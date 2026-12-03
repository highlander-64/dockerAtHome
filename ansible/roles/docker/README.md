# Role Name

Role name: **docker**

Installation and update of different applications based on docker using docker compose files.

## Requirements

Ansible is installed on a Raspberry Pi. Secrets are encrypted with Ansible Vault using a password file. This is not recommended, if you are running your environment not on a trusted local network!

Install the required Docker collection on the Ansible control node:

    ansible-galaxy collection install -r requirements.yml

The target host must have Docker Compose v2 available. Failed Docker task sections are recorded while the remaining services are processed; the role then exits with a failure so scheduled systemd jobs report the run as unsuccessful.

Each Compose project is reconciled on every run with `community.docker.docker_compose_v2`; Compose recreates containers when the project configuration requires it. Prometheus is explicitly recreated when its separately mounted configuration file changes.

At the end of each run, the role prunes stopped containers, unused images older than seven days, unused networks, unused anonymous volumes, and Docker build cache. Named volumes are not removed by this prune task.

## Role Variables

Variables used across playbooks are stored in `inventory/group_vars/all/all.yml`.

`main.hostname` is the target's hostname, e. g. `jarvis.fritz.box`.

`dockerall` contains Docker host paths and the default container identity:

    id:                     - UID used by containers that do not access NAS shares, e. g. 1002
    group:                  - GID used by containers that do not access NAS shares, e. g. 100
    path:                   - Docker base path, e. g. /srv/docker/
    compose_files_path:     - base path for Docker Compose files, e. g. /srv/docker/docker/
    data_path:              - path for data mounted into containers, e. g. /srv/docker/data/

NAS settings are stored under `nas`:

    nas.userid:                - UID used by containers that need access to NAS shares, e. g. 1027
    nas.groupid:               - GID for NAS-share access, e. g. 100
    nas.mounts:                - mount paths shared by setup tasks and Docker services

Use `dockerall.id`/`dockerall.group` for containers running as the Docker user. Jellyfin uses this identity even though it reads NAS media; its media mount is explicitly read-only. Use `nas.userid`/`nas.groupid` where NAS ownership is required (currently COPS and Paperless-ngx).

Dedicated variables for this role are:

fritzbox_exporter:  

    user:                      - username of fritzbox user to gather metrics, e.g .monitor  
    gateway:                   - FritzBox gateway URL, e. g. http://192.168.10.1:49000

backup:
  backup_path: path to backup storage
  backup_filename: name of the backup file
  restore_filename: name of the restore file
  control_filename: name of the control file
  systemd_name: systemd name for systemctl
  systemd_time: time to run backup

Set version for each docker compose file

docker:
  cops:
  fritzbox_exporter:
  homeassistant:
  mealie:
  cadvisor:
  node_exporter:
  grafana:
  prometheus:
  traefik:
  wud:
  socket_proxy:
  gethomepage:
  jellyfin:

Set the config files for gethomepage:

gethomepage:
  config_files:

## Example Playbook

Run the playbook in dry-run mode

    ansible-playbook playbooks/docker.yml --check

Run the playbook with vault password

    ansible-playbook playbooks/docker.yml --vault-password-file <path to password file>

## License

BSD

## Author Information

Bastard operator from hell
