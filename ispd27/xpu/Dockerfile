FROM ghcr.io/wushfeng/devcontainer-ispd27:base

ARG USERNAME=devuser

USER root

RUN wget -q -O /usr/share/keyrings/intel-graphics.asc \
        https://repositories.intel.com/gpu/intel-graphics.key && \
    echo "deb [arch=amd64 signed-by=/usr/share/keyrings/intel-graphics.asc] https://repositories.intel.com/gpu/ubuntu noble unified" \
        > /etc/apt/sources.list.d/intel-graphics.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends libze-intel-gpu1 intel-opencl-icd \
        libopenvino-intel-gpu-plugin-${OPENVINO_VERSION} && \
    rm -rf /var/lib/apt/lists/*

USER ${USERNAME}
