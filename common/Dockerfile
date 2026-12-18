ARG UBUNTU_VERSION=26.04
FROM docker.io/library/ubuntu:${UBUNTU_VERSION}

ARG TZ=Asia/Shanghai
ARG LANG=en_US.UTF-8
ARG EXTRA_LOCALES="zh_CN.UTF-8"
ENV TZ=${TZ}
ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-c"]

RUN apt-get update && \
    DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
        autoconf bear build-essential ca-certificates ccache cmake curl gh git less locales lsof nano openssh-client python-is-python3 sudo vim wget tmux && \
    for loc in ${LANG} ${EXTRA_LOCALES}; do \
        sed -i "/^# *${loc} /s/^# *//" /etc/locale.gen; \
    done && \
    locale-gen && \
    rm -rf /var/lib/apt/lists/*

RUN wget -q -O /tmp/bazelisk.deb \
        "https://github.com/bazelbuild/bazelisk/releases/latest/download/bazelisk-amd64.deb" && \
    apt-get update && \
    apt-get install -y --no-install-recommends /tmp/bazelisk.deb && \
    rm -f /tmp/bazelisk.deb && \
    rm -rf /var/lib/apt/lists/*

RUN wget -q -O /tmp/mihomo.gz \
        "https://github.com/MetaCubeX/mihomo/releases/download/v1.19.35/mihomo-linux-amd64-v3-v1.19.35.gz" && \
    gzip -dc /tmp/mihomo.gz > /usr/local/bin/mihomo && \
    chmod 755 /usr/local/bin/mihomo && \
    rm -f /tmp/mihomo.gz

ENV LANG=${LANG} LC_ALL=${LANG}
ENV PATH=/usr/lib/ccache:${PATH}

ARG USERNAME=devuser
ARG USER_UID=1000
ARG USER_GID=1000
RUN if getent passwd ${USER_UID} >/dev/null; then \
        OLDUSER=$(getent passwd ${USER_UID} | cut -d: -f1); \
        OLDGID=$(id -g ${OLDUSER}); \
        OLDGROUP=$(getent group ${OLDGID} | cut -d: -f1); \
        usermod -l ${USERNAME} -d /home/${USERNAME} -m ${OLDUSER}; \
        groupmod -n ${USERNAME} ${OLDGROUP}; \
        usermod -g ${USERNAME} ${USERNAME}; \
    else \
        groupadd --gid ${USER_GID} ${USERNAME}; \
        useradd --uid ${USER_UID} --gid ${USER_GID} -m ${USERNAME}; \
    fi \
    && echo "${USERNAME} ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/${USERNAME}

RUN mkdir -p /workspaces && \
    chown -R ${USERNAME}:${USERNAME} /workspaces

WORKDIR /workspaces
