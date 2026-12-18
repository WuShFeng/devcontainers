FROM ghcr.io/wushfeng/devcontainer-ispd27:cuda

ARG USERNAME=devuser

USER root

RUN wget -q -O /tmp/mihomo.gz \
        "https://github.com/MetaCubeX/mihomo/releases/download/v1.19.35/mihomo-linux-amd64-v3-v1.19.35.gz" && \
    gzip -dc /tmp/mihomo.gz > /usr/local/bin/mihomo && \
    chmod 755 /usr/local/bin/mihomo && \
    rm -f /tmp/mihomo.gz

USER ${USERNAME}
