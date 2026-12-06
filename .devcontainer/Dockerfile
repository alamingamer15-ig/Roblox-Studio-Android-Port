FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

ENV DEBIAN_FRONTEND=noninteractive

# Native development tools, Python, and the runtime dependencies used by Ghidra.
# clang provides the clang++ driver; there is no separate clang++ binary package.
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    gcc \
    g++ \
    clang \
    clangd \
    lldb \
    lld \
    llvm \
    cmake \
    ninja-build \
    make \
    python3 \
    python3-dev \
    python3-pip \
    python3-venv \
    git \
    curl \
    wget \
    unzip \
    zip \
    jq \
    file \
    pkg-config \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

# GhidraMCP 2.0 targets Ghidra 12.1.4. Pin the compatible Ghidra release
# instead of silently downloading a newer, potentially incompatible version.
ARG GHIDRA_VERSION=12.1.4
ARG GHIDRA_SHA256=ddac49f903da9d5bac833e5cc79395098b9c33cfd3279be5f31bd00387d2d4db
ARG GHIDRAMCP_VERSION=2.0

RUN set -eux; \
    mkdir -p /opt/ghidra /opt/ghidra-mcp-extension; \
    GHIDRA_URL="$(curl -fsSL \
      "https://api.github.com/repos/NationalSecurityAgency/ghidra/releases/tags/Ghidra_${GHIDRA_VERSION}_build" \
      | jq -er '.assets[] | select(.name | test("^ghidra_12\\.1\\.4_PUBLIC_.*\\.zip$")) | .browser_download_url' \
      | head -n 1)"; \
    test -n "$GHIDRA_URL"; \
    curl -fL --retry 3 "$GHIDRA_URL" -o /tmp/ghidra.zip; \
    echo "$GHIDRA_SHA256  /tmp/ghidra.zip" | sha256sum -c -; \
    unzip -q /tmp/ghidra.zip -d /opt; \
    rm /tmp/ghidra.zip; \
    GHIDRA_DIR="$(find /opt -maxdepth 1 -type d -name "ghidra_${GHIDRA_VERSION}_PUBLIC_*" -print -quit)"; \
    test -n "$GHIDRA_DIR"; \
    ln -s "$GHIDRA_DIR" /opt/ghidra; \
    MCP_RELEASE_URL="https://api.github.com/repos/LaurieWired/GhidraMCP/releases/tags/${GHIDRAMCP_VERSION}"; \
    MCP_ASSET_URL="$(curl -fsSL "$MCP_RELEASE_URL" \
      | jq -er '.assets[] | select(.name | endswith("_GhidraMCP.zip")) | .browser_download_url' \
      | head -n 1)"; \
    test -n "$MCP_ASSET_URL"; \
    curl -fL --retry 3 "$MCP_ASSET_URL" -o /tmp/ghidra-mcp.zip; \
    unzip -q /tmp/ghidra-mcp.zip -d /opt/ghidra-mcp-extension; \
    rm /tmp/ghidra-mcp.zip; \
    MCP_JAR="$(find /opt/ghidra-mcp-extension -type f -name GhidraMCP.jar -print -quit)"; \
    test -n "$MCP_JAR"; \
    ln -s "$MCP_JAR" /opt/ghidra-mcp-extension/GhidraMCP.jar

# Keep the MCP server isolated from Ubuntu's externally-managed Python.
# Ubuntu 24.04 ships Python 3.12, which is supported by GhidraMCP's headless mode.
RUN python3 -m venv /opt/ghidra-mcp-venv \
    && /opt/ghidra-mcp-venv/bin/pip install --no-cache-dir \
      "ghidra-mcp[headless] @ git+https://github.com/LaurieWired/GhidraMCP@${GHIDRAMCP_VERSION}"

ENV GHIDRA_INSTALL_DIR=/opt/ghidra
ENV GHIDRA_MCP_EXTENSION_JAR=/opt/ghidra-mcp-extension/GhidraMCP.jar
ENV PATH="/opt/ghidra-mcp-venv/bin:${PATH}:/opt/ghidra/support"

COPY ghidra-mcp-headless /usr/local/bin/ghidra-mcp-headless
RUN chmod 0755 /usr/local/bin/ghidra-mcp-headless

WORKDIR /workspaces
