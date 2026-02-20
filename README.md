# Spark Arena CLI

Interactive CLI for running and submitting benchmarks to [Spark Arena](https://spark-arena.com).

## Installation

### Debian / Ubuntu

Download the `.deb` package for your architecture from [Releases](https://github.com/spark-arena/spark-arena-cli/releases):

```bash
# ARM64 (e.g. NVIDIA Jetson, AWS Graviton)
wget https://github.com/spark-arena/spark-arena-cli/releases/latest/download/spark-arena-cli_0.1.0_arm64.deb
sudo dpkg -i spark-arena-cli_0.1.0_arm64.deb

# x86_64
wget https://github.com/spark-arena/spark-arena-cli/releases/latest/download/spark-arena-cli_0.1.0_amd64.deb
sudo dpkg -i spark-arena-cli_0.1.0_amd64.deb
```

### macOS / Manual Install

Download the binary for your platform from [Releases](https://github.com/spark-arena/spark-arena-cli/releases) and place it in your PATH:

```bash
# macOS Apple Silicon
curl -L -o spark-arena-cli https://github.com/spark-arena/spark-arena-cli/releases/latest/download/spark-arena-cli-0.1.0-darwin-arm64
chmod +x spark-arena-cli
sudo mv spark-arena-cli /usr/local/bin/
```

### Verify Installation

```bash
spark-arena-cli
```

You should see `Spark Arena CLI - Interactive Mode`.

## Usage

The CLI runs as an interactive REPL. Launch it and use the commands below:

```
spark-arena> help
Available commands: login, setup, benchmark, update, logout, exit
```

### First-Time Setup

1. **Login** — authenticate with your Google/Github account (must be pre-approved by an admin):

   ```
   spark-arena> login
   ```

2. **Setup** — configure paths for `llama-benchy` and `spark-vllm-docker` (clones them if needed):

   ```
   spark-arena> setup
   ```

### Running Benchmarks

Run a single recipe:

```
spark-arena> benchmark nemotron-3-nano-nvfp4.yaml
```

Run multiple recipes in sequence:

```
spark-arena> benchmark recipe1.yaml recipe2.yaml recipe3.yaml
```

List available recipes:

```
spark-arena> benchmark
```

After each benchmark completes, results are **automatically uploaded** to Spark Arena.

### Updating Repos

Pull the latest changes for `llama-benchy` and `spark-vllm-docker`:

```
spark-arena> update
```

### Other Commands

| Command | Description |
|---------|-------------|
| `login` | Authenticate with Google/Github |
| `setup` | Configure environment and clone repos |
| `benchmark [recipes...]` | Run one or more benchmark recipes |
| `update` | Pull latest changes for llama-benchy and spark-vllm-docker |
| `logout` | Clear current session |
| `exit` | Quit the CLI |

## Requirements

- **Docker** — required for running benchmark containers
- **Python 3** — required by `llama-benchy`
- **Git** — required for setup and updates
- **Google account** — must be approved by a Spark Arena admin

## Uninstall

### Debian / Ubuntu

```bash
sudo dpkg -r spark-arena-cli
```

### Manual Install

```bash
sudo rm /usr/local/bin/spark-arena-cli
```

### Clean Up Config

```bash
rm -rf ~/.spark-arena
```

## Verifying Downloads

Each release includes a `checksums.txt` file with SHA256 hashes:

```bash
sha256sum -c checksums.txt
```
