# Claude Code dev container

Claude Code in a sandboxed container, on the laptop (CPU) or a GPU server (CUDA), with an
egress firewall and its own clone of the repo. Setup steps are in my notes; this file records
how the kit works, for when I change it.

## Commands
Run from my clone.
```bash
.devcontainer/up.sh [name]                       # start or reuse agent <name> (default agent), open bash
.devcontainer/up.sh --local-only [name]          # first run only: Claude also runs experiments here
.devcontainer/up.sh --rebuild [name]             # after changing .devcontainer/ or .devcontainer-domains
.devcontainer/up.sh --reset-env [name]           # delete the agent's conda env; next start rebuilds it
.devcontainer/server-setup.sh [--idle-stop MIN]  # once per GPU server
```
`CLAUDE_DEV_CUDA=<version>` forces CUDA builds, `CLAUDE_DEV_CUDA=` (empty) forces CPU.
An `environment.yml` change needs no rebuild: the next start applies it.

## Trust model
- **My clone**, `~/repo/<repo>`: reviewed. The image (Dockerfile, start scripts, firewall,
  domain list) is built from it, never from Claude's clone.
- **Claude's clone**, `~/workspaces/<repo>/<name>`, made by `up.sh`: untrusted. Its origin is
  my clone's `.git`, mounted read-only at `/upstream`; push is disabled. My clone fetches it
  as remote `<name>`.
- On the host, only *fetch* from Claude's clone: no other git command, magit, editor, LSP or
  tests there. Git config (`.git/commondir`), `.dir-locals.el` and `conftest.py` can run
  code. Read a diff before checking it out in my clone.
- The container's env follows Claude's `environment.yml` unreviewed. That is acceptable, since
  it only runs in the container. My host env comes from my reviewed file.

## Firewall
`init-firewall.sh`, at every start:
- Allowed: GitHub (its published ranges), Anthropic, npm, conda-forge, PyPI and the hosts in
  `.devcontainer-domains`, each with subdomains. No IPv6.
- DNS goes through a local dnsmasq that answers only for allowed names and adds the
  addresses it returns to the allowlist.
- It does not stop uploads to allowed hosts with someone else's credentials, or traffic to
  the Docker bridge /24. So nothing secret goes in the repo (Claude sees all committed
  branches and `.git/config`), in `/data` or in the shared secrets.

## Where things live
```
~/repo/<repo>/                              my clone (.git -> /upstream, read-only)
~/workspaces/<repo>/<name>/                 agent clone -> /workspace
~/data/<repo>/                              -> /data (read-only)
~/.config/claude-dev/shared/hf-token        -> /run/secrets/shared/ (read-only)
~/.config/claude-dev/shared/netrc           machine api.wandb.ai login user password <key>
~/.config/claude-dev/repos/<repo>/gh-token  GPU server only: my clone's read-only token
```
- Volumes per repo, shared by its agents: `claude-dev-{config,history,hf,pkgs}-<repo>` (Claude
  login, shell history, HF cache, conda package cache).
- Volume per agent: `claude-dev-env-<repo>-<name>`, holding env `dev`. It is rebuilt at
  start when the hash of `environment.yml` or the CUDA target changes.
- `CLAUDE.local.md` in the agent clone is written once by `up.sh`. It imports
  `claude/local.md`, `local-only.md` or `server.md`.

## Removing a project
```bash
c=$(docker ps -aq --filter label=devcontainer.local_folder=$HOME/workspaces/<repo>/agent)
[ -z "$c" ] || { img=$(docker inspect -f '{{.Image}}' $c); docker rm -f $c; docker image rm $img || true; }
docker volume rm claude-dev-config-<repo> claude-dev-history-<repo> claude-dev-hf-<repo> \
  claude-dev-pkgs-<repo> claude-dev-env-<repo>-agent
rm -rf ~/workspaces/<repo> ~/repo/<repo> ~/data/<repo> ~/.config/claude-dev/repos/<repo>
```
Repeat the first two lines and the env volume for each extra agent. `docker image rm` fails
harmlessly if another project shares the image.
