# kind-local clusters

Shared infrastructure note, not an exercise itself. Every `kind-local/<dir>/`
exercise runs on a throwaway kind cluster: each Kubernetes "node" is a
container (`kindest/node`, with systemd, kubelet and containerd inside it)
on the host's Docker daemon, which the devcontainer reaches through
Docker-outside-of-Docker. A cluster is created from the kind config file
that exercise contains, used for the sitting, and deleted at session close.

This file is infrastructure Claude maintains, the same tier as
`.devcontainer/` — not the learning material itself. Everything inside a
`kind-local/<dir>/` exercise directory (the kind config, every manifest, any
Dockerfile for an image the exercise builds) is written by you, guided
Socratically — fresh, or carried over from one of your own earlier exercises
(see CLAUDE.md's "Exercise files"). Claude never writes or completes any of
it (see CLAUDE.md's "Hard constraints").

## Versions

The `kind` binary pinned in `.devcontainer/Dockerfile` (v0.33.0 when this
repo was set up) defaults to one `kindest/node` image (Kubernetes v1.37.0 for
that release); `kubectl` is pinned within one minor version of it. Each kind
release notes list the node images built for it, by digest — an exercise
that needs a specific Kubernetes version names that image, with its
`@sha256:` digest, in its own kind config. Confirm what a cluster actually
runs with `kubectl version` and `kubectl get nodes -o wide`, never from this
file.

## Create a cluster

Cluster names are prefixed with the exercise directory, because the host's
daemon is shared with everything else running on this machine:

```bash
kind create cluster --name <dir> --config kind-local/<dir>/<kind-config>.yaml
```

That works, but it leaves `kubectl` pointing somewhere unreachable — the
first Docker-outside-of-Docker pitfall. kind publishes each cluster's API
server on the host's `127.0.0.1:<random port>` and writes that address into
`~/.kube/config`. From inside the devcontainer, `127.0.0.1` is the
devcontainer's own loopback, so every `kubectl` call fails with
`connection refused`, even though `kind create` itself succeeded (kind
drives the nodes with `docker exec`, never through that port). The fix is
to put the devcontainer on kind's own Docker network and switch to the
internal address, the control-plane container's name on port 6443, which
the cluster's serving certificate already covers:

```bash
# once per devcontainer, after the first cluster created the `kind` network:
docker network connect kind "$(hostname)" 2>/dev/null || true

# rewrite the kind-<dir> context to the in-network address:
kind export kubeconfig --internal --name <dir>
kubectl config current-context        # kind-<dir>
kubectl get nodes -o wide
```

`$(hostname)` inside a devcontainer is its own container ID, which is what
`docker network connect` expects. Once attached, every node container is
directly reachable by name and IP from the devcontainer (`kubectl get nodes
-o wide` shows the IPs), so a NodePort is reached at
`http://<node-ip>:<node-port>` straight from here. A kind config's
`extraPortMappings` publishes on the *host's* interfaces instead, so
`localhost:<port>` from the devcontainer doesn't reach it, for the same
reason as the kubeconfig — it matters only when something on the host
itself needs the port. A
multi-control-plane config adds an `<dir>-external-load-balancer` container,
and `--internal` then points at that instead.

## Bind mounts (`extraMounts`)

The second pitfall: a kind config's `extraMounts.hostPath` is resolved by
the host's Docker daemon, on the *host*, where `/workspaces/...` doesn't
exist — Docker silently creates an empty directory there and the node sees
nothing. A mount from this workspace must use the workspace's host-side
path, looked up from the devcontainer's own mounts (run from the repo
root):

```bash
HOST_WS=$(docker inspect "$(hostname)" \
  --format '{{range .Mounts}}{{if eq .Destination "'"$PWD"'"}}{{.Source}}{{end}}{{end}}')
echo "$HOST_WS"
```

Which host path goes into the exercise's own kind config is that exercise's
decision; this file only explains why a devcontainer path there is wrong.

## Images

Nodes run containerd, not Docker, so an image built with `docker build`
exists only in the host daemon until it is copied into every node:

```bash
docker build -t <name>:<tag> kind-local/<dir>/<image-dir>
kind load docker-image <name>:<tag> --name <dir>
docker exec <dir>-worker crictl images | grep <name>    # confirm it arrived
```

## Looking inside a node

A node is a container, so node-side checks are `docker exec` into it:
`crictl ps`, `crictl inspect`, `journalctl -u kubelet`, the cgroup tree
under `/sys/fs/cgroup`, `ip`, `nft list ruleset`. What those show is the
node container's view of the host's kernel — see CLAUDE.md's "Cross-target
comparison" for what that can and can't prove.

## Resource limits

Node containers get no CPU or memory limit, and every node reports the
whole host as its capacity (20 CPUs and about 31 GiB here), however many
nodes there are — so requests, limits, QoS and eviction behave as if each
node were the full machine, and memory pressure is shared by all of them
plus everything else on the host. Sessions about real node sizes belong on
`qemu-kubeadm`. A two-to-four-node cluster idles at roughly 1–2 GB of host
memory; check `free -g` before creating a large one, and don't run a large
kind cluster and the `qemu-kubeadm` VMs at the same time.

The host's inotify limits are kind's best-known failure mode: this host has
`fs.inotify.max_user_instances = 128` and `max_user_watches = 65536`, and
kind's own known-issues page recommends 512 and 524288. Symptoms are pods
failing with `too many open files` or a kube-proxy/kubelet that won't start
on larger clusters. The fix is a host-side `sysctl`, outside the
devcontainer, and therefore your decision — never worked around from here.

## Tear down

```bash
kind delete cluster --name <dir>
kind get clusters                      # confirm nothing from this sitting is left
```

The `kind` Docker network is left in place by kind and the devcontainer can
stay attached to it; `docker network disconnect kind "$(hostname)"` detaches
it when no cluster is left. Every cluster is ephemeral: deleted at the end
of the sitting that created it, regardless of whether the exercise
concluded (the exercise's *files* persist; the cluster never needs to).
