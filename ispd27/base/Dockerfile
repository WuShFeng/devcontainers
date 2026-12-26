FROM ghcr.io/wushfeng/devcontainer-common:24.04

ARG USERNAME=devuser
ARG OPENVINO_VERSION=2026.5.1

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

# OpenVINO 的 CPU、Intel NPU 和跨设备调度插件由各镜像共用。
RUN wget -q -O /usr/share/keyrings/oneapi-archive-keyring.asc \
        https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB && \
    echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.asc] https://apt.repos.intel.com/oneapi all main" \
        > /etc/apt/sources.list.d/oneAPI.list && \
    echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.asc] https://apt.repos.intel.com/openvino ubuntu24 main" \
        > /etc/apt/sources.list.d/openvino.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends intel-oneapi-runtime-opencl \
        libopenvino-dev-${OPENVINO_VERSION} \
        libopenvino-intel-cpu-plugin-${OPENVINO_VERSION} \
        libopenvino-intel-npu-plugin-${OPENVINO_VERSION} \
        libopenvino-auto-plugin-${OPENVINO_VERSION} \
        libopenvino-hetero-plugin-${OPENVINO_VERSION} && \
    rm -rf /var/lib/apt/lists/*

RUN wget -q -O /tmp/sycl_linux.tar.gz \
        "https://github.com/intel/llvm/releases/download/v6.3.0/sycl_linux.tar.gz" && \
    echo "1b06d89dd0e64caa578bbf2ae72f03b7178bc60cd914514b7733725bf0721d97  /tmp/sycl_linux.tar.gz" | sha256sum -c - && \
    mkdir -p /opt/dpcpp && \
    tar -xzf /tmp/sycl_linux.tar.gz -C /opt/dpcpp && \
    rm -f /tmp/sycl_linux.tar.gz

# Intel NPU：Level Zero 加载器、用户态驱动和驱动侧编译器。固件由宿主机提供。
RUN mkdir -p /tmp/intel-npu && \
    curl -fsSL --retry 3 -o /tmp/intel-npu/libze1.deb \
        https://github.com/oneapi-src/level-zero/releases/download/v1.34.0/libze1_1.34.0%2Bu24.04_amd64.deb && \
    echo '45210e4549cd965ad7b9f160eefe53cbcdba01af341bea7ac7ba0aedeeb613ba  /tmp/intel-npu/libze1.deb' | sha256sum -c - && \
    curl -fsSL --retry 3 -o /tmp/intel-npu/driver.tar.gz \
        https://github.com/intel/linux-npu-driver/releases/download/v1.39.1/linux-npu-driver-v1.39.1.20261119-44517102376-ubuntu2404.tar.gz && \
    echo '884a461b152281f259cd6759a8ae17a77968712b939543607360ec562d4741fc  /tmp/intel-npu/driver.tar.gz' | sha256sum -c - && \
    tar -xzf /tmp/intel-npu/driver.tar.gz -C /tmp/intel-npu --wildcards \
        './intel-level-zero-npu_*.deb' './intel-driver-compiler-npu_*.deb' && \
    apt-get update && \
    apt-get install -y --no-install-recommends /tmp/intel-npu/*.deb && \
    rm -rf /tmp/intel-npu /var/lib/apt/lists/*

# AMD NPU：XRT 和 XDNA 用户态插件。仅提取插件文件，避免执行安装内核模块的 DKMS 脚本。
# XDNA 直接使用 XRT；将 FPGA 的 OpenCL ICD 移出默认扫描目录，避免无 FPGA 时每次枚举都报错。
RUN set -o pipefail && \
    curl -fsSL --retry 3 -o /tmp/amd-npu.zip \
        https://download.amd.com/opendownload/RyzenAI/1.9.0/RAI_1.9_Linux_NPU_XRT.zip && \
    echo '074c981fad839ea4b7623337f63ed772e3469f5212d16c220b0f6f8b002b7877  /tmp/amd-npu.zip' | sha256sum -c - && \
    /opt/miniconda3/bin/python -m zipfile -e /tmp/amd-npu.zip /tmp/amd-npu && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        /tmp/amd-npu/*-base.deb /tmp/amd-npu/*-base-dev.deb /tmp/amd-npu/*-npu.deb && \
    mv /etc/OpenCL/vendors/xilinx.icd /opt/xilinx/xrt/share/xilinx.icd && \
    dpkg-deb --fsys-tarfile /tmp/amd-npu/*-amdxdna.deb | \
        tar -x -C / ./opt/xilinx/xrt/lib ./opt/xilinx/xrt/include ./opt/xilinx/xrt/share/amdxdna/version.json && \
    rm -rf /tmp/amd-npu /tmp/amd-npu.zip /var/lib/apt/lists/*

ENV OPENVINO_VERSION=${OPENVINO_VERSION}
ENV XILINX_XRT=/opt/xilinx/xrt
# WSL2 通过 /dev/dxg 访问 NPU，需要优先加载宿主机挂载的 Level Zero 驱动。
ENV PATH=/opt/dpcpp/bin:${XILINX_XRT}/bin:$PATH \
    LD_LIBRARY_PATH=/usr/lib/wsl/lib:/opt/dpcpp/lib:${XILINX_XRT}/lib \
    CMAKE_PREFIX_PATH=${XILINX_XRT} \
    PYTHONPATH=${XILINX_XRT}/python

ENV KEPLER_FORMAL_EXE=/usr/local/bin/kepler-formal
ENV OPENROAD_EXE=/usr/local/bin/openroad

USER ${USERNAME}
RUN /opt/miniconda3/bin/conda init --all
