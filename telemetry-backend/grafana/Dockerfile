FROM grafana/grafana:13.4.1@sha256:5733544633c2af3000acf7cb689848aaa9a87f8562d15e3f27b3f0f1341263a7

USER root
# renovate: datasource=custom.grafana-plugins depName=victoriametrics-logs-datasource versioning=semver
ARG VICTORIALOGS_DATASOURCE_VERSION=0.36.1
RUN grafana cli plugins install victoriametrics-logs-datasource "${VICTORIALOGS_DATASOURCE_VERSION}"
USER grafana
