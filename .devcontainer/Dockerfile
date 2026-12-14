FROM mcr.microsoft.com/devcontainers/base:bookworm
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Kubernetes tooling is pinned, never "latest", so a rebuild months from now
# produces the same client set the repo's notes were written against. To
# update: bump the ARG below to a newer upstream release tag, keep kubectl
# within one minor version of the clusters in use (kind's default node image
# and the qemu-kubeadm packages), rebuild, and say so in the next session.
#   kubectl  https://dl.k8s.io/release/stable.txt
#   kind     https://github.com/kubernetes-sigs/kind/releases (each release
#            names the kindest/node images built for it)
#   helm     https://github.com/helm/helm/releases
#   k9s      https://github.com/derailed/k9s/releases
#   crictl   https://github.com/kubernetes-sigs/cri-tools/releases
#   etcd     https://github.com/etcd-io/etcd/releases
#   yq       https://github.com/mikefarah/yq/releases
ARG KUBECTL_VERSION=v1.37.4
ARG KIND_VERSION=v0.33.0
ARG HELM_VERSION=v4.3.3
ARG K9S_VERSION=v0.60.0
ARG CRICTL_VERSION=v1.37.0
ARG ETCD_VERSION=v3.7.4
ARG YQ_VERSION=v4.55.1

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates curl git ripgrep jq tzdata python3 python3-yaml \
    openssh-client iproute2 iputils-ping dnsutils tcpdump socat uuid-runtime \
    qemu-system-x86 qemu-utils cloud-image-utils \
    && rm -rf /var/lib/apt/lists/* \
    && KVM_HOLDER=$(getent group 104 | cut -d: -f1) \
    && if [ -n "$KVM_HOLDER" ] && [ "$KVM_HOLDER" != kvm ]; then groupmod -g 1104 "$KVM_HOLDER"; fi \
    && (getent group kvm >/dev/null && groupmod -g 104 kvm || groupadd -g 104 kvm) \
    && usermod -aG kvm vscode

RUN cd /tmp \
    && curl -fsSLO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" \
    && echo "$(curl -fsSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl.sha256")  kubectl" | sha256sum -c - \
    && install -m 0755 kubectl /usr/local/bin/kubectl \
    && curl -fsSLO "https://github.com/kubernetes-sigs/kind/releases/download/${KIND_VERSION}/kind-linux-amd64" \
    && curl -fsSL "https://github.com/kubernetes-sigs/kind/releases/download/${KIND_VERSION}/kind-linux-amd64.sha256sum" | sha256sum -c - \
    && install -m 0755 kind-linux-amd64 /usr/local/bin/kind \
    && curl -fsSLO "https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz" \
    && curl -fsSL "https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz.sha256sum" | sha256sum -c - \
    && tar -xzf "helm-${HELM_VERSION}-linux-amd64.tar.gz" linux-amd64/helm \
    && install -m 0755 linux-amd64/helm /usr/local/bin/helm \
    && curl -fsSLO "https://github.com/derailed/k9s/releases/download/${K9S_VERSION}/k9s_Linux_amd64.tar.gz" \
    && curl -fsSL "https://github.com/derailed/k9s/releases/download/${K9S_VERSION}/checksums.sha256" | grep ' k9s_Linux_amd64.tar.gz$' | sha256sum -c - \
    && tar -xzf k9s_Linux_amd64.tar.gz k9s \
    && install -m 0755 k9s /usr/local/bin/k9s \
    && curl -fsSLO "https://github.com/kubernetes-sigs/cri-tools/releases/download/${CRICTL_VERSION}/crictl-${CRICTL_VERSION}-linux-amd64.tar.gz" \
    && echo "$(curl -fsSL "https://github.com/kubernetes-sigs/cri-tools/releases/download/${CRICTL_VERSION}/crictl-${CRICTL_VERSION}-linux-amd64.tar.gz.sha256")  crictl-${CRICTL_VERSION}-linux-amd64.tar.gz" | sha256sum -c - \
    && tar -xzf "crictl-${CRICTL_VERSION}-linux-amd64.tar.gz" crictl \
    && install -m 0755 crictl /usr/local/bin/crictl \
    && curl -fsSLO "https://github.com/etcd-io/etcd/releases/download/${ETCD_VERSION}/etcd-${ETCD_VERSION}-linux-amd64.tar.gz" \
    && curl -fsSL "https://github.com/etcd-io/etcd/releases/download/${ETCD_VERSION}/SHA256SUMS" | grep " etcd-${ETCD_VERSION}-linux-amd64.tar.gz$" | sha256sum -c - \
    && tar -xzf "etcd-${ETCD_VERSION}-linux-amd64.tar.gz" \
    && install -m 0755 "etcd-${ETCD_VERSION}-linux-amd64/etcdctl" "etcd-${ETCD_VERSION}-linux-amd64/etcdutl" /usr/local/bin/ \
    && curl -fsSL "https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/yq_linux_amd64" -o /usr/local/bin/yq \
    && chmod 0755 /usr/local/bin/yq \
    && rm -rf /tmp/* \
    && kubectl version --client && kind version && helm version --short && k9s version --short \
    && crictl --version && etcdctl version && yq --version

RUN GH_RELEASE=$(curl -fsSL https://api.github.com/repos/cli/cli/releases/latest) \
    && GH_DEB=$(echo "$GH_RELEASE" | grep -o 'https://[^"]*linux_amd64\.deb' | head -1) \
    && if [ -n "$GH_DEB" ]; then \
         curl -fsSL "$GH_DEB" -o /tmp/gh.deb \
         && apt-get update && apt-get install -y /tmp/gh.deb \
         && rm -f /tmp/gh.deb; \
       else \
         GH_TAR=$(echo "$GH_RELEASE" | grep -o 'https://[^"]*linux_amd64\.tar\.gz' | head -1) \
         && curl -fsSL "$GH_TAR" -o /tmp/gh.tar.gz \
         && tar -xzf /tmp/gh.tar.gz -C /usr/local --strip-components=1 \
         && rm -f /tmp/gh.tar.gz; \
       fi \
    && rm -rf /var/lib/apt/lists/* \
    && gh --version

USER vscode
ENV PATH="/home/vscode/.local/bin:${PATH}"

RUN kubectl completion bash > /home/vscode/.kubectl-completion.bash \
    && echo 'source ~/.kubectl-completion.bash' >> /home/vscode/.bashrc \
    && mkdir -p /home/vscode/.kube

RUN curl -fsSL https://claude.ai/install.sh | bash -s stable \
    && claude --version \
    && mkdir -p /home/vscode/.claude
