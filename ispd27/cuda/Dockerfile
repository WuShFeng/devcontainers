FROM ghcr.io/wushfeng/devcontainer-ispd27:base

ARG USERNAME=devuser

USER root

RUN wget -q -O /tmp/cuda-keyring.deb \
        https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb && \
    dpkg -i /tmp/cuda-keyring.deb && \
    rm -f /tmp/cuda-keyring.deb && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        cuda-compiler-12-9 cuda-cudart-dev-12-9 && \
    rm -rf /var/lib/apt/lists/* && \
    mkdir -p /etc/OpenCL/vendors && \
    printf 'libnvidia-opencl.so.1\n' > /etc/OpenCL/vendors/nvidia.icd

ENV CUDA_HOME=/usr/local/cuda-12.9 \
    NVIDIA_DRIVER_CAPABILITIES=compute,utility
ENV PATH=${CUDA_HOME}/bin:$PATH \
    LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${CUDA_HOME}/lib64

USER ${USERNAME}
