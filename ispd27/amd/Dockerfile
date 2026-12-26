FROM ghcr.io/wushfeng/devcontainer-ispd27:base

ARG USERNAME=devuser
# DPC++ v6.3.0 的 HIP 适配器依赖 libamdhip64.so.6。
ARG ROCM_VERSION=6.4.4

USER root

RUN wget -q -O /usr/share/keyrings/rocm.asc https://repo.radeon.com/rocm/rocm.gpg.key && \
    echo "deb [arch=amd64 signed-by=/usr/share/keyrings/rocm.asc] https://repo.radeon.com/rocm/apt/${ROCM_VERSION} noble main" \
        > /etc/apt/sources.list.d/rocm.list && \
    printf 'Package: *\nPin: release o=repo.radeon.com\nPin-Priority: 600\n' > /etc/apt/preferences.d/rocm && \
    apt-get update && \
    apt-get install -y --no-install-recommends rocm-hip-runtime rocm-device-libs libxml2 && \
    rm -rf /var/lib/apt/lists/*

ENV ROCM_PATH=/opt/rocm
ENV PATH=${ROCM_PATH}/bin:$PATH \
    LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${ROCM_PATH}/lib

USER ${USERNAME}
