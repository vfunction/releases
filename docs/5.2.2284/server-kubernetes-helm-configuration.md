# Kubernetes Helm Installation Configuration Reference

_For vFunction 5.2.2284. Last updated 2027-01-01._

This document provides a comprehensive reference for all configuration options available in the `installation.yaml` file used for vFunction Server Helm chart installation on Kubernetes.

## Configuration Options Tree

**🖥️ [Server](#server-section)**
- [`server.host`](#serverhost)
- [`server.org_name`](#serverorg_name)
- [`server.admin.email`](#serveradminemail)
- [`server.admin.name`](#serveradminname)
- [`server.admin.password`](#serveradminpassword)

**📊 [Measurements](#measurements-section)**
- [`server.measurements.auto_scaling`](#servermeasurementsauto_scaling)
- [`server.measurements.min_number_of_services`](#servermeasurementsmin_number_of_services)
- [`server.measurements.max_number_of_services`](#servermeasurementsmax_number_of_services)
- [`server.measurements.max_pod_memory_capacity`](#servermeasurementsmax_pod_memory_capacity)
- [`server.measurements.max_pod_cpu_capacity`](#servermeasurementsmax_pod_cpu_capacity)
- [`server.measurements.pod_ephemeral_storage`](#servermeasurementspod_ephemeral_storage)
- [`server.measurements.quality_of_service_class`](#servermeasurementsquality_of_service_class)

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

**🗄️ [MySQL](#mysql-section)**
- [`server.mysql.max_pod_memory_capacity`](#servermysqlmax_pod_memory_capacity)
- [`server.mysql.max_pod_cpu_capacity`](#servermysqlmax_pod_cpu_capacity)
- [`server.mysql.pod_ephemeral_storage`](#servermysqlpod_ephemeral_storage)
- [`server.mysql.quality_of_service_class`](#servermysqlquality_of_service_class)
- [`server.mysql.keep_mysql_data_in_installation`](#servermysqlkeep_mysql_data_in_installation)

**🌐 [Nginx](#nginx-section)**
- [`server.nginx.force_http`](#servernginxforce_http)
- [`server.nginx.ipv6_disabled`](#servernginxipv6_disabled)
- [`server.nginx.service_type`](#servernginxservice_type)

**🚪 [Ingress](#ingress-section)**
- [`server.ingress.use_ingress`](#serveringressuse_ingress)
- [`server.ingress.external_ingress`](#serveringressexternal_ingress)
- [`server.ingress.tls_termination`](#serveringresstls_termination)
- [`server.ingress.use_tls_certificate`](#serveringressuse_tls_certificate)
- [`server.ingress.additional_hosts`](#serveringressadditional_hosts)
- [`server.ingress.ingress_type`](#serveringressingress_type)
- [`server.ingress.nginx.controller_type`](#serveringressnginxcontroller_type)
- [`server.ingress.nginx.class`](#serveringressnginxclass)
- [`server.ingress.nginx.additional_annotations`](#serveringressnginxadditional_annotations)
- [`server.ingress.kong.class`](#serveringresskongclass)
- [`server.ingress.kong.additional_annotations`](#serveringresskongadditional_annotations)
- [`server.ingress.alb.scheme`](#serveringressalbscheme)
- [`server.ingress.alb.certificate_arn`](#serveringressalbcertificate_arn)
- [`server.ingress.alb.additional_annotations`](#serveringressalbadditional_annotations)
- [`server.ingress.istio.gateway.controller`](#serveringressistiogatewaycontroller)
- [`server.ingress.istio.gateway.external_gateway`](#serveringressistiogatewayexternal_gateway)
- [`server.ingress.istio.gateway.external_gateway_name`](#serveringressistiogatewayexternal_gateway_name)
- [`server.ingress.istio.gateway.external_gateway_namespace`](#serveringressistiogatewayexternal_gateway_namespace)
- [`server.ingress.istio.gateway.external_secret_name`](#serveringressistiogatewayexternal_secret_name)
- [`server.ingress.gateway_api.parent_refs`](#serveringressgateway_apiparent_refs)
- [`server.ingress.gateway_api.request_timeout`](#serveringressgateway_apirequest_timeout)
- [`server.ingress.gateway_api.additional_annotations`](#serveringressgateway_apiadditional_annotations)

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

**🎯 [Affinity](#affinity-section)**
- [`server.affinity.node_affinity`](#serveraffinitynode_affinity)
- [`server.affinity.node_selectors`](#serveraffinitynode_selectors)
- [`server.affinity.additional_labels`](#serveraffinityadditional_labels)
- [`server.affinity.additional_annotations`](#serveraffinityadditional_annotations)

**📊 [Resources](#resources-section)**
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
- [`server.security.use_network_policies`](#serversecurityuse_network_policies)
- [`server.security.existing_secret`](#serversecurityexisting_secret)
- [`server.security.rotatable_secret`](#serversecurityrotatable_secret)
- [`server.security.use_reloader`](#serversecurityuse_reloader)
- [`server.security.proxy.http_proxy`](#serversecurityproxyhttp_proxy)
- [`server.security.proxy.https_proxy`](#serversecurityproxyhttps_proxy)
- [`server.security.proxy.additional_no_proxy`](#serversecurityproxyadditional_no_proxy)
- [`server.security.proxy.use_rate_limiting`](#serversecurityproxyuse_rate_limiting)
- [`server.security.proxy.requests_per_second`](#serversecurityproxyrequests_per_second)

**📦 [Offline](#offline-section)**
- [`offline.custom_docker_registry`](#offlinecustom_docker_registry)
- [`offline.custom_image_pull_secret`](#offlinecustom_image_pull_secret)

## Table of Contents
- [Server Section](#server-section)
- [Measurements Section](#measurements-section)
- [Authentication Section](#authentication-section)
- [TLS Section](#tls-section)
- [MySQL Section](#mysql-section)
- [Nginx Section](#nginx-section)
- [Ingress Section](#ingress-section)
- [Storage Section](#storage-section)
- [Logging Section](#logging-section)
- [Distributed Section](#distributed-section)
- [Backup Section](#backup-section)
- [Affinity Section](#affinity-section)
- [Resources Section](#resources-section)
- [Security Section](#security-section)
- [Offline Section](#offline-section)

---

## Server Section

Core server configuration options.

### `server.host`
- **Type:** String (Required)
- **Description:** The host URL where the vFunction server will be accessible. Must start with `http://` or `https://`.
- **Example Values:** 
  - `"http://vfunction.mydomain.com"`
  - `"https://vfunction.mydomain.com"`
  - `"http://vfunction.mydomain.com:8080"`
- **Validation:** Must match pattern `^http[s]?://.*`
- **Note:** This hostname will be used to create the Kubernetes Ingress resource.

### `server.org_name`
- **Type:** String (Required)
- **Description:** The organization name for the vFunction installation.
- **Example Values:** `"MyCompany"`, `"Acme Corp"`

### `server.admin.email`
- **Type:** String (Required)
- **Description:** Administrator email address.
- **Example Values:** `"admin@example.com"`, `"john.doe@company.com"`
- **Validation:** Must be a valid email format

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

---

## Measurements Section

Configuration for the measurements service pods and resources.

### `server.measurements.auto_scaling`
- **Type:** String
- **Description:** Enable horizontal pod autoscaling for measurements service.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Note:** When enabled, measurements pods will automatically scale between `min_number_of_services` and `max_number_of_services` based on CPU/memory usage.

### `server.measurements.min_number_of_services`
- **Type:** String
- **Description:** Minimum number of measurements service replicas.
- **Example Values:** `"1"`, `"2"`, `"3"`
- **Default:** `"2"`
- **Note:** Used as the base replica count, or minimum when autoscaling is enabled.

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

---

## Authentication Section

External authentication and SSO configuration.

### `server.authentication.authority`
- **Type:** String
- **Description:** OAuth/OIDC authority URL for external authentication.
- **Example Values:** `"https://auth.example.com"`, `"https://login.microsoftonline.com/tenant-id"`
- **Default:** Empty (uses built-in authentication)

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
- **Note:** Requires proper DNS configuration and external access for ACME challenge validation.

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

### `server.mysql.keep_mysql_data_in_installation`
- **Type:** String
- **Description:** Avoid cleaning up MySQL data during installation and allow MySQL schema upgrades.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Important Notes:**
  - **Recommended approach:** Use the upgrade script (`upgrade.sh`) instead of reinstalling
  - When set to `"Yes"`, MySQL data is preserved during re-installation
  - You must keep the same "generated" fields from the original installation configuration
  - MySQL schema will be automatically upgraded if a new version is detected
  - Use with caution - may cause issues if configuration changes are incompatible

---

## Nginx Section

Nginx service configuration.

### `server.nginx.force_http`
- **Type:** String
- **Description:** Force HTTP mode even when using HTTPS URL.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Note:** Useful for testing or when TLS termination happens at load balancer/ingress level.

### `server.nginx.ipv6_disabled`
- **Type:** String
- **Description:** Disable IPv6 support in nginx.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`

### `server.nginx.service_type`
- **Type:** String
- **Description:** Kubernetes service type for nginx.
- **Example Values:** `"LoadBalancer"`, `"NodePort"`, `"ClusterIP"`
- **Default:** `"ClusterIP"` with `ingress.use_ingress: "Yes"` (the chart's ingress, or an external one), `"LoadBalancer"` with `"No"`
- **Use Cases:**
  - **`LoadBalancer`** - For cloud providers (AWS, GCP, Azure) to provision external load balancer
  - **`NodePort`** - Expose service on static port on each cluster node
  - **`ClusterIP`** - Internal cluster access only (typical with Ingress)

### `server.nginx.service_annotations`
- **Type:** Array of Objects (`key` / `value`), or a map
- **Description:** Annotations of the `vfunction-nginx` Service, e.g. for the cloud load balancer that a `LoadBalancer` Service gets.
- **Example:**
```yaml
server:
  nginx:
    service_type: "LoadBalancer"
    service_annotations:
      - key: "service.beta.kubernetes.io/aws-load-balancer-scheme"
        value: "internal"
```

---

## Ingress Section

Kubernetes Ingress configuration for external access. vFunction supports multiple ingress controllers.

### `server.ingress.use_ingress`
- **Type:** String
- **Description:** Enable Kubernetes Ingress for external access.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"Yes"`
- **Note:** When disabled, you must expose nginx service directly (e.g., via LoadBalancer).

### `server.ingress.external_ingress`
- **Type:** String
- **Description:** Use an existing external ingress controller instead of creating vFunction-managed ingress.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`

### `server.ingress.tls_termination`
- **Type:** String
- **Description:** TLS termination mode for the ingress.
- **Example Values:** `"edge"`, `"passthrough"`, `"reencrypt"`
- **Default:** `"edge"`
- **Options:**
  - **`edge`** - TLS is terminated at the ingress controller, traffic to pods is HTTP
  - **`passthrough`** - TLS connection passes through to nginx pod (end-to-end encryption, if supported by ingress controller)
  - **`reencrypt`** - TLS is terminated at ingress and re-encrypted to nginx pod (if supported by ingress controller)
- **Supported per `ingress_type`** (an `https://` host; other combinations stop the installation with an error):

| `ingress_type` | `edge` | `passthrough` | `reencrypt` |
|---|---|---|---|
| `nginx` (`ingress-nginx`) | yes | yes (controller flag `--enable-ssl-passthrough`) | yes (`backend-protocol: HTTPS`) |
| `nginx` (`nginx-ingress-controller`) | yes | no (needs a TransportServer) | yes (`nginx.org/ssl-services`) |
| `kong` | yes | no | yes (`konghq.com/protocol: https` on the nginx Service) |
| `alb` | yes | no (use an NLB with `external_ingress`) | yes (`backend-protocol` / `healthcheck-protocol: HTTPS`) |
| `traefik` | yes | yes (IngressRouteTCP) | yes (ServersTransport `insecureSkipVerify` + nginx Service annotations) |
| `istio` | yes | yes | yes (Gateway `SIMPLE` + VirtualService to 443 + DestinationRule TLS `insecureSkipVerify`) |
| `gateway-api` | yes | no | no |

- **Note:** With `passthrough` and `reencrypt`, nginx serves HTTPS with `tls.crt` / `tls.key` (or `tls.existing_secret`). With `reencrypt` the ingress controller doesn't verify that certificate, so a self-signed one works.

### `server.ingress.use_tls_certificate`
- **Type:** String
- **Description:** Use custom TLS certificate (from `tls.crt` and `tls.key`) instead of ingress controller default certificate.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Note:** Only applicable when `tls_termination` is `"edge"` or `"reencrypt"`.

### `server.ingress.additional_hosts`
- **Type:** String
- **Description:** Comma-separated list of additional hostnames to include in ingress rules.
- **Example Values:** `"vfunction-alt.mydomain.com,vf.mydomain.com"`
- **Default:** Empty

### `server.ingress.ingress_type`
- **Type:** String
- **Description:** Type of ingress controller to use.
- **Example Values:** `"nginx"`, `"istio"`, `"kong"`, `"alb"`, `"traefik"`, `"gateway-api"`
- **Default:** `"nginx"`
- **Supported Controllers:**
  - **`nginx`** - NGINX Ingress Controller (most common)
  - **`istio`** - Istio Service Mesh Gateway
  - **`kong`** - Kong Ingress Controller
  - **`alb`** - AWS Application Load Balancer (via AWS Load Balancer Controller)
  - **`traefik`** - Traefik Ingress Controller
  - **`gateway-api`** - Kubernetes Gateway API HTTPRoute to your own Gateway (Gloo / kgateway / Envoy Gateway), see [Gateway API](#gateway-api-gateway-api---gloo--kgateway--envoy-gateway)

...---

## Nginx Ingress — Certificate & TLS Behaviour

Two nginx controller variants are supported, each using a different annotation namespace.
The variant is selected via `server.ingress.nginx.controller_type`.

| `controller_type` | Distribution |
|-------------------|-------------|
| `"ingress-nginx"` | Community controller (`kubernetes/ingress-nginx`) — **default** |
| `"nginx-ingress-controller"` | Commercial NGINX Inc. controller |

**Annotations set automatically per controller type:**

| Annotation | `ingress-nginx` | `nginx-ingress-controller` |
|-----------|----------------|---------------------------|
| Rewrite target | `nginx.ingress.kubernetes.io/rewrite-target: /` | *(not set)* |
| Body size | `nginx.ingress.kubernetes.io/proxy-body-size: 250m` | `nginx.org/client-max-body-size: 250m` |
| Connect timeout | `nginx.ingress.kubernetes.io/proxy-connect-timeout: 600` | `nginx.org/proxy-connect-timeout: 600s` |
| Send timeout | `nginx.ingress.kubernetes.io/proxy-send-timeout: 600` | `nginx.org/proxy-send-timeout: 600s` |
| Read timeout | `nginx.ingress.kubernetes.io/proxy-read-timeout: 600` | `nginx.org/proxy-read-timeout: 600s` |

### Mode 1 — Plain HTTP (`server.host` starts with `http://`)

A standard Kubernetes `Ingress` resource is created with no TLS block. No TLS-related
annotations are added.

### Mode 2 — HTTPS with Edge TLS Termination (`tls_termination: "edge"`)

Additional annotations set automatically for HTTPS:

| Annotation | `ingress-nginx` | `nginx-ingress-controller` |
|-----------|----------------|---------------------------|
| SSL redirect | `nginx.ingress.kubernetes.io/ssl-redirect: "true"` | `nginx.org/ssl-redirect: "true"` |
| Force SSL redirect | `nginx.ingress.kubernetes.io/force-ssl-redirect: "true"` | `nginx.org/redirect-to-https: "true"` |

**Certificate selection — in priority order:**

| Priority | Condition | What happens |
|----------|-----------|--------------|
| 1 (highest) | `use_tls_certificate: "Yes"` | A Kubernetes Secret named `certificate-secret-` followed by a hash is created from `tls.crt` / `tls.key` and referenced in `Ingress.spec.tls[].secretName`. The nginx controller serves exactly that certificate. |
| 2 (lowest) | `use_tls_certificate: "No"` (default) | `secretName` is left empty. The nginx controller uses its cluster-wide default certificate (set via the `--default-ssl-certificate` flag). If no default is configured, nginx falls back to a self-signed certificate. |

### Mode 3 — TLS Passthrough (`tls_termination: "passthrough"`)

Supported by **`ingress-nginx` only** — `nginx-ingress-controller` does not support passthrough.

Annotation set automatically: `nginx.ingress.kubernetes.io/ssl-passthrough: "true"`

The `ingress-nginx` controller forwards the raw TLS stream directly to the backend without
decrypting it. No certificate is managed at the Ingress level — TLS is terminated entirely
by the backend.

### NGINX Ingress Options

#### `server.ingress.nginx.controller_type`
- **Type:** String
- **Description:** NGINX controller variant.
- **Example Values:** `"ingress-nginx"`, `"nginx-ingress-controller"`
- **Default:** `"ingress-nginx"`
- **Variants:**
  - **`ingress-nginx`** - Community Kubernetes ingress-nginx controller
  - **`nginx-ingress-controller`** - NGINX Inc. commercial controller

#### `server.ingress.nginx.class`
- **Type:** String
- **Description:** IngressClass name for NGINX.
- **Example Values:** `"nginx"`, `"nginx-external"`
- **Default:** `"nginx"`

#### `server.ingress.nginx.additional_annotations`
- **Type:** Array of Objects
- **Description:** Additional annotations for NGINX ingress resource.
- **Example:**
```yaml
server:
  ingress:
    nginx:
      additional_annotations:
        - key: "nginx.ingress.kubernetes.io/proxy-body-size"
          value: "100m"
        - key: "nginx.ingress.kubernetes.io/ssl-redirect"
          value: "true"
```

---

## Kong Ingress — Certificate & TLS Behaviour

Kong operates in one of three modes, selected automatically based on `server.ingress.tls_termination`
and the URL scheme of `server.host`.

### Mode 1 — Plain HTTP (`server.host` starts with `http://`)

A standard Kubernetes `Ingress` resource is created with no TLS block.

Annotations set automatically:

| Annotation | Value |
|-----------|-------|
| `konghq.com/protocols` | `"http"` |
| `konghq.com/preserve-host` | `"true"` |
| `konghq.com/strip-path` | `"true"` |
| `konghq.com/client-max-body-size` | `"250m"` |

### Mode 2 — HTTPS with Edge TLS Termination (`tls_termination: "edge"`)

A standard Kubernetes `Ingress` resource is created. Kong terminates TLS at its proxy.

Annotations set automatically:

| Annotation | Value |
|-----------|-------|
| `konghq.com/protocols` | `"https"` |
| `konghq.com/https-redirect-status-code` | `"301"` (HTTP → HTTPS redirect) |
| `konghq.com/preserve-host` | `"true"` |
| `konghq.com/strip-path` | `"true"` |
| `konghq.com/client-max-body-size` | `"250m"` |

**Certificate selection — in priority order:**

| Priority | Condition | What happens |
|----------|-----------|--------------|
| 1 (highest) | `use_tls_certificate: "Yes"` | A Kubernetes Secret named `certificate-secret-` followed by a hash is created from `tls.crt` / `tls.key` and referenced in `Ingress.spec.tls[].secretName`. Kong's proxy terminates TLS with exactly that certificate. |
| 2 | `use_tls_certificate: "No"` (default) and a cluster-wide certificate is configured in Kong | `secretName` is left empty. Kong falls back to the default certificate registered via its own KongPlugin or cluster certificate store. |
| 3 (lowest) | `use_tls_certificate: "No"` and no default Kong certificate configured | Kong uses its own built-in self-signed certificate. Acceptable for development/testing only — browsers will show a security warning. |

### Mode 3 — HTTPS with Re-encryption (`tls_termination: "reencrypt"`)

Like edge (Kong terminates the client TLS with the same certificate options), and the `vfunction-nginx` Service gets
`konghq.com/protocol: "https"`: Kong connects to nginx over HTTPS (port 443). nginx serves `tls.crt` / `tls.key`;
Kong doesn't verify it.

### Mode 4 — TLS Passthrough (`tls_termination: "passthrough"`) — ⚠️ NOT SUPPORTED

**Kong passthrough is currently not supported.** Kong's Ingress Controller (KIC) does not
yet register a controller for `TLSRoute` resources (still `v1alpha2`), so the resource
would be silently ignored and no traffic would be routed. The installation stops with an error.

**Workaround:** Use `tls_termination: "edge"` or `"reencrypt"` (Kong terminates TLS) or switch to an
ingress controller that supports TLS passthrough (e.g. Traefik or nginx).

### Kong Ingress Options

#### `server.ingress.kong.class`
- **Type:** String
- **Description:** IngressClass name for Kong.
- **Example Values:** `"kong"`, `"kong-external"`
- **Default:** `"kong"`

#### `server.ingress.kong.additional_annotations`
- **Type:** Array of Objects
- **Description:** Additional annotations for Kong ingress resource.
- **Example:**
```yaml
server:
  ingress:
    kong:
      additional_annotations:
        - key: "konghq.com/strip-path"
          value: "true"
        - key: "konghq.com/protocols"
          value: "https"
```

---

## ALB Ingress — Certificate & TLS Behaviour

The **AWS Load Balancer Controller (ALB)** operates at Layer 7 and always terminates TLS
at the load balancer.

> **Critical difference:** ALB does **not** use Kubernetes TLS Secrets. Certificates are
> managed exclusively through **AWS Certificate Manager (ACM)**. Setting
> `use_tls_certificate: "Yes"` is not supported — it is logged as a warning and ignored.
> You must upload your certificate to ACM before using HTTPS with ALB.

### Mode 1 — Plain HTTP (`server.host` starts with `http://`)

A standard Kubernetes `Ingress` resource is created with no TLS configuration.

Annotations set automatically:

| Annotation | Value |
|-----------|-------|
| `alb.ingress.kubernetes.io/scheme` | `"internet-facing"` (or `"internal"`) |
| `alb.ingress.kubernetes.io/target-type` | `"ip"` |
| `alb.ingress.kubernetes.io/backend-protocol` | `"HTTP"` |
| `alb.ingress.kubernetes.io/healthcheck-path` | `"/"` |
| `alb.ingress.kubernetes.io/load-balancer-attributes` | `"idle_timeout.timeout_seconds=600"` |
| `alb.ingress.kubernetes.io/target-group-attributes` | `"deregistration_delay.timeout_seconds=300"` |

### Mode 2 — HTTPS with Edge TLS Termination (`tls_termination: "edge"`)

Additional annotations set automatically:

| Annotation | Value |
|-----------|-------|
| `alb.ingress.kubernetes.io/listen-ports` | `[{"HTTP": 80}, {"HTTPS": 443}]` |
| `alb.ingress.kubernetes.io/ssl-redirect` | `"443"` |

**Certificate selection — in priority order:**

| Priority | Condition | What happens |
|----------|-----------|--------------|
| 1 (highest) | `certificate_arn` is set to an ACM ARN | `alb.ingress.kubernetes.io/certificate-arn` annotation is set. The ALB serves exactly that certificate. |
| 2 (lowest) | `certificate_arn` is empty (default) | No `certificate-arn` annotation is added. The ALB controller auto-discovers ACM certificates whose domain matches the ingress hostname. If multiple match, AWS picks one arbitrarily — use an explicit ARN to avoid ambiguity. |

> **⚠️ `use_tls_certificate` is ignored for ALB.** You must upload the certificate to ACM
> and either specify its ARN in `ingress.alb.certificate_arn`, or leave it empty for
> ACM hostname auto-discovery.

### Mode 3 — HTTPS with Re-encryption (`tls_termination: "reencrypt"`)

Like edge (the ALB terminates the client TLS with `certificate_arn` or an auto-discovered ACM certificate), and the
ALB connects to nginx over HTTPS: `alb.ingress.kubernetes.io/backend-protocol: HTTPS` and `healthcheck-protocol: HTTPS`.
The ALB doesn't verify nginx's certificate (`tls.crt` / `tls.key`).

### Mode 4 — TLS Passthrough (`tls_termination: "passthrough"`) — ⚠️ NOT SUPPORTED

**ALB passthrough is not supported.** ALB operates at Layer 7 and cannot forward raw TLS
streams. The installation stops with an error.

**Workaround:** Use `tls_termination: "edge"` or `"reencrypt"` (ALB terminates TLS via ACM), or switch to
an AWS Network Load Balancer (NLB) with `external_ingress: "Yes"` / a different ingress controller.

### AWS ALB Ingress Options

#### `server.ingress.alb.scheme`
- **Type:** String
- **Description:** AWS ALB scheme for internet accessibility.
- **Example Values:** `"internet-facing"`, `"internal"`
- **Default:** `"internet-facing"`
- **Options:**
  - **`internet-facing`** - ALB accessible from the internet
  - **`internal`** - ALB accessible only from within VPC

#### `server.ingress.alb.certificate_arn`
- **Type:** String
- **Description:** ARN of AWS ACM certificate for HTTPS.
- **Example Values:** `"arn:aws:acm:us-east-1:123456789012:certificate/12345678-1234-1234-1234-123456789012"`
- **Default:** Empty (auto-discovery from ACM based on hostname)
- **Note:** If not specified, AWS Load Balancer Controller will attempt to find a matching certificate.

#### `server.ingress.alb.additional_annotations`
- **Type:** Array of Objects
- **Description:** Additional annotations for ALB ingress resource.
- **Example:**
```yaml
server:
  ingress:
    alb:
      additional_annotations:
        - key: "alb.ingress.kubernetes.io/target-type"
          value: "ip"
        - key: "alb.ingress.kubernetes.io/healthcheck-path"
          value: "/health"
```

---

## Traefik Ingress — Certificate & TLS Behaviour

Traefik operates in one of three modes, selected automatically based on
`server.ingress.tls_termination` and the URL scheme of `server.host`.

### Mode 1 — HTTPS with Edge TLS Termination (`tls_termination: "edge"`)

A standard Kubernetes `Ingress` resource is created. The annotation
`traefik.ingress.kubernetes.io/router.tls: "true"` routes the request through the HTTPS
entrypoint (default: `websecure`) and Traefik terminates TLS.

**Certificate selection — in priority order:**

| Priority | Condition | What happens |
|----------|-----------|--------------|
| 1 (highest) | `use_tls_certificate: "Yes"` | A Kubernetes Secret named `certificate-secret-` followed by a hash is created from `tls.crt` / `tls.key` and referenced in `Ingress.spec.tls[].secretName`. Traefik serves exactly that certificate. |
| 2 | `use_tls_certificate: "No"` (default) and a default TLSStore is configured in Traefik | `secretName` is left empty. Traefik falls back to the certificate in its built-in `default` TLSStore. |
| 3 (lowest) | `use_tls_certificate: "No"` and no TLSStore default configured | Traefik uses its built-in self-signed certificate ("TRAEFIK DEFAULT CERT"). Acceptable for development/testing only. |

### Mode 2 — TLS Passthrough (`tls_termination: "passthrough"`)

A standard `Ingress` resource is **not** created. Instead, a Traefik-native
**`IngressRouteTCP`** CRD is created with `tls.passthrough: true`. Traefik forwards the
raw TLS stream directly to the backend without decrypting it. No certificate is managed
at the Ingress level.

The `server.ingress.traefik.api_version` field controls which CRD API group is used:

| Value | Traefik version |
|-------|----------------|
| `traefik.io/v1alpha1` | Traefik v3+ (**default**) |
| `traefik.containo.us/v1alpha1` | Traefik v2 (legacy API group) |

### Mode 3 — Plain HTTP (`server.host` starts with `http://`)

A standard `Ingress` is created with no TLS block. No certificate is involved.

### Traefik Ingress Options

#### `server.ingress.traefik.class`
- **Type:** String
- **Description:** IngressClass name for Traefik.
- **Example Values:** `"traefik"`, `"traefik-external"`
- **Default:** `"traefik"`

#### `server.ingress.traefik.entrypoint_http`
- **Type:** String
- **Description:** Name of the Traefik entrypoint that listens for plain HTTP traffic.
- **Example Values:** `"web"`, `"http"`
- **Default:** `"web"`
- **Note:** Must match the entrypoint name configured in your Traefik deployment.

#### `server.ingress.traefik.entrypoint_https`
- **Type:** String
- **Description:** Name of the Traefik entrypoint that listens for HTTPS traffic.
- **Example Values:** `"websecure"`, `"https"`
- **Default:** `"websecure"`
- **Note:** Must match the entrypoint name configured in your Traefik deployment. Used for both edge TLS termination and TLS passthrough (IngressRouteTCP).

#### `server.ingress.traefik.api_version`
- **Type:** String
- **Description:** Kubernetes CRD API version used when creating `IngressRouteTCP` resources (TLS passthrough mode only).
- **Example Values:** `"traefik.io/v1alpha1"`, `"traefik.containo.us/v1alpha1"`
- **Default:** `"traefik.io/v1alpha1"`
- **Options:**
  - **`traefik.io/v1alpha1`** - Traefik v3+ (recommended)
  - **`traefik.containo.us/v1alpha1`** - Traefik v2 (legacy API group)

#### `server.ingress.traefik.additional_annotations`
- **Type:** Array of Objects
- **Description:** Additional annotations for Traefik ingress resource.
- **Example:**
```yaml
server:
  ingress:
    traefik:
      additional_annotations:
        - key: "traefik.ingress.kubernetes.io/router.middlewares"
          value: "default-redirect-https@kubernetescrd"
```

---

## Istio Ingress — Certificate & TLS Behaviour

The Helm chart creates an Istio **`Gateway`** and **`VirtualService`** resource pair.
No standard Kubernetes `Ingress` resource is created.

### Option 1 — New Gateway (`external_gateway: "No"`, default)

A Gateway is created with a selector pointing to the `ingressgateway` controller pod
(or whichever value you set in `gateway.controller`). A VirtualService is also created.

**TLS modes:**

| `tls_termination` | Gateway TLS mode | What the Helm chart does |
|-------------------|-----------------|--------------------------|
| `"edge"` | `SIMPLE` | Sets `CredentialName` to the Secret named by `external_secret_name`. Gateway terminates TLS with that certificate. **`external_secret_name` is mandatory.** |
| `"passthrough"` | `PASSTHROUGH` | No certificate at the Gateway. TLS is forwarded raw to the backend; VirtualService routes via SNI match. |
| `"reencrypt"` | `SIMPLE` | Like edge (**`external_secret_name` is mandatory**), then a `DestinationRule` re-encrypts to nginx's HTTPS port (TLS, `insecureSkipVerify`); the VirtualService routes to port 443. nginx needs `tls.crt` / `tls.key`. |
| `""` / plain HTTP | none | HTTP-only Gateway (port 80). No TLS involved. |

**Certificate requirements for edge TLS:**

> **⚠️ Istio-specific constraint:** Istio Gateways can only read TLS Secrets from the
> **`istio-system` namespace**, not from the vfunction namespace. The Gateway's
> `CredentialName` is set to the value of `external_secret_name` — this Secret must
> already exist in `istio-system`. Create it manually:

```bash
kubectl create secret tls my-vfunction-cert \
  --cert=tls.crt --key=tls.key \
  -n istio-system
```

Then set in `installation.yaml`:
```yaml
server:
  ingress:
    tls_termination: "edge"
    istio:
      gateway:
        external_secret_name: "my-vfunction-cert"
```

> **Note:** Cross-namespace secret access for Istio Gateways requires **Istio v1.17+**
> with Gateway API support enabled. If `external_secret_name` is empty while
> `tls_termination` is `"edge"` or `"reencrypt"` (with an `https://` host), the installation stops with an error.

### Option 2 — External Gateway (`external_gateway: "Yes"`)

Gateway creation is skipped entirely. Only a `VirtualService` is created, referencing
the existing shared gateway at `external_gateway_namespace` / `external_gateway_name`.

Certificate management is **completely outside the Helm chart's scope** — it is handled
by the pre-existing shared gateway configuration.

### Istio Ingress Options

#### `server.ingress.istio.additional_annotations`
- **Type:** Array of Objects (`key` / `value`), or a map
- **Description:** Annotations of the Istio Gateway, VirtualService and DestinationRule created by the chart.
- **Example:**
```yaml
server:
  ingress:
    istio:
      additional_annotations:
        - key: "example.com/team"
          value: "platform"
```

#### `server.ingress.istio.gateway.controller`
- **Type:** String
- **Description:** Custom pod or VM controller selector for Istio gateway.
- **Example Values:** `"ingressgateway"`, `"my-custom-gateway"`
- **Default:** Empty (uses default ingressgateway controller)

#### `server.ingress.istio.gateway.external_gateway`
- **Type:** String
- **Description:** Use an existing external Istio gateway.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`

#### `server.ingress.istio.gateway.external_gateway_name`
- **Type:** String
- **Description:** Name of existing external Istio gateway.
- **Example Values:** `"my-gateway"`, `"shared-gateway"`
- **Required:** When `external_gateway` is `"Yes"`

#### `server.ingress.istio.gateway.external_gateway_namespace`
- **Type:** String
- **Description:** Namespace of existing external Istio gateway.
- **Example Values:** `"istio-system"`, `"networking"`
- **Default:** `"istio-system"`

#### `server.ingress.istio.gateway.external_secret_name`
- **Type:** String
- **Description:** Name of existing TLS secret in istio-system namespace for gateway.
- **Example Values:** `"vfunction-tls-secret"`
- **Note:** Mandatory with an `https://` host and `tls_termination` `"edge"` or `"reencrypt"`, when not using an existing external gateway.

---

## Gateway API (`gateway-api`) - Gloo / kgateway / Envoy Gateway

For clusters that route with the Kubernetes Gateway API and terminate TLS at their own Gateway (Gloo Gateway,
kgateway, Envoy Gateway, Istio, ...). The chart creates only an **`HTTPRoute`** (`gateway.networking.k8s.io/v1`),
attached to your existing Gateway(s). No Gateway, no Ingress, no certificate in the vfunction namespace.

- TLS is terminated at the Gateway; the route sends plain HTTP to the `vfunction-nginx` Service (port 80, ClusterIP).
- Hostnames: the host of `server.host` plus `ingress.additional_hosts`.
- Only `tls_termination: "edge"` is supported.
- The Gateway listener must accept routes from the vfunction namespace (`listeners[].allowedRoutes.namespaces`).
- The route always sets a request timeout (default `600s`). Envoy-based gateways (kgateway, Gloo, Envoy Gateway)
  otherwise end every request after 15 seconds (504), which breaks long uploads and analyses.
- Requires the Gateway API CRDs (`HTTPRoute` v1, `timeouts` field: Gateway API >= v1.2).

```yaml
server:
  host: "https://vfunction.example.com"
  ingress:
    use_ingress: "Yes"
    ingress_type: "gateway-api"
    tls_termination: "edge"
    gateway_api:
      parent_refs:
        - name: "public-gateway"          # your Gateway
          namespace: "gloo-system"        # default: the vfunction namespace
          section_name: "https"           # optional: a listener of the Gateway
      request_timeout: ""                 # optional - default 600s
      additional_annotations:
      #  - key: "example.com/annotation"
      #    value: "value"
```

#### `server.ingress.gateway_api.parent_refs`
- **Type:** Array of `{name, namespace, section_name}`
- **Description:** The Gateways the HTTPRoute is attached to. At least one; `name` is mandatory.

#### `server.ingress.gateway_api.request_timeout`
- **Type:** String (duration)
- **Description:** HTTPRoute `timeouts.request`. `"0s"` disables the timeout.
- **Default:** `"600s"`

#### `server.ingress.gateway_api.additional_annotations`
- **Type:** Array of `{key, value}`
- **Description:** Annotations of the HTTPRoute (e.g. implementation-specific route options).

To route with a gateway that doesn't support the Gateway API (or to manage the route yourself), use
`external_ingress: "Yes"` instead: the chart then creates no routing objects, only the ClusterIP Service
`vfunction-nginx` (HTTP on port 80 with `tls_termination: "edge"`).

---
## Storage Section

Persistent storage configuration for stateful components.

### `server.storage.storage_class`
- **Type:** String
- **Description:** Kubernetes StorageClass name to use for persistent volumes.
- **Example Values:** `"gp2"`, `"standard"`, `"fast-ssd"`, `"cephfs"`
- **Default:** Cluster default StorageClass
- **Note:** The StorageClass must exist in your cluster before installation.

### `server.storage.mysql_persistent_volume`
- **Type:** String
- **Description:** Name of pre-created PersistentVolume for MySQL data (if using static provisioning).
- **Example Values:** `"vfunction-mysql-pv"`
- **Default:** Empty (uses dynamic provisioning)

### `server.storage.mysql_persistent_volume_claim`
- **Type:** String
- **Description:** Name of pre-created PersistentVolumeClaim for MySQL data.
- **Example Values:** `"vfunction-mysql-pvc"`
- **Default:** Empty (creates new PVC)

### `server.storage.mysql_persistent_volume_claim_access_mode`
- **Type:** String
- **Description:** Access mode for MySQL PVC.
- **Example Values:** `"ReadWriteOnce"`, `"ReadWriteMany"`
- **Default:** `"ReadWriteOnce"`
- **Note:** MySQL typically only requires ReadWriteOnce.

### `server.storage.storage_persistent_volume`
- **Type:** String
- **Description:** Name of pre-created PersistentVolume for measurements/application data.
- **Example Values:** `"vfunction-storage-pv"`
- **Default:** Empty (uses dynamic provisioning)

### `server.storage.storage_persistent_volume_claim`
- **Type:** String
- **Description:** Name of pre-created PersistentVolumeClaim for measurements/application data.
- **Example Values:** `"vfunction-storage-pvc"`
- **Default:** Empty (creates new PVC)

### `server.storage.storage_persistent_volume_claim_access_mode`
- **Type:** String
- **Description:** Access mode for storage PVC.
- **Example Values:** `"ReadWriteOnce"`, `"ReadWriteMany"`
- **Default:** `"ReadWriteOnce"`

### `server.storage.lets_encrypt_persistent_volume`
- **Type:** String
- **Description:** Name of pre-created PersistentVolume for Let's Encrypt certificates.
- **Example Values:** `"vfunction-letsencrypt-pv"`
- **Default:** Empty (uses dynamic provisioning)

### `server.storage.lets_encrypt_persistent_volume_claim`
- **Type:** String
- **Description:** Name of pre-created PersistentVolumeClaim for Let's Encrypt certificates.
- **Example Values:** `"vfunction-letsencrypt-pvc"`
- **Default:** Empty (creates new PVC)

### `server.storage.lets_encrypt_persistent_volume_claim_access_mode`
- **Type:** String
- **Description:** Access mode for Let's Encrypt PVC.
- **Example Values:** `"ReadWriteOnce"`, `"ReadWriteMany"`
- **Default:** `"ReadWriteOnce"`

### `server.storage.logs_persistent_volume`
- **Type:** String
- **Description:** Name of pre-created PersistentVolume for logs storage (used when fluentd logging is enabled).
- **Example Values:** `"vfunction-logs-pv"`
- **Default:** Empty (uses dynamic provisioning)
- **Note:** Only relevant when `logging.use_fluentd` is set to `"Yes"`.

### `server.storage.logs_persistent_volume_claim`
- **Type:** String
- **Description:** Name of pre-created PersistentVolumeClaim for logs storage.
- **Example Values:** `"vfunction-logs-pvc"`
- **Default:** Empty (creates new PVC with 50Gi size)
- **Note:** Only relevant when `logging.use_fluentd` is set to `"Yes"`.

### `server.storage.logs_pvc_access_mode`
- **Type:** String
- **Description:** Access mode for logs PVC.
- **Example Values:** `"ReadWriteOnce"`, `"ReadWriteMany"`
- **Default:** `"ReadWriteOnce"`
- **Note:** Only relevant when `logging.use_fluentd` is set to `"Yes"`.

### `server.storage.mysql_pvc_size` / `storage_pvc_size` / `lets_encrypt_pvc_size` / `logs_pvc_size`
- **Type:** String (Kubernetes quantity)
- **Description:** Size of the PVCs the chart creates (only when the matching `*_persistent_volume_claim` is empty).
- **Default:** `"50Gi"`, `"50Gi"`, `"10Mi"`, `"50Gi"`
- **Note:** A PVC can only grow later, and only with a StorageClass that allows volume expansion.

---

## Logging Section

Centralized logging configuration using Fluentd for Kubernetes deployments.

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
- **PVC Size:** 50Gi (default)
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
- Fluentd logging is only available for Kubernetes Helm installations
- Not available for Docker-based or host-based installations
- When disabled, logs are only available via `kubectl logs` (not persisted)
- Disabling fluentd does not delete the logs PVC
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
- **Description:** Index name prefix. Each vFunction service gets its own index: `{prefix}-{service}`. For example with the default prefix: `vfunction-nginx`, `vfunction-mysql`, `vfunction-vfapi`, `vfunction-storage`, `vfunction-parser`.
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
- **Description:** Maximum number of OTLP service replicas (for horizontal pod autoscaling).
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
- **Description:** Maximum number of DM service replicas (for horizontal pod autoscaling).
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
- **Default:** Empty (no S3 backup)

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

## Affinity Section

Pod placement and scheduling configuration.

### `server.affinity.node_affinity`
- **Type:** Array of Objects
- **Description:** Node affinity rules for pod scheduling using requiredDuringSchedulingIgnoredDuringExecution. All the entries that apply to a service are ANDed together (one `nodeSelectorTerm`). `operator` defaults to `In`; `Exists` / `DoesNotExist` don't need `values`.
- **Example:**
```yaml
server:
  affinity:
    node_affinity:
      - key: "node-role.kubernetes.io/vfunction"
        operator: "In"
        values: "true,yes"
        services: "mysql,vfapi-measurements"
      - key: "topology.kubernetes.io/zone"
        operator: "In"
        values: "us-east-1a,us-east-1b"
        services: ""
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
- **Description:** Simple node selector constraints for pod scheduling (nodeSelector).
- **Examples:**

MySQL and storage services on nodes with `disktype=ssd` label, all other services on any node:
```yaml
server:
  affinity:
    node_selectors:
      - key: "disktype"
        value: "ssd"
        services: "mysql,storage"
      - key: "performance"
        value: "high"
        services: "vfapi-measurements"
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
- **Description:** Additional labels to apply to Kubernetes resources (pods and deployments).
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
- **Description:** Additional annotations to apply to Kubernetes resources (pods and deployments).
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
- `nginx` - Nginx reverse proxy
- `storage` - Storage service
- `vfapi-parser` - Parser service
- `vfapi-users` - Users service
- `vfapi-organizations` - Organizations service
- `vfapi-idp` - Identity Provider service
- `vfapi-mcp` - MCP service
- `vfapi-measurements` - Measurements service
- `vfapi-otlp` - OTLP service
- `vfapi-dm` - Data Management service

### `server.affinity.tolerations`
- **Type:** Array of Objects
- **Description:** Tolerations of the pods (standard Kubernetes tolerations), e.g. to run on tainted, dedicated nodes. The optional `services` field (comma-separated, as above) limits an entry to some services; empty = all services.
- **Example:**
```yaml
server:
  affinity:
    tolerations:
      - key: "dedicated"
        operator: "Equal"
        value: "vfunction"
        effect: "NoSchedule"
```

### `server.image_overrides`
- **Type:** Map (component: full image reference)
- **Description:** Use a specific image for a component instead of the image of the registry and version of the installation (e.g. a patched image). Unknown components stop the installation.
- **Components:** `mysql`, `nginx`, `storage`, `fluentd`, `vfapi_parser`, `vfapi_idp`, `vfapi_mcp`, `vfapi_organizations`, `vfapi_measurements`, `vfapi_users`, `vfapi_otlp`, `vfapi_dm`
- **Example:**
```yaml
server:
  image_overrides:
    nginx: "registry.company.com/vfunction/vfunction-nginx-alpine:v5.2.1234-patch1"
```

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
- **Description:** Default ephemeral storage limit for pod containers. This value is used as a minimum for services with dedicated ephemeral storage settings (mysql, measurements, otlp, dm) and as the actual value for other services.
- **Example Values:** `"250M"`, `"500M"`, `"1G"`, `"2G"`
- **Default:** `"1G"`
- **Format:** Use standard Kubernetes resource notation (e.g., `250M`, `1G`, `500Mi`, `2Gi`)
- **Note:** 
  - For services with dedicated `pod_ephemeral_storage` settings, the maximum of the default and the service-specific value is used
  - For other services (nginx, storage, vfapi-users, vfapi-organizations, vfapi-parser, vfapi-idp, vfapi-mcp), this value is used directly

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
- **Note:** Set to "No" to skip setting ephemeral storage resources entirely.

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
- **Options:**
  - **`Always`** - Always pull images (recommended for `latest` tags or development)
  - **`IfNotPresent`** - Pull only if not present locally (recommended for production)
  - **`Never`** - Never pull, use only local images

### `server.security.use_network_policies`
- **Type:** String
- **Description:** Enable Kubernetes NetworkPolicies for pod-to-pod communication restrictions.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`
- **Note:** Requires network plugin support (e.g., Calico, Cilium, Weave Net).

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
  It checks the admin password against the password policy of `server.admin.password` (the value can't be changed later) and refuses to overwrite an existing Secret. Needs bash, `kubectl` (or `oc`) and `ssh-keygen`.
- **With External Secrets Operator:** `examples/external-secret.yaml` in the installation package has the two ExternalSecrets: `vfunction-server-secrets` for `existing_secret` (`refreshInterval: "0"`, never refreshed) and `vfunction-server-rotatable-secrets` for `rotatable_secret`. For AWS Secrets Manager, `examples/aws-secrets-manager-store.yaml` has the `ClusterSecretStore` (`aws-secrets-manager`) and `examples/aws-secrets-manager-policy.json` the IAM policy that External Secrets Operator needs to read the entry (attach it to the role of the ESO ServiceAccount - IRSA or EKS Pod Identity; with a customer-managed KMS key also `kms:Decrypt`).

#### What `existing_secret` protects - and what it doesn't

| Where the credentials are | Inline values (generated by the installation) | `existing_secret` (e.g. with External Secrets Operator) |
|---|---|---|
| The configuration file (`installation.yaml` / Helm values) and Git | yes, in plain text | no |
| The `VfunctionServer` resource / Helm release history (`sh.helm.release.v1.*`) / Argo CD | yes | no - only the name of the Secret |
| ConfigMaps of the installation | yes - some of them (e.g. `CLIENT_SECRET`, `BROWSER_KEY`, `MANAGEMENT_KEY`) | no |
| A Kubernetes Secret in the installation namespace, read by the pods | yes (created by the installation) | yes - your Secret (e.g. `vfunction-server-secrets`, created by ESO) |
| Source of truth | the installation | your secret manager (e.g. AWS Secrets Manager: access audited, rotation, one place for all clusters) |

- **A Kubernetes Secret stays in the namespace.** The vFunction pods read their credentials as environment variables
  from a Secret, so a Secret exists in both cases. External Secrets Operator doesn't remove it - it creates and updates
  it from the secret manager. Its values are base64-encoded, not encrypted: they are protected by Kubernetes RBAC
  (who may `get` / `list` Secrets in the namespace) and by the encryption of the cluster's etcd.
- **Recommended in addition:**
  - Envelope encryption of Kubernetes Secrets with your own KMS key (Amazon EKS: `aws eks associate-encryption-config`
    with `resources: ["secrets"]`; other platforms: the API server's `EncryptionConfiguration`). Re-write the existing
    Secrets once afterwards, so they are encrypted with the key.
  - Restrict `get` / `list` on `secrets` in the installation namespace to the people and tools that need it.
- **Without any Kubernetes Secret** (e.g. the Secrets Store CSI Driver mounting the values as files straight from the
  secret manager) is not supported: the vFunction components read their credentials from environment variables.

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
- **Default:** Empty

### `server.security.proxy.https_proxy`
- **Type:** String
- **Description:** HTTPS proxy URL for outbound connections.
- **Example Values:** `"http://proxy.company.com:8443"`
- **Default:** Empty

### `server.security.proxy.additional_no_proxy`
- **Type:** String
- **Description:** Additional hosts to bypass proxy (comma-separated).
- **Example Values:** `"localhost,127.0.0.1,.svc,.cluster.local,internal.company.com"`
- **Default:** Empty
- **Note:** Common Kubernetes internal addresses (`.svc`, `.cluster.local`) are often automatically excluded.

### `server.security.proxy.use_rate_limiting`
- **Type:** String
- **Description:** Enable rate limiting for API requests in nginx.
- **Example Values:** `"Yes"`, `"No"`
- **Default:** `"No"`

### `server.security.proxy.requests_per_second`
- **Type:** String
- **Description:** Maximum requests per second when rate limiting is enabled.
- **Example Values:** `"10"`, `"20"`, `"50"`, `"100"`
- **Default:** `"10"`

---

## Offline Section

Configuration for offline/air-gapped installations.

### `offline.custom_docker_registry`
- **Type:** String
- **Description:** Custom Docker registry URL for pulling images (for offline/air-gapped installations).
- **Example Values:** `"registry.company.com:5000"`, `"harbor.local/vfunction"`
- **Default:** Empty (uses default public registry)
- **Note:** All vFunction images must be available in this registry before installation.

### `offline.custom_image_pull_secret`
- **Type:** String
- **Description:** Kubernetes secret name for authenticating with custom Docker registry.
- **Example Values:** `"regcred"`, `"pull-secret"`, `"harbor-secret"`
- **Default:** Empty
- **Note:** The secret must exist in the target namespace before installation.
- **Example secret creation:**
```bash
read -rp 'Registry user: ' REGISTRY_USER; read -rsp 'Registry password: ' REGISTRY_PASSWORD; echo
kubectl create secret docker-registry regcred \
  --docker-server=registry.company.com:5000 \
  --docker-username="$REGISTRY_USER" \
  --docker-password="$REGISTRY_PASSWORD" \
  -n vfunction
```

---

## Complete Example Configuration

Below is a complete example showing all major configuration options:

```yaml
server:
  host: "https://vfunction.mydomain.com"
  org_name: "MyCompany"
  admin:
    email: "admin@mycompany.com"
    name: "Admin"
    password: "SecureP@ss1!"

  measurements:
    auto_scaling: "Yes"
    min_number_of_services: "2"
    max_number_of_services: "10"
    max_pod_memory_capacity: "16G"
    max_pod_cpu_capacity: "1"
    pod_ephemeral_storage: "2500M"
    quality_of_service_class: "Burstable"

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

  mysql:
    max_pod_memory_capacity: "4G"
    max_pod_cpu_capacity: "1"
    pod_ephemeral_storage: "1G"
    quality_of_service_class: "Burstable"
    keep_mysql_data_in_installation: "No"

  nginx:
    force_http: "No"
    ipv6_disabled: "No"
    service_type: "ClusterIP"

  ingress:
    use_ingress: "Yes"
    external_ingress: "No"
    tls_termination: "edge"
    use_tls_certificate: "Yes"
    additional_hosts: ""
    ingress_type: "nginx"
    nginx:
      controller_type: "ingress-nginx"
      class: "nginx"
      additional_annotations:
        - key: "nginx.ingress.kubernetes.io/proxy-body-size"
          value: "100m"

  storage:
    storage_class: "gp2"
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
    use_fluentd: "Yes"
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
      quality_of_service_class: "Burstable"
    dm:
      min_number_of_services: "1"
      max_number_of_services: "10"
      max_pod_memory_capacity: "8G"
      max_pod_cpu_capacity: "1"
      pod_ephemeral_storage: "1G"
      quality_of_service_class: "Burstable"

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
    use_network_policies: "No"
    proxy:
      http_proxy: "http://proxy.company.com:8080"
      https_proxy: "http://proxy.company.com:8443"
      additional_no_proxy: "internal.company.com"
      use_rate_limiting: "No"
      requests_per_second: "10"

offline:
  custom_docker_registry: ""
  custom_image_pull_secret: ""
```

---

## Minimal Required Configuration

The minimal configuration required for installation:

```yaml
server:
  host: "https://vfunction.mydomain.com"
  org_name: "MyCompany"
  admin:
    email: "admin@mycompany.com"
    name: "Admin"
    password: "SecureP@ss1!"
```

All other options will use default values.

---

## Configuration File Location

The installation configuration file is located at:
```
config/installation.yaml
```

---

## Installation Commands

### Standard Installation

Run the scripts from the extracted package directory:

```bash
tar -xzf vfunction-server-installation-helm-kubernetes.v5.2.2284.tgz
cd vfunction-server-for-kubernetes
./install.sh -n vfunction
```

**Parameters:**
- `-n vfunction` - Kubernetes namespace (required, will be created if doesn't exist)
- `-i vfunction-server` - Helm release name (optional, default: `vfunction-server`)
- `-d` - Dry run (optional, see below)

**Example:**
```bash
./install.sh -n vfunction
```

**Important:** If the server is already installed in the namespace, `install.sh` asks you to type `continue`, and then
deletes the server Deployments and PVCs - all the data is lost. Use `upgrade.sh` for an installed server.

### Dry Run (Preview Generated YAML)

```bash
./install.sh -n vfunction -d
```

This generates all Kubernetes manifests without applying them to the cluster.

### Upgrade Existing Installation

Before upgrading:
1. Make sure there is at least 1 GB free where you put the new package.
2. Copy the MySQL dumps out of the cluster (see "Backup Before Upgrade" in [Important Notes](#important-notes)).
3. In the vFunction UI, download a measurement of each application: select the application, open the **Analysis**
   tab, hover over **Measurements** and select **Download Measurement**.
4. Extract the new package next to the existing `vfunction-server-for-kubernetes/` directory, on the machine with
   `kubectl` access to the cluster. You don't need to back up the old directory: the upgrade takes the configuration
   from the cluster.

```bash
tar -xzf vfunction-server-installation-helm-kubernetes.v5.2.2284.tgz
cd vfunction-server-for-kubernetes
./upgrade.sh -n vfunction
```

Use the same `-n vfunction` and `-i vfunction-server` as the installation. `upgrade.sh` also applies configuration
changes in `config/installation.yaml`.

`./upgrade.sh -n vfunction -d` shows the manifests of the upgrade (with the configuration merged from the cluster)
without changing anything: the package files, the PVCs and the Deployments are left as they are.

**Note:** The upgrade script preserves existing data and performs rolling updates. On the first run from a new
package, it restores the configuration and the generated credentials from the cluster (ConfigMap
`vfunction-server-configuration`) and merges them into `config/installation.yaml` of the new package. The cluster
values take precedence, so edit the file only after that first run.

### Uninstall

```bash
./utils/helm uninstall vfunction-server -n vfunction
```

**Important:** This does not delete PersistentVolumeClaims (they have `helm.sh/resource-policy: keep`). Delete them
manually only to wipe all the data:
```bash
kubectl delete pvc -n vfunction -l app=vfunction-server
```

---

## Kubernetes-Specific Features

### Ingress Controllers

vFunction supports multiple ingress controllers:

#### NGINX Ingress Controller
Most common choice for Kubernetes. Two variants are supported:
- **Community ingress-nginx:** Open-source Kubernetes ingress-nginx controller
- **NGINX Inc. controller:** Commercial NGINX Ingress Controller

**Installation:**
```bash
# Community ingress-nginx
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.0/deploy/static/provider/cloud/deploy.yaml

# Check status
kubectl get pods -n ingress-nginx
```

#### AWS Application Load Balancer (ALB)
For AWS EKS clusters using AWS Load Balancer Controller.

**Prerequisites:**
- AWS Load Balancer Controller must be installed
- IAM roles and policies configured
- VPC and subnet tags set correctly

**Example configuration:**
```yaml
server:
  ingress:
    ingress_type: "alb"
    alb:
      scheme: "internet-facing"
      certificate_arn: "arn:aws:acm:us-east-1:123456789012:certificate/..."
```

#### Istio Service Mesh
For clusters using Istio service mesh.

**Prerequisites:**
- Istio must be installed and configured
- Istio ingress gateway deployed

**Example configuration:**
```yaml
server:
  ingress:
    ingress_type: "istio"
    istio:
      gateway:
        controller: "ingressgateway"
```

#### Kong Ingress Controller
For clusters using Kong API Gateway.

**Prerequisites:**
- Kong Ingress Controller must be installed

### Storage Classes

Different cloud providers offer different storage classes:

**AWS EKS:**
- `gp2` / `gp3` - General Purpose SSD
- `io1` / `io2` - Provisioned IOPS SSD
- `st1` - Throughput Optimized HDD
- `efs-sc` - Elastic File System (for RWX)

**Google GKE:**
- `standard` - Standard Persistent Disk
- `standard-rwo` - Standard PD (ReadWriteOnce)
- `premium-rwo` - SSD Persistent Disk

**Azure AKS:**
- `default` / `managed-premium` - Premium SSD
- `azurefile` - Azure Files (for RWX)
- `azurefile-premium` - Premium Azure Files

**On-Premise / Bare Metal:**
- `local-path` - Local path provisioner
- `nfs` - NFS storage
- `ceph-rbd` / `cephfs` - Ceph storage

### Resource Requirements

**Minimum Cluster Requirements:**
- **Nodes:** 3 worker nodes (for high availability)
- **CPU:** 8 cores total (across all nodes)
- **Memory:** 16 GB total (across all nodes)
- **Storage:** 200 GB persistent storage

**Recommended Production Requirements:**
- **Nodes:** 5+ worker nodes
- **CPU:** 16+ cores total
- **Memory:** 32+ GB total
- **Storage:** 500 GB+ persistent storage with SSD

**CPU and memory of the vFunction pods:** the cluster must support a maximum of 40 GB RAM and 11 CPU, with a
minimum of 2.75 GB RAM and 1.375 CPU.

**Persistent storage by number of applications** (MySQL + storage PVCs together):

| Applications | Storage |
|--------------|---------|
| 1-2 | 100 GB |
| 3-7 | 200 GB |
| 8+ | 500 GB |

Set the sizes with `server.storage.mysql_pvc_size` and `server.storage.storage_pvc_size` (default `50Gi` each).

### Network Policies

When enabling network policies (`use_network_policies: "Yes"`):

**Supported Network Plugins:**
- **Calico** - Most feature-rich, supports Kubernetes and Calico policies
- **Cilium** - eBPF-based, high performance
- **Weave Net** - Simple to deploy and configure
- **Canal** - Combination of Flannel and Calico

**Not Supported:**
- **Flannel** - Does not support NetworkPolicies
- **kubenet** (Azure default) - Limited support

**Check network plugin:**
```bash
kubectl get pods -n kube-system | grep -E 'calico|cilium|weave|canal'
```

---

## Air-Gapped / Offline Installation

For air-gapped Kubernetes clusters without internet access:

### Step 1: Mirror Images

Use the offline package (`vfunction-server-offline-installation-helm-kubernetes`), on a machine with Docker and at
least 5 GB free, from the extracted `vfunction-server-for-kubernetes` directory:

```bash
bash offline/load-offline-images.sh -l    # list the images
```

Set the internal registry first (Step 2), then load the images:

| Option | Action |
|--------|--------|
| `-p` | Extract the images from the package and push them to the internal registry |
| `-m` | Mirror the images to the internal registry directly from Docker Hub |
| `-e` | Only extract the images to the local machine |

Each image is checked with the vFunction key of the package before it is loaded or pushed, and `-p` / `-m` copy its
signature and SBOM attestations with it, for the check of `install.sh` (see [Image Signature Check](#image-signature-check)).

### Step 2: Set the Registry and the Image Pull Secret

`offline/init.sh` sets `offline.custom_docker_registry` and `offline.custom_image_pull_secret` in
`config/installation.yaml`, and with `-c` creates the docker-registry pull secret:

```bash
read -rp 'Registry user: ' REGISTRY_USER; read -rsp 'Registry password: ' REGISTRY_PASSWORD; echo
bash offline/init.sh -r registry.company.com:5000/vfunction -s regcred \
  -c -u "$REGISTRY_USER" -p "$REGISTRY_PASSWORD" -e admin@example.com -n vfunction
```

`-s` defaults to `vfunction-server-image-pull-secret`. Without `-c`, create the secret with that name yourself.
`init.sh` also writes the registry into `offline/load-offline-images.sh`, so run it before loading the images.

### Step 3: Configure Installation

After `offline/init.sh`, `config/installation.yaml` contains:

```yaml
offline:
  custom_docker_registry: "registry.company.com:5000/vfunction"
  custom_image_pull_secret: "regcred"
```

Then push the images: `bash offline/load-offline-images.sh -p` (or `-m`).

### Step 4: Install

```bash
./install.sh -n vfunction
```
### Image Signature Check

`install.sh` and `upgrade.sh` check the vFunction signature of every image of the installation before they deploy
anything, with the public key of the package (`utils/vfunction-cosign.pub`). They check the images in the registry the
cluster pulls from (`offline.custom_docker_registry` included), with the docker / podman login of the machine that runs the script,
and with the image pull secret of the installation when the registry refuses that login. A failed check stops the
installation / upgrade, and nothing is deployed.

- **Private registry or mirror:** copy the images with their signatures - `offline/load-offline-images.sh -p` / `-m`
  (offline package) or `cosign copy`. `docker push`, `skopeo copy` and `oc image mirror` copy only the images.
- **`--skip-image-verification`** (`install.sh`, `upgrade.sh`, `offline/load-offline-images.sh`) skips the check. Not
  recommended: use it only once you know why the check failed.
- To check the images yourself, read their SBOMs, or enforce the signatures in the cluster with Kyverno, see "Verify the images" in the release notes and the [installation guide](server-kubernetes-helm.md#3-verify-the-package-recommended).

---

## Ingress Examples

### NGINX Ingress with Custom Annotations

```yaml
server:
  host: "https://vfunction.mydomain.com"
  ingress:
    use_ingress: "Yes"
    ingress_type: "nginx"
    tls_termination: "edge"
    use_tls_certificate: "Yes"
    nginx:
      controller_type: "ingress-nginx"
      class: "nginx"
      additional_annotations:
        - key: "nginx.ingress.kubernetes.io/proxy-body-size"
          value: "100m"
        - key: "nginx.ingress.kubernetes.io/proxy-read-timeout"
          value: "3600"
        - key: "nginx.ingress.kubernetes.io/proxy-send-timeout"
          value: "3600"
        - key: "nginx.ingress.kubernetes.io/ssl-redirect"
          value: "true"
```

### AWS ALB Ingress

```yaml
server:
  host: "https://vfunction.mydomain.com"
  ingress:
    use_ingress: "Yes"
    ingress_type: "alb"
    tls_termination: "edge"
    alb:
      scheme: "internet-facing"
      certificate_arn: "arn:aws:acm:us-east-1:123456789012:certificate/abc123"
      additional_annotations:
        - key: "alb.ingress.kubernetes.io/target-type"
          value: "ip"
        - key: "alb.ingress.kubernetes.io/healthcheck-path"
          value: "/health"
        - key: "alb.ingress.kubernetes.io/listen-ports"
          value: '[{"HTTP": 80}, {"HTTPS": 443}]'
```

### Istio Gateway

```yaml
server:
  host: "https://vfunction.mydomain.com"
  ingress:
    use_ingress: "Yes"
    ingress_type: "istio"
    tls_termination: "edge"
    istio:
      gateway:
        controller: "ingressgateway"
        external_gateway: "No"
        external_secret_name: "vfunction-tls-secret"
```

---

## Troubleshooting

### Check Installation Status

```bash
# Check all pods
kubectl get pods -n vfunction

# Check pod details
kubectl describe pod -n vfunction -l app=vfunction-vfapi-measurements   # the pods of one component, e.g. vfunction-vfapi-measurements

# Check logs
kubectl logs deploy/vfunction-vfapi-measurements -n vfunction

# Check events
kubectl get events -n vfunction --sort-by='.lastTimestamp'
```

### Common Issues

#### Pods in Pending State
**Cause:** Insufficient resources or unbound PVCs

**Solution:**
```bash
# Check node resources
kubectl describe nodes

# Check PVC status
kubectl get pvc -n vfunction

# Check storage class
kubectl get storageclass
```

#### ImagePullBackOff
**Cause:** Cannot pull Docker images

**Solution:**
```bash
# Check image pull secret
kubectl get secret regcred -n vfunction -o yaml     # the image pull secret, here regcred

# Verify registry access
kubectl run test --image=registry.company.com:5000/vfunction/vfunction-nginx:latest -n vfunction --restart=Never
```

#### CrashLoopBackOff
**Cause:** Application error or misconfiguration

**Solution:**
```bash
# Check logs
kubectl logs deploy/vfunction-vfapi-measurements -n vfunction

# Check previous logs if pod restarted
kubectl logs deploy/vfunction-vfapi-measurements -n vfunction --previous
```

#### vfapi Pods Fail With "One of the given keys is nil"
**Cause:** The configuration has no `generated.controllers_key` (or `browser_key` / `management_key`) - seen on
installations created with version 4.2.

**Solution:** Upgrade with `upgrade.sh` from a new package. It takes the missing key from the running installation
(ConfigMap `vfapi-custom-env.list`), or creates a new one when it is empty there too.

#### Ingress Not Working
**Cause:** Ingress controller issues or DNS misconfiguration

**Solution:**
```bash
# Check ingress
kubectl describe ingress -n vfunction

# Check ingress controller logs
kubectl logs -n ingress-nginx -l app.kubernetes.io/component=controller

# Test service directly
kubectl port-forward svc/vfunction-nginx 8080:80 -n vfunction
```

---

## Important Notes

1. **Namespace:** The namespace will be created if it doesn't exist during installation.

2. **Helm Release Name:** Default release name is `vfunction-server`. Use the `-i` flag to customize it, and pass the
   same `-i` to `upgrade.sh`.

3. **Persistent Storage:** PVCs are not automatically deleted during uninstall. Delete manually to reclaim storage.

4. **Ingress Controller:** Must be installed before vFunction installation if using ingress.

5. **DNS Configuration:** Ensure DNS record points to ingress controller or load balancer IP/hostname.

6. **TLS Certificates:** When using custom certificates:
   - Must be PEM-encoded
   - Certificate chain should include intermediate certificates
   - Private key must not be password-protected

7. **External MySQL:** When using external MySQL:
   - Database must be accessible from Kubernetes cluster
   - MySQL version must be compatible (5.7 or 8.0)
   - User must have full privileges on the database

8. **Upgrade Strategy:** Always use the `upgrade.sh` script instead of reinstalling.

9. **Backup Before Upgrade:** The MySQL pod keeps its dumps (`dump-…sql.tgz`, named after the time and the version; the last 20 files)
   in `/opt/vfunction/backups` on the MySQL PVC, and creates a `…-pre-upgrade-to-` dump (with the new version) itself before it
   upgrades the database. Copy the dumps out of the cluster before upgrading:
   ```bash
   MYSQL_POD=$(kubectl get pods -n vfunction -o name | grep vfunction-mysql | head -1 | cut -d/ -f2)
   kubectl cp -c vfunction-mysql vfunction/$MYSQL_POD:/opt/vfunction/backups ./vfunction-mysql-backups
   ```

10. **Resource Quotas:** Ensure namespace has sufficient resource quotas:
    ```bash
    kubectl describe resourcequota -n vfunction
    ```

11. **Network Policies:** When enabling network policies, ensure cluster network plugin supports them.

12. **Monitoring:** Consider integrating with Prometheus/Grafana for production monitoring.

---

## Advanced Configuration

### Custom Resource Limits

Set the pod resources in `config/installation.yaml`, not in the Helm values: the scripts generate
`config/helm/custom-values.yaml` from `installation.yaml` on every run, so manual edits there are lost.

| Pods | Limit keys | QoS key |
|------|------------|---------|
| `vfunction-mysql` | `server.mysql.max_pod_memory_capacity`, `max_pod_cpu_capacity`, `pod_ephemeral_storage` | `server.mysql.quality_of_service_class` |
| `vfunction-vfapi-measurements` | `server.measurements.max_pod_memory_capacity`, `max_pod_cpu_capacity`, `pod_ephemeral_storage` | `server.measurements.quality_of_service_class` |
| `vfunction-vfapi-otlp` | `server.distributed.otlp.max_pod_memory_capacity`, `max_pod_cpu_capacity`, `pod_ephemeral_storage` | `server.distributed.otlp.quality_of_service_class` |
| `vfunction-vfapi-dm` | `server.distributed.dm.max_pod_memory_capacity`, `max_pod_cpu_capacity`, `pod_ephemeral_storage` | `server.distributed.dm.quality_of_service_class` |
| All the other pods (nginx, storage, fluentd, vfapi-parser, vfapi-users, vfapi-organizations, vfapi-idp, vfapi-mcp) | `server.resources.default_pod_memory_capacity`, `default_pod_cpu_capacity`, `default_pod_ephemeral_storage` | `server.resources.quality_of_service_class` |

Example - MySQL with 8 GB memory and 2 CPUs:

```yaml
server:
  mysql:
    max_pod_memory_capacity: "8G"
    max_pod_cpu_capacity: "2"
    quality_of_service_class: "Burstable"
```

Then apply the change on the installed server (the data is kept):
```bash
./upgrade.sh -n vfunction
```

How the values become requests and limits:
- Write memory and ephemeral storage with `G` / `M` (e.g. `"8G"`, `"2500M"`): the chart appends `i` (`8Gi`), so
  `"8Gi"` would render as the invalid `8Gii`. CPU is a number of cores (e.g. `"2"`) or millicores (e.g. `"500m"`).
- The values are the **limits**. The **requests** depend on the QoS class:
  - `Burstable` (default): the smaller of the limit and a minimum - CPU `125m`; memory `1Gi` for MySQL, OTLP and DM,
    `2500Mi` for measurements, `250Mi` for the other pods.
  - `Guaranteed`: requests = limits. The cluster must have that much free capacity for every pod.
  - `BestEffort`: no CPU / memory requests or limits (only ephemeral storage).
- `server.resources.set_pod_resources: "No"` removes all requests and limits.
  `set_pod_memory_capacity_resource`, `set_pod_cpu_capacity_resource` and `set_pod_ephemeral_storage_resource`
  turn off one resource type. These switches apply to all the pods.
- The measurements, OTLP and DM pods are scaled by a HorizontalPodAutoscaler on CPU usage, between
  `min_number_of_services` and `max_number_of_services` of their sections. Size the cluster for the maximum number
  of pods multiplied by their limits.

See [Measurements Section](#measurements-section), [MySQL Section](#mysql-section),
[Distributed Section](#distributed-section) and [Resources Section](#resources-section) for each key.

### Multiple Environments

Maintain separate configuration files for different environments:

```bash
config/
├── installation.yaml                     # Template
├── installation-dev.yaml                 # Development
├── installation-staging.yaml             # Staging
└── installation-production.yaml          # Production
```

Install specific environment:
```bash
cp config/installation-production.yaml config/installation.yaml
./install.sh -n vfunction-prod
```

---

## Support

For issues or questions:
- Collect the logs: `./scripts/collect-logs.sh -n vfunction` puts the state and the logs of the installation into one
  `.tgz` (read-only; no Secrets, no ConfigMaps) - send it to vFunction support
- Check logs: `kubectl logs deploy/vfunction-vfapi-measurements -n vfunction`
- Review events: `kubectl get events -n vfunction`
- Contact vFunction support with:
  - Kubernetes version: `kubectl version`
  - Helm version: `helm version`
  - Installation configuration
  - Pod status and logs
