FROM ghcr.io/wushfeng/devcontainer-common:26.04

ARG USERNAME=devuser
ARG ONETBB_SOURCE_VERSION=v2023.3.0
ARG DPCPP_VERSION=v7.2.1
ARG DPCPP_SHA256=f4c577f54e07211237a9b271c7ab0fa9dcd1f355cfe201dbd1fea340d7932a43
ARG MINICONDA_VERSION=py312_26.10.0-0
ARG MINICONDA_SHA256=51e619f0facac44e9c51a5dff6c93d28724addbddf45564a02868af93fe33a67

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Asia/Shanghai \
    ONEAPI_ROOT=/opt/intel/oneapi \
    TBB_ROOT=/opt/intel/oneapi/tbb/latest \
    TBB_LIBCXX_ROOT=/opt/intel/oneapi/tbb-libcxx

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        clang \
        clangd \
        clang-format \
        libarchive-dev \
        libhwloc15 \
        libc++-dev \
        libc++abi-dev \
        libtinfo6 \
        libzstd1 \
        ninja-build \
        pkg-config \
        pybind11-dev \
        python3-dev \
        python3-venv \
        gdb \
        clinfo \
        ocl-icd-libopencl1 \
        ocl-icd-opencl-dev \
        opencl-headers \
        opencl-clhpp-headers \
        pocl-opencl-icd && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*.deb

RUN wget -q -O /usr/share/keyrings/oneapi-archive-keyring.asc \
        https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB && \
    echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.asc] https://apt.repos.intel.com/oneapi all main" \
        > /etc/apt/sources.list.d/oneAPI.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        intel-oneapi-tbb-devel=2023.3.0-376 \
        intel-oneapi-runtime-opencl && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*.deb

RUN wget -q -O /tmp/sycl_linux.tar.gz \
        "https://github.com/intel/llvm/releases/download/${DPCPP_VERSION}/sycl_linux.tar.gz" && \
    echo "${DPCPP_SHA256}  /tmp/sycl_linux.tar.gz" | sha256sum -c - && \
    mkdir -p /opt/dpcpp && \
    tar -xzf /tmp/sycl_linux.tar.gz -C /opt/dpcpp && \
    rm -f /tmp/sycl_linux.tar.gz

RUN curl -fsSL \
        "https://github.com/oneapi-src/oneTBB/archive/refs/tags/${ONETBB_SOURCE_VERSION}.tar.gz" \
        -o /tmp/onetbb.tar.gz && \
    tar -xzf /tmp/onetbb.tar.gz -C /tmp && \
    cmake -S "/tmp/oneTBB-${ONETBB_SOURCE_VERSION#v}" -B /tmp/onetbb-build -G Ninja \
        -DCMAKE_BUILD_TYPE=Release \
        -DCMAKE_C_COMPILER=clang \
        -DCMAKE_CXX_COMPILER=clang++ \
        -DCMAKE_CXX_FLAGS="-stdlib=libc++" \
        -DCMAKE_SHARED_LINKER_FLAGS="-stdlib=libc++" \
        -DCMAKE_INSTALL_PREFIX=/opt/intel/oneapi/tbb-libcxx \
        -DTBB_TEST=OFF \
        -DTBB_EXAMPLES=OFF \
        -DTBB_STRICT=OFF \
        -DTBB4PY_BUILD=OFF \
        -DTBB_ENABLE_IPO=OFF \
        -DTBBMALLOC_BUILD=OFF \
        -DTBBMALLOC_PROXY_BUILD=OFF && \
    cmake --build /tmp/onetbb-build --parallel && \
    cmake --install /tmp/onetbb-build && \
    rm -rf /tmp/oneTBB-* /tmp/onetbb.tar.gz /tmp/onetbb-build

RUN curl -fsSL \
        https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2604/x86_64/60DF8A40.pub \
        -o /usr/share/keyrings/cuda-archive-keyring.asc && \
    echo "deb [signed-by=/usr/share/keyrings/cuda-archive-keyring.asc] https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2604/x86_64/ /" \
        > /etc/apt/sources.list.d/cuda.list && \
    apt-get update && \
    apt-get install -y --no-install-recommends \
        cuda-nvcc-13-5 cuda-cudart-dev-13-5 && \
    ln -sfn "$(ls -d /usr/local/cuda-[0-9]* | sort -V | tail -n1)" /usr/local/cuda && \
    rm -rf /var/lib/apt/lists/* /var/cache/apt/archives/*.deb

RUN wget -q -O /tmp/miniconda.sh \
        "https://repo.anaconda.com/miniconda/Miniconda3-${MINICONDA_VERSION}-Linux-x86_64.sh" && \
    echo "${MINICONDA_SHA256}  /tmp/miniconda.sh" | sha256sum -c - && \
    bash /tmp/miniconda.sh -b -p /opt/miniconda3 && \
    rm -f /tmp/miniconda.sh && \
    /opt/miniconda3/bin/conda clean -afy && \
    chown -R "${USERNAME}:${USERNAME}" /opt/miniconda3 /workspaces

ENV CUDA_HOME=/usr/local/cuda
ENV PATH=/opt/miniconda3/bin:/opt/dpcpp/bin:/usr/local/cuda/bin:${PATH} \
    LD_LIBRARY_PATH=/opt/dpcpp/lib:/usr/local/cuda/lib64:/usr/lib

USER ${USERNAME}
RUN /opt/miniconda3/bin/conda init --all
