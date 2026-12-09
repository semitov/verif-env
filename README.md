# SemiTO-V verification environment

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

Open-source Docker / Dev Container environment for the **SemiTO-V** student
team: the same verification tools on every laptop and in CI.

Image (public): [`ghcr.io/semitov/semitov-verif-env:latest`](https://ghcr.io/semitov/semitov-verif-env:latest)

| Included | Role |
| --- | --- |
| Verilator, Yosys, SymbiYosys, SMT solvers | Via [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build) |
| cocotb, pyuvm, cocotb-coverage, PyVSC, PyUCIS | Python verification (pinned in `docker/requirements.txt`) |
| Spike (lowRISC cosim), ACT4, riscv-formal | ISA sim, [Architectural Certification Tests](https://github.com/riscv/riscv-arch-test) (ACT4 Framework; replaces deprecated RISCOF), formal checkers |
| RISC-V GCC | Bare-metal RV32 programs (`gcc-riscv64-unknown-elf`) |
| Verible | Verilog/SystemVerilog language server, formatter, and style linter |
| lcov | `lcov` and `genhtml`: HTML code-coverage report from Verilator's `coverage.dat` |

First-day guide: **[docs/SETUP.md](docs/SETUP.md)**.

## Quick start (normal workflow)

You do **not** need to clone this repository to do verification work. Copy
[`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json) into the
project repo you are working on, then open that project in the container.

1. Install [Git](https://git-scm.com/), [Docker](https://docs.docker.com/get-docker/), and [VS Code](https://code.visualstudio.com/) with the **Dev Containers** extension (`ms-vscode-remote.remote-containers`).
2. **Windows:** use **WSL2** before anything else. Install WSL (`wsl --install` in an admin PowerShell, then reboot), install [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) with the WSL2 backend, enable your Ubuntu distro under Docker Desktop → Settings → Resources → WSL integration, and install the **WSL** extension in VS Code. Clone and open project repos **inside WSL** (for example `~/my-project`), not on `C:\`. 
3. **macOS / Linux:** install Docker (Docker Desktop on macOS; Docker Engine on Linux, then `sudo usermod -aG docker $USER` and log out/in).
4. Log in to GHCR so Docker can pull the image (once per machine):
   1. On GitHub: profile picture → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.
   2. Give it a name, set an expiry, enable the **`read:packages`** scope, and generate the token. Copy it once — do **not** commit it. Save it with a password manager, with [GitHub CLI](https://cli.github.com/) (`gh auth login`), or with a Git credential helper (below).
   3. Configure a credential helper (pick your OS), then store the PAT:

   ```bash
   # macOS
   git config --global credential.helper osxkeychain

   # Windows (Git Credential Manager; run inside WSL if that is where you work)
   git config --global credential.helper manager

   # Linux (plaintext file in your home directory — prefer a password manager if you can)
   git config --global credential.helper store
   # Or short-lived cache only:
   # git config --global credential.helper 'cache --timeout=86400'
   ```

   ```bash
   printf "protocol=https\nhost=ghcr.io\nusername=<YOUR_GITHUB_USERNAME>\npassword=<YOUR_PAT>\n\n" \
     | git credential approve
   ```

   Or skip the helper and use GitHub CLI instead:

   ```bash
   gh auth login
   # choose GitHub.com → HTTPS → authenticate (browser or token)
   ```

   4. In a terminal (on Windows: inside WSL), log Docker into GHCR:

   ```bash
   # With the PAT (from your password manager / credential helper):
   echo "<YOUR_PAT>" | docker login ghcr.io -u <YOUR_GITHUB_USERNAME> --password-stdin

   # Or if you used gh auth login:
   echo "$(gh auth token)" | docker login ghcr.io -u "$(gh api user -q .login)" --password-stdin
   ```

5. Open the project folder in VS Code (`code .` from WSL on Windows) → **Dev Containers: Reopen in Container**. First open pulls `ghcr.io/semitov/semitov-verif-env:latest` (~1.3 GB; keep ~15 GB free).

Give Docker at least 4 CPUs and 8 GB of memory (Docker Desktop → Settings → Resources).
## Testing the tools (this repository)

Clone and open **this** repository only when you are developing or smoke-testing
the environment itself (not for day-to-day project work):

```bash
git clone https://github.com/semitov/semitov-verif-env.git
cd semitov-verif-env
```

On Windows, clone **inside WSL**, then `code .` from that terminal.
**Dev Containers: Reopen in Container**, wait for the image pull, then:

```bash
check-tools
make -C tests/hello
make -C tests/hello WAVES=1
make -C tests/hello formal
spike --isa=rv32i $RISCV_TESTS/isa/rv32ui-p-add && echo "Spike OK"
```

Without an IDE: `scripts/devshell.sh` or `scripts/devshell.sh make -C tests/hello`.

## Repository layout

| Path | Purpose |
| --- | --- |
| `docker/` | Dockerfile, Python pins, `check-tools`, `tap-up` |
| `.devcontainer/` | Dev Container config (pulls the GHCR image) |
| `.github/workflows/` | Image publish + CI smoke tests |
| `tests/hello/` | Hello-world sim, waves, and formal check |
| `scripts/devshell.sh` | Container shell without VS Code |
| `docs/SETUP.md` | Full onboarding and troubleshooting |

## Updating tools

Every version is pinned:

| Tool | Pin location |
| --- | --- |
| Verilator, Yosys, SymbiYosys, solvers | `OSS_CAD_SUITE_DATE` in `docker/Dockerfile` |
| Verible | `VERIBLE_VERSION` in `docker/Dockerfile` |
| Spike | `SPIKE_COMMIT` (lowRISC `ibex_cosim`) |
| riscv-formal / ACT4 (`riscv-arch-test`) | Their `*_COMMIT` ARGs in the Dockerfile |
| Python packages | `docker/requirements.txt` |
| lcov | Distro package (`apt` in `docker/Dockerfile`) |
| Base OS / RISC-V GCC | `ubuntu:24.04` + distro package |

Change pins on a branch, open a PR, merge when CI is green. The *Build verification image* workflow publishes a new multi-arch image. Teammates refresh with **Dev Containers: Rebuild Container**.

## Publishing the image

```mermaid
flowchart LR
  subgraph ci["verif-env repo CI"]
    direction LR
    Dockerfile --> build_amd64["build amd64"]
    build_amd64 --> test["test in container"]
    test --> build_multi["build amd64+arm64"]
    build_multi --> push["docker push"]
  end

  push --> ghcr[("GHCR package")]
  ghcr --> local["Dev Container / local pull"]
  ghcr --> other["other repo CI jobs<br/>container: image: …"]
```

Pushes that touch `docker/` (or a manual workflow run) rebuild via
[`.github/workflows/image.yml`](.github/workflows/image.yml) and push
`ghcr.io/semitov/semitov-verif-env:latest` (amd64 + arm64).

If the package is **Public**, pulls work without a token. If it is private (or
pulls return `denied` / `unauthorized`), use the classic PAT login steps in
**Quick start** above.

## License

This project is licensed under the [Apache License 2.0](LICENSE).

Third-party tools inside the image (OSS CAD Suite, Spike, etc.) keep their own licenses; this repository’s license covers the Dockerfiles, scripts, tests, and docs authored here.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Issues and pull requests from the team (and the wider community) are welcome.
