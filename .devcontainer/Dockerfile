FROM fedora:44

ARG USER_NAME=${USER_NAME:-dev.user}
ARG USER_UID=${USER_UID:-1000}
ARG USER_GID=${USER_GID:-1000}

# Update the system and install necessary packages e limpar o cache do dnf para reduzir o tamanho da imagem
RUN dnf -y update \
    && dnf -y install \
    git \
    ripgrep \
    && dnf clean all

# Install UV ------------------------------------
ENV UV_LINK_MODE=copy

ADD https://astral.sh/uv/install.sh /uv-installer.sh
RUN sh /uv-installer.sh \
    && rm /uv-installer.sh \
    && mv /root/.local/bin/uv /usr/local/bin/uv \
    && mv /root/.local/bin/uvx /usr/local/bin/uvx

RUN groupadd -g ${USER_GID} dev_group && \
    useradd -u ${USER_UID} -g dev_group -m -s /bin/bash ${USER_NAME}

RUN mkdir -pv /workspace \
    && chown ${USER_UID}:${USER_GID} /workspace

USER ${USER_NAME}
RUN curl -s https://ohmyposh.dev/install.sh | bash -s \
    && echo 'eval "$(oh-my-posh init bash --config https://raw.githubusercontent.com/mgrb/oh-my-posh/refs/heads/main/themes/star.omp.json)"' >> /home/${USER_NAME}/.bashrc \
    && curl -fsSL https://antigravity.google/cli/install.sh | bash \
    && uv tool install commitizen \
    && uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v0.11.9

# Set the working directory
WORKDIR /workspace

CMD ["sleep", "infinity"]
