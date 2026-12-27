FROM ghcr.io/wushfeng/devcontainer-common:24.04

ARG USERNAME=devuser

RUN mkdir -p /opt/miniconda3 && \
    wget -q https://repo.anaconda.com/miniconda/Miniconda3-py312_26.9.4-1-Linux-x86_64.sh \
        -O /opt/miniconda3/miniconda.sh && \
    bash /opt/miniconda3/miniconda.sh -b -u -p /opt/miniconda3 && \
    rm -f /opt/miniconda3/miniconda.sh && \
    . /opt/miniconda3/etc/profile.d/conda.sh && \
    conda activate base && \
    CONDA_PLUGINS_AUTO_ACCEPT_TOS=true conda install -y -c conda-forge tbb-devel && \
    conda clean -afy

ENV PATH=/opt/miniconda3/bin:$PATH

COPY --from=ghcr.io/wushfeng/devcontainer-oss-cad-suite:20260929 /opt/oss-cad-suite /opt/oss-cad-suite
ENV PATH=/opt/oss-cad-suite/bin:$PATH

COPY --from=ghcr.io/wushfeng/devcontainer-kepler-formal:latest /opt/kepler-formal /usr/local

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libqt6gui6 libxcb-cursor0 clangd clang-format && \
    rm -rf /var/lib/apt/lists/*

RUN curl -fsSL -o /tmp/openroad.tar.gz \
        "https://github.com/WuShFeng/OpenROAD/releases/download/ispd27/openroad-ispd27-linux-x86_64.tar.gz" && \
    tar -xzf /tmp/openroad.tar.gz -C /opt && \
    mv /opt/openroad/bin/openroad /usr/local/bin/openroad && \
    rm -rf /opt/openroad /tmp/openroad.tar.gz

RUN . /opt/miniconda3/etc/profile.d/conda.sh && \
    conda activate base && \
    pip install --no-cache-dir --no-deps \
        "https://github.com/WuShFeng/OpenROAD/releases/download/ispd27/openroad-0.0.1-cp310-abi3-linux_x86_64.whl" && \
    SITE=$(python -c 'import site; print(site.getsitepackages()[0])') && \
    echo python > "$SITE/openroad.pth" && \
    pip cache purge && \
    conda clean -afy

# OpenCL CPU 运行时和 DPC++ 的 SYCL / Unified Runtime 适配器。
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        libhwloc15 libzstd1 libtinfo6 clinfo \
        ocl-icd-libopencl1 ocl-icd-opencl-dev opencl-headers opencl-clhpp-headers && \
    rm -rf /var/lib/apt/lists/*

RUN wget -q -O /usr/share/keyrings/oneapi-archive-keyring.asc \
        https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB && \
    echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.asc] https://apt.repos.intel.com/oneapi all main" \
        > /etc/apt/sources.list.d/oneAPI.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends intel-oneapi-runtime-opencl && \
    rm -rf /var/lib/apt/lists/*

# CUDA/HIP 编译依赖，运行时由 GPU 子镜像提供。
RUN wget -q -O /tmp/cuda-keyring.deb \
        https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2404/x86_64/cuda-keyring_1.1-1_all.deb && \
    dpkg -i /tmp/cuda-keyring.deb && \
    rm -f /tmp/cuda-keyring.deb && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        cuda-nvcc-13-5 cuda-cudart-dev-13-5 && \
    ln -sfn /usr/local/cuda-13.5 /usr/local/cuda && \
    rm -rf /var/lib/apt/lists/*

RUN wget -q -O /usr/share/keyrings/rocm.asc https://repo.radeon.com/rocm/rocm.gpg.key && \
    echo "deb [arch=amd64 signed-by=/usr/share/keyrings/rocm.asc] https://repo.radeon.com/rocm/apt/6.4.4 noble main" \
        > /etc/apt/sources.list.d/rocm.list && \
    printf 'Package: *\\nPin: release o=repo.radeon.com\\nPin-Priority: 600\\n' > /etc/apt/preferences.d/rocm && \
    apt-get update && \
    apt-get install -y --no-install-recommends rocm-hip-runtime-dev && \
    rm -rf /var/lib/apt/lists/*

RUN wget -q -O /tmp/sycl_linux.tar.gz \
        "https://github.com/intel/llvm/releases/download/v6.3.0/sycl_linux.tar.gz" && \
    echo "1b06d89dd0e64caa578bbf2ae72f03b7178bc60cd914514b7733725bf0721d97  /tmp/sycl_linux.tar.gz" | sha256sum -c - && \
    mkdir -p /opt/dpcpp && \
    tar -xzf /tmp/sycl_linux.tar.gz -C /opt/dpcpp && \
    rm -f /tmp/sycl_linux.tar.gz

ENV PATH=/opt/dpcpp/bin:$PATH \
    LD_LIBRARY_PATH=/opt/dpcpp/lib \
    CUDA_HOME=/usr/local/cuda \
    ROCM_PATH=/opt/rocm
ENV PATH=${CUDA_HOME}/bin:${ROCM_PATH}/bin:$PATH \
    LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:${CUDA_HOME}/lib64:${ROCM_PATH}/lib

ENV KEPLER_FORMAL_EXE=/usr/local/bin/kepler-formal
ENV OPENROAD_EXE=/usr/local/bin/openroad

USER ${USERNAME}
RUN /opt/miniconda3/bin/conda init --all
