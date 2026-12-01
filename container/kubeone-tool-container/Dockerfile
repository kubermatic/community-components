# Copyright YEAR The XXX Authors.
#
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
#
#     http://www.apache.org/licenses/LICENSE-2.0
#
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.


ARG ARCH=amd64
ARG OS=linux
ARG BASE_IMAGE=ubuntu:24.04
FROM ${BASE_IMAGE}
# FIXME: Validate every software to see if it offers darwin and arm64 builds and replace hardcoded values with variables
# Added args again since args before FROM are not available after FROM statement [Ref: https://docs.docker.com/engine/reference/builder/#understand-how-arg-and-from-interact]
ARG ARCH
ARG OS
USER 0
ENV GO111MODULE=on
ENV DEBIAN_FRONTEND=noninteractive

# All APT-managed software is installed in a single transaction to keep the
# image small and the build fast:
#   1. Bootstrap just enough to reach HTTPS-protected repos.
#   2. Configure every third-party APT source from apt-sources.sh.
#   3. Install the full package list from apt-packages.txt.
# Package list and repository setup live in their own files (see those for
# what each entry is for and why each repo is needed).
COPY apt-packages.txt apt-sources.sh /tmp/
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        ca-certificates curl gnupg lsb-release \
        apt-transport-https software-properties-common && \
    bash /tmp/apt-sources.sh && \
    apt-get update && \
    sed 's/#.*$//' /tmp/apt-packages.txt | xargs apt-get install -y && \
    apt-get autoremove -y && apt-get clean && \
    rm -rf /var/lib/apt/lists/* /tmp/apt-packages.txt /tmp/apt-sources.sh

RUN terraform -install-autocomplete

# Install AWS CLI
RUN curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" && \
    unzip awscliv2.zip && \
    ./aws/install && \
    rm -rf awscliv2.zip aws

# Install govc
RUN curl -L $(curl -s https://api.github.com/repos/vmware/govmomi/releases/latest | grep browser_download_url | grep -i govc_linux_x86 | cut -d '"' -f 4) | tar -xvz govc && mv govc /usr/local/bin && \
    chmod +x /usr/local/bin/govc

# Install just from GitHub releases (Ubuntu packages are outdated)
# https://github.com/casey/just/
RUN JUST_VERSION=$(curl -s https://api.github.com/repos/casey/just/releases/latest | jq -r '.tag_name') && \
    curl -LO "https://github.com/casey/just/releases/download/${JUST_VERSION}/just-${JUST_VERSION}-x86_64-unknown-linux-musl.tar.gz" && \
    tar -xzf just-${JUST_VERSION}-x86_64-unknown-linux-musl.tar.gz just && \
    install -o root -g root -m 0755 just /usr/local/bin/just && \
    rm -f just just-${JUST_VERSION}-x86_64-unknown-linux-musl.tar.gz

# Install Helmfile and required Helm plugins
RUN HELMFILE_VERSION=$(curl -s https://api.github.com/repos/helmfile/helmfile/releases/latest | jq -r '.tag_name' | sed 's/v//') && \
    curl -LO "https://github.com/helmfile/helmfile/releases/download/v${HELMFILE_VERSION}/helmfile_${HELMFILE_VERSION}_linux_amd64.tar.gz" && \
    tar -xzf helmfile_${HELMFILE_VERSION}_linux_amd64.tar.gz && \
    mv helmfile /usr/local/bin/helmfile && \
    chmod +x /usr/local/bin/helmfile && \
    rm -f helmfile_${HELMFILE_VERSION}_linux_amd64.tar.gz
    # helm-diff and other plugins installed after USER kubermatic switch below.

# Install Yq
RUN RELEASE_URL=$(curl -Ls -o /dev/null -w %{url_effective} https://github.com/mikefarah/yq/releases/latest) && \
    YQ_LATEST="${RELEASE_URL##*/}" && \
    wget https://github.com/mikefarah/yq/releases/download/$YQ_LATEST/yq_linux_amd64 -O /usr/bin/yq && chmod +x /usr/bin/yq

# Install velero
RUN mkdir /tmp/velero-inst && cd /tmp/velero-inst \
    && curl -L $(curl -sL https://api.github.com/repos/vmware-tanzu/velero/releases/latest | grep browser_download_url | grep -i linux-amd64 | cut -d '"' -f 4) | tar --strip 1 -xzf - \
    && chmod +x velero && mv velero /usr/bin && cd \
    && velero version --client-only

# Install KubeOne
ARG kubeone_version
RUN VERSION=$kubeone_version && \
    curl -LO "https://github.com/kubermatic/kubeone/releases/download/v${VERSION}/kubeone_${VERSION}_linux_amd64.zip" && \
    unzip kubeone_${VERSION}_linux_amd64.zip -d kubeone_${VERSION}_linux_amd64 && \
    mv kubeone_${VERSION}_linux_amd64/kubeone /usr/local/bin && \
    rm -rf kubeone_*

# Install kubeovn kubectl plugin ko
# https://kubeovn.github.io/docs/v1.14.x/en/ops/kubectl-ko/
ARG kubeovn_ko_release
RUN wget https://raw.githubusercontent.com/kubeovn/kube-ovn/release-${kubeovn_ko_release}/dist/images/kubectl-ko && \
    mv kubectl-ko /usr/local/bin/kubectl-ko && \
    chmod +x /usr/local/bin/kubectl-ko && \
    /usr/local/bin/kubectl-ko

# Install kustomize
RUN curl -s "https://raw.githubusercontent.com/kubernetes-sigs/kustomize/master/hack/install_kustomize.sh"  | bash && \
    mv kustomize /usr/local/bin

# Install Sops
RUN SOPS_VERSION=$(curl -w '%{url_effective}' -I -L -s -S https://github.com/mozilla/sops/releases/latest -o /dev/null | sed -e 's|.*/v||') && \
    curl -LO https://github.com/getsops/sops/releases/download/v${SOPS_VERSION}/sops-v${SOPS_VERSION}.linux.amd64 && \
    install -o root -g root -m 0755 sops-v${SOPS_VERSION}.linux.amd64 /usr/local/bin/sops && \
    rm sops-*

# Install the Vault CLI, latest OSS release, from the release zip. Not from the
# HashiCorp apt repo: that package is built for a server, its postinst generates
# a TLS private key under /opt/vault/tls and sets cap_ipc_lock on the binary,
# which then fails with "Operation not permitted" in containers without IPC_LOCK.
RUN VAULT_VERSION=$(curl -fsSL 'https://api.releases.hashicorp.com/v1/releases/vault/latest?license_class=oss' | jq -r '.version') && \
    curl -fsSLO "https://releases.hashicorp.com/vault/${VAULT_VERSION}/vault_${VAULT_VERSION}_${OS}_${ARCH}.zip" && \
    unzip -o vault_${VAULT_VERSION}_${OS}_${ARCH}.zip vault -d /usr/local/bin && \
    rm vault_${VAULT_VERSION}_${OS}_${ARCH}.zip && \
    vault version

# Install k9s
RUN K9S_RELEASE_URL=$(curl -Ls -o /dev/null -w %{url_effective} https://github.com/derailed/k9s/releases/latest) && \
    K9S_LATEST="${K9S_RELEASE_URL##*/}" && \
    wget -c "https://github.com/derailed/k9s/releases/download/${K9S_LATEST}/k9s_Linux_amd64.tar.gz"  -O - | tar -xz -C /usr/local/bin/

# Cilium CLI
RUN CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/master/stable.txt) && \
    curl -L --remote-name-all https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-${OS}-${ARCH}.tar.gz && \
    sudo tar -C /usr/local/bin -xzvf cilium-${OS}-${ARCH}.tar.gz && \
    rm cilium-${OS}-${ARCH}.tar.gz

# Install LazyGit
RUN LAZYGIT_VERSION=0.37.0 && \
    mkdir /tmp/lazygit-inst && cd /tmp/lazygit-inst && \
    curl -sL https://github.com/jesseduffield/lazygit/releases/download/v${LAZYGIT_VERSION}/lazygit_${LAZYGIT_VERSION}_Linux_x86_64.tar.gz | tar -xvz && \
    mv lazygit /usr/local/bin && \
    cd .. && rm -rf /tmp/lazygit-inst

### INSTALL helper
RUN wget https://raw.githubusercontent.com/kubermatic/fubectl/refs/heads/main/fubectl.source -O /bin/fubectl.source && \
    # powerline go
    wget https://github.com/justjanne/powerline-go/releases/latest/download/powerline-go-linux-amd64 -O /bin/powerline-go && \
    chmod +x /bin/powerline-go

ARG USER=kubermatic
ARG USER_ID=1000
ARG USER_HOME=/home/${USER}
ENV USER_HOME=$USER_HOME
ENV HOME=$USER_HOME
RUN useradd -rm -d ${USER_HOME} -s /bin/bash -g root -G sudo -u ${USER_ID} ${USER} && chown $USER -R $USER_HOME
USER ${USER}
WORKDIR ${USER_HOME}

# Install Helm plugins (helm-diff, helm-secrets, helm-git) as the kubermatic user
# so they land directly in the correct HELM_DATA_HOME.
RUN helm plugin install https://github.com/databus23/helm-diff --verify=false && \
    helm plugin install https://github.com/jkroepke/helm-secrets --verify=false && \
    helm plugin install https://github.com/aslafy-z/helm-git --verify=false

# Install fzf manually since apt-get install does not install bash completion
RUN git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf && ~/.fzf/install

# Install zsh, oh-my-zsh, powerlevel10k
COPY .zshrc ${USER_HOME}
COPY .p10k.zsh ${USER_HOME}
RUN sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)" "" --unattended --keep-zshrc && \
    git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k && \
    git clone --depth=1 https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions && \
    git clone --depth=1 https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting && \
    git clone --depth=1 https://github.com/kubermatic/fubectl.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/fubectl

### INSTALL krew
RUN echo $USER_HOME && mkdir ${USER_HOME}/bin && cd ${USER_HOME}/bin && \
    # krew
    set -x; cd "$(mktemp -d)" && \
    curl -fsSLO "https://github.com/kubernetes-sigs/krew/releases/latest/download/krew-linux_amd64.tar.gz" && \
    tar -zxvf krew*.tar.gz && \
    KREW=./krew-"$(uname | tr '[:upper:]' '[:lower:]')_$(uname -m | sed -e 's/x86_64/amd64/' -e 's/arm.*$/arm/')" && \
    "$KREW" install krew && \
    rm -rf *

### configure bash, use attach to ensure previous changes are stored
COPY .bashrc .gitconfig /tmp/
RUN cat /tmp/.bashrc >> $USER_HOME/.bashrc && cat /tmp/.gitconfig >> $USER_HOME/.gitconfig
USER 0
RUN cp $USER_HOME/.bashrc /root/.bashrc && cp $USER_HOME/.gitconfig /root/.gitconfig
USER ${USER}

# Install minio Operator Kubectl krew plugin, disk utils, resource-capacity and service-account creation
# Install fubectl dependencies
RUN bash -ic 'kubectl krew install minio df-pv pv-migrate pvmigrate resource-capacity view-serviceaccount-kubeconfig virt view-secret kyverno oidc-login view-allocations && kinstall' && \
    ln -s "$(find $USER_HOME/.krew -name virtctl -type f 2>/dev/null | head -1)" $USER_HOME/.krew/bin/virtctl

### Init terrafrom poviders to cache provider binaries for offline setups
COPY terraform_libraries.tf .
RUN terraform init -input=false && \
    mkdir -p ${USER_HOME}/.terraform.d/plugins/linux_amd64 && \
    mv .terraform/providers ${USER_HOME}/.terraform.d/plugins/linux_amd64/
ENV TF_CLI_ARGS_init="-plugin-dir ${USER_HOME}/.terraform.d/plugins/linux_amd64/providers"

##only if you start ssh on demand
EXPOSE 22

SHELL ["/bin/bash", "-ic"]
### tail to enable to run in backend
CMD exec /bin/bash -c "trap : TERM INT; sleep infinity & wait"
