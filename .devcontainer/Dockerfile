FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

ENV DEBIAN_FRONTEND=noninteractive

# C/C++ and Python development tools
RUN apt-get update && apt-get install -y \
    build-essential \
    gcc \
    g++ \
    clang \
    clang++ \
    lldb \
    lld \
    llvm \
    cmake \
    ninja-build \
    make \
    python3 \
    python3-pip \
    python3-venv \
    python3-dev \
    git \
    curl \
    wget \
    unzip \
    zip \
    jq \
    file \
    pkg-config \
    && rm -rf /var/lib/apt/lists/*

# Install latest stable Ghidra release
RUN set -eux; \
    mkdir -p /opt/ghidra; \
    GHIDRA_URL="$(curl -fsSL \
      https://api.github.com/repos/NationalSecurityAgency/ghidra/releases/latest \
      | jq -r '[.assets[] | select(.name | test("PUBLIC.*\\.zip$"))][0].browser_download_url')"; \
    test "$GHIDRA_URL" != "null"; \
    wget -q "$GHIDRA_URL" -O /tmp/ghidra.zip; \
    unzip -q /tmp/ghidra.zip -d /opt; \
    rm /tmp/ghidra.zip; \
    GHIDRA_DIR="$(find /opt -maxdepth 1 -type d -name 'ghidra_*_PUBLIC*' | head -n 1)"; \
    test -n "$GHIDRA_DIR"; \
    ln -s "$GHIDRA_DIR" /opt/ghidra

ENV GHIDRA_HOME=/opt/ghidra
ENV PATH="${PATH}:/opt/ghidra/support"

# Default working directory
WORKDIR /workspaces
