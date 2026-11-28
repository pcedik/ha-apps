# Built locally by the Supervisor. BUILD_FROM is ignored on purpose: the add-on is
# just the official smartctl_exporter image, pinned by its multi-arch index digest
# (the digest is the integrity check), with no extra software on top.
ARG BUILD_FROM
FROM quay.io/prometheuscommunity/smartctl-exporter:v0.15.0@sha256:a76e08dbf5db4781fefd1ed81c65ad46ae8d2849dae6b6d3acebcde2fc4e59d6

# The upstream image runs as nobody; /dev/sda is root:disk 0660, so smartctl
# could not open it ("Permission denied"). Root is needed inside the container.
USER root

ENTRYPOINT ["/bin/smartctl_exporter"]
CMD ["--web.listen-address=:9633", \
     "--smartctl.device=/dev/sda", \
     "--smartctl.interval=300s"]
