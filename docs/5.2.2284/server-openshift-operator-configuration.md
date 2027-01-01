# OpenShift Operator Installation Configuration Reference

_For vFunction 5.2.2284. Last updated 2027-01-01._

This document provides a comprehensive reference for all configuration options available in the `installation.yaml` file used for vFunction Server OpenShift Operator installation.

## Configuration Options Tree

**🖥️ [Server](#server-section)**
- [`server.host`](#serverhost)
- [`server.org_name`](#serverorg_name)
- [`server.admin.email`](#serveradminemail)
- [`server.admin.name`](#serveradminname)
- [`server.admin.password`](#serveradminpassword)
- [`server.upgrade`](#serverupgrade)
- [`server.offline`](#serveroffline)
- [`server.custom_docker_registry`](#servercustom_docker_registry)
- [`server.custom_image_pull_secret`](#servercustom_image_pull_secret)

**🔐 [Authentication](#authentication-section)**
- [`server.authentication.authority`](#serverauthenticationauthority)
- [`server.authentication.client_id`](#serverauthenticationclient_id)
- [`server.authentication.client_secret`](#serverauthenticationclient_secret)
- [`server.authentication.jwks_url`](#serverauthenticationjwks_url)
- [`server.authentication.issuer`](#serverauthenticationissuer)
- [`server.authentication.ca_root_crt`](#serverauthenticationca_root_crt)

**🔒 [TLS](#tls-section)**
- [`server.tls.use_letsencrypt`](#servertlsuse_letsencrypt)
- [`server.tls.crt`](#servertlscrt)
- [`server.tls.key`](#servertlskey)

**📊 [Measurements](#measurements-section)**
- [`server.measurements.min_number_of_services`](#servermeasurementsmin_number_of_services)
- [`server.measurements.max_number_of_services`](#servermeasurementsmax_number_of_services)
- [`server.measurements.max_pod_memory_capacity`](#servermeasurementsmax_pod_memory_capacity)
- [`server.measurements.max_pod_cpu_capacity`](#servermeasurementsmax_pod_cpu_capacity)
- [`server.measurements.pod_ephemeral_storage`](#servermeasurementspod_ephemeral_storage)
- [`server.measurements.quality_of_service_class`](#servermeasurementsquality_of_service_class)
- [`server.measurements.S3.bucket`](#servermeasurementss3bucket)
- [`server.measurements.S3.key`](#servermeasurementss3key)
- [`server.measurements.S3.secret`](#servermeasurementss3secret)
- [`server.measurements.S3.region`](#servermeasurementss3region)

**🗄️ [MySQL](#mysql-section)**
- [`server.mysql.max_pod_memory_capacity`](#servermysqlmax_pod_memory_capacity)
- [`server.mysql.max_pod_cpu_capacity`](#servermysqlmax_pod_cpu_capacity)
- [`server.mysql.pod_ephemeral_storage`](#servermysqlpod_ephemeral_storage)
- [`server.mysql.quality_of_service_class`](#servermysqlquality_of_service_class)

**💾 [Storage](#storage-section)**
- [`server.storage.storage_class`](#serverstoragestorage_class)
- [`server.storage.mysql_persistent_volume`](#serverstoragemysql_persistent_volume)
- [`server.storage.mysql_persistent_volume_claim`](#serverstoragemysql_persistent_volume_claim)
- [`server.storage.mysql_persistent_volume_claim_access_mode`](#serverstoragemysql_persistent_volume_claim_access_mode)
- [`server.storage.storage_persistent_volume`](#serverstoragestorage_persistent_volume)
- [`server.storage.storage_persistent_volume_claim`](#serverstoragestorage_persistent_volume_claim)
- [`server.storage.storage_persistent_volume_claim_access_mode`](#serverstoragestorage_persistent_volume_claim_access_mode)
- [`server.storage.lets_encrypt_persistent_volume`](#serverstoragelets_encrypt_persistent_volume)
- [`server.storage.lets_encrypt_persistent_volume_claim`](#serverstoragelets_encrypt_persistent_volume_claim)
- [`server.storage.lets_encrypt_persistent_volume_claim_access_mode`](#serverstoragelets_encrypt_persistent_volume_claim_access_mode)
- [`server.storage.logs_persistent_volume`](#serverstoragelogs_persistent_volume)
- [`server.storage.logs_persistent_volume_claim`](#serverstoragelogs_persistent_volume_claim)
- [`server.storage.logs_pvc_access_mode`](#serverstoragelogs_pvc_access_mode)

**📋 [Logging](#logging-section)**
- [`server.logging.use_fluentd`](#serverlogginguse_fluentd)
- [`server.logging.coralogix.private_key`](#serverloggingcoralogixprivate_key)
- [`server.logging.coralogix.endpoint`](#serverloggingcoralogixendpoint)
- [`server.logging.coralogix.app_name`](#serverloggingcoralogixapp_name)
- [`server.logging.grafana.loki_url`](#serverlogginggrafanaloki_url)
- [`server.logging.grafana.loki_username`](#serverlogginggrafanaloki_username)
- [`server.logging.grafana.loki_password`](#serverlogginggrafanaloki_password)
- [`server.logging.grafana.app_name`](#serverlogginggrafanaapp_name)
- [`server.logging.opensearch.host`](#serverloggingopensearchhost)
- [`server.logging.opensearch.port`](#serverloggingopensearchport)
- [`server.logging.opensearch.scheme`](#serverloggingopensearchscheme)
- [`server.logging.opensearch.user`](#serverloggingopensearchuser)
- [`server.logging.opensearch.password`](#serverloggingopensearchpassword)
- [`server.logging.opensearch.index_prefix`](#serverloggingopensearchindex_prefix)
- [`server.logging.datadog.api_key`](#serverloggingdatadogapi_key)
- [`server.logging.datadog.site`](#serverloggingdatadogsite)
- [`server.logging.datadog.service`](#serverloggingdatadogservice)

**🔄 [Distributed](#distributed-section)**
- [`server.distributed.otlp.min_number_of_services`](#serverdistributedotlpmin_number_of_services)
- [`server.distributed.otlp.max_number_of_services`](#serverdistributedotlpmax_number_of_services)
- [`server.distributed.otlp.max_pod_memory_capacity`](#serverdistributedotlpmax_pod_memory_capacity)
- [`server.distributed.otlp.max_pod_cpu_capacity`](#serverdistributedotlpmax_pod_cpu_capacity)
- [`server.distributed.otlp.pod_ephemeral_storage`](#serverdistributedotlppod_ephemeral_storage)
- [`server.distributed.otlp.max_folder_size_in_mb`](#serverdistributedotlpmax_folder_size_in_mb)
- [`server.distributed.otlp.quality_of_service_class`](#serverdistributedotlpquality_of_service_class)
- [`server.distributed.dm.min_number_of_services`](#serverdistributeddmmin_number_of_services)
- [`server.distributed.dm.max_number_of_services`](#serverdistributeddmmax_number_of_services)
- [`server.distributed.dm.max_pod_memory_capacity`](#serverdistributeddmmax_pod_memory_capacity)
- [`server.distributed.dm.max_pod_cpu_capacity`](#serverdistributeddmmax_pod_cpu_capacity)
- [`server.distributed.dm.pod_ephemeral_storage`](#serverdistributeddmpod_ephemeral_storage)
- [`server.distributed.dm.quality_of_service_class`](#serverdistributeddmquality_of_service_class)

**💿 [Backup](#backup-section)**
- [`server.backup.mysql.S3.bucket`](#serverbackupmysqls3bucket)
- [`server.backup.mysql.S3.key`](#serverbackupmysqls3key)
- [`server.backup.mysql.S3.secret`](#serverbackupmysqls3secret)
- [`server.backup.mysql.S3.region`](#serverbackupmysqls3region)

**🌐 [Nginx](#nginx-section)**
- [`server.nginx.force_http`](#servernginxforce_http)
- [`server.nginx.ipv6_disabled`](#servernginxipv6_disabled)
- [`server.nginx.service_type`](#servernginxservice_type)

**🚪 [Route](#route-section)**
- [`server.route.use_route`](#serverrouteuse_route)
- [`server.route.tls_termination`](#serverroutetls_termination)
- [`server.route.use_tls_certificate`](#serverrouteuse_tls_certificate)

**🎯 [Affinity](#affinity-section)**
- [`server.affinity.node_affinity`](#serveraffinitynode_affinity)
- [`server.affinity.node_selectors`](#serveraffinitynode_selectors)
- [`server.affinity.additional_labels`](#serveraffinityadditional_labels)
- [`server.affinity.additional_annotations`](#serveraffinityadditional_annotations)

**⚙️ [Resources](#resources-section)**
- [`server.resources.set_pod_resources`](#serverresourcesset_pod_resources)
- [`server.resources.default_pod_ephemeral_storage`](#serverresourcesdefault_pod_ephemeral_storage)
- [`server.resources.default_pod_memory_capacity`](#serverresourcesdefault_pod_memory_capacity)
- [`server.resources.default_pod_cpu_capacity`](#serverresourcesdefault_pod_cpu_capacity)
- [`server.resources.set_pod_ephemeral_storage_resource`](#serverresourcesset_pod_ephemeral_storage_resource)
- [`server.resources.set_pod_memory_capacity_resource`](#serverresourcesset_pod_memory_capacity_resource)
- [`server.resources.set_pod_cpu_capacity_resource`](#serverresourcesset_pod_cpu_capacity_resource)
- [`server.resources.quality_of_service_class`](#serverresourcesquality_of_service_class)

**🔐 [Security](#security-section)**
- [`server.security.image_pull_policy`](#serversecurityimage_pull_policy)
- [`server.security.force_hashed_images`](#serversecurityforce_hashed_images)
- [`server.security.use_network_policies`](#serversecurityuse_network_policies)
- [`server.security.existing_secret`](#serversecurityexisting_secret)
- [`server.security.rotatable_secret`](#serversecurityrotatable_secret)
- [`server.security.use_reloader`](#serversecurityuse_reloader)
- [`server.security.proxy.http_proxy`](#serversecurityproxyhttp_proxy)
- [`server.security.proxy.https_proxy`](#serversecurityproxyhttps_proxy)
- [`server.security.proxy.additional_no_proxy`](#serversecurityproxyadditional_no_proxy)
- [`server.security.use_rate_limiting`](#serversecurityuse_rate_limiting)
- [`server.security.requests_per_second`](#serversecurityrequests_per_second)

## Table of Contents
- [Server Section](#server-section)
- [Authentication Section](#authentication-section)
- [TLS Section](#tls-section)
- [Measurements Section](#measurements-section)
- [MySQL Section](#mysql-section)
- [Storage Section](#storage-section)
- [Logging Section](#logging-section)
- [Distributed Section](#distributed-section)
- [Backup Section](#backup-section)
- [Nginx Section](#nginx-section)
- [Route Section](#route-section)
- [Affinity Section](#affinity-section)
- [Resources Section](#resources-section)
- [Security Section](#security-section)

---

## Server Section

Core server configuration options.

### `server.host`
- **Type:** String (Required)
- **Description:** The host URL where the vFunction server will be accessible via OpenShift route. Must start with `http://` or `https://`.
- **Example Values:** 
  - `"http://vfunction.mydomain.com"`
  - `"https://vfunction.mydomain.com"`
  - `"http://vfunction.mydomain.com:8080"`
- **Validation:** Must match pattern `^http[s]?://.*`
- **Note:** The hostname will be used to create the OpenShift route.

### `server.org_name`
- **Type:** String (Required)
- **Description:** The organization name for the vFunction installation.
- **Example Values:** `"MyCompany"`, `"Acme Corp"`

### `server.admin.email`
- **Type:** String (Required)
- **Description:** Administrator email address.
- **Example Values:** `"admin@example.com"`, `"john.doe@company.com"`
- **Validation:** Pattern `^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,6}$`

### `server.admin.name`
- **Type:** String (Required)
- **Description:** Administrator display name.
- **Example Values:** `"Admin"`, `"John Doe"`

### `server.admin.password`
- **Type:** String (Required, unless `server.security.existing_secret` is set - then the password is `ADMIN_PASSWORD` in that Secret and this key can be omitted)
- **Description:** Administrator password.
- **Example Values:** `"Password1!"`, `"SecureP@ss123"`
- **Validation:**
  - Minimum 8 characters
  - Must contain lowercase letter(s)
  - Must contain uppercase letter(s)
  - Must contain number(s)
  - Must contain special character(s) from: `!@#$%^&`
  - Must not contain: `"'~*()-_+=<>{}?,./\`

### `server.upgrade`
- **Type:** String
- **Description:** Automatic upgrade of the **vFunction server** (the operand - the server components that the operator runs). It doesn't upgrade the **operator** itself: the operator is upgraded by `upgrade.sh` (script installation) or by OperatorHub / OLM (the InstallPlan of the Subscription).
- **Values:**
  - `"WithOperator"` (the value in the `installation.yaml` template): the server runs the server version of the
    operator - it is upgraded when the operator is upgraded, and only then (no check of published versions, no access
    to the internet needed). A new installation gets the server version of the package. From OperatorHub with the
    update approval `Manual`, approving the operator upgrade upgrades the server too.
  - `"Never"` (also when the key is empty or missing): the operator doesn't look for newer server versions.
  - `"Always"`: every few minutes, the operator checks for the newest published server version and upgrades the server to it. Needs access to the internet.
  - `"Daily"`: the same check, once a day between 3:00 and 4:00 (the time zone of the operator pod, usually UTC).
  - `"Maintenance"`: stops the server - the operator deletes the server Deployments; the data (PVCs, Secrets) is kept. Any other value starts the server again.
- **Default:** `"WithOperator"` in the `installation.yaml` template; `"Never"` when the key is empty or missing (e.g. in a VfunctionServer resource without it)
- **Recommendation:**
  - Script installation (`install.sh` / `upgrade.sh`): `"WithOperator"` - the operator is upgraded only when you run
    `upgrade.sh`, and the server with it.
  - OperatorHub with the update approval `Manual`: `"WithOperator"` - approving the operator update upgrades the
    operator and the server.
  - OperatorHub with the update approval `Automatic`: `"Never"`, so an automatic operator upgrade never changes the
    server unexpectedly. When you are ready to upgrade the server too, set `"Always"` (upgraded within minutes), and
    back to `"Never"` once it is upgraded - or set `"Daily"` to upgrade the server in the next night. Both need access
    to the internet.
- **The server version:**
  - A new installation gets the newest published server version (with access to the internet and `offline: "No"`), otherwise - and always with `"WithOperator"` - the server version of the operator.
  - After an **operator** upgrade with `upgrade.sh`: when the server version of the new operator is newer than the running one, the operator upgrades the server to it.
  - After an **operator** upgrade by OperatorHub / OLM: the server version doesn't change with `"Never"` - with `"WithOperator"` (or `offline: "Yes"`), the server is upgraded to the server version of the new operator; `"Always"` / `"Daily"` upgrade it to the newest published version, independently of the operator.

### `server.offline`
- **Type:** String
- **Description:** Enable offline installation mode (air-gapped environments).
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"Yes"`
- **Note:** OpenShift installations typically run in air-gapped mode. When set to `"Yes"`, you must configure `custom_docker_registry` and/or `custom_image_pull_secret`.

### `server.custom_docker_registry`
- **Type:** String
- **Description:** Custom Docker registry URL for pulling images (for offline/air-gapped installations).
- **Example Values:** `"registry.company.com:5000"`, `"quay.io/myorg"`
- **Default:** Empty (uses default registry)
- **Note:** For OpenShift internal registry, use format: `image-registry.openshift-image-registry.svc:5000/vfunction`

### `server.custom_image_pull_secret`
- **Type:** String
- **Description:** Kubernetes/OpenShift secret name for authenticating with custom Docker registry.
  Leave empty when the registry needs no authentication (`offline/init.sh -r registry.example.com/vfunction -s none`).
- **Example Values:** `"regcred"`, `"pull-secret"`
- **Default:** Empty
- **Note:** The secret must exist in the target namespace before installation.

---

## Authentication Section

External authentication and SSO configuration.

### `server.authentication.authority`
- **Type:** String
- **Description:** OAuth/OIDC authority URL for external authentication.
- **Example Values:** `"https://auth.example.com"`, `"https://login.microsoftonline.com/tenant-id"`

### `server.authentication.client_id`
- **Type:** String
- **Description:** OAuth/OIDC client ID for external authentication.
- **Example Values:** `"vfunction-client"`, `"a1b2c3d4-e5f6-7890"`

### `server.authentication.client_secret`
- **Type:** String
- **Description:** OAuth/OIDC client secret for external authentication.
- **Example Values:** `"your-client-secret"`

### `server.authentication.jwks_url`
- **Type:** String
- **Description:** JSON Web Key Set (JWKS) URL for token validation.
- **Example Values:** `"https://auth.example.com/.well-known/jwks.json"`

### `server.authentication.issuer`
- **Type:** String
- **Description:** JWT token issuer for validation.
- **Example Values:** `"https://auth.example.com"`, `"https://accounts.google.com"`

### `server.authentication.ca_root_crt`
- **Type:** String (Multi-line)
- **Description:** CA root certificate for validating external authentication provider's SSL certificate.
- **Example:**
```yaml
server:
  authentication:
    ca_root_crt: |
      -----BEGIN CERTIFICATE-----
      MIIDXTCCAkWgAwIBAgIJAKL0UG+mRKSzMA0GCSqGSIb3DQEBCwUA...
      -----END CERTIFICATE-----
```

---

## TLS Section

TLS/SSL certificate configuration.

### `server.authentication.ca_root_existing_secret`
- **Type:** String
- **Description:** Name of an existing Secret, in the installation namespace, with key `ca-root-crt` (PEM). Use it instead of `server.authentication.ca_root_crt`, for example with External Secrets Operator.
- **Default:** `""` (use `ca_root_crt`)
- **Note:** The installation script checks that the Secret exists and contains `ca-root-crt`. To restart the pods automatically when it changes, use `server.security.use_reloader`.

### `server.tls.use_letsencrypt`
- **Type:** String
- **Description:** Enable automatic SSL certificate generation using Let's Encrypt.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Note:** Not commonly used in OpenShift; typically rely on route certificates or custom certificates.

### `server.tls.existing_secret`
- **Type:** String
- **Description:** Name of an existing `kubernetes.io/tls` Secret, in the installation namespace, with `tls.crt` and `tls.key`. For example, one created by cert-manager or External Secrets Operator. Use it instead of `server.tls.crt` / `server.tls.key`.
- **Default:** `""` (use `crt` / `key`)
- **When set:** nginx, the Ingress (`use_tls_certificate`) and, on OpenShift, the Route take the certificate from this Secret. The certificate is never copied into the configuration file or the VfunctionServer resource. The installation script checks that the Secret exists and contains both keys.
- **Note:** Certificates renew. Use `server.security.use_reloader` so the pods restart when the Secret changes. On OpenShift, the operator also updates the Route with the new certificate.

### `server.tls.crt`
- **Type:** String (Multi-line)
- **Description:** TLS certificate for HTTPS connections.
- **Example:**
```yaml
server:
  tls:
    crt: |
      -----BEGIN CERTIFICATE-----
      MIIDXTCCAkWgAwIBAgIJAKL0UG+mRKSzMA0GCSqGSIb3DQEBCwUA...
      -----END CERTIFICATE-----
```

### `server.tls.key`
- **Type:** String (Multi-line)
- **Description:** TLS private key for HTTPS connections.
- **Example:**
```yaml
server:
  tls:
    key: |
      -----BEGIN PRIVATE KEY-----
      MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQC...
      -----END PRIVATE KEY-----
```

---

## Measurements Section

Configuration for the measurements service pods and resources.

### `server.measurements.min_number_of_services`
- **Type:** String
- **Description:** Minimum number of measurements service replicas (for horizontal pod autoscaling).
- **Example Values:** `"1"`, `"2"`, `"3"`
- **Default:** `"2"`

### `server.measurements.max_number_of_services`
- **Type:** String
- **Description:** Maximum number of measurements service replicas (for horizontal pod autoscaling).
- **Example Values:** `"5"`, `"10"`, `"20"`
- **Default:** `"10"`

### `server.measurements.max_pod_memory_capacity`
- **Type:** String
- **Description:** Maximum memory limit per measurements pod.
- **Example Values:** `"8G"`, `"16G"`, `"32G"`
- **Default:** `"16G"`

### `server.measurements.max_pod_cpu_capacity`
- **Type:** String
- **Description:** Maximum CPU limit per measurements pod.
- **Example Values:** `"1"`, `"2"`, `"4"`
- **Default:** `"1"`

### `server.measurements.pod_ephemeral_storage`
- **Type:** String
- **Description:** Ephemeral storage limit per measurements pod.
- **Example Values:** `"1G"`, `"2500M"`, `"5G"`
- **Default:** `"2500M"`

### `server.measurements.quality_of_service_class`
- **Type:** String
- **Description:** Kubernetes Quality of Service (QoS) class for measurements pods. Controls how resource requests and limits are configured.
- **Example Values:** `"Guaranteed"`, `"Burstable"`, `"BestEffort"`
- **Default:** `"Burstable"`
- **Options:**
  - **`Guaranteed`** - CPU/memory requests equal limits (predictable, highest priority)
  - **`Burstable`** - CPU/memory requests are lower than limits (flexible resource usage)
  - **`BestEffort`** - No CPU/memory requests or limits set (lowest priority, first to be evicted)

### `server.measurements.S3.bucket`
- **Type:** String
- **Description:** AWS S3 bucket name for storing measurements data externally.
- **Example Values:** `"my-vfunction-measurements"`, `"vfunction-prod-data"`

### `server.measurements.S3.key`
- **Type:** String
- **Description:** AWS access key ID for S3 measurements storage.
- **Example Values:** `"AKIAIOSFODNN7EXAMPLE"`

### `server.measurements.S3.secret`
- **Type:** String
- **Description:** AWS secret access key for S3 measurements storage.
- **Example Values:** `"wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"`

### `server.measurements.S3.region`
- **Type:** String
- **Description:** AWS region for S3 measurements bucket.
- **Example Values:** `"us-east-1"`, `"us-west-2"`, `"eu-west-1"`

---

## MySQL Section

Database configuration.

### `server.mysql.max_pod_memory_capacity`
- **Type:** String
- **Description:** Maximum memory limit for MySQL pod (if using embedded MySQL).
- **Example Values:** `"2G"`, `"4G"`, `"8G"`
- **Default:** `"4G"`

### `server.mysql.max_pod_cpu_capacity`
- **Type:** String
- **Description:** Maximum CPU limit for MySQL pod (if using embedded MySQL).
- **Example Values:** `"1"`, `"2"`, `"4"`
- **Default:** `"1"`

### `server.mysql.pod_ephemeral_storage`
- **Type:** String
- **Description:** Ephemeral storage limit for MySQL pod.
- **Example Values:** `"500M"`, `"1G"`, `"2G"`
- **Default:** `"1G"`

### `server.mysql.quality_of_service_class`
- **Type:** String
- **Description:** Kubernetes Quality of Service (QoS) class for MySQL pods. Controls how resource requests and limits are configured.
- **Example Values:** `"Guaranteed"`, `"Burstable"`, `"BestEffort"`
- **Default:** `"Burstable"`
- **Options:**
  - **`Guaranteed`** - CPU/memory requests equal limits (predictable, highest priority)
  - **`Burstable`** - CPU/memory requests are lower than limits (flexible resource usage)
  - **`BestEffort`** - No CPU/memory requests or limits set (lowest priority, first to be evicted)

---

## Storage Section

Persistent storage configuration for stateful components.

### `server.storage.storage_class`
- **Type:** String
- **Description:** OpenShift StorageClass name to use for persistent volumes.
- **Example Values:** `"gp2"`, `"ocs-storagecluster-cephfs"`, `"thin"`
- **Default:** Cluster default StorageClass

### `server.storage.mysql_persistent_volume`
- **Type:** String
- **Description:** Name of pre-created PersistentVolume for MySQL data (if using static provisioning).
- **Example Values:** `"vfunction-mysql-pv"`

### `server.storage.mysql_persistent_volume_claim`
- **Type:** String
- **Description:** Name of pre-created PersistentVolumeClaim for MySQL data.
- **Example Values:** `"vfunction-mysql-pvc"`

### `server.storage.mysql_persistent_volume_claim_access_mode`
- **Type:** String
- **Description:** Access mode for MySQL PVC.
- **Example Values:** `"ReadWriteOnce"`, `"ReadWriteMany"`
- **Default:** `"ReadWriteOnce"`

### `server.storage.storage_persistent_volume`
- **Type:** String
- **Description:** Name of pre-created PersistentVolume for measurements/application data.
- **Example Values:** `"vfunction-storage-pv"`

### `server.storage.storage_persistent_volume_claim`
- **Type:** String
- **Description:** Name of pre-created PersistentVolumeClaim for measurements/application data.
- **Example Values:** `"vfunction-storage-pvc"`

### `server.storage.storage_persistent_volume_claim_access_mode`
- **Type:** String
- **Description:** Access mode for storage PVC.
- **Example Values:** `"ReadWriteOnce"`, `"ReadWriteMany"`
- **Default:** `"ReadWriteOnce"`

### `server.storage.lets_encrypt_persistent_volume`
- **Type:** String
- **Description:** Name of pre-created PersistentVolume for Let's Encrypt certificates.
- **Example Values:** `"vfunction-letsencrypt-pv"`

### `server.storage.lets_encrypt_persistent_volume_claim`
- **Type:** String
- **Description:** Name of pre-created PersistentVolumeClaim for Let's Encrypt certificates.
- **Example Values:** `"vfunction-letsencrypt-pvc"`

### `server.storage.lets_encrypt_persistent_volume_claim_access_mode`
- **Type:** String
- **Description:** Access mode for Let's Encrypt PVC.
- **Example Values:** `"ReadWriteOnce"`, `"ReadWriteMany"`
- **Default:** `"ReadWriteOnce"`

### `server.storage.logs_persistent_volume`
- **Type:** String
- **Description:** Name of pre-created PersistentVolume for logs storage (used when fluentd logging is enabled).
- **Example Values:** `"vfunction-logs-pv"`
- **Note:** Only relevant when `logging.use_fluentd` is set to `"Yes"`.

### `server.storage.logs_persistent_volume_claim`
- **Type:** String
- **Description:** Name of pre-created PersistentVolumeClaim for logs storage.
- **Example Values:** `"vfunction-logs-pvc"`
- **Note:** Only relevant when `logging.use_fluentd` is set to `"Yes"`.

### `server.storage.logs_pvc_access_mode`
- **Type:** String
- **Description:** Access mode for logs PVC.
- **Example Values:** `"ReadWriteOnce"`, `"ReadWriteMany"`
- **Default:** `"ReadWriteOnce"`
- **Note:** Only relevant when `logging.use_fluentd` is set to `"Yes"`.

---

## Logging Section

Centralized logging configuration using Fluentd for OpenShift deployments.

### `server.logging.use_fluentd`
- **Type:** String
- **Description:** Enable centralized fluentd-based log collection for all pods. When enabled, a fluentd aggregator pod is deployed and all service pods get fluentd forwarder sidecar containers that capture stdout/stderr logs. Logs are aggregated and stored persistently on the logs PVC configured in the storage section.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Example:**
```yaml
server:
  logging:
    use_fluentd: "Yes"
```

**Architecture:**
- **Fluentd Aggregator:** Single pod that receives logs from all service sidecars
- **Fluentd Forwarder:** Lightweight sidecar container injected into each service pod
- **Log Flow:** Pod stdout/stderr → Forwarder sidecar → Aggregator → Persistent storage

**Storage Requirements:**
- **PVC Size:** Configured via `server.storage.logs_persistent_volume` (default: 50Gi)
- **Access Mode:** Configured via `server.storage.logs_pvc_access_mode` (default: ReadWriteOnce)
- **Storage Class:** Uses `server.storage.storage_class` if specified

**Resource Allocation:**
- **Aggregator Pod:** Resources are controlled by the global `server.resources.*` settings:
  - CPU Limit: `server.resources.default_pod_cpu_capacity` (default: `1`)
  - Memory Limit: `server.resources.default_pod_memory_capacity` (default: `1Gi`)
  - Ephemeral Storage Limit: `server.resources.default_pod_ephemeral_storage` (default: `1Gi`)
  - CPU/Memory Requests: determined by `server.resources.quality_of_service_class` (default: `Burstable` — requests use minimum of 125m CPU / 250Mi memory)
  - For `Guaranteed` QoS: requests equal limits
  - For `BestEffort` QoS: no resources set
  - Controlled by flags: `set_pod_resources`, `set_pod_cpu_capacity_resource`, `set_pod_memory_capacity_resource`, `set_pod_ephemeral_storage_resource`
- **Forwarder Sidecars (per pod):** Fixed resources, toggled by `set_pod_resources` flags:
  - CPU Request: `50m` / CPU Limit: `100m`
  - Memory Request: `50Mi` / Memory Limit: `100Mi`
  - Ephemeral Storage Request: `100Mi` / Ephemeral Storage Limit: `500Mi`

**Log Organization:**
- **Base Path:** `/var/log/vfunction/archive/` on the PVC
- **Service Directories:** Separate subdirectory for each service:
  - `nginx/` - Nginx reverse proxy logs
  - `mysql/` - MySQL database logs
  - `storage/` - Storage service logs
  - `parser/` - Parser service logs
  - `vfapi-users/` - Users API logs
  - `vfapi-organizations/` - Organizations API logs
  - `vfapi-idp/` - Identity Provider logs
  - `vfapi-mcp/` - MCP service logs
  - `vfapi-measurements/` - Measurements service logs
  - `vfapi-otlp/` - OTLP service logs (if enabled)
  - `vfapi-dm/` - Data Management service logs (if enabled)

**Log Retention:**
- **Rotation:** Daily log rotation at midnight UTC
- **Retention Period:** 60 days
- **Compression:** Rotated logs are gzip compressed
- **Cleanup:** Automated deletion of logs older than 60 days

**Features:**
- Application logs continue to be available via `kubectl logs` command
- Logs persist across pod restarts and rescheduling
- No log data loss during pod failures
- Structured logging with pod name, namespace, and service metadata
- Network policies automatically configured to allow forwarder → aggregator traffic

**Monitoring:**
- Aggregator pod has health checks (liveness/readiness probes)
- Forwarder sidecars wait for aggregator to be ready before starting main container
- Failed log delivery is buffered locally in forwarder sidecars

**Important Notes:**
- Fluentd logging is only available for Kubernetes/OpenShift operator installations
- Not available for Docker-based or host-based installations
- When disabled, logs are only available via `kubectl logs` (not persisted)
- Changing `use_fluentd` from "Yes" to "No" does not delete the logs PVC
- The logs PVC must be manually deleted if storage reclamation is needed

### `server.logging.coralogix.private_key`
- **Type:** String
- **Description:** Send-Your-Data API key for Coralogix (cxtp_... format). When set, the fluentd aggregator forwards all logs to Coralogix in addition to storing them on the PVC. Each vFunction service (nginx, storage, mysql, vfapi-*) is automatically reported as a separate Coralogix Subsystem.
- **Example Values:** `"cxtp_abc123..."`, `"cxtp_xyz789..."`
- **Default:** Empty (Coralogix forwarding disabled)
- **Note:** Requires `server.logging.use_fluentd` to be set to `"Yes"`.

### `server.logging.coralogix.endpoint`
- **Type:** String
- **Description:** Coralogix regional ingress hostname (hostname only — no `https://` prefix). Omit entirely for EU1 (default).
- **Example Values:**
  - EU1 (default): omit this field
  - EU2: `"ingress.eu2.coralogix.com"`
  - US1: `"ingress.coralogix.us"`
  - US2: `"ingress.cx498.coralogix.com"`
  - AP1: `"ingress.coralogixsg.com"`
  - AP2: `"ingress.coralogix.in"`
- **Default:** `"ingress.coralogix.com"` (EU1)
- **Note:** Requires `server.logging.coralogix.private_key` to be set.

### `server.logging.coralogix.app_name`
- **Type:** String
- **Description:** Application name that identifies this vFunction installation in the Coralogix UI (e.g. customer hostname or environment name).
- **Example Values:** `"vfunction"`, `"vfunction-prod"`, `"customer.example.com"`
- **Default:** `"vfunction"`
- **Note:** Requires `server.logging.coralogix.private_key` to be set.

**Example (Coralogix enabled):**
```yaml
server:
  logging:
    use_fluentd: "Yes"
    coralogix:
      private_key: "cxtp_abc123..."
      endpoint: "ingress.eu2.coralogix.com"
      app_name: vfunction-prod
```

### `server.logging.grafana.loki_url`
- **Type:** String
- **Description:** Grafana Loki push endpoint URL. When set, the fluentd aggregator forwards all logs to Grafana Loki in addition to storing them on the PVC. Each vFunction service (nginx, storage, mysql, vfapi-*) is automatically reported as a separate Loki stream (`subsystem` label). Pod name is included as a label for multi-replica services (vfapi-measurements, vfapi-otlp, vfapi-dm).
- **Example Values:**
  - Grafana Cloud: `"https://logs-prod-006.grafana.net"`
  - Self-hosted: `"http://loki:3100"`
- **Default:** Empty (Grafana Loki forwarding disabled)
- **Note:** Requires `server.logging.use_fluentd` to be set to `"Yes"`. Coralogix takes priority if both `coralogix.private_key` and `grafana.loki_url` are set.

### `server.logging.grafana.loki_username`
- **Type:** String
- **Description:** Grafana Cloud Tenant/User ID for HTTP Basic authentication. Leave unset for self-hosted Loki without authentication.
- **Example Values:** `"123456"`
- **Default:** Empty (no authentication)
- **Note:** Requires `server.logging.grafana.loki_url` to be set.

### `server.logging.grafana.loki_password`
- **Type:** String
- **Description:** Grafana Cloud API key or password for HTTP Basic authentication. Leave unset for self-hosted Loki without authentication.
- **Example Values:** `"glc_eyJvIjoiMTIzNDU2IiwibiI6..."`
- **Default:** Empty (no authentication)
- **Note:** Requires `server.logging.grafana.loki_url` to be set.

### `server.logging.grafana.app_name`
- **Type:** String
- **Description:** Application name that identifies this vFunction installation in Grafana (used as the `app` Loki label for filtering and grouping).
- **Example Values:** `"vfunction"`, `"vfunction-prod"`, `"customer.example.com"`
- **Default:** `"vfunction"`
- **Note:** Requires `server.logging.grafana.loki_url` to be set.

**Example (Grafana Loki enabled — Grafana Cloud):**
```yaml
server:
  logging:
    use_fluentd: "Yes"
    grafana:
      loki_url: "https://logs-prod-006.grafana.net"
      loki_username: "123456"
      loki_password: "glc_eyJvIjoiMTIzNDU2..."
      app_name: vfunction-prod
```

**Example (Grafana Loki enabled — self-hosted):**
```yaml
server:
  logging:
    use_fluentd: "Yes"
    grafana:
      loki_url: "http://loki.monitoring.svc.cluster.local:3100"
      app_name: vfunction-prod
```

### `server.logging.opensearch.host`
- **Type:** String
- **Description:** OpenSearch endpoint hostname (hostname only — no `https://` prefix). When set, the fluentd aggregator forwards all logs to OpenSearch in addition to storing them on the PVC. Each vFunction service gets its own dedicated index (`{index_prefix}-{service}`). Pod name is included in each document body automatically.
- **Example Values:**
  - AWS OpenSearch Service: `"search-domain.us-east-1.es.amazonaws.com"`
  - Self-hosted: `"opensearch.monitoring.svc.cluster.local"`
- **Default:** Empty (OpenSearch forwarding disabled)
- **Note:** Requires `server.logging.use_fluentd` to be set to `"Yes"`. Coralogix takes priority over OpenSearch if both `coralogix.private_key` and `opensearch.host` are set.

### `server.logging.opensearch.port`
- **Type:** String
- **Description:** OpenSearch port.
- **Example Values:** `"443"`, `"9200"`
- **Default:** `"443"`
- **Note:** Requires `server.logging.opensearch.host` to be set.

### `server.logging.opensearch.scheme`
- **Type:** String
- **Description:** Protocol to use when connecting to OpenSearch (`http` or `https`).
- **Example Values:** `"https"`, `"http"`
- **Default:** `"https"`
- **Note:** Requires `server.logging.opensearch.host` to be set.

### `server.logging.opensearch.user`
- **Type:** String
- **Description:** Username for HTTP Basic authentication. Leave unset for anonymous access or IAM-based authentication (AWS OpenSearch Service).
- **Example Values:** `"admin"`
- **Default:** Empty (no authentication)
- **Note:** Requires `server.logging.opensearch.host` to be set.

### `server.logging.opensearch.password`
- **Type:** String
- **Description:** Password for HTTP Basic authentication. Leave unset for anonymous access or IAM-based authentication.
- **Example Values:** `"MySecretPassword"`
- **Default:** Empty (no authentication)
- **Note:** Requires `server.logging.opensearch.host` to be set.

### `server.logging.opensearch.index_prefix`
- **Type:** String
- **Description:** Index name prefix. Each vFunction service gets its own index: `{prefix}-{service}`. For example with the default prefix: `vfunction-nginx`, `vfunction-mysql`, `vfunction-vfapi`, `vfunction-storage`, `vfunction-parser`. Pod name is included in each document body automatically for multi-replica services.
- **Example Values:** `"vfunction"`, `"vfunction-prod"`, `"customer.example.com"`
- **Default:** `"vfunction"`
- **Note:** Requires `server.logging.opensearch.host` to be set.

**Example (OpenSearch enabled — AWS OpenSearch Service):**
```yaml
server:
  logging:
    use_fluentd: "Yes"
    opensearch:
      host: "search-domain.us-east-1.es.amazonaws.com"
      index_prefix: vfunction-prod
```

**Example (OpenSearch enabled — self-hosted with basic auth):**
```yaml
server:
  logging:
    use_fluentd: "Yes"
    opensearch:
      host: "opensearch.monitoring.svc.cluster.local"
      port: "9200"
      scheme: http
      user: admin
      password: MySecretPassword
      index_prefix: vfunction-prod
```

### `server.logging.datadog.api_key`
- **Description:** Datadog API key. When set, the fluentd aggregator forwards all logs to Datadog in addition to storing them on the PVC. Each vFunction service (nginx, storage, mysql, vfapi-*) appears as a separate `service` facet in Datadog automatically. Pod name is sent as `hostname` for pod-level filtering in multi-replica services.
- **Example Values:** `"ab1234567890abcdef1234567890abcd"`
- **Default:** Empty (Datadog forwarding disabled)
- **Note:** Requires `server.logging.use_fluentd` to be set to `"Yes"`. Coralogix takes priority if both `coralogix.private_key` and `datadog.api_key` are set.

### `server.logging.datadog.site`
- **Description:** Datadog intake site hostname. Must match the region of your Datadog account.
- **Example Values:**
  - US1 (default): omit or `"datadoghq.com"`
  - US3: `"us3.datadoghq.com"`
  - US5: `"us5.datadoghq.com"`
  - EU1: `"datadoghq.eu"`
  - AP1: `"ap1.datadoghq.com"`
  - US1-FED: `"ddog-gov.com"`
- **Default:** `"datadoghq.com"` (US1)
- **Note:** Requires `server.logging.datadog.api_key` to be set.

### `server.logging.datadog.service`
- **Description:** Application name that identifies this vFunction installation in Datadog (used as the `app` tag for grouping and filtering across services).
- **Example Values:** `"vfunction-prod"`, `"customer-hostname.com"`
- **Default:** `"vfunction"`
- **Note:** Requires `server.logging.datadog.api_key` to be set.

**Example (Datadog enabled — US1):**
```yaml
server:
  logging:
    use_fluentd: "Yes"
    datadog:
      api_key: "ab1234567890abcdef1234567890abcd"
      service: "customer-hostname.com"
```

**Example (Datadog enabled — EU1):**
```yaml
server:
  logging:
    use_fluentd: "Yes"
    datadog:
      api_key: "ab1234567890abcdef1234567890abcd"
      site: "datadoghq.eu"
      service: "vfunction-prod"
```

---

## Distributed Section

Configuration for distributed tracing and data management services.

### `server.distributed.otlp.min_number_of_services`
- **Type:** String
- **Description:** Minimum number of OTLP (OpenTelemetry) service replicas.
- **Example Values:** `"1"`, `"2"`, `"3"`
- **Default:** `"1"`

### `server.distributed.otlp.max_number_of_services`
- **Type:** String
- **Description:** Maximum number of OTLP service replicas (for autoscaling).
- **Example Values:** `"5"`, `"10"`, `"20"`
- **Default:** `"10"`

### `server.distributed.otlp.max_pod_memory_capacity`
- **Type:** String
- **Description:** Maximum memory limit per OTLP pod.
- **Example Values:** `"4G"`, `"8G"`, `"16G"`
- **Default:** `"8G"`

### `server.distributed.otlp.max_pod_cpu_capacity`
- **Type:** String
- **Description:** Maximum CPU limit per OTLP pod.
- **Example Values:** `"1"`, `"2"`, `"4"`
- **Default:** `"1"`

### `server.distributed.otlp.pod_ephemeral_storage`
- **Type:** String
- **Description:** Ephemeral storage limit per OTLP pod.
- **Example Values:** `"250M"`, `"500M"`, `"1G"`
- **Default:** `"250M"`

### `server.distributed.otlp.max_folder_size_in_mb`
- **Type:** String
- **Description:** Maximum folder size in MB for OTLP data before rotation.
- **Example Values:** `"100"`, `"200"`, `"500"`
- **Default:** `"200"`

### `server.distributed.otlp.quality_of_service_class`
- **Type:** String
- **Description:** Kubernetes Quality of Service (QoS) class for OTLP pods. Controls how resource requests and limits are configured.
- **Example Values:** `"Guaranteed"`, `"Burstable"`, `"BestEffort"`
- **Default:** `"Burstable"`
- **Options:**
  - **`Guaranteed`** - CPU/memory requests equal limits (predictable, highest priority)
  - **`Burstable`** - CPU/memory requests are lower than limits (flexible resource usage)
  - **`BestEffort`** - No CPU/memory requests or limits set (lowest priority, first to be evicted)

### `server.distributed.dm.min_number_of_services`
- **Type:** String
- **Description:** Minimum number of DM (Data Management) service replicas.
- **Example Values:** `"1"`, `"2"`, `"3"`
- **Default:** `"1"`

### `server.distributed.dm.max_number_of_services`
- **Type:** String
- **Description:** Maximum number of DM service replicas (for autoscaling).
- **Example Values:** `"5"`, `"10"`, `"20"`
- **Default:** `"10"`

### `server.distributed.dm.max_pod_memory_capacity`
- **Type:** String
- **Description:** Maximum memory limit per DM pod.
- **Example Values:** `"4G"`, `"8G"`, `"16G"`
- **Default:** `"8G"`

### `server.distributed.dm.max_pod_cpu_capacity`
- **Type:** String
- **Description:** Maximum CPU limit per DM pod.
- **Example Values:** `"1"`, `"2"`, `"4"`
- **Default:** `"1"`

### `server.distributed.dm.pod_ephemeral_storage`
- **Type:** String
- **Description:** Ephemeral storage limit per DM pod.
- **Example Values:** `"500M"`, `"1G"`, `"2G"`
- **Default:** `"1G"`

### `server.distributed.dm.quality_of_service_class`
- **Type:** String
- **Description:** Kubernetes Quality of Service (QoS) class for DM pods. Controls how resource requests and limits are configured.
- **Example Values:** `"Guaranteed"`, `"Burstable"`, `"BestEffort"`
- **Default:** `"Burstable"`
- **Options:**
  - **`Guaranteed`** - CPU/memory requests equal limits (predictable, highest priority)
  - **`Burstable`** - CPU/memory requests are lower than limits (flexible resource usage)
  - **`BestEffort`** - No CPU/memory requests or limits set (lowest priority, first to be evicted)

---

## Backup Section

Database backup and restore configuration.

### `server.backup.mysql.S3.bucket`
- **Type:** String
- **Description:** AWS S3 bucket name for MySQL backups.
- **Example Values:** `"vfunction-db-backups"`, `"my-backups"`

### `server.backup.mysql.S3.key`
- **Type:** String
- **Description:** AWS access key ID for S3 backup storage.
- **Example Values:** `"AKIAIOSFODNN7EXAMPLE"`

### `server.backup.mysql.S3.secret`
- **Type:** String
- **Description:** AWS secret access key for S3 backup storage.
- **Example Values:** `"wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"`

### `server.backup.mysql.S3.region`
- **Type:** String
- **Description:** AWS region for S3 backup bucket.
- **Example Values:** `"us-east-1"`, `"us-west-2"`, `"eu-central-1"`
- **Default:** `"us-east-1"`

---

## Nginx Section

Nginx service configuration.

### `server.nginx.force_http`
- **Type:** String
- **Description:** Force HTTP mode even when using HTTPS URL.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`

### `server.nginx.ipv6_disabled`
- **Type:** String
- **Description:** Disable IPv6 support in nginx.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`

### `server.nginx.service_type`
- **Type:** String
- **Description:** Kubernetes service type for nginx (typically not used in OpenShift with routes).
- **Example Values:** `"LoadBalancer"`, `"NodePort"`, `"ClusterIP"`
- **Default:** `"ClusterIP"`
- **Note:** OpenShift routes typically use ClusterIP services.

---

## Route Section

OpenShift Route configuration for external access.

### `server.route.use_route`
- **Type:** String
- **Description:** Enable OpenShift route for external access.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"Yes"`
- **Note:** Routes are the standard way to expose services externally in OpenShift.

### `server.route.tls_termination`
- **Type:** String
- **Description:** TLS termination mode for the OpenShift route.
- **Example Values:** `"edge"`, `"passthrough"`, `"reencrypt"`
- **Default:** `"edge"`
- **Options:**
  - **`edge`** - TLS is terminated at the router, traffic to pods is HTTP
  - **`passthrough`** - TLS connection passes through to the pod (end-to-end encryption)
  - **`reencrypt`** - TLS is terminated at router and re-encrypted to pods

### `server.route.use_tls_certificate`
- **Type:** String
- **Description:** Use custom TLS certificate (from `tls.crt` and `tls.key`) instead of router default certificate.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Note:** Only applicable when `tls_termination` is `"edge"` or `"reencrypt"`.

---

## Affinity Section

Pod placement and scheduling configuration.

### `server.affinity.node_affinity`
- **Type:** Array of Objects
- **Description:** Node affinity rules for pod scheduling.
- **Example:**
```yaml
server:
  affinity:
    node_affinity:
      - key: "node-role.kubernetes.io/vfunction"
        operator: "In"
        values: "true,yes"
        services: "mysql,vfapi-measurements"
```
OTLP on dedicated nodes with `vfuction=otlp` label, and all other services on nodes with `vfuction=general` label:
```yaml
server:
  affinity:
    node_affinity:
      - key: "vfunction"
        operator: "In"
        values: "otlp"
        services: "vfapi-otlp"
      - key: "vfunction"
        operator: "In"
        values: "general"
        services: "mysql,nginx,storage,fluentd,vfapi-users,vfapi-organizations,vfapi-parser,vfapi-idp,vfapi-mcp,vfapi-measurements,vfapi-dm"
```
Measurements on nodes node-1 and node-2, all other services on any node except node-1 and node-2:
```yaml
server:
  affinity:
    node_affinity:
      - key: "kubernetes.io/hostname"
        operator: "In"
        values: "node-1,node-2"
        services: "vfapi-measurements"
      - key: "kubernetes.io/hostname"
        operator: "NotIn"
        values: "node-1,node-2"
        services: "mysql,nginx,storage,fluentd,vfapi-users,vfapi-organizations,vfapi-parser,vfapi-idp,vfapi-mcp,vfapi-otlp,vfapi-dm"
```

- **Fields:**
  - `key`: Node label key
  - `operator`: Comparison operator (`In`, `NotIn`, `Exists`, `DoesNotExist`, `Gt`, `Lt`)
  - `values`: Comma-separated list of values
  - `services`: Comma-separated list of services to apply to (empty = all services)

### `server.affinity.node_selectors`
- **Type:** Array of Objects
- **Description:** Simple node selector constraints for pod scheduling.
- **Examples:**

MySQL and storage services on nodes with `disktype=ssd` label, all other services on any node:
```yaml
server:
  affinity:
    node_selectors:
      - key: "disktype"
        value: "ssd"
        services: "mysql,storage"
```

OTLP on dedicated nodes with `vfuction=otlp` label, and all other services on nodes with `vfuction=general` label:

(Adding a label to a node: `kubectl label nodes node-1 vfunction=otlp`)

```yaml
server:
  affinity:
    node_selectors:
      - key: "vfunction"
        value: "otlp"
        services: "vfapi-otlp"
      - key: "vfunction"
        value: "general"
        services: "mysql,nginx,storage,vfapi-users,vfapi-organizations,vfapi-parser,vfapi-idp,vfapi-mcp,vfapi-measurements,vfapi-dm"
```
- **Fields:**
  - `key`: Node label key
  - `value`: Required value
  - `services`: Comma-separated list of services (empty = all)

### `server.affinity.additional_labels`
- **Type:** Array of Objects
- **Description:** Additional labels to apply to OpenShift/Kubernetes resources.
- **Example:**
```yaml
server:
  affinity:
    additional_labels:
      - key: "environment"
        value: "production"
        services: ""
      - key: "team"
        value: "platform"
        services: "vfapi-measurements,vfapi-users"
      - key: "cost-center"
        value: "engineering"
        services: "mysql"
```
- **Fields:**
  - `key`: Label key
  - `value`: Label value
  - `services`: Comma-separated list of services (empty = all)

### `server.affinity.additional_annotations`
- **Type:** Array of Objects
- **Description:** Additional annotations to apply to OpenShift/Kubernetes resources.
- **Example:**
```yaml
server:
  affinity:
    additional_annotations:
      - key: "prometheus.io/scrape"
        value: "true"
        services: ""
      - key: "prometheus.io/port"
        value: "8080"
        services: "vfapi-measurements"
```
- **Fields:**
  - `key`: Annotation key
  - `value`: Annotation value
  - `services`: Comma-separated list of services (empty = all)

**Available Services:**
- `mysql` - MySQL database
- `nginx` - Nginx service
- `storage` - Storage service
- `vfapi-parser` - Parser service
- `vfapi-users` - Users service
- `vfapi-organizations` - Organizations service
- `vfapi-idp` - Identity Provider service
- `vfapi-mcp` - MCP service
- `vfapi-measurements` - Measurements service
- `vfapi-otlp` - OTLP service
- `vfapi-dm` - Data Management service

---

## Resources Section

Pod resource management configuration.

### `server.resources.set_pod_resources`
- **Type:** String
- **Description:** Enable resource requests and limits for pods.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"Yes"`
- **Note:** Disabling may cause issues with cluster resource management and autoscaling.

### `server.resources.default_pod_ephemeral_storage`
- **Type:** String
- **Description:** Default ephemeral storage limit for pod containers. This value is used as a minimum for services with dedicated ephemeral storage settings (mysql, measurements, otlp, dm) and as the actual value for other services (nginx, storage, vfapi-users, vfapi-organizations, vfapi-parser, vfapi-idp, vfapi-mcp).
- **Example Values:** `"250M"`, `"500M"`, `"1G"`, `"2G"`
- **Default:** `"1G"`
- **Format:** Use standard Kubernetes resource notation (e.g., `250M`, `1G`, `500Mi`, `2Gi`)
- **Note:** 
  - For services with dedicated `pod_ephemeral_storage` settings (mysql, measurements, otlp, dm), the **maximum** of the default and the service-specific value is used
  - For other services, this value is used directly
  - This ensures all services meet a minimum ephemeral storage threshold while allowing service-specific overrides when needed

### `server.resources.default_pod_memory_capacity`
- **Type:** String
- **Description:** Default memory limit and request for pod containers. This value is used for services without dedicated memory settings (nginx, storage, fluentd, vfapi-parser, vfapi-users, vfapi-organizations, vfapi-idp, vfapi-mcp). Services with dedicated `max_pod_memory_capacity` settings (mysql, measurements, otlp, dm) use their own values.
- **Example Values:** `"512M"`, `"1G"`, `"2G"`, `"4G"`
- **Default:** `"1G"`
- **Format:** Use standard Kubernetes resource notation (e.g., `512M`, `1G`, `2Gi`, `4Gi`)

### `server.resources.default_pod_cpu_capacity`
- **Type:** String
- **Description:** Default CPU limit and request for pod containers. This value is used for services without dedicated CPU settings (nginx, storage, fluentd, vfapi-parser, vfapi-users, vfapi-organizations, vfapi-idp, vfapi-mcp). Services with dedicated `max_pod_cpu_capacity` settings (mysql, measurements, otlp, dm) use their own values.
- **Example Values:** `"0.5"`, `"1"`, `"2"`, `"4"`
- **Default:** `"1"`
- **Format:** Use standard Kubernetes CPU notation (e.g., `0.5`, `1`, `2`, `500m`, `1000m`)

### `server.resources.set_pod_ephemeral_storage_resource`
- **Type:** String
- **Description:** Control whether to set ephemeral storage resource limits and requests for all deployments. When set to "No", ephemeral storage resources will not be configured on any pods.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"Yes"`
- **Note:** Set to "No" to skip setting ephemeral storage resources entirely. Useful when the cluster doesn't support ephemeral storage limits or when you want to manage this separately.

### `server.resources.set_pod_memory_capacity_resource`
- **Type:** String
- **Description:** Control whether to set memory resource limits and requests for all deployments. When set to "No", memory resources will not be configured on any pods.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"Yes"`
- **Note:** Set to "No" to skip setting memory resources entirely. Not recommended in production environments.

### `server.resources.set_pod_cpu_capacity_resource`
- **Type:** String
- **Description:** Control whether to set CPU resource limits and requests for all deployments. When set to "No", CPU resources will not be configured on any pods.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"Yes"`
- **Note:** Set to "No" to skip setting CPU resources entirely. Not recommended in production environments.

### `server.resources.quality_of_service_class`
- **Type:** String
- **Description:** Kubernetes Quality of Service (QoS) class for standard service pods: nginx, storage, fluentd, vfapi-parser, vfapi-users, vfapi-organizations, vfapi-idp, vfapi-mcp. Controls how resource requests and limits are configured for these services (including the fluentd aggregator pod).
- **Example Values:** `"Guaranteed"`, `"Burstable"`, `"BestEffort"`
- **Default:** `"Burstable"`
- **Options:**
  - **`Guaranteed`** - CPU/memory requests equal limits (predictable, highest priority; recommended for latency-sensitive services)
  - **`Burstable`** - CPU/memory requests are lower than limits (flexible resource usage; default)
  - **`BestEffort`** - No CPU/memory requests or limits set (lowest priority, first to be evicted under resource pressure)
- **Note:** For services with their own `quality_of_service_class` settings (mysql, measurements, otlp, dm), use the service-specific option instead.

---

## Security Section

Security and network policies configuration.

### `server.security.image_pull_policy`
- **Type:** String
- **Description:** Image pull policy for all pods.
- **Example Values:** `"Always"`, `"IfNotPresent"`, `"Never"`
- **Default:** `"IfNotPresent"`

### `server.security.force_hashed_images`
- **Type:** String
- **Description:** Force using hashed image references (SHA256 digests) instead of tags for improved security and reproducibility.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Note:** OpenShift-specific option. When enabled, images are referenced by digest rather than tag.

### `server.security.use_network_policies`
- **Type:** String
- **Description:** Enable Kubernetes NetworkPolicies for pod-to-pod communication restrictions.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Note:** Requires network plugin support (OpenShift SDN or OVN-Kubernetes).

### `server.security.existing_secret`
- **Type:** String
- **Description:** Name of an existing Kubernetes Secret, in the installation namespace, that holds all the credentials. You manage it yourself (External Secrets Operator, Vault, sealed-secrets, `kubectl`...).
- **Example Values:** `"vfunction-server-secrets"`
- **Default:** `""` (credentials are generated by the installation)
- **When set:**
  - Nothing is generated, and `server.admin.password` is not required in the configuration file.
  - No credentials are stored in ConfigMaps or in the configuration file.
  - All pods read the credentials from the Secret. The storage public key is derived from `STORAGE_PRIVATE_KEY` when the pod starts.
  - These values in the configuration file are ignored: `admin.password`, `authentication.client_secret`, `measurements.S3.secret`, `backup.mysql.S3.secret`, `logging.coralogix.private_key`, `logging.grafana.loki_password`, `logging.opensearch.password`, `logging.datadog.api_key`.
  - The installation script checks that the Secret exists and contains all the required keys.
- **Required keys:** `ADMIN_PASSWORD`, `MYSQL_PASSWORD`, `MYSQL_RO_PASSWORD`, `MYSQL_ROOT_PASSWORD`, `CLIENT_ID`, `CLIENT_SECRET`, `APP_CLIENT_ID`, `APP_CLIENT_SECRET`, `BROWSER_KEY`, `CONTROLLERS_KEY`, `MANAGEMENT_KEY`, `STORAGE_PRIVATE_KEY`, `SSH_SERVER_PRIVATE_KEY` (PEM RSA keys).
- **Additional keys, when the feature is used:** `OIDC_CLIENT_SECRET` (external authentication), `AWS_SECRET_ACCESS_KEY` (measurements in S3), `AWS_S3_SECRET` (MySQL backups to S3), and optionally the fluentd output credentials `CORALOGIX_PRIVATE_KEY`, `GRAFANA_LOKI_PASSWORD`, `OPENSEARCH_PASSWORD`, `DATADOG_API_KEY` (an output is enabled when its key is present).
- **Note:** Use `existing_secret` for new installations only, and create the Secret before installing. Don't set it on an installed server: the server keeps the credentials it generated at the first installation in its database, and a new Secret (for example from `create-secret.sh`, which generates new values) doesn't match them. Never change `CLIENT_ID`, `CLIENT_SECRET`, `APP_CLIENT_*` or `*_KEY` afterwards, because they are written into the database during the first installation. Changing the Secret does not restart the pods, so restart them after a rotation: `./restart-server.sh -n vfunction` (it restarts all the server Deployments and waits until they are ready), or set `security.use_reloader: "Yes"`.
- **Creating the Secret:** `scripts/create-secret.sh` in the installation package generates all the required keys (passwords, UUIDs, keys, PEM RSA keys with `ssh-keygen`). Run it once per installation:
  ```bash
  read -rsp 'Admin password: ' ADMIN_PASSWORD; echo     # the password of the first admin user (it can't be changed later)
  ./scripts/create-secret.sh -n vfunction -p "$ADMIN_PASSWORD" [-s vfunction-server-secrets] [-o "$OIDC_CLIENT_SECRET"]
  ./scripts/create-secret.sh -n vfunction -p "$ADMIN_PASSWORD" -d > secret.yaml   # print the Secret manifest only
  ./scripts/create-secret.sh -p "$ADMIN_PASSWORD" -j > vfunction-secrets.json     # print a JSON object for a secret manager (External Secrets Operator, dataFrom.extract)
  aws secretsmanager create-secret --name vfunction/prod/app --secret-string file://vfunction-secrets.json   # e.g. AWS Secrets Manager
  vault kv put secret/vfunction/prod/app @vfunction-secrets.json                     # e.g. HashiCorp Vault
  rm vfunction-secrets.json                                                          # all the credentials in plain text
  ```
  It checks the admin password against the password policy of `server.admin.password` (the value can't be changed later) and refuses to overwrite an existing Secret. Needs bash, `oc` (or `kubectl`) and `ssh-keygen`.
- **With External Secrets Operator:** `examples/external-secret.yaml` in the installation package has the two ExternalSecrets: `vfunction-server-secrets` for `existing_secret` (`refreshInterval: "0"`, never refreshed) and `vfunction-server-rotatable-secrets` for `rotatable_secret`. For AWS Secrets Manager, `examples/aws-secrets-manager-store.yaml` has the `ClusterSecretStore` (`aws-secrets-manager`) and `examples/aws-secrets-manager-policy.json` the IAM policy that External Secrets Operator needs to read the entry (attach it to the role of the ESO ServiceAccount - IRSA or EKS Pod Identity; with a customer-managed KMS key also `kms:Decrypt`).

### `server.security.rotatable_secret`
- **Type:** String
- **Description:** Optional second Secret, in the same namespace, for the credentials that are owned by an external system and may be rotated: `OIDC_CLIENT_SECRET`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_SECRET`, and the fluentd output credentials `CORALOGIX_PRIVATE_KEY`, `GRAFANA_LOKI_PASSWORD`, `OPENSEARCH_PASSWORD`, `DATADOG_API_KEY`.
- **Default:** `""` (these keys are read from `server.security.existing_secret`)
- **Note:** Can only be used together with `existing_secret`. The keys of `existing_secret` are generated once and must **never** be rotated, because they are stored in the database (MySQL users, OAuth clients, token signing keys). With External Secrets Operator, use `refreshInterval: "0"` for `existing_secret`.

### `server.security.use_reloader`
- **Type:** String
- **Description:** `"Yes"` adds the annotation `secret.reloader.stakater.com/reload` to all Deployments, so [Stakater Reloader](https://github.com/stakater/Reloader) restarts them together when one of the watched Secrets changes. Watched: `rotatable_secret` (or `existing_secret`, if no `rotatable_secret` is set), `tls.existing_secret` and `authentication.ca_root_existing_secret`.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Note:** Requires Stakater Reloader in the cluster and at least one of these existing Secrets. Credentials are read only when a pod starts, so without a restart a rotation has no effect, or reaches only some of the pods. Without Reloader, restart them with `./restart-server.sh -n vfunction`.

### `server.security.proxy.http_proxy`
- **Type:** String
- **Description:** HTTP proxy URL for outbound connections.
- **Example Values:** `"http://proxy.company.com:8080"`

### `server.security.proxy.https_proxy`
- **Type:** String
- **Description:** HTTPS proxy URL for outbound connections.
- **Example Values:** `"http://proxy.company.com:8443"`

### `server.security.proxy.additional_no_proxy`
- **Type:** String
- **Description:** Additional hosts to bypass proxy (comma-separated).
- **Example Values:** `"localhost,127.0.0.1,.svc,.cluster.local,internal.company.com"`
- **Note:** Common OpenShift internal addresses are automatically excluded.

### `server.security.use_rate_limiting`
- **Type:** String
- **Description:** Enable rate limiting for API requests.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`

### `server.security.requests_per_second`
- **Type:** String
- **Description:** Maximum requests per second when rate limiting is enabled.
- **Example Values:** `"10"`, `"20"`, `"50"`, `"100"`
- **Default:** `"10"`

---

## Complete Example Configuration

Below is a complete example showing all major configuration options:

```yaml
server:
  host: "https://vfunction-apps.mydomain.com"
  org_name: "MyCompany"
  admin:
    email: "admin@mycompany.com"
    name: "Admin"
    password: "SecureP@ss1!"
  upgrade: "WithOperator"
  offline: "Yes"
  custom_docker_registry: "image-registry.openshift-image-registry.svc:5000/vfunction"
  custom_image_pull_secret: "pull-secret"

  measurements:
    min_number_of_services: "2"
    max_number_of_services: "10"
    max_pod_memory_capacity: "16G"
    max_pod_cpu_capacity: "1"
    pod_ephemeral_storage: "2500M"
    quality_of_service_class: "Burstable"
    S3:
      bucket: "vfunction-measurements-prod"
      key: "AKIAIOSFODNN7EXAMPLE"
      secret: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
      region: "us-east-1"

  authentication:
    authority: "https://auth.example.com"
    client_id: "vfunction-client"
    client_secret: "your-secret"
    jwks_url: "https://auth.example.com/.well-known/jwks.json"
    issuer: "https://auth.example.com"
    ca_root_crt: |
      -----BEGIN CERTIFICATE-----
      ...
      -----END CERTIFICATE-----

  tls:
    use_letsencrypt: "No"
    crt: |
      -----BEGIN CERTIFICATE-----
      ...
      -----END CERTIFICATE-----
    key: |
      -----BEGIN PRIVATE KEY-----
      ...
      -----END PRIVATE KEY-----

  nginx:
    force_http: "No"
    ipv6_disabled: "No"
    service_type: "ClusterIP"

  route:
    use_route: "Yes"
    tls_termination: "edge"
    use_tls_certificate: "Yes"

  mysql:
    max_pod_memory_capacity: "4G"
    max_pod_cpu_capacity: "1"
    pod_ephemeral_storage: "1G"
    quality_of_service_class: "Burstable"

  storage:
    storage_class: "ocs-storagecluster-cephfs"
    mysql_persistent_volume: ""
    mysql_persistent_volume_claim: ""
    mysql_persistent_volume_claim_access_mode: "ReadWriteOnce"
    storage_persistent_volume: ""
    storage_persistent_volume_claim: ""
    storage_persistent_volume_claim_access_mode: "ReadWriteOnce"
    lets_encrypt_persistent_volume: ""
    lets_encrypt_persistent_volume_claim: ""
    lets_encrypt_persistent_volume_claim_access_mode: "ReadWriteOnce"
    logs_persistent_volume: ""
    logs_persistent_volume_claim: ""
    logs_pvc_access_mode: "ReadWriteOnce"

  logging:
    use_fluentd: "No"
    # coralogix:                             # Uncomment to enable Coralogix (highest priority)
    #   private_key: "cxtp_..."
    #   endpoint: "ingress.eu2.coralogix.com"
    #   app_name: "vfunction-prod"
    # datadog:                               # Uncomment to enable Datadog (Coralogix takes priority if both set)
    #   api_key: "ab1234567890abcdef..."
    #   site: "datadoghq.com"
    #   service: "vfunction-prod"
    # grafana:                               # Uncomment to enable Grafana Loki
    #   loki_url: "https://logs-prod-006.grafana.net"
    #   loki_username: "123456"
    #   loki_password: "glc_eyJ..."
    #   app_name: "vfunction-prod"

  distributed:
    otlp:
      min_number_of_services: "1"
      max_number_of_services: "10"
      max_pod_memory_capacity: "8G"
      max_pod_cpu_capacity: "1"
      pod_ephemeral_storage: "250M"
      max_folder_size_in_mb: "200"
    dm:
      min_number_of_services: "1"
      max_number_of_services: "10"
      max_pod_memory_capacity: "8G"
      max_pod_cpu_capacity: "1"
      pod_ephemeral_storage: "1G"

  backup:
    mysql:
      S3:
        bucket: "vfunction-db-backups"
        key: "AKIAIOSFODNN7EXAMPLE"
        secret: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
        region: "us-east-1"

  affinity:
    node_affinity:
      - key: "node-role.kubernetes.io/vfunction"
        operator: "In"
        values: "true"
        services: "mysql,storage"
    node_selectors:
      - key: "disktype"
        value: "ssd"
        services: "mysql"
    additional_labels:
      - key: "environment"
        value: "production"
        services: ""
    additional_annotations:
      - key: "prometheus.io/scrape"
        value: "true"
        services: ""

  resources:
    set_pod_resources: "Yes"
    default_pod_ephemeral_storage: "1G"
    default_pod_memory_capacity: "1G"
    default_pod_cpu_capacity: "1"
    set_pod_ephemeral_storage_resource: "Yes"
    set_pod_memory_capacity_resource: "Yes"
    set_pod_cpu_capacity_resource: "Yes"
    quality_of_service_class: "Burstable"

  security:
    image_pull_policy: "IfNotPresent"
    force_hashed_images: "No"
    set_pod_resources: "Yes"
    use_network_policies: "No"
    proxy:
      http_proxy: "http://proxy.company.com:8080"
      https_proxy: "http://proxy.company.com:8443"
      additional_no_proxy: "internal.company.com"
    use_rate_limiting: "No"
    requests_per_second: "10"
```

---

## Minimal Required Configuration

The minimal configuration required for installation:

```yaml
server:
  host: "https://vfunction-apps.mydomain.com"
  org_name: "MyCompany"
  admin:
    email: "admin@mycompany.com"
    name: "Admin"
    password: "SecureP@ss1!"
```

All other options will use default values.

---

## Configuration File Location

The configuration file is `config/installation.yaml` in the extracted package (`vfunction-server-for-openshift/`).

---

## Installation Commands

### Standard Installation

```bash
cd vfunction-server-for-openshift
./install.sh -n vfunction -i vfunction-server
```

### Dry Run (Preview Generated YAML)
```bash
./install.sh -n vfunction -i vfunction-server -d
```

### Upgrade Existing Installation
```bash
./upgrade.sh -n vfunction -i vfunction-server
```

`upgrade.sh` (from the new package) upgrades the **operator**; the operator then upgrades the **vFunction server
(operand)** to its own server version, when that is newer. To apply configuration changes to the server without a new
package, use `./update-server.sh`. See [`server.upgrade`](#serverupgrade) for automatic server upgrades.
### Image Signature Check

`install.sh` and `upgrade.sh` check the vFunction signature of every image of the installation before they deploy
anything, with the public key of the package (`utils/vfunction-cosign.pub`). They check the images in the registry the
cluster pulls from (`server.custom_docker_registry` included), with the docker / podman login of the machine that runs the script,
and with the image pull secret of the installation when the registry refuses that login. A failed check stops the
installation / upgrade, and nothing is deployed.

- **Private registry or mirror:** copy the images with their signatures - `offline/load-offline-images.sh -p` / `-m`
  (offline package) or `cosign copy`. `docker push`, `skopeo copy` and `oc image mirror` copy only the images.
- **`--skip-image-verification`** (`install.sh`, `upgrade.sh`, `offline/load-offline-images.sh`) skips the check. Not
  recommended: use it only once you know why the check failed.
- To check the images yourself, read their SBOMs, or enforce the signatures in the cluster with Kyverno, see "Verify the images" in the release notes and the [installation guide](server-openshift-operator.md#3-verify-the-package-recommended).
The images on `registry.connect.redhat.com` keep their signatures on Docker Hub (`docker.io/vfunction/vfunction-nginx-ubi` and the other `-ubi` images,
`docker.io/vfunction/vfunction-server-operator-openshift`), so the check of these images needs access to Docker Hub.

---

## OpenShift-Specific Features

### Routes vs Ingress
OpenShift uses **Routes** instead of Kubernetes Ingress for external access:
- Routes provide simpler configuration compared to Ingress
- Integrated with OpenShift router for automatic DNS and certificate management
- Support edge, passthrough, and reencrypt TLS termination modes

### Internal Image Registry
OpenShift includes an internal image registry that can be used for air-gapped installations:
```yaml
custom_docker_registry: "image-registry.openshift-image-registry.svc:5000/vfunction"
```

### Security Context Constraints (SCCs)
OpenShift's SCCs are automatically applied by the operator. No additional configuration is needed in the installation.yaml for SCC management.

### Image Hashing
OpenShift supports forcing image references by SHA256 digest:
```yaml
security:
  force_hashed_images: "Yes"
```
This provides:
- Immutable image references
- Protection against tag manipulation
- Compliance with strict security policies

---

## Air-Gapped Installation

For air-gapped OpenShift clusters:

1. **Initialize offline images:**
   ```bash
   cd offline/
   ./init.sh
   ```

2. **Push the images to the internal registry:**
   ```bash
   ./offline/load-offline-images.sh -p     # from the package
   ./offline/load-offline-images.sh -d     # or mirror them from the Red Hat registry (-o: without docker)
   ```
   All three copy the image signatures with the images, for the [Image Signature Check](#image-signature-check) of
   `install.sh`.

3. **Configure custom registry:**
   ```yaml
   server:
     offline: "Yes"
     custom_docker_registry: "registry.company.com:5000/vfunction"
     custom_image_pull_secret: "pull-secret"
   ```

4. **Create pull secret in namespace:**
   ```bash
   read -rp 'Registry user: ' REGISTRY_USER; read -rsp 'Registry password: ' REGISTRY_PASSWORD; echo
   oc create secret docker-registry pull-secret \
     --docker-server=registry.company.com:5000 \
     --docker-username="$REGISTRY_USER" \
     --docker-password="$REGISTRY_PASSWORD" \
     -n vfunction
   ```

---

## Important Notes

**Logs for support:** `./scripts/collect-logs.sh -n vfunction` collects the state and the logs of the
installation into one `.tgz` (read-only; no Secrets, no ConfigMaps; the VfunctionServer with its secret values replaced by `*****`).

1. **Namespace:** The namespace must be specified and will be created if it doesn't exist.

2. **Instance Name:** Default instance name is `vfunction-server`. Can be customized with `-i` flag.

3. **Routes:** OpenShift routes automatically handle external access. The hostname from `server.host` is used to create the route.

4. **TLS Termination Modes:**
   - **`edge`** - Most common; TLS terminated at router, HTTP to pods
   - **`passthrough`** - End-to-end TLS; route passes encrypted traffic to pods
   - **`reencrypt`** - TLS terminated and re-encrypted; requires certificates on both router and pods

5. **Certificates:** When using custom certificates with routes:
   - Set `tls.crt` and `tls.key` with PEM-encoded certificates
   - Set `route.use_tls_certificate: "Yes"`
   - Ensure `route.tls_termination` is `"edge"` or `"reencrypt"`

7. **Storage Classes:** OpenShift Container Storage (OCS) provides:
   - `ocs-storagecluster-ceph-rbd` - Block storage (RWO)
   - `ocs-storagecluster-cephfs` - File storage (RWX)
   - Choose appropriate storage class based on access mode requirements

8. **Resource Limits:** OpenShift has resource quotas that may affect pod scheduling:
   - Ensure namespace has sufficient resource quotas
   - Adjust pod resource limits if necessary
   - Use `oc describe quota` to check current usage

9. **Network Policies:** When enabling network policies:
   - Requires OpenShift SDN or OVN-Kubernetes network plugin
   - May affect inter-pod communication
   - Test thoroughly before production deployment

10. **Operator Lifecycle:** The vFunction operator manages:
    - Pod deployments and scaling
    - Configuration updates
    - Version upgrades
    - Backup and restore operations
