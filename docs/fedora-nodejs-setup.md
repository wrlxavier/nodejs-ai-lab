# Node.js Setup on Fedora 44 Workstation

To avoid locking the machine to a single OS-managed version or hitting permission conflicts with global packages, install Node.js in user space with **`fnm` (Fast Node Manager)** instead of `sudo dnf install nodejs`.

`fnm` is written in Rust, adds virtually zero shell startup latency, requires no `sudo` after prerequisites, and automatically switches Node.js versions when entering study folders containing a `.nvmrc` file.

## 1. Install Prerequisites

Ensure `curl` and `unzip` are available:

```bash
sudo dnf install -y curl unzip
```

## 2. Install `fnm`

Install `fnm` in user space (`~/.local/share/fnm`):

```bash
curl -fsSL [https://fnm.vercel.app/install](https://fnm.vercel.app/install) | bash
```

## 3. Enable Automatic Version Switching (`.nvmrc`)

The installer appends an `fnm` initialization block to `~/.bashrc`. Update the `eval` line to include `--use-on-cd` and `--version-file-strategy=recursive` so `fnm` automatically switches versions when navigating into any study directory (or its subdirectories such as `src/`):

```bash
# fnm
FNM_PATH="$HOME/.local/share/fnm"
if [ -d "$FNM_PATH" ]; then
  export PATH="$FNM_PATH:$PATH"
  eval "$(fnm env --use-on-cd --version-file-strategy=recursive --shell bash)"
fi
```

You can apply this update directly from the terminal:

```bash
sed -i 's/eval "$(fnm env --shell bash)"/eval "$(fnm env --use-on-cd --version-file-strategy=recursive --shell bash)"/' ~/.bashrc
```

## 4. Install Node.js LTS and Set as Default

Reload your shell configuration, install the latest Active LTS release, and set it as the default runtime:

```bash
source ~/.bashrc
fnm install --lts
fnm default lts-latest
fnm use default
```

## 5. Verify the Installation

Open a new terminal tab (or use the reloaded shell) and run:

```bash
which node && node -v && npm -v
```

- `which node` should resolve to an `fnm`-managed path (under `~/.local/share/fnm/...` or `/run/user/.../fnm_multishells/...`), not `/usr/bin/node`.
- Verified baseline on Fedora 44 Workstation: **Node.js `v26.15.1`** and **`npm 11.21.3`**.

## Working Conventions

- **Per-study runtime overrides:** If a specific study requires an older LTS line (e.g., Node 24), install it with `fnm install 24` and pin it inside that study's folder via `echo "24" > .nvmrc`.
- **Avoid global installs (`npm install -g`):** Keep dependencies isolated per study. Use `npx <cli>` for one-off tools or `npm install -D <package>` inside the study directory.
