# dockerAtHome

Automated setup and maintenance of a self-hosted Docker environment on a home network using Ansible. The environment is air-gapped from the internet by design and serves as a platform for home applications such as recipe managers, e-book servers, monitoring dashboards, and more.

## Overview

The project automates the full lifecycle of a home server:

1. **Bare-metal OS installation** – Ubuntu 24.04 LTS or 26.04 LTS via an unattended autoinstall (cloud-init)
2. **Base system provisioning** – Docker installation, NFS mounts, hostname, SSH banner, and git setup via Ansible
3. **Service deployment** – All Docker services are deployed through Ansible templates and `docker compose`
4. **OS maintenance** – Unattended system updates via a dedicated Ansible playbook

A Raspberry Pi acts as the Ansible control node. The primary Docker host (`jarvis`) runs on an Intel machine inside the home network (`192.168.10.x`).

## Project Dashboard

Ideas and planned work are collected in the [GitHub Project Dashboard](https://github.com/users/highlander-64/projects/1/views/1). Create an issue with the `idea` label to add it to the dashboard.

To close an idea issue automatically when its work is merged, add `Closes #<issue-number>` to the pull request description and merge the pull request into `main`. GitHub also recognizes `Fixes #<issue-number>` and `Resolves #<issue-number>`. The closing keyword must reference the issue; a branch name alone is not enough.

## Architecture

```text
┌─────────────────────────┐      Ansible SSH      ┌──────────────────────────────┐
│   Raspberry Pi           │──────────────────────▶│   jarvis (Intel, Ubuntu 24)  │
│   Ansible Control Node   │                        │   Docker Host                │
└─────────────────────────┘                        └──────────────────────────────┘
                                                            │
                                        ┌───────────────────┼───────────────────┐
                                        ▼                   ▼                   ▼
                                   [Traefik]           [Monitoring]        [Applications]
                                  Reverse Proxy    Prometheus + Grafana   Mealie, COPS, WUD
```

## Deployed Services

| Service | Description |
| --- | --- |
| [Traefik](https://traefik.io/) | Reverse proxy and ingress controller |
| [Home Assistant](https://www.home-assistant.io/) | Ultimate smart home manager |
| [Homebox](https://homebox.software/) | Home inventory and organization |
| [Paperless-ngx](https://docs.paperless-ngx.com/) | Paperless document management system |
| [Mealie](https://mealie.io/) | Self-hosted recipe manager |
| [Jellyfin](https://jellyfin.org/) | Media manager |
| [Immich](https://immich.app/) | Photo and video management |
| [COPS](https://github.com/mikespub-org/seblucas-cops) | Calibre OPDS/HTML e-book server |
| [homepage](https://gethomepage.dev/) | Dashboard for all services |
| [WUD](https://fmartinou.github.io/whats-up-docker/) | Docker image update notifier |
| [Prometheus](https://prometheus.io/) | Metrics collection and storage |
| [Grafana](https://grafana.com/) | Monitoring dashboards |
| [cAdvisor](https://github.com/google/cadvisor) | Container resource metrics |
| [Node Exporter](https://github.com/prometheus/node_exporter) | Host system metrics |
| [FritzBox Exporter](https://github.com/pdreker/fritz_exporter) | AVM FritzBox router metrics for Prometheus |

## Repository Structure

```text
.
├── ansible/
│   ├── ansible.cfg
│   ├── inventory/
│   │   ├── hosts.yml               # Host definitions (Raspberry Pi, Docker host, playground)
│   │   └── group_vars/
│   │       └── all.yml             # Shared variables (paths, Docker user/group)
│   ├── playbooks/
│   │   ├── setup_system.yml        # Initial base system provisioning
│   │   ├── docker.yml              # Deploy all Docker services
│   │   └── update_system.yml       # OS package updates
│   └── roles/
│       ├── setup/                  # Base system role (Docker install, NFS, git, SSH banner)
│       ├── docker/                 # Service deployment role (all Docker containers)
│       └── update/                 # OS update role
└── Ubuntu_setup/
    ├── autoinstall.yaml            # Ubuntu cloud-init autoinstall configuration
    ├── user-data                   # Cloud-init user data
    ├── meta-data                   # Cloud-init meta data
    └── boot/grub/grub.cfg          # Custom GRUB config for autoinstall boot
```

## Prerequisites

- A Raspberry Pi (or any Linux machine) as the Ansible control node
- A target machine with at least one 64-bit Intel/AMD CPU, 8 GB RAM recommended
- An AVM FritzBox router on the home network (for the FritzBox Exporter)
- An NFS share available for automated backups
- Ansible installed on the control node:

  ```bash
  sudo apt install ansible
  ansible-galaxy collection install -r ansible/requirements.yml
  ```

- SOPS with age for secret management (the encrypted secrets are stored in `ansible/inventory/group_vars/all/secrets.sops.yml`)

### NFS ownership and Ansible warnings

The Paperless-ngx directories on the NFS share are assigned the numeric owner ID `1027` (`nas.userid` in `ansible/inventory/group_vars/all/all.yml`). If that UID has no matching user account on the Docker host, Ansible may warn that it could not look up UID 1027. This is expected: the numeric ownership is intentional so it matches the user on the NFS server, and the warning does not prevent the permissions from being applied. There is no need to create a local account solely to silence this warning. Avoid disabling Ansible action warnings globally, as that would also hide unrelated warnings.

## Getting Started

### 1. Prepare the Docker host

1. Download the [Ubuntu Server 24.04 LTS or 26.04 LTS](https://ubuntu.com/download/server) ISO.
2. Create a bootable USB drive (e.g. with [Rufus](https://rufus.ie/)).
![Rufus](./pictures/Rufus.png)
3. Copy `Ubuntu_setup/autoinstall.yaml`, `user-data`, `meta-data`, and `boot/grub/grub.cfg` to the USB drive root.
4. Boot the target machine from USB – the installation runs fully unattended.

**Disk selection:** The autoinstall selects the largest disk and repartitions it, deleting its existing data. To install on a different disk, adjust `storage.layout.match`; keeping the intended target disk free of partitions is recommended, but does not change the largest-disk selection by itself.

> **Note:** `autoinstall.yaml` and `user-data` must be in Unix line endings (`LF`). Use `dos2unix` if needed.

### 2. Set up the Ansible control node (Raspberry Pi)

```bash
# Run the helper script to create the ansible system user
bash Ubuntu_setup/create_ansible_user.sh

# Copy your private SSH key
cp <YOUR_PRIVATE_KEY> /home/ansible/.ssh/
chmod 600 /home/ansible/.ssh/<YOUR_PRIVATE_KEY>
```

Configure `ansible/inventory/hosts.yml` with the correct IP addresses for your environment.

### 3. Test connectivity

```bash
ansible all -m ping
```

### 4. Initial system provisioning

```bash
ansible-playbook ansible/playbooks/setup_system.yml
```

This installs Docker, configures NFS mounts, sets hostnames, and prepares the git environment.

### 5. Deploy Docker services

```bash
ansible-playbook ansible/playbooks/docker.yml
```

This deploys the containers selected by `docker_container_selection` using the `community.docker` Ansible collection. Docker hosts use the full default selection; the playground host can override it with a smaller list. Failed service deployments do not prevent the remaining services from being processed, but the playbook exits with a failure if any Docker task fails.

Traefik obtains wildcard certificates with Let's Encrypt through the DuckDNS DNS challenge. Configure `main.domain`, `main.acme_email`, and each application in `main.subdomains` in `ansible/inventory/group_vars/all/all.yml`. Set `docker_domain_override` per host when that host has a separate DuckDNS domain, as configured for the playground. Store the DuckDNS token as `secret_duckdns.token` in the encrypted SOPS file. The DNS challenge does not require public ports or a public IP.

The wildcard certificate covers `*.schwanennest.duckdns.org` or `*.jarvis-playground.duckdns.org`, depending on the host. DuckDNS supports the ACME challenge only at the DuckDNS domain level, not at nested names such as `_acme-challenge.wud.jarvis-playground.duckdns.org`. The wildcard certificate therefore avoids an exact per-subdomain certificate request that DuckDNS cannot publish.

For local-only access, configure the Heimnetz-DNS or router so every configured subdomain resolves to the private Docker host IP (`192.168.10.51` for Jarvis and `192.168.10.50` for the playground). The ACME TXT records are managed by Traefik through the DuckDNS API; this is separate from the local A-record mapping used by clients.

The Fritzbox DNS-Rebind-Schutz must be disabled for both DuckDNS domains. Otherwise the Fritzbox can reject the public DuckDNS name when it resolves to a private IP address. Provider DNS servers may enforce the same protection; if the domains are not reachable, switch the client or router to public DNS servers such as `1.1.1.1` and `8.8.8.8`.

Test the local DNS resolution before opening the applications:

```bash
nslookup traefik.schwanennest.duckdns.org
nslookup traefik.jarvis-playground.duckdns.org
```

The output should contain the corresponding private Docker host IP (`192.168.10.51` or `192.168.10.50`). If `nslookup` returns no address, an NXDOMAIN response, or a public address, check the router DNS settings, DNS-Rebind-Schutz and the DNS servers used by the client. The public DNS servers `1.1.1.1` and `8.8.8.8` can be used to verify that the provider DNS is the cause.

## Maintenance

### Update all OS packages

```bash
ansible-playbook ansible/playbooks/update_system.yml
```

### Automated backup

The `docker` role installs a systemd service + timer that runs a backup script every night at **03:30** to the NFS mount at `/mnt/backup/docker`. No manual intervention is required after initial setup.

### Update Docker image versions

Image versions are centrally managed in `ansible/roles/docker/vars/main.yml`. Update the version strings there and re-run:

```bash
ansible-playbook ansible/playbooks/docker.yml
```

The playbook applies the new compose configuration with the `community.docker` collection, which recreates services when required.

### Automated image updates with Renovate

Renovate checks the image versions in `ansible/roles/docker/vars/main.yml` and opens pull requests for available updates. Its configuration is in `renovate.json`; patch and minor updates are configured for automatic merge. Major updates remain open for manual review. Renovate uses `fix(deps)` commit messages so Release Please includes merged dependency updates in the changelog and creates a patch release. Dependency Dashboard approval is disabled and pull requests are created immediately, so eligible updates do not need to be manually checked off before Renovate creates their pull requests.

To enable Renovate on GitHub:

1. Install the [Mend Renovate GitHub App](https://github.com/marketplace/renovate) and grant it access to this repository.
2. In Mend, open the repository's **Settings → Dependencies** page. Make sure **Dependency Updates** is enabled, turn **Silent mode** off, and turn **Renovate → Automated PRs** on. Otherwise Renovate may detect updates but not create branches or pull requests.
3. Keep `renovate.json` in the repository root. If **Require config file** is enabled in Mend, ensure the file is present on the default branch. The **Create onboarding PRs** option is currently off, so do not expect an onboarding PR.
4. In **Settings → General → Pull Requests**, enable **Allow auto-merge**.
5. In **Settings → Rules → Rulesets**, create a ruleset targeting the `main` branch. Alternatively, configure a branch protection rule under **Settings → Branches**.
6. Require pull requests for changes to `main` and add these required status checks:
   - `yaml-lint`
   - `ansible-validate`
7. Prevent force pushes to `main`. For automatic patch and minor merges, do not require a human approval; the required checks provide the merge gate. If approvals are required, someone must approve Renovate's pull requests before they can merge.

The required check names become available for selection after the `Validate` workflow in `.github/workflows/validate.yml` has run on a pull request. It runs YAML linting and Ansible playbook syntax checks; it does not deploy or test upgraded containers on the Docker host. For the syntax check, Ansible uses a local inventory and an isolated configuration, so it does not load the local `ansible.cfg` or contact production hosts.

Renovate updates and merges version changes in Git. The setup role also configures the Ansible control host to pull the repository and deploy the Docker playbook automatically. The repository location is configurable with `setup_git.repo_path` and defaults to `/home/ansible/dockerAtHome`. The timer runs on Saturday at 08:00 and Sunday at 06:00 in the system timezone, and retries are persistent after missed runs. GitHub does not receive any access to the Raspberry Pi.

### Automated releases with Release Please

The workflow `.github/workflows/release.yml` runs Release Please when changes are pushed to `main`. It creates or updates a release pull request. `.github/workflows/auto-release.yml` recognizes release pull requests from the Release Please bot and enables auto-merge with squash. After all required checks succeed and branch protection is satisfied, GitHub merges the PR automatically; merging that PR creates the GitHub release and tag.

The workflow authenticates with a GitHub App and creates a short-lived installation token for each run. The App must be installed for this repository and have **Contents**, **Issues**, and **Pull requests** set to **Read and write**. The workflow uses these repository-level Actions entries under **Settings → Secrets and variables → Actions**:

- Variable `RELEASE_APP_CLIENT_ID`: the GitHub App's Client ID.
- Secret `RELEASE_APP_PRIVATE_KEY`: the complete contents of a private key generated in the GitHub App settings.

Keep the private key in GitHub Actions secrets only; do not commit it to the repository or print it in workflow logs. GitHub generates and expires the installation token automatically, so no token needs to be stored or rotated manually.

## Secret management

Sensitive values such as passwords and API keys are encrypted with [SOPS](https://getsops.io/) and [age](https://age-encryption.org/). The encrypted file is `ansible/inventory/group_vars/all/secrets.sops.yml`; the encryption rule and age recipient are configured in `.sops.yaml`.

The repository contains only encrypted values and the age public recipient. The matching age private key is kept outside the repository and is required to decrypt or edit the secrets.

### Install SOPS and age on Windows

Install both applications with Windows Package Manager:

```powershell
winget install --exact --id SecretsOPerationS.SOPS
winget install --exact --id FiloSottile.age
```

Open a new terminal after the installation so that the updated `PATH` is available. Verify the installation:

```powershell
sops --version
age --version
```

Store the existing age private key outside the repository, for example at `$env:USERPROFILE\.config\sops\age\keys.txt`:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\sops\age"
Copy-Item "C:\path\to\existing-age-key.txt" "$env:USERPROFILE\.config\sops\age\keys.txt"
```

Set `SOPS_AGE_KEY_FILE` for the current user so that SOPS and the VS Code extension can find the key:

```powershell
[Environment]::SetEnvironmentVariable(
  "SOPS_AGE_KEY_FILE",
  "$env:USERPROFILE\.config\sops\age\keys.txt",
  "User"
)
```

Start a new terminal or VS Code window after setting the environment variable.

For a new age key, run `age-keygen -o "$env:USERPROFILE\.config\sops\age\keys.txt"` and use the printed public recipient in `.sops.yaml`. When changing the recipient, all secrets must be re-encrypted.

### Edit secrets in VS Code

Use the VS Code extension **SOPS easy edit** from ShipitSmarter (`shipitsmarter.sops-edit`). It decrypts the file in the editor, lets you edit it in place, and re-encrypts it when saving. Install it from the Extensions view or with:

```powershell
code --install-extension shipitsmarter.sops-edit
```

Make sure `sops` is available in `PATH` and that `SOPS_AGE_KEY_FILE` points to the private key. Open `ansible/inventory/group_vars/all/secrets.sops.yml` in VS Code and edit the decrypted values. Do not commit plaintext values or the age private key.

### Copy the private key to the Ansible server

The Ansible control node also needs SOPS, age and the `community.sops` collection. The setup role installs SOPS and age; `ansible-galaxy collection install -r ansible/requirements.yml` installs the collection.

The private key belonging to the public age recipient must be copied manually to the Ansible server. This step must be performed outside the Git workflow so that the private key never lands in the GitHub repository. On Windows, copy it from the local key file to the `ansible` user's key file on the Ansible server:

```powershell
ssh ansible@<ANSIBLE_SERVER> "mkdir -p ~/.config/sops/age && chmod 700 ~/.config/sops/age"
scp "$env:USERPROFILE\.config\sops\age\keys.txt" ansible@<ANSIBLE_SERVER>:~/.config/sops/age/keys.txt
ssh ansible@<ANSIBLE_SERVER> "chmod 600 ~/.config/sops/age/keys.txt"
```

Replace `<ANSIBLE_SERVER>` with the hostname or IP address of the Ansible server. The path `~/.config/sops/age/keys.txt` matches the `age_keyfile` setting in `ansible/ansible.cfg`. Do not copy the private key into the repository or commit it.

## Security Notes

- Application hostnames are protected by Let's Encrypt certificates and HTTP-to-HTTPS redirects through Traefik. The services are intended for local Heimnetz access only; do not publish ports 80/443 through NAT or the router firewall.
- Sensitive credentials are encrypted with SOPS and age.
- SSH access relies on **key-based authentication only**.

## Collection of hints and tipps to get the environment running

### ssh connection after reboot take several minutes

option 1:  
Edit /etc/ssh/sshd_config and set GSSAPIAuthentication=no

option 2:  
Edit ~/.ssh/config and add  

```bash
Host *
  GSSAPIAuthentication no
```

## Git

### Set your user information

Add your real name and email address manually via command line

```bash
git config --global user.name "FIRST_NAME LAST_NAME"
git config --global user.email "MY_NAME@example.com"
```

or edit your .gitconfig file, usually stored in your home directory

```bash
[user]
  name = "FIRST_NAME LAST_NAME"
  email = "MY_NAME@example.com"
```

### Using dedicated private key for github

Copy private key into ~/.ssh/

Edit ~/.ssh/config and add

```bash
Host github.com
  User git
  Hostname github.com
  IdentityFile ~/.ssh/<your_private_key_file>
```

Don't forget to set the required permissions

```bash
chmod 600 ~/.ssh/<your_private_key_file>
```

### Enable auto-versioning via github action

Use following commit formating to use automatic versioning and changelog.md update

```text
Patch release fix: fix a typo in configuration
Minor release feat: add new docker application
Major release feat!: Switch from docker to podman
              refactor!: Drop monitoring
Non release   docs: update README
              chore: cleanup unused variables
              ci: update workflow
```

The non release messages will not trigger a release.

## License

MIT
