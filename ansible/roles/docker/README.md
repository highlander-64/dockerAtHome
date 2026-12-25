# Role Name

Role name: **docker**

Installation and update of different applications based on docker using docker compose files.

## Requirements

Ansible is installed on a Raspberry Pi. Secrets are encrypted with SOPS and age.

Install the required Docker collection on the Ansible control node:

    ansible-galaxy collection install -r requirements.yml

The target host must have Docker Compose v2 available. Failed Docker task sections are recorded while the remaining services are processed; the role then exits with a failure so scheduled systemd jobs report the run as unsuccessful.

Each Compose project is reconciled on every run with `community.docker.docker_compose_v2`; Compose recreates containers when the project configuration requires it. Prometheus is explicitly recreated when its separately mounted configuration file changes.

At the end of each run, the role prunes stopped containers, unused images older than seven days, unused networks, unused anonymous volumes, and Docker build cache. Named volumes are not removed by this prune task.

## Role Variables

Variables used across playbooks are stored in `inventory/group_vars/all/all.yml`.

`main.hostname` is the target's hostname, e. g. `jarvis.fritz.box`.

`main.domain` is the public DuckDNS base domain, e. g. `schwanennest.duckdns.org`.

`docker_domain_override` is an optional host variable for a Docker host with a separate DuckDNS domain. The playground sets it to `jarvis-playground.duckdns.org`; hosts without this override use `main.domain`.

`main.acme_email` is used for Let's Encrypt registration.

`main.subdomains` contains one hostname label per application. Traefik combines each label with the effective `docker_domain`, routes HTTPS traffic to the selected service, and requests a wildcard certificate through the `letsencrypt` ACME DNS resolver.

`secret_duckdns.token` is the DuckDNS API token stored in `inventory/group_vars/all/secrets.sops.yml`. It is passed to Traefik as `DUCKDNS_TOKEN` for the ACME DNS challenge. The wildcard domain is configured as `*.{{ docker_domain }}` on the Traefik TLS store and applies to every HTTPS router.

For local-only access, configure the Heimnetz-DNS or router to map every configured subdomain to the private Docker host IP. No public IP, port forwarding, or public HTTP challenge is needed.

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

docker_container_selection:

    - list of Docker task sections to run

The default list deploys every Docker service. Override it per host in `inventory/hosts.yml` to run only selected containers. The playground currently selects the Docker networks, Traefik, and WUD.

fritzbox_exporter:  

    user:                      - username of fritzbox user to gather metrics, e.g .monitor  
    hostname:                  - FritzBox hostname or IP address, e. g. 192.168.10.1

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
  homebox:
  donetick:
  mealie:
  cadvisor:
  node_exporter:
  blackbox_exporter:
  speedtest_exporter:
  grafana:
  prometheus:
  traefik:
  wud:
  socket_proxy:
  gethomepage:
  jellyfin:
  immich:

Set the config files for gethomepage:

gethomepage:
  config_files:

`homeassistant.trusted_proxies` contains the Docker network CIDR allowed to forward client IP headers to Home Assistant. It defaults to `172.19.0.0/16`, the Traefik external Docker network used by this setup. On a fresh installation, Ansible starts Home Assistant once so `.storage/http` is initialized, then writes the proxy settings and starts the container again. On subsequent runs, Home Assistant is stopped and restarted only when the proxy settings in `.storage/http` differ from the configured values.

`main.subdomains.homebox` defines the Homebox hostname label. It defaults to `inventar`. The role creates `/srv/docker/data/homebox-data`, persists a generated API key pepper in `.api_key_pepper`, mounts the data directory at `/data`, and exposes Homebox through Traefik. The pepper is generated once and reused on later runs.

`main.subdomains.immich` defines the Immich hostname label and defaults to `fotos`. `nas.mounts.immich_upload` and `nas.mounts.immich_archive` point to the local NFS mount paths for `/volume1/Bilder` and `/volume1/photo`. The Immich upload share is mounted read-write, while the existing photo archive is mounted read-only. The Immich database and local caches remain under `/srv/docker/data/immich-data` and are included in the existing Docker backup.

The Synology NFS exports for `/volume1/Bilder` and `/volume1/photo` must preserve UID/GID `1027/100` (`No mapping`). The Immich server runs with that identity. Set `immich_allow_setup` to `false` after the initial administrator has been created.

After the initial login, create an external library for the administrator and add `/external/photos` as its import path. Run a scan to import the existing archive. Mobile uploads are stored automatically in `/Bilder` through the writable `/data` upload location.

Homebox runtime settings are configurable through `homebox_mode`, `homebox_log_level`, `homebox_log_format`, `homebox_web_max_upload_size`, `homebox_allow_analytics`, `homebox_allow_registration`, and `homebox_trust_proxy`. The defaults are production mode, info/text logging, a 10 MB upload limit, analytics disabled, registration disabled, and proxy headers trusted. Set `homebox_allow_registration` to `true` only while creating the first user.

`main.subdomains.donetick` defines the Donetick hostname label and defaults to `aufgaben`. `secret_donetick.jwt_secret` is stored in `inventory/group_vars/all/secrets.sops.yml` and must be at least 32 characters long. Generate a suitable value with `openssl rand -hex 32`, add it through the SOPS editor, and do not commit the plaintext value.

`monitor.grafana_org_name` sets both the Grafana anonymous organization and the name applied to the default organization through the Grafana API. It defaults to `KDS115`.

`monitor.prometheus_group` sets the Prometheus `group` label and the `monitor` external label suffix. It defaults to `kds115`.

`monitor_speedtest_scrape_interval` controls how often the BlackDark Speedtest Exporter runs a test. It defaults to `1h`. The exporter is deployed with the other monitoring clients and exposes download, upload, ping, and jitter metrics to Prometheus.

### Temporary speedtest diagnosis

For a temporary diagnosis, override the interval with a shorter Prometheus duration, for example `15m`:

    ansible-playbook playbooks/docker.yml --limit jarvis -e monitor_speedtest_scrape_interval=15m

The temporary interval remains active until the next playbook run without the extra variable. Restore the normal one-hour interval with:

    ansible-playbook playbooks/docker.yml --limit jarvis

Use a short interval only while diagnosing a problem because every test briefly consumes the internet uplink and downlink. After the diagnosis, restore the normal interval.

## Example Playbook

Run the playbook in dry-run mode

    ansible-playbook playbooks/docker.yml --check

## License

BSD

## Author Information

Bastard operator from hell
