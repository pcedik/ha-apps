# SMART Exporter (minimal)

Prometheus [smartctl_exporter](https://github.com/prometheus-community/smartctl_exporter)
as a Home Assistant OS app (add-on), exporting SMART data of the host's disk.

- Port: host `:9633` (`/metrics`), no authentication — keep it on a trusted LAN.
- Privileges: only `/dev/sda` and `CAP_SYS_RAWIO` (needed for the ATA pass-through
  ioctl). No privileged mode, protection mode on, default AppArmor profile.
  The disk path is fixed to `/dev/sda` (rp01 boots from a USB SSD); change it in
  `config.yaml` (`devices`) and `Dockerfile` (`--smartctl.device`) for other hosts.
- Runs as root inside the container: the upstream image uses `nobody`, which cannot
  open the block device.
- SMART is read every 5 minutes (`--smartctl.interval=300s`).
- Update: bump the image tag + digest in `Dockerfile` and `version` in `config.yaml`.
