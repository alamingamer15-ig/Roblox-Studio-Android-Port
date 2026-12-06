# Codespaces reverse-engineering environment

The Dev Container installs:

- Temurin JDK 21
- GCC, G++, Clang/Clang++, LLVM, LLDB, CMake, and Ninja
- Python 3.12 and a dedicated GhidraMCP virtual environment
- Ghidra 12.1.4 and the matching GhidraMCP 2.0 extension
- Node.js 22 and Claude Code

Ghidra is deliberately pinned to 12.1.4 because the GhidraMCP 2.0 release is built for that Ghidra version. The image verifies the official Ghidra archive checksum during the build.

## Headless Ghidra MCP

The MCP server analyzes one binary per server process. After the container is created, register a target binary with Claude Code:

```bash
claude mcp add --scope user ghidra -- /usr/local/bin/ghidra-mcp-headless /absolute/path/to/binary
```

Replace the example path with the binary you want Claude Code to analyze. For example, a file in this workspace might be:

```bash
claude mcp add --scope user ghidra -- /usr/local/bin/ghidra-mcp-headless /workspaces/Roblox-Studio-Android-Port/path/to/target
```

To keep a Ghidra project between server restarts, add a project directory after the binary:

```bash
claude mcp add --scope user ghidra -- /usr/local/bin/ghidra-mcp-headless /absolute/path/to/binary --project /workspaces/ghidra-project
```

The helper passes additional arguments directly to `ghidra-mcp`. Remove or replace the MCP entry when switching to a different target binary.

## Claude Code headless mode

Claude Code's non-interactive mode is available after the post-create install:

```bash
claude -p "Summarize the structure of this repository."
```

Authentication is still required. The container setup does not embed or create an Anthropic credential.

## Rebuild

After changing the Dev Container files, run **Codespaces: Rebuild Container**. The first build downloads the Ghidra and GhidraMCP release archives, so it can take a while.
