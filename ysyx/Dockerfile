FROM docker.io/wushf/riscv-gnu-toolchain:2026.6.29 AS riscv-gnu-toolchain
FROM ghcr.io/wushfeng/devcontainer-common:26.04 AS base
ENV PATH="/usr/lib/ccache:/opt/riscv/bin:${PATH}"
RUN echo 'export PATH="$HOME/.local/bin:${PATH}"' > /etc/profile.d/local-bin.sh

# System packages
RUN apt-get update \
    && apt-get install -y --no-install-recommends \
        libfl2 \
        libsdl2-image-dev libsdl2-ttf-dev libsdl2-dev libncurses-dev libreadline-dev\
        clang clangd yosys openjdk-25-jdk-headless bash-completion xxd device-tree-compiler\
        gtkwave libunwind-dev liblzma-dev unzip gdb iverilog \
        bison flex scons\
    && rm -rf /var/lib/apt/lists/*

# riscv-gnu-toolchain
COPY --from=riscv-gnu-toolchain /opt/riscv /opt/riscv

# ccache wrappers
RUN update-ccache-symlinks && \
    for tool in gcc g++ clang clang++; do \
        for f in /opt/riscv/bin/riscv64-*-$tool; do \
            if [ -f "$f" ] && [ -x "$f" ]; then \
                filename=$(basename "$f"); \
                ln -sf /usr/bin/ccache "/usr/lib/ccache/$filename"; \
            fi; \
        done; \
    done

# Mill (Scala build tool)
RUN curl -L https://repo1.maven.org/maven2/com/lihaoyi/mill-dist/1.4.2/mill-dist-1.4.2-mill.sh \
        -o /usr/local/bin/mill && \
        chmod a+x /usr/local/bin/mill

# Miniconda (system-wide)
RUN mkdir -p /opt/miniconda3 && \
    wget -q https://repo.anaconda.com/miniconda/Miniconda3-py312_26.9.4-1-Linux-x86_64.sh \
        -O /opt/miniconda3/miniconda.sh && \
    bash /opt/miniconda3/miniconda.sh -b -u -p /opt/miniconda3 && \
    rm -f /opt/miniconda3/miniconda.sh
ENV PATH=/opt/miniconda3/bin:$PATH

COPY environment.yml /tmp/environment.yml
RUN . /opt/miniconda3/etc/profile.d/conda.sh && \
    CONDA_PLUGINS_AUTO_ACCEPT_TOS=true conda env update --name base --file /tmp/environment.yml && \
    conda clean -afy && \
    rm -f /tmp/environment.yml

ARG USERNAME=devuser

# Shell config (shared)
COPY .bashrc /etc/skel/.bashrc
RUN cp /etc/skel/.bashrc /home/${USERNAME}/.bashrc && \
    chown ${USERNAME}:${USERNAME} /home/${USERNAME}/.bashrc

# Target: ysyx
FROM base AS ysyx

ARG USERNAME=devuser
USER ${USERNAME}
RUN /opt/miniconda3/bin/conda init --all
