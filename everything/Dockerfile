FROM docker.io/redhat/ubi10:latest

ARG USERNAME=zuki
ARG USER_UID=1000
ARG USER_GID=1000

# Minimal bootstrap prerequisites for Homebrew (everything else comes from brew)
RUN dnf install -y gcc make git procps-ng file tar \
    && dnf clean all

# Create non-root user (no sudo)
RUN groupadd --gid ${USER_GID} ${USERNAME} \
    && useradd --uid ${USER_UID} --gid ${USER_GID} -m -s /bin/bash ${USERNAME}

# Pre-create the Homebrew prefix owned by the user so the installer needs no sudo
RUN mkdir -p /home/linuxbrew/.linuxbrew \
    && chown -R ${USERNAME}:${USERNAME} /home/linuxbrew

ENV HOMEBREW_PREFIX=/home/linuxbrew/.linuxbrew \
    HOMEBREW_CELLAR=/home/linuxbrew/.linuxbrew/Cellar \
    HOMEBREW_REPOSITORY=/home/linuxbrew/.linuxbrew/Homebrew \
    HOMEBREW_NO_ANALYTICS=1 \
    HOMEBREW_NO_AUTO_UPDATE=1 \
    PATH=/home/linuxbrew/.linuxbrew/bin:/home/linuxbrew/.linuxbrew/sbin:$PATH

USER ${USERNAME}
WORKDIR /home/${USERNAME}

# Install Homebrew
RUN NONINTERACTIVE=1 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)" \
    && echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"' >> ~/.bashrc

# rustup's proxies (cargo, rustc) live in its keg; cargo-installed binaries in ~/.cargo/bin
ENV PATH=/home/${USERNAME}/.cargo/bin:/home/linuxbrew/.linuxbrew/opt/rustup/bin:$PATH

# Toolchains via Homebrew (node provides npm)
RUN brew install git rustup go node \
    && brew cleanup --prune=all

# Install latest stable Rust toolchain (includes cargo)
RUN rustup set profile minimal \
    && rustup default stable

# Install Claude Code (native installer, goes to ~/.local/bin)
ENV PATH=/home/${USERNAME}/.local/bin:$PATH
RUN curl -fsSL https://claude.ai/install.sh | bash
