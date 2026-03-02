# Grafana role

Installs Grafana from the Grafana RPM repository and ensures the `grafana-server` service is enabled and started.

## Variables

- `grafana_repo_baseurl` (default: `https://packages.grafana.com/oss/rpm`)
- `grafana_repo_gpgkey` (default: `https://packages.grafana.com/gpg.key`)
- `grafana_package_name` (default: `grafana`)
- `grafana_service_name` (default: `grafana-server`)
