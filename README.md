# Ghidra MCP Server

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![Java Version](https://img.shields.io/badge/Java-21%20LTS-orange.svg)](https://openjdk.java.net/projects/jdk/21/)
[![Ghidra Version](https://img.shields.io/badge/Ghidra-12.0.3-green.svg)](https://ghidra-sre.org/)
[![Version](https://img.shields.io/badge/Version-4.3.0-brightgreen.svg)](CHANGELOG.md)

> If you find this useful, please star the repo.

Ghidra MCP connects Ghidra to AI agents, editor integrations, and automation through the Model Context Protocol. It is built for real reverse-engineering work: inspecting programs, decompiling functions, renaming and typing symbols, writing comments, running scripts, and moving analysis forward from an MCP client instead of bouncing between copy/paste prompts.

This project is a good fit if you want:
- a Ghidra plugin and bridge that support both interactive RE sessions and headless automation
- broad write access, not just read-only inspection
- multi-program and Ghidra Server workflows
- repeatable AI-assisted documentation and triage workflows for real binaries

## Why Use It

Most Ghidra MCP projects focus on one narrow path:
- headless-only automation
- a lightweight embedded server with a small tool surface
- an experimental AI integration for demos

This project aims to cover the full working reverse-engineering loop:
- inspect code and data
- rename, type, and comment what you learn
- run scripts and batch operations
- compare or document across versions
- do it either from the GUI or in headless/server-driven environments

In practical terms, that means:
- broad tool coverage across analysis, typing, labeling, comments, scripts, projects, and server workflows
- both GUI and headless modes
- batch operations and transaction semantics for safer large edits
- workflows and prompts shaped by repeated use on real targets rather than a toy crackme-only setup

## How It Compares

There are several good Ghidra MCP projects now, but they optimize for different things.

- `clearbluejar/pyghidra-mcp` is Python-first, headless-first, and especially strong for CLI automation, CI, containers, and project-wide scripted analysis.
- `suidpit/ghidra-mcp` is a simpler embedded Ghidra server aimed at connecting AI tools to a live Ghidra session over SSE.
- `jtang613/GhidrAssistMCP` is positioned as a smaller Ghidra extension with a built-in tool set for assistant integrations.
- suite-style projects such as `sjkim1127/Reversecore_MCP` combine Ghidra with other reversing tools, which is useful when you want orchestration across multiple engines rather than deep Ghidra coverage alone.

What this project emphasizes instead:
- one repo that covers interactive GUI use, headless use, and Ghidra Server workflows
- rich write operations, not only extraction and inspection
- cross-binary documentation propagation and analysis workflows
- a larger end-to-end surface for real RE sessions, including project management, scripts, types, comments, labels, imports/exports, and version control

If you only want a Python-native headless server for automation pipelines, `pyghidra-mcp` may be the simpler choice. If you want Ghidra itself to be a deeply controllable MCP backend for day-to-day reversing, this project is the stronger fit.

## Key Capabilities

- approximately 190 MCP tools across the bridge, with dynamic tool registration from the Ghidra-side schema
- GUI plugin and standalone headless server modes
- function analysis, decompilation, xrefs, call graphs, and completeness scoring
- struct/enum/union creation and type application
- comments, labels, renaming, and variable typing
- batch operations for lower round-trip cost during AI-driven sessions
- Ghidra script management and inline script execution
- multi-program support and Ghidra Server version-control operations
- cross-binary documentation transfer via function hashing

## Two-Minute Quickstart

If you just want one successful end-to-end run:

1. Clone the repo and deploy the extension.
2. Start Ghidra and open a program in CodeBrowser.
3. Enable the `GhidraMCP` plugin.
4. Start the server from `Tools > GhidraMCP > Start MCP Server`.
5. Start the bridge with `python bridge_mcp_ghidra.py`.
6. Confirm the server is reachable with `curl http://127.0.0.1:8089/check_connection`.

Once that works, point your MCP client at `bridge_mcp_ghidra.py` over stdio, or run the bridge in SSE mode for HTTP clients.

## 🚀 Quick Start

### What You Get

- a Python MCP bridge for your client
- a Ghidra plugin or headless server exposing Ghidra functionality over HTTP
- a workflow where your MCP client can inspect and modify analysis directly inside Ghidra

### Prerequisites

- **Java 21 LTS** (OpenJDK recommended)
- **Apache Maven 3.9+**
- **Ghidra 12.0.3** (or compatible version)
- **Python 3.8+** with pip

### Installation

> Recommended for Windows: use `ghidra-mcp-setup.ps1` as the primary entry point.
> It handles prerequisite setup + build + deployment in one command.
>
> **Important:** `-SetupDeps` installs Maven/Ghidra JAR dependencies only.
> `-Deploy` is the end-user command and (by default) also ensures Python requirements before build/deploy.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/anombyte93/ghidra-mcp.git
   cd ghidra-mcp
   ```

2. **Recommended: run environment preflight first:**
   ```powershell
   .\ghidra-mcp-setup.ps1 -Preflight -GhidraPath "C:\ghidra_12.0.3_PUBLIC"
   ```

3. **Build and deploy to Ghidra (single command):**
   ```powershell
   .\ghidra-mcp-setup.ps1 -Deploy -GhidraPath "C:\ghidra_12.0.3_PUBLIC"
   ```

4. **Optional strict/manual mode** (advanced):
   ```powershell
   # Skip automatic prerequisite setup
   .\ghidra-mcp-setup.ps1 -Deploy -NoAutoPrereqs -GhidraPath "C:\ghidra_12.0.3_PUBLIC"
   ```

5. **Show script help**:
   ```powershell
   .\ghidra-mcp-setup.ps1 -Help
   # or
   Get-Help .\ghidra-mcp-setup.ps1 -Detailed
   ```

6. **Optional build-only mode** (advanced/troubleshooting):
   ```powershell
   # Preferred: script-managed build-only
   .\ghidra-mcp-setup.ps1 -BuildOnly
   ```

   ```bash
   # Manual Maven build (requires Ghidra deps already installed in local .m2)
   mvn clean package assembly:single -DskipTests
   ```

### Installation (Linux — Ubuntu/Debian)

> Use `ghidra-mcp-setup.sh` as the primary entry point on Linux.
> It handles prerequisite setup, Maven dependency installation, building, and deployment.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/anombyte93/ghidra-mcp.git
   cd ghidra-mcp
   ```

2. **Install system prerequisites** (if not already installed):
   ```bash
   sudo apt update && sudo apt install -y openjdk-21-jdk maven python3 python3-pip curl jq unzip
   ```

3. **Run environment preflight:**
   ```bash
   ./ghidra-mcp-setup.sh --preflight --ghidra-path ~/ghidra_12.0.3_PUBLIC
   ```

4. **Build and deploy to Ghidra (single command):**
   ```bash
   ./ghidra-mcp-setup.sh --deploy --ghidra-path ~/ghidra_12.0.3_PUBLIC
   ```

   This will:
   - Install Ghidra JAR dependencies into your local `~/.m2/repository`
   - Build `GhidraMCP-<version>.zip` with Maven
   - Extract the extension to `~/.config/ghidra/ghidra_<version>_PUBLIC/Extensions/`
   - Update `preferences` with `LastExtensionImportDirectory`
   - Install Python requirements

5. **Optional: setup only Maven dependencies:**
   ```bash
   ./ghidra-mcp-setup.sh --setup-deps --ghidra-path ~/ghidra_12.0.3_PUBLIC
   ```

6. **Show script help:**
   ```bash
   ./ghidra-mcp-setup.sh --help
   ```

> **Linux paths:** The extension is installed to `$HOME/.config/ghidra/ghidra_<version>_PUBLIC/Extensions/GhidraMCP/`.
> Ghidra config files are in `$HOME/.config/ghidra/ghidra_<version>_PUBLIC/`.

> **Additional helper scripts** (Linux equivalents of the PowerShell utilities):
> - `functions-extract.sh` — Extract functions via Ghidra REST API (uses `curl`/`jq`)
> - `functions-process.sh` — Parallel function processing with Claude CLI

### Basic Usage

#### Option 1: Stdio Transport (recommended for local AI tools)
```bash
python bridge_mcp_ghidra.py
```

#### Option 2: SSE Transport (web or HTTP clients)
```bash
python bridge_mcp_ghidra.py --transport sse --mcp-host 127.0.0.1 --mcp-port 8081
```

#### In Ghidra
1. Start Ghidra and open a **CodeBrowser** window
2. In **CodeBrowser**, enable the plugin via **File > Configure > Configure All Plugins > GhidraMCP**
3. Optional: configure custom port via **CodeBrowser > Edit > Tool Options > GhidraMCP HTTP Server**
4. Start the server via **Tools > GhidraMCP > Start MCP Server**
5. The server runs on `http://127.0.0.1:8089/` by default

#### Verify It Works
```bash
# Quick health check
curl http://127.0.0.1:8089/check_connection
# Expected: "Connected: GhidraMCP plugin running with program '<name>'"

# Get version info
curl http://127.0.0.1:8089/get_version
```

#### Example MCP client config

```json
{
  "mcpServers": {
    "ghidra-mcp": {
      "command": "python3",
      "args": ["bridge_mcp_ghidra.py"],
      "cwd": "/path/to/ghidra-mcp"
    }
  }
}
```

## ❓ Troubleshooting

### "GhidraMCP" menu not appearing in Tools

**Cause:** Plugin not enabled or installed incorrectly.

**Solution:**
1. Verify extension is installed: **File > Install Extensions** — GhidraMCP should be listed
2. Enable the plugin: **File > Configure > Configure All Plugins > GhidraMCP** (check the box)
3. **Restart Ghidra** after installation/enabling

### Server not responding / Connection refused

**Cause:** Server not started or wrong port.

**Solution:**
1. Ensure you started the server: **Tools > GhidraMCP > Start MCP Server**
2. Check configured port: **Edit > Tool Options > GhidraMCP HTTP Server**
3. Check if port is in use:
   ```bash
   # Linux/macOS
   lsof -i :8089
   # Windows
   netstat -ano | findstr :8089
   ```
4. Look for errors in Ghidra console: **Window > Console**

### 500 Internal Server Errors

**Cause:** Server-side exception, often due to missing program data.

**Solution:**
1. Ensure a binary is loaded in CodeBrowser
2. Run auto-analysis first: **Analysis > Auto Analyze**
3. Check Ghidra console (**Window > Console**) for Java exceptions
4. Some operations require fully analyzed binaries

### 404 Not Found Errors

**Cause:** Endpoint doesn't exist or wrong URL.

**Solution:**
1. Verify endpoint exists: `curl http://127.0.0.1:8089/get_version`
2. Check for typos in endpoint name
3. Ensure you're using correct HTTP method (GET vs POST)

### Extension not appearing in Install Extensions

**Cause:** JAR file in wrong location.

**Solution:**
1. Manual install location: `~/.ghidra/ghidra_12.0.3_PUBLIC/Extensions/GhidraMCP/lib/GhidraMCP.jar`
2. Or use: **File > Install Extensions > Add** and select the ZIP file
3. Ensure JAR/ZIP was built for your Ghidra version

### Build fails with "Ghidra dependencies not found"

**Cause:** Ghidra JARs not installed in local Maven repository.

**Solution:**
```powershell
# Windows (recommended)
.\ghidra-mcp-setup.ps1 -SetupDeps -GhidraPath "C:\ghidra_12.0.3_PUBLIC"

# Or manual install (see install-ghidra-deps.sh)
```

## 📊 Production Performance

- **MCP Tools**: approximately 190 tools available through the bridge
- **Speed**: Sub-second response for most operations
- **Efficiency**: 93% reduction in API calls via batch operations
- **Reliability**: Atomic transactions with all-or-nothing semantics
- **AI Workflows**: Proven documentation prompts refined across hundreds of real functions
- **Deployment**: Automated version-aware deployment script

## 🛠️ API Reference

This project exposes a large MCP surface, but most users only need a few categories to get started.

### Common Tool Categories

- connection and metadata
  - `check_connection`
  - `get_version`
  - `get_metadata`
  - `get_entry_points`
- function analysis
  - `list_functions`
  - `decompile_function`
  - `get_function_call_graph`
  - `get_function_signature`
  - `analyze_function_completeness`
  - `diff_functions`
- data, memory, and xrefs
  - `read_memory`
  - `disassemble_function`
  - `get_xrefs_to`
  - `search_byte_patterns`
  - `analyze_data_region`
- renaming, typing, and comments
  - `rename_function_by_address`
  - `rename_variables`
  - `set_function_prototype`
  - `set_local_variable_type`
  - `set_plate_comment`
  - `batch_set_comments`
- types and structures
  - `create_struct`
  - `modify_struct_field`
  - `create_enum`
  - `apply_data_type`
  - `import_data_types`
- scripts and automation
  - `run_script`
  - `run_ghidra_script`
  - `run_script_inline`
  - `save_ghidra_script`
- projects and multi-program workflows
  - `open_program`
  - `list_open_programs`
  - `switch_program`
  - `create_project`
  - `list_project_files`
- Ghidra Server workflows
  - `connect_server`
  - `list_repositories`
  - `checkout_file`
  - `checkin_file`
  - `get_version_history`

### Where To Find The Full Tool List

- `GET /mcp/schema` on the Ghidra-side server returns the machine-readable tool schema used by the bridge
- [tests/endpoints.json](tests/endpoints.json) contains the endpoint catalog used by tests
- [CHANGELOG.md](CHANGELOG.md) tracks additions and changes across releases

## 🏗️ Architecture

```
┌───────────────┐    MCP stdio / SSE    ┌────────────────────┐    HTTP    ┌────────────────────────┐
│ MCP Client    │ ◄───────────────────► │ bridge_mcp_ghidra  │ ◄────────► │ Ghidra plugin or       │
│ Claude/Codex  │                       │ Python bridge       │            │ headless server        │
└───────────────┘                       └────────────────────┘            └────────────────────────┘
```

### Components

- **`bridge_mcp_ghidra.py`** — MCP bridge process. It speaks MCP to your client and HTTP to Ghidra.
- **`GhidraMCP.jar`** — GUI plugin for use inside CodeBrowser.
- **`GhidraMCPHeadlessServer`** — headless entry point for automation, CI, and container workflows.
- **`ghidra_scripts/`** — helper scripts for repeatable tasks and analysis workflows.

### Design Notes

- most bridge tools are registered dynamically from the Ghidra-side schema instead of being hardcoded one by one
- GUI and headless modes share most of the core service layer
- the split between MCP bridge and Ghidra-side HTTP server keeps the client side simple and the Ghidra side close to native APIs

## 🔧 Development

### Building from Source
```bash
# Recommended: one command does setup + build + deploy
.\ghidra-mcp-setup.ps1 -Deploy -GhidraPath "C:\ghidra_12.0.3_PUBLIC"

# Optional: build only (no deploy)
.\ghidra-mcp-setup.ps1 -BuildOnly

# Version bump (updates all 7 project files atomically)
.\bump-version.ps1 -New X.Y.Z
```

### Setup Script Reference

Primary actions (choose one):
- `-Deploy` (default): auto-setup prereqs, build, deploy
- `-SetupDeps`: install Ghidra JARs into local `.m2` (Maven deps only; no Python package install)
- `-BuildOnly`: build artifacts only
- `-Clean`: remove build/cache artifacts and local Ghidra dependency folders in `.m2` for the active Ghidra version
- `-Preflight`: validate tools, paths, required Ghidra jars, and write access without making changes

Useful options:
- `-GhidraPath "C:\ghidra_12.0.3_PUBLIC"`
- `-GhidraVersion "12.0.3"`
- `-StrictPreflight`
- `-NoAutoPrereqs`
- `-SkipBuild`
- `-SkipRestart`
- `-DryRun`
- `-Force`
- `-Verbose`
- `-Help`

Quick examples:

```powershell
# Standard deploy (recommended)
.\ghidra-mcp-setup.ps1 -Deploy -GhidraPath "C:\ghidra_12.0.3_PUBLIC"

# First-time dependency setup only
.\ghidra-mcp-setup.ps1 -SetupDeps -GhidraPath "C:\ghidra_12.0.3_PUBLIC"

# Build only
.\ghidra-mcp-setup.ps1 -BuildOnly

# Preflight checks only
.\ghidra-mcp-setup.ps1 -Preflight -GhidraPath "C:\ghidra_12.0.3_PUBLIC"

# Strict preflight (fails on warnings)
.\ghidra-mcp-setup.ps1 -Preflight -StrictPreflight -GhidraPath "C:\ghidra_12.0.3_PUBLIC"

# Show command help
.\ghidra-mcp-setup.ps1 -Help
```

### Project Structure
```
ghidra-mcp/
├── bridge_mcp_ghidra.py     # MCP server (Python bridge)
├── src/main/java/           # Ghidra plugin + headless server (Java)
│   └── com/xebyte/
│       ├── GhidraMCPPlugin.java         # GUI plugin (176 endpoints)
│       ├── headless/                    # Headless server implementation
│       └── core/                        # Shared service layer (12 services)
├── ghidra_scripts/          # Automation scripts
├── tests/                   # Python unit tests + endpoint catalog
│   ├── unit/               # Catalog consistency, schema, tool function tests
│   └── endpoints.json      # Endpoint specification (191 entries)
├── docs/                    # Documentation
│   ├── prompts/            # AI workflow prompts
│   ├── releases/           # Version release notes
│   └── project-management/ # Project docs
└── .github/workflows/      # CI/CD pipelines
```

### Build Notes

Ghidra JARs must be installed into your local Maven repository (`~/.m2/repository`) before compilation.
This is a one-time setup per machine, and again when your Ghidra version changes.
`-Deploy` now installs these automatically by default.

The tool enforces version consistency between:
- `pom.xml` (`ghidra.version`)
- `-GhidraVersion` (if provided)
- `-GhidraPath` version segment (e.g., `ghidra_12.0.3_PUBLIC`)

If these do not match, deployment fails fast with a clear error.

### Version Mismatch

If you see a version mismatch error, align all three values:
1. `pom.xml` → `ghidra.version`
2. `-GhidraVersion` (if used)
3. `-GhidraPath` version segment (`ghidra_X.Y.Z_PUBLIC`)

Then rerun:

```powershell
.\ghidra-mcp-setup.ps1 -Deploy -GhidraPath "C:\ghidra_12.0.3_PUBLIC" -GhidraVersion "12.0.3"
```

```powershell
# Windows
.\ghidra-mcp-setup.ps1 -SetupDeps -GhidraPath "C:\path\to\ghidra_12.0.3_PUBLIC"

# Optional version override
.\ghidra-mcp-setup.ps1 -SetupDeps -GhidraPath "C:\path\to\ghidra_12.0.3_PUBLIC" -GhidraVersion "12.0.3"
```

> **Note**: Libraries are NOT included in the repository (see `.gitignore`). You must install them from your Ghidra installation before building.

> **Script roles**:
> - `ghidra-mcp-setup.ps1`: unified automation script (`-SetupDeps`, `-BuildOnly`, `-Deploy`, `-Clean`)
> - default `-Deploy` behavior: auto-setup prerequisites, then build and deploy
> - use `-NoAutoPrereqs` for strict/manual prerequisite management

### Development Priorities
- version-aware build and deploy scripts
- shared service layer between GUI and headless modes
- batch operations to reduce round trips during agent-driven workflows
- enough logging to debug bridge-side and Ghidra-side failures

## 📚 Documentation

### Core Documentation
- [Documentation Index](docs/README.md) - Complete documentation navigation
- [Project Structure](docs/PROJECT_STRUCTURE.md) - Project organization guide
- [Naming Conventions](docs/NAMING_CONVENTIONS.md) - Code naming standards
- [Hungarian Notation](docs/HUNGARIAN_NOTATION.md) - Variable naming guide

### AI Workflow Prompts
- [Function Documentation V5](docs/prompts/FUNCTION_DOC_WORKFLOW_V5.md) — Primary workflow: 7-step process with Hungarian notation, type auditing, and verification scoring
- [Batch Documentation V5](docs/prompts/FUNCTION_DOC_WORKFLOW_V5_BATCH.md) — Parallel subagent dispatch for multi-function processing
- [Orphaned Code Discovery](docs/prompts/ORPHANED_CODE_DISCOVERY_WORKFLOW.md) — Automated scanner for undiscovered functions
- [Data Type Investigation](docs/prompts/DATA_TYPE_INVESTIGATION_WORKFLOW.md) — Systematic structure discovery
- [Cross-Version Matching](docs/prompts/CROSS_VERSION_MATCHING_COMPREHENSIVE.md) — Hash-based function matching
- [Quick Start Prompt](docs/prompts/QUICK_START_PROMPT.md) — Simplified beginner workflow
- [All Prompts](docs/prompts/README.md) — Complete prompt index

### Release History
- [Complete Changelog](CHANGELOG.md) - All version release notes
- [Release Notes](docs/releases/) - Detailed release documentation

## 🐳 Headless Server (Docker)

This project includes a headless server mode for automated analysis without the Ghidra GUI.

### Quick Start with Docker

```bash
# Build and run
docker-compose up -d ghidra-mcp

# Test connection
curl http://localhost:8089/check_connection
# Connection OK - GhidraMCP Headless Server v4.3.0
```

### Headless API Workflow

```bash
# 1. Load a binary
curl -X POST -d "file=/data/program.exe" http://localhost:8089/load_program

# 2. Run auto-analysis (identifies functions, strings, data types)
curl -X POST http://localhost:8089/run_analysis

# 3. List discovered functions
curl "http://localhost:8089/list_functions?limit=20"

# 4. Decompile a function
curl "http://localhost:8089/decompile_function?address=0x401000"

# 5. Get metadata
curl http://localhost:8089/get_metadata
```

### Key Headless Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/load_program` | POST | Load binary file for analysis |
| `/run_analysis` | POST | Run Ghidra auto-analysis |
| `/list_functions` | GET | List all discovered functions |
| `/list_exports` | GET | List exported symbols |
| `/list_imports` | GET | List imported symbols |
| `/decompile_function` | GET | Decompile function to C code |
| `/create_function` | POST | Create function at address |
| `/get_metadata` | GET | Get program metadata |
| `/create_project` | POST | Create a Ghidra project |
| `/list_analyzers` | GET | List available analyzers |
| `/server/status` | GET | Check Ghidra Server connection |

### Configuration

Environment variables for Docker:
- `GHIDRA_MCP_PORT` - Server port (default: 8089)
- `GHIDRA_MCP_BIND_ADDRESS` - Bind address (default: 0.0.0.0 in Docker)
- `JAVA_OPTS` - JVM options (default: -Xmx4g -XX:+UseG1GC)

## 🤝 Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for detailed contribution guidelines.

### Quick Start
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Build and test your changes (`mvn clean package assembly:single -DskipTests`)
4. Update documentation as needed
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## 🏆 Production Status

| Metric | Value |
|--------|-------|
| **Version** | 4.3.0 |
| **MCP Tools** | ~190 tools available through the bridge |
| **GUI Endpoints** | 175 (GhidraMCPPlugin) |
| **Headless Endpoints** | 183 (GhidraMCPHeadlessServer) |
| **Compilation** | Passing |
| **Batch Efficiency** | 93% API call reduction |
| **AI Workflows** | 7 proven documentation workflows |
| **Ghidra Scripts** | Automation scripts included |
| **Documentation** | Comprehensive with AI prompts |

See [CHANGELOG.md](CHANGELOG.md) for version history and release notes.
## 👥 Contributors

This project has benefited from the work of dedicated contributors:

### Core Contributors

**[@heeen](https://github.com/heeen)** — Significant contributions including:
- Fuzzy function matching and structured diff for cross-binary comparison (#13)
- Script execution improvements and bug fixes (#12)
- New API endpoints: `save_program`, `exit_ghidra`, `delete_function`, `create_memory_block`, `run_script_inline` (#11)
- Architectural vision: annotation-driven design, UDS transport, Python bridge optimization proposals

## 🙏 Acknowledgments


- **Ghidra Team** - For the incredible reverse engineering platform
- **Model Context Protocol** - For the standardized AI integration framework
- **Contributors** - For testing, feedback, and improvements

---

## 🔗 Related Projects

- [re-universe](https://github.com/bethington/re-universe) — Ghidra BSim PostgreSQL platform for large-scale binary similarity analysis. Pairs perfectly with GhidraMCP for AI-driven reverse engineering workflows.
- [cheat-engine-server-python](https://github.com/bethington/cheat-engine-server-python) — MCP server for dynamic memory analysis and debugging.

Ready for production deployment in serious reverse-engineering workflows.
