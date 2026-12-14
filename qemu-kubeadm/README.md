# qemu-kubeadm nodes

Shared infrastructure note, not an exercise itself. Every `qemu-kubeadm/<dir>/`
exercise runs on small QEMU/KVM virtual machines booted inside the
devcontainer from a Debian cloud image: empty, SSH-reachable machines on a
private network, and nothing else. Everything that turns them into a
cluster — kernel modules and sysctls, the container runtime, kubelet and
kubeadm, `kubeadm init`/`join`, the CNI — is the exercise, written and run by
you, guided Socratically (see CLAUDE.md's "Exercise files" and "Hard
constraints"). This file only brings the empty machines up and down; it is
infrastructure Claude maintains, the same tier as `.devcontainer/`.

## Why VMs, and why this layout

kind's nodes are containers sharing the host's kernel (see
`kind-local/README.md`); these are real machines with their own kernel,
systemd, memory size and boot sequence, which is the whole point of this
target (see CLAUDE.md's "Cross-target comparison"). The image is Debian 13's
`generic` cloud image rather than `genericcloud`: same cloud-init, but the
full kernel, so CNI plugins don't run into a trimmed module set. It's the
same family of image packer-with-llm's qemu sessions build on.

The VMs need to reach each other, the devcontainer needs to reach them
(SSH, and `kubectl` to the API server), and they need the internet (apt,
`pkgs.k8s.io`, container registries) — all without root on the host. QEMU's
user-mode networking alone can't do it: every VM gets its own private
`10.0.2.0/24` that no other VM can see. So each VM gets two NICs:

- **uplink** — user-mode networking (slirp): outbound internet through
  QEMU itself, no host privileges, no NAT rules anywhere. Every VM sees the
  same `10.0.2.15` here, and this NIC carries the default route.
- **cluster** — a tap device on a Linux bridge, `k8sbr0` (`10.20.0.0/24`),
  that exists only inside the devcontainer's own network namespace. The
  devcontainer is `10.20.0.1` on it, so it reaches every node directly.
  Creating the bridge and taps needs `CAP_NET_ADMIN` and `/dev/net/tun` in
  the devcontainer — both granted in `.devcontainer/devcontainer.json` —
  and `sudo` inside the devcontainer, which is not root on the host.

The two-NIC layout has a consequence a cluster build must deal with
deliberately: anything that guesses "this node's IP" from the default route
(kubelet's node IP, kubeadm's advertise address, some CNIs' interface
choice) finds the uplink's `10.0.2.15` — identical on every node, and
unreachable from the others. Which address each component should use, and
how it's told, is part of the cluster-building exercise, not of this file.

Address plan (the cluster network, MACs derived from the last octet):

| VM    | role            | cluster IP   | uplink MAC          | cluster MAC         | default size   |
|-------|-----------------|--------------|---------------------|---------------------|----------------|
| —     | devcontainer    | 10.20.0.1    | —                   | —                   | —              |
| —     | reserved (VIP)  | 10.20.0.10   | —                   | —                   | —              |
| `cp1` | control plane   | 10.20.0.11   | 52:54:00:02:00:11   | 52:54:00:20:00:11   | 2 vCPU, 3 GiB  |
| `cp2` | control plane   | 10.20.0.12   | 52:54:00:02:00:12   | 52:54:00:20:00:12   | 2 vCPU, 3 GiB  |
| `cp3` | control plane   | 10.20.0.13   | 52:54:00:02:00:13   | 52:54:00:20:00:13   | 2 vCPU, 3 GiB  |
| `w1`  | worker          | 10.20.0.21   | 52:54:00:02:00:21   | 52:54:00:20:00:21   | 2 vCPU, 2 GiB  |
| `w2`  | worker          | 10.20.0.22   | 52:54:00:02:00:22   | 52:54:00:20:00:22   | 2 vCPU, 2 GiB  |

The default cluster is `cp1`, `w1`, `w2` (7 GiB of host memory); HA/etcd
sessions add `cp2` and `cp3` (13 GiB). An HA control plane needs a stable
endpoint that isn't any single node's address — `10.20.0.10` is left free
for it, and providing it (a virtual IP or a load balancer) is that session's
work. The cluster network avoids the usual defaults for pod and Service
ranges (`10.244.0.0/16`, `192.168.0.0/16`, `10.96.0.0/12`), but which ranges
the cluster actually uses is the exercise's decision. Every VM gets a
unique MAC per NIC, a unique SMBIOS UUID (`-uuid`, which the guest reports
as `product_uuid`), a unique hostname, and its own disk — kubeadm's
preflight checks expect all of these to differ between nodes. The 2 vCPU /
3 GiB control-plane size clears kubeadm's preflight minimum (2 CPUs,
1700 MB); change sizes only for a reason the session states.

## Prepare (once per devcontainer start)

Run from the repo root. The bridge and taps live in the devcontainer's
network namespace, so they vanish when the devcontainer is rebuilt or
restarted and are recreated here:

```bash
sudo ip link add k8sbr0 type bridge
sudo ip addr add 10.20.0.1/24 dev k8sbr0
sudo ip link set k8sbr0 up
for vm in cp1 w1 w2; do                       # add cp2 cp3 for HA
  sudo ip tuntap add dev tap-$vm mode tap user vscode
  sudo ip link set tap-$vm master k8sbr0 up
done
```

The base image is downloaded once into `.cache/` (gitignored, deliberately
kept across sittings — it's an upstream download, not session state) and
verified against Debian's published checksums. It's pinned to a dated
build; to move to a newer one, pick a newer directory from
<https://cloud.debian.org/images/cloud/trixie/> and update `SERIAL`:

```bash
SERIAL=20261209-2687
BASE=.cache/qemu-kubeadm/debian-13-generic-amd64-$SERIAL.qcow2
mkdir -p .cache/qemu-kubeadm
if [ ! -f "$BASE" ]; then
  curl -fL -o "$BASE" "https://cloud.debian.org/images/cloud/trixie/$SERIAL/debian-13-generic-amd64-$SERIAL.qcow2"
  (cd .cache/qemu-kubeadm && curl -fsSL "https://cloud.debian.org/images/cloud/trixie/$SERIAL/SHA512SUMS" \
     | grep " debian-13-generic-amd64-$SERIAL.qcow2\$" | sha512sum -c -)
fi
```

## Boot the VMs (once per sitting)

A throwaway key pair, then per VM: a copy-on-write disk on top of the base
image (20 GiB virtual, cloud-init grows the root filesystem on first boot),
a NoCloud seed, and a daemonized QEMU. The seed does only what makes an
empty machine reachable — hostname, the login key for the image's default
`debian` user, and the static cluster address — and nothing about
Kubernetes:

```bash
Q=.tmp/qemu-kubeadm
mkdir -p "$Q"
[ -f "$Q/id_ed25519" ] || ssh-keygen -t ed25519 -N "" -q -f "$Q/id_ed25519"

boot_vm() {  # boot_vm <name> <last-octet> <vcpus> <memory-MiB>
  local vm=$1 n=$2 cpus=$3 mem=$4 d="$Q/$1"
  mkdir -p "$d"
  qemu-img create -q -f qcow2 -F qcow2 -b "$PWD/$BASE" "$d/disk.qcow2" 20G
  printf 'instance-id: %s\nlocal-hostname: %s\n' "$vm-$(date +%s)" "$vm" > "$d/meta-data"
  printf '#cloud-config\nssh_pwauth: false\nssh_authorized_keys:\n  - %s\n' \
    "$(cat "$Q/id_ed25519.pub")" > "$d/user-data"
  printf 'version: 2\nethernets:\n  uplink:\n    match:\n      macaddress: "52:54:00:02:00:%s"\n    dhcp4: true\n  cluster:\n    match:\n      macaddress: "52:54:00:20:00:%s"\n    addresses: [10.20.0.%s/24]\n' \
    "$n" "$n" "$n" > "$d/network-config"
  cloud-localds -N "$d/network-config" "$d/seed.img" "$d/user-data" "$d/meta-data"
  qemu-system-x86_64 -name "k8s-$vm" -machine q35,accel=kvm -cpu host \
    -smp "$cpus" -m "$mem" -uuid "$(uuidgen)" \
    -drive file="$d/disk.qcow2",if=virtio,format=qcow2 \
    -drive file="$d/seed.img",if=virtio,format=raw,readonly=on \
    -netdev user,id=uplink -device virtio-net-pci,netdev=uplink,mac=52:54:00:02:00:$n \
    -netdev tap,id=cluster,ifname=tap-$vm,script=no,downscript=no \
    -device virtio-net-pci,netdev=cluster,mac=52:54:00:20:00:$n \
    -display none -serial file:"$d/console.log" \
    -monitor unix:"$d/monitor.sock",server,nowait \
    -pidfile "$d/qemu.pid" -daemonize
}

boot_vm cp1 11 2 3072
boot_vm w1  21 2 2048
boot_vm w2  22 2 2048
# HA: boot_vm cp2 12 2 3072; boot_vm cp3 13 2 3072
```

`-daemonize` detaches QEMU from the shell, so the VMs aren't harness
background jobs and keep running for the whole sitting; the devcontainer's
`init: true` reaps them when they exit. Boot to SSH takes well under a
minute with KVM; `console.log` shows the boot and cloud-init if one doesn't
come up. Inside each guest, the uplink NIC appears as `enp0s2` and the
cluster NIC as `enp0s3`.

## Reach a node

```bash
SSH="ssh -i $Q/id_ed25519 -o UserKnownHostsFile=$Q/known_hosts -o StrictHostKeyChecking=accept-new"
$SSH debian@10.20.0.11 hostname
$SSH debian@10.20.0.11 ip -br addr      # enp0s2 10.0.2.15 (uplink), enp0s3 10.20.0.11 (cluster)
scp -i $Q/id_ed25519 -o UserKnownHostsFile=$Q/known_hosts <file> debian@10.20.0.11:
```

`debian` has passwordless `sudo`. Every sitting boots fresh disks, so every
node presents new SSH host keys; the per-sitting `known_hosts` under `.tmp/`
keeps that from colliding with anything else (the same trust problem
ansible-with-llm met with recreated containers). Once a cluster exists, a
copy of its admin kubeconfig lives under `$Q/` and is used with
`--kubeconfig` or `KUBECONFIG` — never committed, never kept past the
sitting. `etcdctl` and `etcdutl` are in the devcontainer for talking to the
cluster's etcd over the cluster network once a session has the client
certificates to do so.

## Power operations

Each VM's QEMU monitor socket is how a node is shut down, reset or
"lost" — useful for drain, node-failure and reboot sessions:

```bash
echo system_powerdown | socat - UNIX-CONNECT:$Q/w1/monitor.sock   # ACPI shutdown, like pressing the power button
echo system_reset     | socat - UNIX-CONNECT:$Q/w1/monitor.sock   # hard reset, no clean shutdown
kill -9 "$(cat $Q/w1/qemu.pid)"                                     # the node vanishes mid-flight
```

To restart a stopped VM with its disk intact, rerun only its
`qemu-system-x86_64` command (not `qemu-img create`, which would wipe the
disk, and not the seed with a new `instance-id`, which would make
cloud-init treat it as a new machine).

## Tear down

```bash
for p in $Q/*/qemu.pid; do [ -f "$p" ] && kill "$(cat "$p")"; done
for vm in cp1 cp2 cp3 w1 w2; do sudo ip link del tap-$vm 2>/dev/null; done
sudo ip link del k8sbr0
rm -rf "$Q"
pgrep -a qemu-system || echo "no VMs left"
```

Every VM is ephemeral: destroyed at the end of the sitting that created it,
regardless of whether the exercise concluded (the exercise's *files*
persist; the VMs never need to). Rebuilding the cluster from those files
next sitting is itself part of "Cluster verification discipline" item 4.
`.cache/qemu-kubeadm/` keeps only the verified base image.
