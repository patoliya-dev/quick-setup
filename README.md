# quick-setup

Copy-paste setup guides and one-command installers for Linux, Kubernetes,
OpenFaaS and the desktop. Each folder is self-contained — open its README for
the details.

## What's in here

| Folder                                   | What it covers                                                         |
| ---------------------------------------- | ---------------------------------------------------------------------- |
| [`AgentSetup/`](AgentSetup/Readme.md)     | One-command **OpenBot + opencode + fleet dashboard + RustDesk** server. |
| [`kubernets/`](kubernets/install-kubernets.md) | Kubernetes install paths: minikube, kind, kubeadm.               |
| [`openfass/`](openfass/openfass-docker.md) | OpenFaaS: Docker, Node.js, kubectl and arkade walkthroughs.          |
| [`ubuntu/`](ubuntu/UBUNTU.md)             | Ubuntu provisioning: desktop/LAMP/JS stacks, Docker cleanup, partitions. |
| [`visualCode/`](visualCode/VISUAL_CODE.md) | VS Code settings and editor conventions.                              |

## AgentSetup — OpenBot server in one command

Turns a fresh Ubuntu 22.04/24.04 or Debian 12+ box into the reference host:
OpenBot hosted server, a multi-account fleet dashboard, guard timers, opencode
and RustDesk with a fixed permanent password. The fleet tooling is embedded in
the script and sha256-checked at startup, so there is nothing else to copy.

| #   | Phase                 | Result                                                                       |
| --- | --------------------- | ---------------------------------------------------------------------------- |
| 1   | OpenBot hosted server | `/opt/OpenBot`, `openbot.service`, signed in with a claim                     |
| 2   | OpenBot Fleet         | dashboard on `:9120`, `fleet` CLI, root agent over a unix socket              |
| 3   | Guards                | nightly 06:00 restart + memory guard every 2 min (user timers, no sudo)       |
| 4   | opencode              | CLI in `~/.opencode/bin` for the owner, symlinked to `/usr/local/bin/opencode` |
| 5   | RustDesk              | system package + service, permanent password set and verified                |

| Requirement | Detail                                                        |
| ----------- | ------------------------------------------------------------- |
| OS          | Ubuntu 22.04/24.04 or Debian 12+, systemd                      |
| Arch        | x86_64 or arm64                                               |
| Access      | root (`sudo`), outbound HTTPS, `curl`                         |
| RAM         | 8 GiB+ for two instances (~1 GiB idle, several GiB under load) |

### Install

Fetch the installer to a temp file and run it. The claim is read from **stdin**,
so do not pipe the script itself into bash (see the note below).

```bash
# with a claim (app: Add server -> Other options -> New server on another computer)
tmp="$(mktemp)" && curl -fsSL \
  https://raw.githubusercontent.com/patoliya-dev/quick-setup/master/AgentSetup/openbot-newserver-setup.sh \
  -o "$tmp" && printf '%s\n' '<claim>' \
  | sudo bash "$tmp" --rustdesk-password 'Kite7Harbor'; rm -f "$tmp"

# without a claim — sign in later with the email code
tmp="$(mktemp)" && curl -fsSL \
  https://raw.githubusercontent.com/patoliya-dev/quick-setup/master/AgentSetup/openbot-newserver-setup.sh \
  -o "$tmp" && sudo bash "$tmp" --rustdesk-password 'Kite7Harbor'; rm -f "$tmp"
```

`--rustdesk-password` is optional: omit it and the installer asks for a password
on the terminal at startup (Enter on a blank prompt generates one and prints it).

Preview without touching the machine (no root needed):

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/patoliya-dev/quick-setup/master/AgentSetup/openbot-newserver-setup.sh) \
  --dry-run --owner "$USER"
```

**Why not `curl … | sudo bash`?** Bash would read the installer from stdin, and
the claim read then consumes a line of the script itself — the run dies with
`That does not look like an OpenBot claim token.` Download to a file first, as
above.

> **Public repo warning:** this repo is public, so `Kite7Harbor` is public too.
> Anyone who has the machine's RustDesk ID can connect with it. On a host
> reachable from the internet, change it after install with
> `sudo rustdesk --password '<new-password>'`.

Full details — adding more accounts, `fleet` commands, the RustDesk sequence
and limits: [`AgentSetup/Readme.md`](AgentSetup/Readme.md).
