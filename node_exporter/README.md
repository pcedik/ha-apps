# Node Exporter (minimal)

Prometheus [node_exporter](https://github.com/prometheus/node_exporter) as a Home Assistant
OS app (add-on), for host metrics (CPU, memory, load, network, disks, temperatures).

Why another one: the community add-ons ask for far more than node_exporter needs
(Docker API, Supervisor/HA/auth API, protection mode off, AppArmor off). This one only
uses `host_network` and runs the official image, pinned by digest, unchanged.

- Port: host `:9100` (`/metrics`), no authentication — keep it on a trusted LAN.
- No `host_pid`: per-process metrics are not available. CPU, memory, load and network
  are host-wide anyway (kernel counters); filesystem usage covers the data partition.
- Update: bump the image tag + digest in `Dockerfile` and `version` in `config.yaml`.
