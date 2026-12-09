# SemiTO-V Verification Task Force: development and CI image (AETHER 2.0)
#
# One image for every laptop (via VS Code Dev Containers) and for CI.
# Every tool version is pinned below. To upgrade a tool, change its ARG,
# rebuild, run `check-tools` and the hello test, then merge.
#
# Builds for linux/amd64 and linux/arm64 (Apple Silicon).

ARG BASE_IMAGE=ubuntu:24.04

# ---------------------------------------------------------------------------
# Stage 1: Spike (lowRISC co-simulation fork), built from source
# ---------------------------------------------------------------------------
FROM ${BASE_IMAGE} AS spike-build

# Head of lowRISC's "ibex_cosim" branch: the Spike that Ibex's co-sim uses.
ARG SPIKE_REPO=https://github.com/lowRISC/riscv-isa-sim.git
ARG SPIKE_COMMIT=aadf648d742de54f0a50eec01ceffd13ed12a1d1

RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      build-essential ca-certificates device-tree-compiler git \
 && rm -rf /var/lib/apt/lists/*

RUN git init -q /src/spike && cd /src/spike \
 && git fetch -q --depth 1 "${SPIKE_REPO}" "${SPIKE_COMMIT}" \
 && git checkout -q FETCH_HEAD \
 && mkdir build && cd build \
 && ../configure --prefix=/opt/spike --enable-commitlog --enable-misaligned --without-boost \
 && make -j"$(nproc)" \
 && make install \
 && { find /opt/spike -type f \( -name '*.a' -o -name '*.so*' -o -perm -u+x \) \
        -exec strip --strip-debug {} + 2>/dev/null || true; }

# ---------------------------------------------------------------------------
# Stage 2: riscv-tests for RV32 (self-checking ISA tests)
# ---------------------------------------------------------------------------
FROM ${BASE_IMAGE} AS riscv-tests-build

ARG RISCV_TESTS_REPO=https://github.com/riscv-software-src/riscv-tests.git
ARG RISCV_TESTS_COMMIT=3df703cd52d5f0d8224e3c50bf03c6cb70efff98

RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      ca-certificates gcc-riscv64-unknown-elf git make \
 && rm -rf /var/lib/apt/lists/*

# Only the suites that match a bare-metal RV32I core: user-level integer
# (rv32ui) and machine-mode (rv32mi), in the physical-memory (-p) environment.
# The -v variants need virtual memory and a C library, so they are skipped.
RUN git clone "${RISCV_TESTS_REPO}" /src/riscv-tests \
 && cd /src/riscv-tests \
 && git checkout "${RISCV_TESTS_COMMIT}" \
 && git submodule update --init --depth 1 env \
 && printf 'p-only: $(rv32ui_p_tests) $(rv32mi_p_tests)\n' > /tmp/p-only.mk \
 && make -C isa -f Makefile -f /tmp/p-only.mk XLEN=32 RISCV_PREFIX=riscv64-unknown-elf- -j"$(nproc)" p-only \
 && mkdir -p /opt/riscv-tests/isa \
 && find isa -maxdepth 1 -type f -name 'rv32*-p-*' -exec cp {} /opt/riscv-tests/isa/ \;

# ---------------------------------------------------------------------------
# Stage 3: the image people actually use
# ---------------------------------------------------------------------------
FROM ${BASE_IMAGE}

ARG TARGETARCH
ARG OSS_CAD_SUITE_DATE=2026-11-17
ARG VERIBLE_VERSION=v0.0-4302-gc6b29d62
ARG RISCV_FORMAL_REPO=https://github.com/YosysHQ/riscv-formal.git
ARG RISCV_FORMAL_COMMIT=c992aa61fdfe0846c5ed90324c596202a1c69b76
ARG USERNAME=dev
ARG USER_UID=1000
ARG USER_GID=1000

LABEL org.opencontainers.image.title="semitov-verif" \
      org.opencontainers.image.description="SemiTO-V verification environment: Verilator, cocotb, pyuvm, SymbiYosys, riscv-formal, Spike, PyVSC, lcov"

# System packages:
#  - build-essential, ccache: compile the C++ that Verilator generates (ccache speeds rebuilds)
#  - liblz4-dev, zlib1g-dev: Verilator's FST waveform writer
#  - python3-dev, python3-venv: cocotb loads into the simulator through libpython
#  - gcc-riscv64-unknown-elf: bare-metal RV32 test programs (freestanding, no C library;
#    the Compiler team's custom toolchain brings its own when the firmware needs one)
#  - device-tree-compiler: needed by Spike at run time
#  - lcov: genhtml and lcov turn Verilator's merged coverage.dat (via
#    verilator_coverage --write-info) into the HTML code-coverage report
#  - iproute2: create the TAP interface (Step 6)
#  - bash-completion: tab completion. Ubuntu's /etc/skel/.bashrc already sources it;
#    the package is what was missing, including git's completion.
#  - vim, neovim, and the search/pager tools: a usable shell inside the container
# The Ubuntu image excludes /usr/share/man and /usr/share/doc. man-db is useless
# without the pages, and fzf's Ctrl-R script is under doc/. Keep the locale and
# other-doc excludes so gcc's HTML documentation stays out of the image.
RUN sed -i '/path-exclude=\/usr\/share\/man/d' /etc/dpkg/dpkg.cfg.d/excludes \
 && printf '%s\n' 'path-include=/usr/share/doc/fzf/*' >> /etc/dpkg/dpkg.cfg.d/excludes \
 && apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends \
      build-essential ccache ca-certificates curl device-tree-compiler git \
      gcc-riscv64-unknown-elf \
      iproute2 iputils-ping lcov less liblz4-dev make nano perl zlib1g-dev \
      python3 python3-dev python3-venv sudo xz-utils \
      bash-completion bat fd-find file fzf git-delta htop jq lsof man-db \
      neovim openssh-client procps psmisc ripgrep rsync shellcheck tmux tree \
      unzip vim wget zip \
 && rm -rf /var/lib/apt/lists/*

# OSS CAD Suite: Verilator, Yosys, SymbiYosys, SMT solvers and more,
# prebuilt by YosysHQ. Pinned to one dated release.
RUN case "${TARGETARCH:-amd64}" in \
      amd64) OCS_ARCH=x64 ;; \
      arm64) OCS_ARCH=arm64 ;; \
      *) echo "Unsupported architecture: ${TARGETARCH}" >&2; exit 1 ;; \
    esac \
 && curl -fsSL "https://github.com/YosysHQ/oss-cad-suite-build/releases/download/${OSS_CAD_SUITE_DATE}/oss-cad-suite-linux-${OCS_ARCH}-$(echo ${OSS_CAD_SUITE_DATE} | tr -d -).tgz" \
    | tar -xz -C /opt

# Verible: language server, formatter, and style linter for Verilog/SystemVerilog.
# Static multi-arch releases from chipsalliance; pinned like OSS CAD Suite.
# Release tarballs ship directories as mode 0700; chmod so non-root user "dev"
# can traverse /opt/verible/bin (otherwise check-tools reports MISSING).
RUN case "${TARGETARCH:-amd64}" in \
      amd64) VERIBLE_ARCH=x86_64 ;; \
      arm64) VERIBLE_ARCH=arm64 ;; \
      *) echo "Unsupported architecture: ${TARGETARCH}" >&2; exit 1 ;; \
    esac \
 && curl -fsSL "https://github.com/chipsalliance/verible/releases/download/${VERIBLE_VERSION}/verible-${VERIBLE_VERSION}-linux-static-${VERIBLE_ARCH}.tar.gz" \
    | tar -xz -C /opt \
 && mv "/opt/verible-${VERIBLE_VERSION}" /opt/verible \
 && chmod -R a+rX /opt/verible \
 && /opt/verible/bin/verible-verilog-ls --version

# Spike and riscv-tests from the build stages
COPY --from=spike-build /opt/spike /opt/spike
COPY --from=riscv-tests-build /opt/riscv-tests /opt/riscv-tests
RUN echo /opt/spike/lib > /etc/ld.so.conf.d/spike.conf && ldconfig

# riscv-formal: a framework of checker files, not a binary
RUN git clone "${RISCV_FORMAL_REPO}" /opt/riscv-formal \
 && git -C /opt/riscv-formal checkout "${RISCV_FORMAL_COMMIT}" \
 && rm -rf /opt/riscv-formal/.git

# Python packages in a virtual environment, pinned in requirements.txt
COPY requirements.txt /tmp/requirements.txt
RUN python3 -m venv /opt/venv \
 && /opt/venv/bin/pip install --no-cache-dir --upgrade pip \
 && /opt/venv/bin/pip install --no-cache-dir -r /tmp/requirements.txt \
 && rm /tmp/requirements.txt

# PATH order matters: the venv's python3 comes before the one bundled in
# OSS CAD Suite, so cocotb, pyuvm and friends are always the pinned ones.
ENV PATH=/opt/venv/bin:/opt/spike/bin:/opt/verible/bin:/opt/oss-cad-suite/bin:${PATH} \
    VIRTUAL_ENV=/opt/venv \
    RISCV_FORMAL=/opt/riscv-formal \
    RISCV_TESTS=/opt/riscv-tests \
    PKG_CONFIG_PATH=/opt/spike/lib/pkgconfig \
    CCACHE_DIR=/home/${USERNAME}/.cache/ccache \
    LANG=C.UTF-8 \
    EDITOR=nvim \
    VISUAL=nvim \
    STARSHIP_CONFIG=/etc/starship.toml

# Helper scripts
COPY check-tools.sh /usr/local/bin/check-tools
COPY tap-up.sh /usr/local/bin/tap-up
RUN chmod 755 /usr/local/bin/check-tools /usr/local/bin/tap-up

# Non-root user with passwordless sudo (sudo is only needed for tap-up).
# The official ubuntu:24.04 image ships a user "ubuntu" with UID 1000: remove it.
RUN (userdel -r ubuntu 2>/dev/null || true) \
 && groupadd --gid "${USER_GID}" "${USERNAME}" \
 && useradd --uid "${USER_UID}" --gid "${USER_GID}" --create-home --shell /bin/bash "${USERNAME}" \
 && echo "${USERNAME} ALL=(root) NOPASSWD:ALL" > "/etc/sudoers.d/${USERNAME}" \
 && chmod 0440 "/etc/sudoers.d/${USERNAME}" \
 && mkdir -p "/home/${USERNAME}/.cache/ccache" \
 && chown -R "${USER_UID}:${USER_GID}" "/home/${USERNAME}"

# GitHub CLI and Starship. Pinned here, after the toolchain, so a version bump
# does not rebuild Verilator or Spike. gh's .deb installs its completion into
# the bash-completion directory; bash loads that file the first time you type gh.
# The prompt matches the host Powerlevel10k classic config: grey powerline,
# round outer caps, two lines, 24-hour clock. The powerline glyphs need a Nerd Font
# in the terminal, the same font the host already uses for that prompt.
ARG GH_VERSION=2.106.1
ARG STARSHIP_VERSION=1.28.0
RUN bash <<'EOS'
set -euo pipefail
# Starship publishes a glibc build for amd64 only. The arm64 archive is musl,
# statically linked, and runs on Ubuntu's glibc.
case "${TARGETARCH:-amd64}" in
  amd64) GH_ARCH=amd64; STARSHIP_TARGET=x86_64-unknown-linux-gnu ;;
  arm64) GH_ARCH=arm64; STARSHIP_TARGET=aarch64-unknown-linux-musl ;;
  *) echo "Unsupported architecture: ${TARGETARCH}" >&2; exit 1 ;;
esac
curl -fsSL -o /tmp/gh.deb \
  "https://github.com/cli/cli/releases/download/v${GH_VERSION}/gh_${GH_VERSION}_linux_${GH_ARCH}.deb"
dpkg -i /tmp/gh.deb
rm /tmp/gh.deb
test -s /usr/share/bash-completion/completions/gh
curl -fsSL \
  "https://github.com/starship/starship/releases/download/v${STARSHIP_VERSION}/starship-${STARSHIP_TARGET}.tar.gz" \
  | tar -xz -C /usr/local/bin starship
chmod 755 /usr/local/bin/starship
ln -sfn /usr/bin/fdfind /usr/local/bin/fd
ln -sfn /usr/bin/batcat /usr/local/bin/bat
gh --version
starship --version

# Quoted heredoc: Starship reads the $names itself. They must not expand here.
cat > /etc/starship.toml << 'EOF'
"$schema" = 'https://starship.rs/config-schema.json'

# Host prompt: Powerlevel10k classic (nerdfont powerline, two lines, 24h time).
# Colors are that config's palette: background 238, directory 39, clean git 76,
# dirty git 178, prompt 76/196, clock 66.
# No Python segment. VIRTUAL_ENV=/opt/venv is set for every shell in this image,
# so a venv module would sit on the prompt even when you did not activate one.

add_newline = true

palette = 'p10k'

format = """
[](fg:segment)\
$os\
$directory\
$git_branch\
$git_status\
[](fg:segment)\
$fill\
[](fg:segment)\
$cmd_duration\
$jobs\
$username\
$time\
[](fg:segment)\
$line_break\
$character"""

[palettes.p10k]
segment = '#444444'
osfg = '#eeeeee'
dir = '#00afff'
git = '#5fd700'
dirty = '#d7af00'
err = '#ff0000'
dim = '#a8a8a8'
jobs = '#00afaf'
timefg = '#5f8787'

[fill]
symbol = ' '

[os]
disabled = false
style = 'bg:segment fg:osfg'
format = '[ $symbol ]($style)'

[os.symbols]
Ubuntu = '󰕈'
Linux = '󰌽'
Debian = '󰣚'

[directory]
style = 'bg:segment fg:dir'
format = '[$path ]($style)[$read_only]($read_only_style)'
truncation_length = 6
truncation_symbol = '…/'
home_symbol = '~'
read_only = ' '
read_only_style = 'bg:segment fg:err'

[git_branch]
symbol = ''
style = 'bg:segment fg:git'
format = '[$symbol $branch ]($style)'

[git_status]
style = 'bg:segment fg:dirty'
# The () group is omitted when there is nothing to report, so a clean repo
# does not leave a coloured gap before the powerline cap.
format = '([($all_status$ahead_behind )]($style))'

[cmd_duration]
min_time = 3000
format = '[ took $duration]($style)'
style = 'bg:segment fg:dim'
show_milliseconds = false
show_notifications = false

[jobs]
symbol = '⚙'
format = '[ $symbol]($style)'
style = 'bg:segment fg:jobs'

[username]
show_always = false
format = '[ $user]($style)'
style_user = 'bg:segment fg:dim'
style_root = 'bg:segment fg:dirty'

[time]
disabled = false
time_format = '%H:%M:%S'
format = '[ at $time ]($style)'
style = 'bg:segment fg:timefg'

[character]
success_symbol = '[❯](bold #5fd700)'
error_symbol = '[❯](bold #ff0000)'
EOF

python3 - << 'PY'
from pathlib import Path
p = Path("/etc/bash.bashrc")
text = p.read_text()
old = """# enable bash completion in interactive shells
#if ! shopt -oq posix; then
#  if [ -f /usr/share/bash-completion/bash_completion ]; then
#    . /usr/share/bash-completion/bash_completion
#  elif [ -f /etc/bash_completion ]; then
#    . /etc/bash_completion
#  fi
#fi
"""
new = """# enable bash completion in interactive shells
if ! shopt -oq posix; then
  if [ -f /usr/share/bash-completion/bash_completion ]; then
    . /usr/share/bash-completion/bash_completion
  elif [ -f /etc/bash_completion ]; then
    . /etc/bash_completion
  fi
fi
"""
if old not in text:
    raise SystemExit("bash.bashrc completion block not found")
p.write_text(text.replace(old, new, 1))
PY

# ~/.bashrc sets PS1 after /etc/bash.bashrc, so Starship has to be appended there
# or the stock prompt replaces it. Skel covers users created later; root and the
# dev user already have a bashrc copied before this layer.
append_shell() {
  local rc=$1
  [ -f "$rc" ] || return 0
  cat >> "$rc" << 'EOF'

# Ubuntu's fzf package puts **<Tab> in the bash-completion file, which is only
# sourced once you complete the fzf command itself. Load it up front.
# Ctrl-R is an example script under /usr/share/doc (kept by removing dpkg's doc exclude).
if [ -r /usr/share/bash-completion/completions/fzf ]; then
  . /usr/share/bash-completion/completions/fzf
fi
if [ -r /usr/share/doc/fzf/examples/key-bindings.bash ]; then
  . /usr/share/doc/fzf/examples/key-bindings.bash
fi

# Last, so it replaces the PS1 set above. Interactive only: the stock bashrc returns earlier.
if command -v starship >/dev/null 2>&1; then
  eval "$(starship init bash)"
fi
EOF
}
append_shell /etc/skel/.bashrc
append_shell /root/.bashrc
if [ -n "${USERNAME:-}" ] && [ -f "/home/${USERNAME}/.bashrc" ]; then
  append_shell "/home/${USERNAME}/.bashrc"
fi
EOS

# Inline history suggestions, the grey text zsh-autosuggestions draws as you type.
# Bash has no equivalent. ble.sh provides it, and Starship already registers ble
# hooks when BLE_VERSION is set. The nightly is pinned: the floating
# ble-nightly.tar.xz moves, and the last tagged release is from 2023.
# Sourced with --attach=none just after the interactive guard (before Starship's
# init, which is at the bottom of bashrc) and attached after that init.
ARG BLESH_BUILD=20261031+1529427
RUN bash <<'EOS'
set -euo pipefail
build_enc=${BLESH_BUILD//+/%2B}
curl -fsSL -o /tmp/ble.tar.xz \
  "https://github.com/akinomyoga/ble.sh/releases/download/nightly/ble-nightly-${build_enc}.tar.xz"
mkdir -p /tmp/blesh-src
tar -xJf /tmp/ble.tar.xz -C /tmp/blesh-src --strip-components=1
# Docker build has no USER. ble.sh aborts its install check when that is empty.
export USER="$(id -un)"
bash /tmp/blesh-src/ble.sh --install /usr/local/share
rm -rf /tmp/ble.tar.xz /tmp/blesh-src
test -s /usr/local/share/blesh/ble.sh
# If ~/.cache is missing, ble.sh does not create it and falls back to
# cache.d under the install tree. The tarball ships that directory mode 1755,
# so a non-root shell cannot create its own entry there.
chmod 1777 /usr/local/share/blesh/cache.d
mkdir -p /etc/skel/.cache /root/.cache
if [ -n "${USERNAME:-}" ] && [ -d "/home/${USERNAME}" ]; then
  mkdir -p "/home/${USERNAME}/.cache"
  chown "${USERNAME}:${USERNAME}" "/home/${USERNAME}/.cache"
fi

# Exit and elapsed marks would sit next to the Starship prompt, which already
# turns the prompt character red on failure. Suggestions stay on.
cat > /etc/blerc << 'EOF'
bleopt complete_auto_complete=1
bleopt complete_auto_history=1
bleopt complete_auto_delay=100
bleopt prompt_eol_mark=
bleopt exec_errexit_mark=
bleopt exec_elapsed_mark=
bleopt exec_exit_mark=
EOF

python3 - << 'PY'
import os
from pathlib import Path

source = (
    "[[ $- == *i* ]] && { export USER=\"${USER:-$(id -un)}\";"
    " source -- /usr/local/share/blesh/ble.sh --attach=none --rcfile /etc/blerc; }\n"
)
guards = (
    """# If not running interactively, don't do anything
case $- in
    *i*) ;;
      *) return;;
esac
""",
    """# If not running interactively, don't do anything
[ -z "$PS1" ] && return
""",
)

def insert(path: Path) -> None:
    if not path.is_file():
        return
    text = path.read_text()
    if "blesh/ble.sh" in text:
        return
    for guard in guards:
        if guard in text:
            path.write_text(text.replace(guard, guard + "\n" + source, 1))
            return
    raise SystemExit(f"no interactive guard in {path}")

insert(Path("/etc/skel/.bashrc"))
insert(Path("/root/.bashrc"))
user = os.environ.get("USERNAME", "")
if user:
    insert(Path(f"/home/{user}/.bashrc"))
PY

attach='[[ ! ${BLE_VERSION-} ]] || ble-attach'
for rc in /etc/skel/.bashrc /root/.bashrc ${USERNAME:+/home/${USERNAME}/.bashrc}; do
  [ -f "$rc" ] || continue
  grep -q 'ble-attach' "$rc" && continue
  printf '\n# After Starship, which registers its ble hooks above.\n%s\n' "$attach" >> "$rc"
done
EOS

USER ${USERNAME}
WORKDIR /home/${USERNAME}
CMD ["/bin/bash"]
