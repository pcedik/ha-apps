# Built locally by the Supervisor. BUILD_FROM is ignored on purpose: the add-on is
# just the official node_exporter image, pinned by its multi-arch index digest
# (the digest is the integrity check), with no extra software on top.
ARG BUILD_FROM
FROM quay.io/prometheus/node-exporter:v1.12.1@sha256:1b4e4438faca4dd7e001dd445d161a4a2091b0fededa84093b3a8dfeae1f1be0

ENTRYPOINT ["/bin/node_exporter"]
CMD ["--web.listen-address=:9100", \
     "--collector.filesystem.mount-points-exclude=^/(dev|proc|sys|run|etc|var/lib/docker/.+)($|/)"]
