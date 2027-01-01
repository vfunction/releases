# Installation Configuration Reference

_For vFunction 5.2.2284. Last updated 2027-01-01._
This document provides a comprehensive reference for all configuration options available in the `installation-conf.yaml` file used for vFunction server installation.
## Configuration Options Tree

**🖥️ [Server](#server-section)**
- [`server.host`](#serverhost)
- [`server.org_name`](#serverorg_name)
- [`server.admin.email`](#serveradminemail)
- [`server.admin.name`](#serveradminname)
- [`server.admin.password`](#serveradminpassword)
- [`server.authentication.authority`](#serverauthenticationauthority)
- [`server.authentication.client_id`](#serverauthenticationclient_id)
- [`server.authentication.client_secret`](#serverauthenticationclient_secret)
- [`server.authentication.jwks_url`](#serverauthenticationjwks_url)
- [`server.authentication.issuer`](#serverauthenticationissuer)
- [`server.tls.use_letsencrypt`](#servertlsuse_letsencrypt)

**💾 [Storage](#storage-section)**
- [`storage.database`](#storagedatabase)
- [`storage.measurements`](#storagemeasurements)
- [`storage.dm`](#storagedm)
- [`storage.use_storage_service`](#storageuse_storage_service)

**📊 [Measurements](#measurements-section)**
- [`measurements.S3.bucket`](#measurementss3bucket)
- [`measurements.S3.key`](#measurementss3key)
- [`measurements.S3.secret`](#measurementss3secret)
- [`measurements.S3.region`](#measurementss3region)

**🔄 [Distributed](#distributed-section)**
- [`distributed.otlp.max_folder_size_in_mb`](#distributedotlpmax_folder_size_in_mb)

**🌐 [Networking](#networking-section)**
- [`networking.bind_nginx_host_ip`](#networkingbind_nginx_host_ip)
- [`networking.disable_ipv6`](#networkingdisable_ipv6)
- [`networking.force_http`](#networkingforce_http)

**🔒 [Security](#security-section)**
- [`security.custom_network`](#securitycustom_network)
- [`security.custom_containers_user`](#securitycustom_containers_user)
- [`security.custom_security_options`](#securitycustom_security_options)
- [`security.custom_docker_binary_path`](#securitycustom_docker_binary_path)
- [`security.use_rate_limiting`](#securityuse_rate_limiting)
- [`security.requests_per_second`](#securityrequests_per_second)

**💿 [Backup](#backup-section)**
- [`backup.mysql.S3.bucket`](#backupmysqls3bucket)
- [`backup.mysql.S3.key`](#backupmysqls3key)
- [`backup.mysql.S3.secret`](#backupmysqls3secret)
- [`backup.mysql.S3.region`](#backupmysqls3region)

**📝 [Logging](#logging-section)**
- [`logging.use_fluentd`](#logginguse_fluentd)
- [`logging.syslog.server_host`](#loggingsyslogserver_host)
- [`logging.syslog.server_port`](#loggingsyslogserver_port)
- [`logging.coralogix.private_key`](#loggingcoralogixprivate_key)
- [`logging.coralogix.endpoint`](#loggingcoralogixendpoint)
- [`logging.coralogix.app_name`](#loggingcoralogixapp_name)
- [`logging.grafana.loki_url`](#logginggrafanaloki_url)
- [`logging.grafana.loki_username`](#logginggrafanaloki_username)
- [`logging.grafana.loki_password`](#logginggrafanaloki_password)
- [`logging.grafana.app_name`](#logginggrafanaapp_name)
- [`logging.opensearch.host`](#loggingopensearchhost)
- [`logging.opensearch.port`](#loggingopensearchport)
- [`logging.opensearch.scheme`](#loggingopensearchscheme)
- [`logging.opensearch.user`](#loggingopensearchuser)
- [`logging.opensearch.password`](#loggingopensearchpassword)
- [`logging.opensearch.index_prefix`](#loggingopensearchindex_prefix)
- [`logging.datadog.api_key`](#loggingdatadogapi_key)
- [`logging.datadog.site`](#loggingdatadogsite)
- [`logging.datadog.service`](#loggingdatadogservice)

**📡 [Monitoring](#monitoring-section)**
- [`monitoring.use_monit`](#monitoringuse_monit)
- [`monitoring.custom_labels`](#monitoringcustom_labels)

**⚙️ [Backend](#backend-section)**
- [`backend.custom_vfapi_organizations_service_port`](#backendcustom_vfapi_organizations_service_port)
- [`backend.custom_vfapi_measurements_service_port`](#backendcustom_vfapi_measurements_service_port)
- [`backend.custom_vfapi_users_service_port`](#backendcustom_vfapi_users_service_port)
- [`backend.custom_vfapi_idp_service_port`](#backendcustom_vfapi_idp_service_port)
- [`backend.custom_vfapi_parser_service_port`](#backendcustom_vfapi_parser_service_port)
- [`backend.custom_mysql_service_port`](#backendcustom_mysql_service_port)
- [`backend.custom_otlp_service_port`](#backendcustom_otlp_service_port)
- [`backend.custom_dm_service_port`](#backendcustom_dm_service_port)

## Table of Contents
- [Server Section](#server-section)
- [Storage Section](#storage-section)
- [Measurements Section](#measurements-section)
- [Distributed Section](#distributed-section)
- [Networking Section](#networking-section)
- [Security Section](#security-section)
- [Backup Section](#backup-section)
- [Logging Section](#logging-section)
- [Monitoring Section](#monitoring-section)
- [Backend Section](#backend-section)

---

## Server Section

Configuration options for the vFunction server installation.

### `server.host`
- **Type:** String (Required)
- **Description:** The host URL where the vFunction server will be accessible. Must start with `http://` or `https://`.
- **Example Values:** 
  - `"http://vfunction.mydomain.com"` (default to port 80)
  - `"https://vfunction.mydomain.com"` (default to port 443)
  - `"http://vfunction.mydomain.com:8080"`
  - `"https://vfunction.mydomain.com:8443"`

### `server.org_name`
- **Type:** String (Required)
- **Description:** The organization name for the vFunction installation.
- **Example Values:** `"MyCompany"`, `"Acme Corp"`

### `server.admin.email`
- **Type:** String (Required)
- **Description:** Administrator email address. Must be a valid email format.
- **Example Values:** `"admin@example.com"`, `"john.doe@company.com"`
- **Validation:** Pattern `^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,6}$`

### `server.admin.name`
- **Type:** String (Required)
- **Description:** Administrator display name.
- **Example Values:** `"John Doe"`, `"Admin User"`

### `server.admin.password`
- **Type:** String (Required)
- **Description:** Administrator password.
- **Example Values:** `"SecurePass123!"`, `"MyP@ssw0rd"`
- **Validation:**
  - Minimum 8 characters long
  - Must contain lowercase letter(s)
  - Must contain uppercase letter(s)
  - Must contain number(s)
  - Must contain special character(s) from: `!@#$%^&`
  - Must not contain: `"'~*()-_+=<>{}?,./\`

### `server.authentication.authority`
- **Type:** String
- **Description:** OAuth/OIDC authority URL for external authentication.
- **Example Values:** `"https://auth.example.com"`, `"https://login.microsoftonline.com/tenant-id"`

### `server.authentication.client_id`
- **Type:** String
- **Description:** OAuth/OIDC client ID for external authentication.
- **Example Values:** `"vfunction-client"`, `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`

### `server.authentication.client_secret`
- **Type:** String
- **Description:** OAuth/OIDC client secret for external authentication.
- **Example Values:** `"your-client-secret"`, `"abc123xyz789"`

### `server.authentication.jwks_url`
- **Type:** String
- **Description:** JSON Web Key Set (JWKS) URL for token validation.
- **Example Values:** `"https://auth.example.com/.well-known/jwks.json"`

### `server.authentication.issuer`
- **Type:** String
- **Description:** JWT token issuer for validation.
- **Example Values:** `"https://auth.example.com"`, `"https://accounts.google.com"`

### `server.tls.use_letsencrypt`
- **Type:** Boolean
- **Description:** Enable automatic SSL certificate generation using Let's Encrypt.
- **Example Values:** `true`, `false`
- **Default:** `false`
- **Note:** When using HTTPS without Let's Encrypt, you must provide certificate files (under `/` for the package with sudo, under the extracted `vfunction/` folder for the sudo-less package) at `etc/sysconfig/vfunction/nginx/certs/server.key` and `etc/sysconfig/vfunction/nginx/certs/server.crt`

---

## Storage Section

Configuration options for storage volumes and backends.

### `storage.database`
- **Type:** String
- **Description:** Path to external volume for database storage. If empty, an internal Docker volume will be used.
- **Example Values:** `"/data/mysql"`, `"/mnt/vfunction/database"`
- **Default:** Internal Docker volume

### `storage.measurements`
- **Type:** String
- **Description:** Path to external volume for measurements storage. If empty, an internal Docker volume will be used.
- **Example Values:** `"/data/measurements"`, `"/mnt/vfunction/measurements"`
- **Default:** Internal Docker volume

### `storage.dm`
- **Type:** String
- **Description:** Path to external volume for DM (Data Management) storage. If empty, an internal Docker volume will be used.
- **Example Values:** `"/data/dm"`, `"/mnt/vfunction/dm"`
- **Default:** Internal Docker volume

### `storage.use_storage_service`
- **Type:** Boolean
- **Description:** Enable SFTP storage service backend instead of local storage. Sets `STORAGE_BACKEND` to `SFTP` when enabled.
- **Example Values:** `true`, `false`
- **Default:** `false`
- **Note:** Storage backend priority: AWS S3 (if configured) > SFTP (if enabled) > LOCAL (default)

---

## Measurements Section

Configuration options for measurements storage using AWS S3.

### `measurements.S3.bucket`
- **Type:** String
- **Description:** AWS S3 bucket name for measurements storage. When all S3 credentials (bucket, key, secret) are provided, `STORAGE_BACKEND` is set to `AWS`.
- **Example Values:** `"my-vfunction-measurements"`, `"vfunction-prod-measurements"`

### `measurements.S3.key`
- **Type:** String
- **Description:** AWS access key ID for S3 measurements storage.
- **Example Values:** `"AKIAIOSFODNN7EXAMPLE"`

### `measurements.S3.secret`
- **Type:** String
- **Description:** AWS secret access key for S3 measurements storage.
- **Example Values:** `"wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"`

### `measurements.S3.region`
- **Type:** String
- **Description:** AWS region for S3 measurements storage.
- **Example Values:** `"us-east-1"`, `"us-west-2"`, `"eu-west-1"`

---

## Distributed Section

Configuration options for distributed tracing and telemetry.

### `distributed.otlp.max_folder_size_in_mb`
- **Type:** String
- **Description:** Maximum folder size in megabytes for OpenTelemetry (OTLP) application data.
- **Example Values:** `"200"`, `"500"`, `"1000"`
- **Default:** `"200"`

---

## Networking Section

Configuration options for network settings and connectivity.

### `networking.bind_nginx_host_ip`
- **Type:** String
- **Description:** Bind nginx container to a specific host IP address. Results in nginx running with port binding like `-p 192.168.1.2:80:80`.
- **Example Values:** `"192.168.1.2"`, `"10.0.0.5"`

### `networking.disable_ipv6`
- **Type:** Boolean
- **Description:** Disable IPv6 support in nginx.
- **Example Values:** `true`, `false`
- **Default:** `false`

### `networking.force_http`
- **Type:** Boolean
- **Description:** Force HTTP mode even when using HTTPS in the host URL.
- **Example Values:** `true`, `false`
- **Default:** `false`

---

## Security Section

Configuration options for security, networking, and Docker runtime settings.

### `security.custom_network`
- **Type:** String
- **Description:** Use a custom Docker network name instead of the default "vfunction" network.
- **Example Values:** `"my-custom-network"`, `"host"`, `"bridge"`
- **Default:** `"vfunction"`
- **Note:** Setting to `"host"` enables host networking mode (custom backend service ports are ignored in this mode).

### `security.custom_containers_user`
- **Type:** String
- **Description:** Run all Docker containers with a customized user ID and group ID in `uid:gid` format.
- **Example Values:** `"1000:1000"`, `"1001:1001"`
- **Default:** Each container runs with its originally defined user

### `security.custom_security_options`
- **Type:** String
- **Description:** Run all Docker containers with customized security options.
- **Example Values:** `"--security-opt no-new-privileges"`, `"--security-opt no-new-privileges --cap-drop=all"`
- **Default:** `"--security-opt no-new-privileges --cap-drop=all"`

### `security.custom_docker_binary_path`
- **Type:** String
- **Description:** Use a custom Docker binary path instead of the one in PATH.
- **Example Values:** `"/usr/local/bin/docker"`, `"/opt/docker/bin/docker"`
- **Default:** `"docker"` (from PATH)

### `security.use_rate_limiting`
- **Type:** Boolean
- **Description:** Enable rate limiting for incoming requests to the server.
- **Example Values:** `true`, `false`
- **Default:** `false`

### `security.requests_per_second`
- **Type:** Integer
- **Description:** Maximum number of requests per second when rate limiting is enabled.
- **Example Values:** `10`, `20`, `50`, `100`
- **Default:** `10`
- **Note:** Only applies when `security.use_rate_limiting` is set to `true`.

---

## Backup Section

Configuration options for MySQL database backups and restore operations.

### `backup.mysql.S3.bucket`
- **Type:** String
- **Description:** AWS S3 bucket name for MySQL database backups.
- **Example Values:** `"my-vfunction-db-backups"`, `"vfunction-prod-backups"`

### `backup.mysql.S3.key`
- **Type:** String
- **Description:** AWS access key ID for S3 database backups.
- **Example Values:** `"AKIAIOSFODNN7EXAMPLE"`

### `backup.mysql.S3.secret`
- **Type:** String
- **Description:** AWS secret access key for S3 database backups.
- **Example Values:** `"wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"`

### `backup.mysql.S3.region`
- **Type:** String
- **Description:** AWS region for S3 database backups.
- **Example Values:** `"us-east-1"`, `"us-west-2"`, `"eu-central-1"`
- **Default:** `"us-east-1"`

---

## Logging Section

Configuration options for log management and centralization.

### `logging.use_fluentd`
- **Type:** Boolean
- **Description:** Use Fluentd driver to fetch container logs and centralize them under one file system folder. When disabled, logs can be accessed using `docker logs` command for each container.
- **Example Values:** `true`, `false`
- **Default:** `true`

### `logging.syslog.server_host`
- **Type:** String
- **Description:** Syslog server hostname for remote logging. Requires `use_fluentd` to be `true` (or commented out).
- **Example Values:** `"syslog.example.com"`, `"logs.company.com"`

### `logging.syslog.server_port`
- **Type:** Integer
- **Description:** Syslog server port for remote logging.
- **Example Values:** `514`, `6514`
- **Default:** `514`

### `logging.coralogix.private_key`
- **Type:** String
- **Description:** Coralogix Send-Your-Data API key (`cxtp_...` format). When set, all logs are forwarded to Coralogix in addition to being stored locally. Each service (nginx, storage, mysql, monit, vfapi-*) appears as a separate Coralogix Subsystem automatically. Requires `use_fluentd` to be `true` (or commented out). Note: Coralogix takes priority over Grafana if both are configured.
- **Example Values:** `"cxtp_1SCrPac8Xm2FtfMdlp1dMy0iBeTujD"`

### `logging.coralogix.endpoint`
- **Type:** String
- **Description:** Coralogix regional ingress hostname (hostname only — no `https://` prefix). Omit for EU1 (default).
- **Example Values:**
  - EU1 (default): omit or leave blank
  - EU2: `"ingress.eu2.coralogix.com"`
  - US1: `"ingress.coralogix.us"`
  - US2: `"ingress.cx498.coralogix.com"`
  - AP1: `"ingress.coralogixsg.com"`
  - AP2: `"ingress.coralogix.in"`
- **Default:** `ingress.coralogix.com` (EU1)

### `logging.coralogix.app_name`
- **Type:** String
- **Description:** Application name identifying this vFunction installation in the Coralogix UI (shown as the Application field).
- **Example Values:** `"vfunction-prod"`, `"customer-hostname.com"`
- **Default:** `"vfunction"`

### `logging.grafana.loki_url`
- **Type:** String
- **Description:** Grafana Loki push endpoint URL. When set, all logs are forwarded to Grafana Loki in addition to being stored locally. Each service appears as a separate Loki stream (`subsystem` label) automatically. Requires `use_fluentd` to be `true` (or commented out). Note: Coralogix takes priority if both are configured.
- **Example Values:**
  - Grafana Cloud: `"https://logs-prod-006.grafana.net"`
  - Self-hosted: `"http://loki:3100"`

### `logging.grafana.loki_username`
- **Type:** String
- **Description:** Grafana Cloud Tenant/User ID for HTTP Basic authentication. Leave unset for self-hosted Loki without authentication.
- **Example Values:** `"123456"`

### `logging.grafana.loki_password`
- **Type:** String
- **Description:** Grafana Cloud API key or password for HTTP Basic authentication. Leave unset for self-hosted Loki without authentication.
- **Example Values:** `"glc_eyJvIjoiMTIzNDU2IiwibiI6..."`

### `logging.grafana.app_name`
- **Type:** String
- **Description:** Application name identifying this vFunction installation in Grafana (used as the `app` Loki label for filtering).
- **Example Values:** `"vfunction-prod"`, `"customer-hostname.com"`
- **Default:** `"vfunction"`

### `logging.opensearch.host`
- **Type:** String
- **Description:** OpenSearch endpoint hostname (hostname only — no `https://` prefix). When set, all logs are forwarded to OpenSearch in addition to being stored locally. Each service (nginx, storage, mysql, monit, vfapi-*) gets its own dedicated index (`{prefix}-{service}`). Requires `use_fluentd` to be `true` (or commented out). Note: Coralogix takes priority over OpenSearch if both are configured.
- **Example Values:**
  - AWS OpenSearch Service: `"search-domain.us-east-1.es.amazonaws.com"`
  - Self-hosted: `"opensearch.internal.example.com"`

### `logging.opensearch.port`
- **Type:** String
- **Description:** OpenSearch port.
- **Example Values:** `"443"`, `"9200"`
- **Default:** `"443"`

### `logging.opensearch.scheme`
- **Type:** String
- **Description:** Protocol to use when connecting to OpenSearch.
- **Example Values:** `"https"`, `"http"`
- **Default:** `"https"`

### `logging.opensearch.user`
- **Type:** String
- **Description:** Username for HTTP Basic authentication. Leave unset for anonymous access or when using IAM-based authentication (AWS OpenSearch Service).
- **Example Values:** `"admin"`

### `logging.opensearch.password`
- **Type:** String
- **Description:** Password for HTTP Basic authentication. Leave unset for anonymous access or when using IAM-based authentication.
- **Example Values:** `"MySecretPassword"`

### `logging.opensearch.index_prefix`
- **Type:** String
- **Description:** Index name prefix. Each service gets its own index: `{prefix}-{service}`. For example with the default prefix: `vfunction-nginx`, `vfunction-mysql`, `vfunction-vfapi`, `vfunction-storage`, `vfunction-parser`, `vfunction-monit`.
- **Example Values:** `"vfunction"`, `"vfunction-prod"`, `"customer-prod"`
- **Default:** `"vfunction"`

**Example (OpenSearch enabled — AWS OpenSearch Service):**
```yaml
logging:
  opensearch:
    host: search-domain.us-east-1.es.amazonaws.com
    index_prefix: vfunction
```

**Example (OpenSearch enabled — self-hosted with basic auth):**
```yaml
logging:
  opensearch:
    host: opensearch.internal.example.com
    port: "9200"
    scheme: http
    user: admin
    password: MySecretPassword
    index_prefix: vfunction-prod
```

### `logging.datadog.api_key`
- **Type:** String
- **Description:** Datadog API key. When set, all logs are forwarded to Datadog in addition to being stored locally. Each service (nginx, storage, mysql, monit, vfapi-*) appears as a separate `service` facet in Datadog automatically. Requires `use_fluentd` to be `true` (or commented out). Note: Coralogix takes priority over Datadog if both are configured.
- **Example Values:** `"ab1234567890abcdef1234567890abcd"`
- **Where to find it:** Datadog Organization Settings → API Keys

### `logging.datadog.site`
- **Type:** String
- **Description:** Datadog intake site hostname. Use the hostname matching your Datadog account region.
- **Example Values:**
  - US1 (default): omit or `"datadoghq.com"`
  - US3: `"us3.datadoghq.com"`
  - US5: `"us5.datadoghq.com"`
  - EU1: `"datadoghq.eu"`
  - AP1: `"ap1.datadoghq.com"`
  - US1-FED: `"ddog-gov.com"`
- **Default:** `datadoghq.com`

### `logging.datadog.service`
- **Type:** String
- **Description:** Application name identifying this vFunction installation in Datadog (used as the `app` tag). Typically set to the customer hostname or environment name.
- **Example Values:** `"vfunction-prod"`, `"customer-hostname.com"`
- **Default:** `"vfunction"`

**Example (Datadog enabled — US1):**
```yaml
logging:
  datadog:
    api_key: ab1234567890abcdef1234567890abcd
    service: customer-hostname.com
```

**Example (Datadog enabled — EU1):**
```yaml
logging:
  datadog:
    api_key: ab1234567890abcdef1234567890abcd
    site: datadoghq.eu
    service: vfunction-prod
```

---

## Monitoring Section

Configuration options for container monitoring and labeling.

### `monitoring.use_monit`
- **Type:** Boolean
- **Description:** Use Monit container to health check and revive containers when needed. When disabled and containers go down (after reboot or Docker daemon restart), run `upgrade.sh` to revive the system.
- **Example Values:** `true`, `false`
- **Default:** `true`
- **Note:** Not available for Podman installations.

### `monitoring.custom_labels`
- **Type:** Array of Strings
- **Description:** Attach custom labels to all containers in `key=value` format.
- **Example:**
```yaml
monitoring:
  custom_labels:
    - environment=production
    - team=infrastructure
    - version=1.0
```

---

## Backend Section

Configuration options for customizing backend service ports.

### `backend.custom_vfapi_organizations_service_port`
- **Type:** Integer
- **Description:** Custom port for the vFAPI Organizations service.
- **Example Values:** `8081`, `9001`
- **Note:** Not applicable when using host network mode.

### `backend.custom_vfapi_measurements_service_port`
- **Type:** Integer
- **Description:** Custom port for the vFAPI Measurements service.
- **Example Values:** `8082`, `9002`
- **Note:** Not applicable when using host network mode.

### `backend.custom_vfapi_users_service_port`
- **Type:** Integer
- **Description:** Custom port for the vFAPI Users service.
- **Example Values:** `8083`, `9003`
- **Note:** Not applicable when using host network mode.

### `backend.custom_vfapi_idp_service_port`
- **Type:** Integer
- **Description:** Custom port for the vFAPI IDP (Identity Provider) service.
- **Example Values:** `8084`, `9004`
- **Note:** Not applicable when using host network mode.

### `backend.custom_vfapi_parser_service_port`
- **Type:** Integer
- **Description:** Custom port for the vFAPI Parser service.
- **Example Values:** `8085`, `9005`
- **Note:** Not applicable when using host network mode.

### `backend.custom_mysql_service_port`
- **Type:** Integer
- **Description:** Custom port for the MySQL database service.
- **Example Values:** `3307`, `3308`
- **Default:** `3306`
- **Note:** Not applicable when using host network mode.

### `backend.custom_otlp_service_port`
- **Type:** Integer
- **Description:** Custom port for the OpenTelemetry (OTLP) service.
- **Example Values:** `4317`, `4318`
- **Note:** Not applicable when using host network mode.

### `backend.custom_dm_service_port`
- **Type:** Integer
- **Description:** Custom port for the DM (Data Management) service.
- **Example Values:** `8086`, `9006`
- **Note:** Not applicable when using host network mode.

---

## Complete Example Configuration

Below is a complete example showing all available configuration options:

```yaml
server:
  host: https://vfunction.example.com
  org_name: MyCompany
  admin:
    email: admin@example.com
    name: John Doe
    password: SecurePass123!
  authentication:
    authority: https://auth.example.com
    client_id: vfunction-client
    client_secret: your-client-secret
    jwks_url: https://auth.example.com/.well-known/jwks.json
    issuer: https://auth.example.com
  tls:
    use_letsencrypt: true

storage:
  database: /data/mysql
  measurements: /data/measurements
  dm: /data/dm
  use_storage_service: false

measurements:
  S3:
    bucket: my-vfunction-measurements
    key: AKIAIOSFODNN7EXAMPLE
    secret: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
    region: us-east-1

distributed:
  otlp:
    max_folder_size_in_mb: "200"

networking:
  bind_nginx_host_ip: 192.168.1.2
  disable_ipv6: false
  force_http: false

security:
  custom_network: vfunction
  custom_containers_user: 1000:1000
  custom_security_options: "--security-opt no-new-privileges --cap-drop=all"
  custom_docker_binary_path: /usr/bin/docker
  use_rate_limiting: true
  requests_per_second: 10

backup:
  mysql:
    S3:
      bucket: my-vfunction-db-backups
      key: AKIAIOSFODNN7EXAMPLE
      secret: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
      region: us-east-1

logging:
  use_fluentd: true
  syslog:
    server_host: syslog.example.com
    server_port: 514
  coralogix:
    private_key: cxtp_1SCrPac8Xm2FtfMdlp1dMy0iBeTujD
    endpoint: ingress.eu2.coralogix.com
    app_name: vfunction-prod
  # grafana:                                        # Use grafana instead of coralogix (mutually exclusive)
  #   loki_url: https://logs-prod-006.grafana.net
  #   loki_username: "123456"
  #   loki_password: glc_eyJvIjoiMTIzNDU2...
  #   app_name: vfunction-prod
  # datadog:                                        # Use datadog instead of coralogix (mutually exclusive)
  #   api_key: ab1234567890abcdef1234567890abcd
  #   site: datadoghq.com
  #   service: vfunction-prod

monitoring:
  use_monit: true
  custom_labels:
    - environment=production
    - team=infrastructure
    - version=1.0

backend:
  custom_vfapi_organizations_service_port: 8081
  custom_vfapi_measurements_service_port: 8082
  custom_vfapi_users_service_port: 8083
  custom_vfapi_idp_service_port: 8084
  custom_vfapi_parser_service_port: 8085
  custom_mysql_service_port: 3307
  custom_otlp_service_port: 4317
  custom_dm_service_port: 8086

```

---

## Minimal Required Configuration

The minimal configuration required for installation includes only the mandatory fields:

```yaml
server:
  host: https://vfunction.example.com
  org_name: MyCompany
  admin:
    email: admin@example.com
    name: John Doe
    password: SecurePass123!
```

All other options are optional and will use default values if not specified.

---

## Configuration File Location

The configuration file is `/etc/sysconfig/vfunction/installation/server-installation.yaml` for the package with
sudo, and `vfunction/etc/sysconfig/vfunction/installation/server-installation.yaml` under the folder where you
extracted the sudo-less package.

---

## Important Notes

1. **Boolean Values**: In YAML, use `true` or `false` (lowercase, no quotes).

2. **String Values**: Can be specified with or without quotes. Quotes are recommended for values containing special characters.

3. **Comments**: Lines starting with `#` are comments and are ignored by the parser.

4. **Optional Fields**: Fields prefixed with `#` in the template are commented out and use default values.

5. **Validation**: The installation scripts validate required fields and format constraints before proceeding with installation.

6. **Updates**: To apply configuration changes after initial installation, run the `upgrade.sh` script.

7. **HTTPS Requirements**: When using HTTPS without Let's Encrypt, you must provide SSL certificate files at (under `/` for the package with sudo, under the extracted `vfunction/` folder for the sudo-less package):
   - `etc/sysconfig/vfunction/nginx/certs/server.key` (private key)
   - `etc/sysconfig/vfunction/nginx/certs/server.crt` (certificate)

8. **Storage Backend Priority**: The storage backend is determined in the following order:
   - If `measurements.S3` credentials (bucket, key, secret) are provided → AWS
   - If `storage.use_storage_service: true` → SFTP
   - Otherwise → LOCAL

9. **Network Mode**: When using `security.custom_network: host`, custom backend service ports are ignored.

11. **Image Signature Check**: `install.sh` and `upgrade.sh` check the vFunction signature of every image with the
    public key of the package (`utils/vfunction-cosign.pub`): online packages before they pull the image (then they run
    exactly the verified digest), offline packages before they load the image from `images/`. A failed check stops the
    installation / upgrade. `--skip-image-verification` skips the check - not recommended, use it only once you know
    why the check failed. To verify the images yourself, see "Verify the images" in the release notes, and the [installation guide](server-linux-host.md#3-verify-the-package-recommended).

