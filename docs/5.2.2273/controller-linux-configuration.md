# Controller Installation Configuration Reference — Linux

_For vFunction 5.2.2273. Last updated 2027-01-01._

This document is a complete reference for the configuration options used by the vFunction controller host installation on **standard Linux** packages:

| Package | Mode | Notes |
|---------|------|-------|
| `vfunction-controller-installation.v$VERSION.tgz` | sudo (root) | Installs under `/` (`/opt/vfunction`, `/etc/sysconfig/vfunction`, `/var/log/vfunction`) |
| `vfunction-controller-sudo-less-installation.v$VERSION.tgz` | sudo-less | Installs everything under the extracted `vfunction/` folder |
| `vfunction-controller-arm-installation.v$VERSION.tgz` | sudo (ARM64) | Same as sudo, with ARM binaries |
| `vfunction-controller-arm-sudo-less-installation.v$VERSION.tgz` | sudo-less (ARM64) | Same as sudo-less, with ARM binaries |

In the commands and paths below, `$BASE_DIR` is empty for the sudo package and the extracted `vfunction` folder for
the sudo-less packages, `$BASE_CONFIG_DIR` is `$BASE_DIR/etc/sysconfig/vfunction`, `$LOG_DIR` is the logs folder
(`$BASE_DIR/var/log/vfunction`, or `general.custom_logs_folder`), `$INSTANCE` is the name of an instance and
`$VERSION` the version of the package, as in its file name. Set them in your shell to run the commands as they are,
for example:

```bash
VERSION=5.2.2273
INSTANCE=orders-agent
BASE_DIR=                                   # the sudo package; sudo-less: the extracted folder, e.g. BASE_DIR=/opt/apps/vfunction
BASE_CONFIG_DIR=$BASE_DIR/etc/sysconfig/vfunction
LOG_DIR=$BASE_DIR/var/log/vfunction
```

Other platforms have their own reference: [Windows](controller-windows-configuration.md), [Alpine](controller-alpine-configuration.md), [Restricted (legacy Linux)](controller-restricted-linux-configuration.md).

## Concepts

- **Instance** – one controller configuration. Each instance has its own `installation.yaml`, runs in exactly one **mode**, and has one **type**.
- **Mode** – `agent` (runtime agent that you attach to your application) or `viper` (static analysis service that scans your binaries). Chosen when the instance is created.
- **Type** – `java` or `dotnet`. Chosen when the instance is created.
- The package ships two ready-made instances in **agent** mode: `default-java` and `default-dotnet`. Create more with:
  ```bash
  bash create-instance.sh -i $INSTANCE -t java -a   # agent mode (-t dotnet for .NET)
  bash create-instance.sh -i $INSTANCE -t java -v   # viper mode (-t dotnet for .NET)
  ```
  Long options (`--instance`, `--type`, `--agent-mode`, `--viper-mode`) work too.
- **Which application instances to profile:** each profiled application instance needs its own agent-mode instance, also when several run on the same machine (for example several Tomcat instances). If the application runs as several identical instances behind a load balancer, the agent is needed on only one of them. If the application's instances each do a different job, install the agent on each instance ([best practices](https://kb.vfunction.com/installations/prerequisites/installation-best-practices)).
- There are two configuration files:
  - `installation.yaml` – per instance (server connection, agent/viper settings).
  - `global.yaml` – shared by all instances on the machine (logs folder, intervals, proxy).

The options available in `installation.yaml` depend on the mode and type. The **Applies to** field of each option below shows where it is used.

## Requirements for the Java agent

From the vFunction knowledge base ([sudo](https://kb.vfunction.com/installations/prerequisites/mono-dynamic-agent/java/host/linux-sudo) and [sudo-less](https://kb.vfunction.com/installations/prerequisites/mono-dynamic-agent/java/host/linux-sudoless) Java Linux dynamic agent prerequisites):

- **Operating systems:** Alpine, Debian, CentOS 8+, Fedora, RHEL 7+, SUSE 12+ and Ubuntu 14+. For Alpine, use the [Alpine package](controller-alpine-configuration.md).
- **Application servers:** Apache Tomcat 6+, Eclipse Jetty 9.4.20+, IBM WebSphere 8.5.5+, IBM WebSphere Liberty 22+, Open Liberty 21+, Oracle WebLogic 10.3.6+, Payara 5.2020+, Red Hat JBoss 7.2+ and WildFly 14.0.1+. Set [`agent.application_server`](#agentapplication_server) to the matching value, or to `other`.
- **JVMs:** Amazon Corretto 8, 11 and 17, Azul Zulu 8 and 11, IBM J9 8.0.3+, Oracle HotSpot / OpenJDK 8, 9, 11 and 17, OpenJ9 8, 11 and 17, and SAPMachine 8 and 11. Set [`agent.application_java_version`](#agentapplication_java_version) to the Java version of the application. For an application on Java 6 or 7, check with vFunction support before you install.
- **Free resources** for the agent on the application's machine: 1 vCPU and 1 GB RAM.
- **Network:** the machine must reach the vFunction server on the port the server uses (80 or 443).
- **Startup time:** the agent can slow down the application's startup. If something restarts the application when it starts too slowly, double that timeout.
- **JVM options:** know where the application's JVM options (or environment variables) are set. The agent's arguments from `vmargs-examples` are added there.
- **Permissions:** the user that runs the Java application must be able to read the agent files and write the agent's logs. See [Troubleshooting: the Java agent](#troubleshooting-the-java-agent).

## Requirements for viper (static analysis)

From the vFunction knowledge base ([Java viper prerequisites](https://kb.vfunction.com/installations/prerequisites/mono-static-agent/java/host/linux-sudoless), [Java](https://kb.vfunction.com/installations/prerequisites/mono-static-agent/java/container/linux-envvars) and [.NET](https://kb.vfunction.com/installations/prerequisites/mono-static-agent/dotnet/container/linux) viper in a container):

- **Binaries:** the application's JARs, WARs or EARs (Java) or assemblies (.NET), copied to the machine (or image) where viper runs. List them in [`viper.archives`](#viperarchives) / [`viper.assemblies`](#viperassemblies).
- **One viper per vFunction application.** If the application's binaries are on several machines, bring them all to one machine and run one viper there ([best practices](https://kb.vfunction.com/installations/prerequisites/installation-best-practices)).
- **Free CPU and RAM for viper**, by the number of classes in the application's namespaces:

  | Classes in namespace(s) | Free vCPU | Free RAM |
  |---|---|---|
  | Less than 8k | 2 | 2 GB |
  | 8k to 20k | 2 | 4 GB |
  | 20k to 100k | 2 | 8 GB |

  The Java viper's heap is set with [`viper.jvm_memory_params`](#viperjvm_memory_params) (default `-Xms300m -Xmx3g -Xss50m`).
- **Network:** the machine must reach the vFunction server on the port the server uses (80 or 443).

## Configuration Options Tree

**🌍 [Global (`global.yaml`)](#global-configuration-globalyaml)**
- [`general.custom_logs_folder`](#generalcustom_logs_folder)
- [`general.custom_sleep_after_service_start`](#generalcustom_sleep_after_service_start)
- [`general.custom_sleep_after_service_stop`](#generalcustom_sleep_after_service_stop)
- [`general.skip_server_certificate_check`](#generalskip_server_certificate_check)
- [`controller.poll_interval_secs`](#controllerpoll_interval_secs)
- [`controller.upload_interval_secs`](#controllerupload_interval_secs)
- [`viper.use_machine_java_for_viper`](#viperuse_machine_java_for_viper)
- [`proxy.http_proxy`](#proxyhttp_proxy)
- [`proxy.https_proxy`](#proxyhttps_proxy)
- [`proxy.no_proxy`](#proxyno_proxy)

**🔌 [Controller](#controller-section)**
- [`controller.name`](#controllername)
- [`controller.host`](#controllerhost)
- [`controller.org_id`](#controllerorg_id)
- [`controller.app_id`](#controllerapp_id)
- [`controller.client_id`](#controllerclient_id)
- [`controller.client_secret`](#controllerclient_secret)
- [`controller.type`](#controllertype)
- [`controller.tags`](#controllertags)
- [`controller.instrconf_additions.inclusions`](#controllerinstrconf_additionsinclusions)
- [`controller.instrconf_additions.exclusions`](#controllerinstrconf_additionsexclusions)
- [`controller.client_certificate.crt`](#controllerclient_certificatecrt)
- [`controller.client_certificate.key`](#controllerclient_certificatekey)
- [`controller.json_auth`](#controllerjson_auth)

**🏗️ [Server Application](#server-application-section)**
- [`server_application.name`](#server_applicationname)
- [`server_application.include_classes`](#server_applicationinclude_classes)
- [`server_application.allowed_users`](#server_applicationallowed_users)
- [`server_application.new_user_default_password`](#server_applicationnew_user_default_password)
- [`server_application.server_username`](#server_applicationserver_username)
- [`server_application.server_password`](#server_applicationserver_password)

**☕ [Agent — Java](#agent-section--java)**
- [`agent.application_server`](#agentapplication_server)
- [`agent.disable_jdbc`](#agentdisable_jdbc)
- [`agent.disable_spring`](#agentdisable_spring)
- [`agent.application_java_version`](#agentapplication_java_version)
- [`agent.add_pid_to_log_file`](#agentadd_pid_to_log_file)
- [`agent.override_properties`](#agentoverride_properties)
- [`agent.native_conf`](#agentnative_conf)

**🟣 [Agent — .NET](#agent-section--net)**
- [`agent.log_level`](#agentlog_level)
- [`agent.add_pid_to_log_file`](#agentadd_pid_to_log_file-1)
- [`agent.enable_rejit`](#agentenable_rejit)
- [`agent.disable_db` / `disable_files` / `disable_sockets`](#agentdisable_db--disable_files--disable_sockets)

**🔍 [Viper — Java](#viper-section--java)**
- [`viper.archives`](#viperarchives)
- [`viper.spring.custom_context_roots`](#viperspringcustom_context_roots)
- [`viper.spring.root_bean_classes`](#viperspringroot_bean_classes)
- [`viper.jvm_memory_params`](#viperjvm_memory_params)
- [`viper.debug_mode`](#viperdebug_mode)
- [`viper.trace_mode`](#vipertrace_mode)

**🔍 [Viper — .NET](#viper-section--net)**
- [`viper.assemblies`](#viperassemblies)
- [`viper.detect_convention_routes`](#viperdetect_convention_routes)

## Table of Contents
- [Requirements for the Java agent](#requirements-for-the-java-agent)
- [Requirements for viper (static analysis)](#requirements-for-viper-static-analysis)
- [Global Configuration (`global.yaml`)](#global-configuration-globalyaml)
- [Controller Section](#controller-section)
- [Server Application Section](#server-application-section)
- [Agent Section — Java](#agent-section--java)
- [Agent Section — .NET](#agent-section--net)
- [Viper Section — Java](#viper-section--java)
- [Viper Section — .NET](#viper-section--net)
- [Environment Variable Overrides](#environment-variable-overrides)
- [Scripts Reference](#scripts-reference)
- [Complete Example Configurations](#complete-example-configurations)
- [Minimal Required Configuration](#minimal-required-configuration)
- [Configuration File Locations](#configuration-file-locations)
- [Important Notes](#important-notes)
- [Troubleshooting: the Java agent](#troubleshooting-the-java-agent)

---

## Global Configuration (`global.yaml`)

Settings shared by all instances on the machine.

### `general.custom_logs_folder`
- **Type:** String
- **Description:** Custom folder for all controller logs (installation log and per-instance logs under `instances/$INSTANCE/`). The folder is also written into the agent log paths of the generated `vmargs-examples`.
- **Example Values:** `"/data/vfunction/logs"`
- **Default:** `$BASE_DIR/var/log/vfunction` (`/var/log/vfunction` for the sudo package)

### `general.custom_sleep_after_service_start`
- **Type:** Integer (seconds)
- **Description:** How long to wait after starting the viper service before checking that its process is running. Increase on slow machines if the installation reports that viper failed to start although it eventually does.
- **Example Values:** `5`, `10`
- **Default:** `1`

### `general.custom_sleep_after_service_stop`
- **Type:** Integer (seconds)
- **Description:** How long to wait after stopping the viper service before checking that its process is gone (it is killed with `kill -9` if it is still running).
- **Example Values:** `3`, `5`
- **Default:** `1`

### `general.skip_server_certificate_check`
- **Type:** Boolean
- **Description:** Whether the installation's own requests to the server (the connectivity check of `install.sh` / `upgrade.sh` / `restart-controller.sh` and the automatic application creation) skip the check of the server's TLS certificate. By default (`true`) the check is skipped (`curl -k` / `wget --no-check-certificate`), as in older packages, so servers with self-signed or internal-CA certificates keep working. Set it to `false` to check the certificate. This is more secure: the client credentials and the server password are then sent only to a server whose certificate this machine trusts. With `false`, a self-signed or internal-CA server certificate must be trusted on this machine (add the CA to its trusted certificates). Any value other than `false` skips the check.
- **Example Values:** `true`, `false`
- **Default:** `true`

### `controller.poll_interval_secs`
- **Type:** Integer (seconds)
- **Description:** How often the agent/viper polls the vFunction server for instructions. Written to `poll_interval_secs` in the generated `conf.json`.
- **Example Values:** `5`, `30`
- **Default:** `5`

### `controller.upload_interval_secs`
- **Type:** Integer (seconds)
- **Description:** How often the agent uploads collected data to the server. Written to `upload_interval_secs` in the agent `conf.json`.
- **Applies to:** agent mode
- **Example Values:** `15`, `60`
- **Default:** `15`

### `viper.use_machine_java_for_viper`
- **Type:** Boolean or String (path)
- **Description:** Which Java runtime runs a Java viper instance.
  - `false` – use the OpenJ9 JRE bundled with the package (extracted to `$BASE_DIR/opt/vfunction/j9/jre`).
  - `true` – use the `java` found in `PATH` (installation fails if none is found).
  - `/path/to/bin/java` – use this Java binary (installation fails if the file doesn't exist).
- **Applies to:** viper mode, Java
- **Example Values:** `false`, `true`, `"/usr/lib/jvm/java-17/bin/java"`
- **Default:** `false`

### `proxy.http_proxy`
- **Type:** String (URL)
- **Description:** HTTP proxy used by the agent/viper to reach the server. Written to `http_proxy_uri` in the generated `conf.json`.
- **Example Values:** `"http://proxy.example.com:3128"`

### `proxy.https_proxy`
- **Type:** String (URL)
- **Description:** HTTPS proxy used by the agent/viper to reach the server. Written to `https_proxy_uri`.
- **Example Values:** `"http://proxy.example.com:3128"`

### `proxy.no_proxy`
- **Type:** String
- **Description:** Hosts that bypass the proxy. Written to `no_proxy`.
- **Example Values:** `"localhost,127.0.0.1,.internal.example.com"`

> The installation's own requests to the server (the connectivity check of `install.sh` / `upgrade.sh` / `restart-controller.sh` and the automatic application creation, with `wget` or `curl`) use the same settings: `https_proxy` for an `https://` server URL, `http_proxy` for an `http://` one, and `no_proxy` for the hosts that bypass the proxy. Settings that aren't set here leave the `http_proxy` / `https_proxy` / `no_proxy` environment variables of the shell as they are. When a check fails, the error message shows the proxy that was used.

---

## Controller Section

Connection details between the instance and the vFunction server. Used in every mode and type.

### `controller.name`
- **Type:** String (Required)
- **Description:** Display name of this controller in the vFunction server UI.
- **Example Values:** `"orders-service-prod-1"`, `"billing-agent"`

### `controller.host`
- **Type:** String (Required)
- **Description:** vFunction server URL, including the protocol (and the port, if it isn't the default). The installation checks that the `host` URL followed by `/config.js` is reachable (unless `-n` is used).
- **Example Values:** `"https://vfunction.example.com"`, `"http://10.0.0.5:8080"`

### `controller.org_id`
- **Type:** String (Required unless the application is created automatically)
- **Description:** Organization ID, as shown in the server UI when you add a controller to an application.
- **Example Values:** `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`

### `controller.app_id`
- **Type:** String (Required unless the application is created automatically)
- **Description:** Application ID in the vFunction server.
- **Example Values:** `"f0e1d2c3-b4a5-6789-0abc-def123456789"`

### `controller.client_id`
- **Type:** String (Required unless the application is created automatically)
- **Description:** Client ID used to authenticate to the server. The installation checks it with a `client_credentials` token request (unless `-n` is used).
- **Example Values:** `"a1b2c3d4-..."`
- **Note:** Leave this empty, together with `org_id`, `app_id` and `client_secret`, to [create the application on the server automatically](#server-application-section).

### `controller.client_secret`
- **Type:** String (Required unless the application is created automatically)
- **Description:** Client secret matching `controller.client_id`.
- **Example Values:** `"s3cr3t..."`

### `controller.type`
- **Type:** String
- **Description:** Instance type. It's set by the template chosen when the instance was created (`create-instance.sh -t`). **Don't change it.** To use a different type, create a new instance.
- **Allowed Values:** `java`, `dotnet`
- **Default:** `java`

### `controller.tags`
- **Type:** Array of Strings
- **Description:** Tags attached to this controller in the server.
- **Example:**
  ```yaml
  controller:
    tags:
      - production
      - eu-west
  ```
- **Env var format:** space-separated (`"production eu-west"`)

### `controller.instrconf_additions.inclusions`
- **Type:** Array of Strings (package or class prefixes)
- **Description:** Extra prefixes added to `method_selection.inclusions` in the agent `instrconf.json`, so that they're instrumented. Prefixes that are already in the list aren't added again.
- **Applies to:** agent mode (Java, .NET)
- **Example:**
  ```yaml
  controller:
    instrconf_additions:
      inclusions:
        - com.acme.orders.
        - com.acme.billing.
  ```
- **Env var format:** comma-separated

### `controller.instrconf_additions.exclusions`
- **Type:** Array of Strings (package or class prefixes)
- **Description:** Extra prefixes added to `method_selection.exclusions` in the agent `instrconf.json`, so that they're excluded from instrumentation.
- **Applies to:** agent mode (Java, .NET)
- **Example Values:** `com.acme.generated.`
- **Env var format:** comma-separated

### `controller.client_certificate.crt`
- **Type:** String (PEM, YAML block scalar)
- **Description:** Client certificate for mutual TLS (mTLS) with the server. Written to `$BASE_CONFIG_DIR/agent/instances/$INSTANCE/client_certificate.crt` (`viper/` instead of `agent/` in viper mode) and referenced from `client_cert_path` in `conf.json`. The installation's connectivity check uses it too. The template placeholder (a block containing `...`) is ignored.
- **Example:**
  ```yaml
  controller:
    client_certificate:
      crt: |
        -----BEGIN CERTIFICATE-----
        MIID...
        -----END CERTIFICATE-----
  ```
- **Note:** Can't be set with an environment variable.

### `controller.client_certificate.key`
- **Type:** String (PEM, YAML block scalar)
- **Description:** Private key for `controller.client_certificate.crt`. Written to `client_certificate.key` and referenced from `client_key_path`. Set both `crt` and `key`.
- **Example:**
  ```yaml
  controller:
    client_certificate:
      key: |
        -----BEGIN PRIVATE KEY-----
        MIIE...
        -----END PRIVATE KEY-----
  ```

### `controller.json_auth`
- **Type:** Boolean
- **Description:** Sets the `json_auth` flag in the generated agent/viper `conf.json`. It controls how the runtime sends its authentication request to the server. Change it only when instructed by vFunction support.
- **Default:** `false`
- **Note:** Not in the template. Add it manually if needed.

---

## Server Application Section

Optional. Lets the installation **create (or find) the application on the vFunction server** and fill in `org_id`, `app_id`, `client_id` and `client_secret` for you. The flow:

1. Leave `controller.org_id`, `controller.app_id`, `controller.client_id` and `controller.client_secret` empty.
2. Set `server_application.name`.
3. Provide server user credentials: username with `-u` or `server_application.server_username`, password with `-p`, `server_application.server_password`, or the interactive prompt (not available with `-s`).
4. Run `install.sh`. On success the four `controller.*` values are written back into `installation.yaml`, and `server_username`/`server_password` are **removed** from the file.

Requires `wget` or `curl` on the machine. Skipped when `-n` (no services) is used.

Instances that should connect to the **same application** on the server, for example an agent instance and a viper instance of that application, can use the same `server_application.name`. Instances that belong to different applications need different names, otherwise they all connect to the same application. If the application already exists on the server, the server returns its existing IDs instead of creating a new application. So you don't need to copy the four IDs from one instance to the other: set the same name in each instance and run `install.sh` with the server credentials for each one.

### `server_application.name`
- **Type:** String (Required for automatic creation)
- **Description:** Name of the application to create or look up on the server.
- **Example Values:** `"Orders Service"`

### `server_application.include_classes`
- **Type:** String (comma-separated prefixes)
- **Description:** "Classes to include" setting of the newly created application.
- **Example Values:** `"com.acme."`, `"com.acme.,org.acme."`
- **Default:** `"com."`

### `server_application.allowed_users`
- **Type:** String (comma-separated emails)
- **Description:** Users that are granted access to the new application. Users that don't exist yet are created with `new_user_default_password`.
- **Example Values:** `"dev1@example.com,dev2@example.com"`

### `server_application.new_user_default_password`
- **Type:** String
- **Description:** First-login password for users created through `allowed_users`. **Required when `allowed_users` is set.**
- **Example Values:** `"ChangeMe123!"`

### `server_application.server_username`
- **Type:** String (email)
- **Description:** vFunction server user that creates the application. Same as `install.sh -u`. When set, `controller.org_id`/`app_id`/`client_id`/`client_secret` aren't required.
- **Example Values:** `"admin@example.com"`
- **Note:** Not in the template. Removed from the file after the application is created.

### `server_application.server_password`
- **Type:** String
- **Description:** Password for `server_username`. Same as `install.sh -p`.
- **Note:** Not in the template. Removed from the file after the application is created. Prefer `-p` or the interactive prompt so the password isn't stored on disk.

---

## Agent Section — Java

**Applies to:** agent mode, Java (`default-java` and instances created with `-t java -a`).

The installation generates `conf.json`, `instrconf.json`, `native-conf.json` and `vfunction-runtime-override.properties` under `$BASE_CONFIG_DIR/agent/instances/$INSTANCE/`, and example JVM arguments under `.../vmargs-examples/`.

### `agent.application_server`
- **Type:** String (Required for Java agent)
- **Description:** Application server that runs your application. For any value other than `other`, EJB tracking (stateless, stateful, singleton, interceptor, MDB) and server-specific AOP settings are enabled. The value also selects the `vmargs-examples` file referenced at the end of the installation.
- **Allowed Values:** `weblogic`, `websphere85`, `websphere9`, `liberty`, `tomcat`, `wildfly`, `payara`, `other`
- **Default in template:** `other` (uses the `raw` JVM-args example)

### `agent.disable_jdbc`
- **Type:** Boolean
- **Description:** Disables JDBC-driver-level DB tracking. Sets `...aop.xml.db.tracking.jdbcdriver.enabled=false` and `...aop.xml.db.tracking.enabled=true` in `vfunction-runtime-override.properties`.
- **Default:** `false`

### `agent.disable_spring`
- **Type:** Boolean
- **Description:** Disables Spring bean tracking (all scopes) and class-loader resource tracking.
- **Default:** `false`

### `agent.application_java_version`
- **Type:** Integer
- **Description:** Java version of the monitored application. For `11`, `17`, `21` or `25`, `--add-opens=java.base/java.lang=ALL-UNNAMED` is added to the generated `vmargs-examples`.
- **Example Values:** `8`, `11`, `17`, `21`, `25`
- **Default:** `8`

### `agent.add_pid_to_log_file`
- **Type:** Boolean
- **Description:** Adds the process ID to the agent log file name in the generated `vmargs-examples`. Useful when several JVMs share one instance.
- **Default:** `false`

### `agent.override_properties`
- **Type:** Array of Strings (`key=value`)
- **Description:** Agent runtime properties merged into `vfunction-runtime-override.properties`. Existing keys (exact match) are updated and new keys are appended. The value can contain `=`.
- **Example:**
  ```yaml
  agent:
    override_properties:
      - com.vfunction.runtime.config.tracking.beans.ejb.mdb.enabled=false
  ```
- **Env var format:** comma-separated

### `agent.native_conf`
- **Type:** String (JSON document)
- **Description:** Full content for the agent's `native-conf.json`, which replaces the file shipped with the package. If it isn't set and you edited `native-conf.json` by hand, your edits are merged into the new file on upgrade.
- **Note:** Not in the template. Use only when instructed by vFunction support.

---

## Agent Section — .NET

**Applies to:** agent mode, .NET (`default-dotnet` and instances created with `-t dotnet -a`).

### `agent.log_level`
- **Type:** String
- **Description:** Agent log level. Written to the agent `conf.json`.
- **Allowed Values:** `trace`, `debug`, `info`, `warning`, `error`, `critical`
- **Default:** `debug`

### `agent.add_pid_to_log_file`
- **Type:** Boolean
- **Description:** Adds `.{pid}` to the agent log file name (`vfagent.net{.pid}.log`).
- **Default:** `false`

### `agent.enable_rejit`
- **Type:** Boolean
- **Description:** Enables ReJIT (re-instrumenting methods that are already JIT-compiled). Written to `tracking_conf.rejit` in `conf.json`.
- **Default:** `false`

### `agent.disable_db` / `disable_files` / `disable_sockets`
- **Type:** Boolean
- **Description:** Disable the .NET agent's tracking of database calls, file access or socket access (`tracking_conf.db` / `files` / `sockets` set to `false` in `conf.json`). Use them only when vFunction support asks for it, for example to find which component causes high CPU or memory ([KB](https://kb.vfunction.com/installations/known-issues/mono-dynamic-agent/dotnet/how-to-disable-db-file-socket-tracking)). Apply them with `upgrade.sh -i $INSTANCE`, then restart the application. Set them here rather than in `conf.json`, because `install.sh` and `upgrade.sh` regenerate `conf.json`.
- **Default:** `false` (everything is tracked)

---

## Viper Section — Java

**Applies to:** viper mode, Java (instances created with `-t java -v`). The installation generates `conf.json` and `repo-conf.yaml` under `$BASE_CONFIG_DIR/viper/instances/$INSTANCE/` and creates the `vf-viper-$INSTANCE` service.

**Stored procedures:** the database connection for the stored procedure analysis isn't set in `installation.yaml`. Set it in the vFunction UI, on the controllers screen under **Advanced** > **DB connection**.

### `viper.archives`
- **Type:** Array of Strings (paths / globs) (Required)
- **Description:** Application binaries to analyze. Replace the template's `/opt/dummy` entry. **The installation fails if `/opt/dummy` is the only entry.** Supports `**` and `*` wildcards.
- **Example:**
  ```yaml
  viper:
    archives:
      - /opt/my-app/lib/**/*.jar
      - /opt/my-app/my-app.war
  ```
- **Env var format:** comma-separated

### `viper.spring.custom_context_roots`
- **Type:** Array of Strings
- **Description:** Additional Spring XML context files to use as roots for the Spring analysis.
- **Example Values:** `path/to/custom-conf.xml`
- **Env var format:** comma-separated

### `viper.spring.root_bean_classes`
- **Type:** Array of Strings (fully-qualified class names)
- **Description:** Classes to treat as Spring root beans.
- **Example Values:** `com.acme.AppConfig`
- **Env var format:** comma-separated

### `viper.jvm_memory_params`
- **Type:** String
- **Description:** JVM memory flags for the viper process.
- **Example Values:** `"-Xms500m -Xmx6g -Xss50m"`
- **Default:** `"-Xms300m -Xmx3g -Xss50m"`
- **Note:** Not in the template. Add it under `viper:` if needed.
- **When to raise it:** the vFunction UI shows `Status: Viper is down` for the controller, and `vfviper-error.log` in `$LOG_DIR/instances/$INSTANCE/` has `java.lang.OutOfMemoryError: Java heap space`. Raise `-Xmx` (for example `"-Xms300m -Xmx6g -Xss50m"`), keep it below the machine's free RAM, and run `upgrade.sh -i $INSTANCE`. If the error stays, run viper on a machine with more memory ([KB](https://kb.vfunction.com/installations/known-issues/mono-static-agent/java/viper-outofmemoryerror-java-heap-size)).

### `viper.debug_mode`
- **Type:** Boolean
- **Description:** Sets viper's repository and request logging to `DEBUG`.
- **Default:** `false`
- **Note:** Not in the template. For troubleshooting.

### `viper.trace_mode`
- **Type:** Boolean
- **Description:** Like `debug_mode`, but at `TRACE` level. Takes precedence over `debug_mode`.
- **Default:** `false`
- **Note:** Not in the template. For troubleshooting.

---

## Viper Section — .NET

**Applies to:** viper mode, .NET (instances created with `-t dotnet -v`).

**Stored procedures:** the database connection for the stored procedure analysis isn't set in `installation.yaml`. Set it in the vFunction UI, on the controllers screen under **Advanced** > **DB connection**.

### `viper.assemblies`
- **Type:** Array of Strings (paths / globs) (Required)
- **Description:** The folder(s) that contain the application's assemblies (DLLs, EXEs and resource files), such as its `bin` folder. Give folder paths, not file names ([KB](https://kb.vfunction.com/installations/configurable-settings/mono-static-agent/dotnet/linux)). Replace the template's `/opt/dummy` entry. **The installation fails if `/opt/dummy` is the only entry.**
- **Example:**
  ```yaml
  viper:
    assemblies:
      - /opt/my-app/bin
  ```
- **Env var format:** comma-separated

### `viper.detect_convention_routes`
- **Type:** Boolean
- **Description:** When `true`, MVC actions without a routing attribute are reported as convention-routed endpoints (`{controller}/{action}`).
- **Default:** `false` (not written to `repo-conf.yaml`)

---

## Environment Variable Overrides

Any option can be overridden with an environment variable. Environment variables take precedence over the file. The name is built from the option path: `.` and `-` become `_`, and the result is upper-cased.

| File | Variable name pattern | Example |
|------|-----------------------|---------|
| `global.yaml` | `VF_GLOBAL_` + section + `_` + key | `VF_GLOBAL_PROXY_HTTPS_PROXY=http://proxy:3128` |
| `installation.yaml` | `VF_CONTROLLER_` + instance + `_` + section + `_` + key | For instance `default-java`: `VF_CONTROLLER_DEFAULT_JAVA_CONTROLLER_HOST=https://vf.example.com` |

- List options take a **comma-separated** value (`viper.archives`, `viper.assemblies`, `viper.spring.*`, `controller.instrconf_additions.*`, `agent.override_properties`). The exception is `controller.tags`, which is **space-separated**.
- `controller.client_certificate.*` and `agent.native_conf` can't be set with environment variables.
- `sudo` drops environment variables by default. Use `sudo -E bash install.sh ...` or `sudo VF_...=... bash install.sh ...`.

---

## Scripts Reference

All scripts are in `$BASE_DIR/opt/vfunction/controller-installation/` (`/opt/vfunction/controller-installation/` for the sudo package). Run them with `bash`:

- The **sudo** package must be run as root (`sudo bash install.sh`, and the same for the other scripts).
- The **sudo-less** packages must be run as a regular user (no `sudo`).

Every run is appended to `$LOG_DIR/controller-installation.log`. All scripts exit with `0` on success and `1` on failure, so they can be used in automation.

| Script | What it does |
|--------|--------------|
| [`create-instance.sh`](#create-instancesh) | Creates a new instance (mode + type) from a template |
| [`install.sh`](#installsh) | Installs (or reinstalls) one instance from its `installation.yaml` |
| [`upgrade.sh`](#upgradesh) | Re-applies the configuration of installed instances, and upgrades them after a new package is extracted |
| [`restart-controller.sh`](#restart-controllersh) | Restarts the viper services of installed instances |
| [`delete-instance.sh`](#delete-instancesh) | Stops and removes an instance |
| [`collect-logs.sh`](#collect-logssh) | Collects logs and generated configuration into one archive for vFunction support |

**Typical flow:**
```bash
# Sudo package: extract (absolute paths -> /opt, /etc, /var)
sudo tar -Pzxf vfunction-controller-installation.v$VERSION.tgz
cd /opt/vfunction/controller-installation

# Sudo-less package: extract anywhere (creates ./vfunction)
#   tar -zxf vfunction-controller-sudo-less-installation.v$VERSION.tgz
#   cd vfunction/opt/vfunction/controller-installation

sudo bash create-instance.sh -i orders -t java -a                           # 1. create
sudo vi /etc/sysconfig/vfunction/installation/instances/orders/installation.yaml   # 2. configure
sudo bash install.sh -i orders                                              # 3. install
sudo bash upgrade.sh -i orders                                              # 4. after later configuration changes
```

### `create-instance.sh`

Creates a new instance: copies the template for the chosen mode and type to `etc/sysconfig/vfunction/installation/instances/$INSTANCE/installation.yaml` and records the mode. It doesn't install anything. Edit the file and then run `install.sh`.

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instance` | Instance name (letters, digits, `.`, `-`, `_`; can't start or end with `.`; other names are rejected). Prompted for if missing | – |
| `-t, --type` | Instance type (any other value is rejected) | `java` |
| `-a, --agent-mode` | Agent mode (exactly one of `-a` / `-v` is required) | – |
| `-v, --viper-mode` | Viper mode | – |
| `-s, --script-mode` | Don't print the logo | `false` |

```bash
sudo bash create-instance.sh -i orders-agent -t java -a
sudo bash create-instance.sh -i billing-viper -t dotnet -v
```

`default-java` and `default-dotnet` (agent mode) already exist in the package.

The script refuses to create an instance that already exists, so an existing `installation.yaml` is never overwritten. To change an existing instance, edit its `installation.yaml` and run `upgrade.sh -i $INSTANCE`. To recreate it, run `delete-instance.sh -i $INSTANCE` first.

### `install.sh`

Installs one instance. It validates `installation.yaml`, checks the connection to the server, optionally [creates the application](#server-application-section), and generates the agent or viper configuration.
- **Agent mode:** nothing is started. Attach the agent to your application using the generated `vmargs-examples` (the path is printed at the end).
- **Viper mode:** the `vf-viper-$INSTANCE` service (or, sudo-less, a background process) is created and started.

Running it on an instance that's already installed asks for a confirmation (unless `-y`), then does the same as `upgrade.sh` for that instance, plus the server checks and the automatic application creation of a first installation. It also deletes the instance's cached server configuration (`dynConf.json` in `var/opt/vfunction/instances/$INSTANCE/`), which the agent or viper downloads again. No other data is deleted: the instance keeps no other state on the machine.

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instance` | Instance to install | `default-java` (asks for confirmation) |
| `-u, --server-username` | Server user for [automatic application creation](#server-application-section) | – |
| `-p, --server-password` | Password for `-u` (prompted for if missing, unless `-s`) | – |
| `-s, --script-mode` | Non-interactive: no logo, no prompts | `false` |
| `-n, --no-services` | Don't check connectivity, don't create the application, don't start services | `false` |
| `-y, --yes` | Answer "yes" to all confirmations | `false` |

```bash
sudo bash install.sh -i orders                                    # interactive
sudo bash install.sh -i orders -u admin@example.com               # create the application, prompt for the password
sudo bash install.sh -i orders -s -y                              # unattended (CI / Ansible)
sudo VF_CONTROLLER_ORDERS_CONTROLLER_HOST=https://vf.example.com bash install.sh -i orders -s -y   # with an env override
```

### `upgrade.sh`

Re-applies the configuration of the installed instances. Use it for both of these:
- **After you edit** `installation.yaml` or `global.yaml` of an installed instance.
- **After you extract a new package** over an existing installation. Your settings are restored from the backup into the new templates (see [Important Notes](#important-notes)), the agent/viper binaries are updated, and the configuration is regenerated.

For each instance it validates the configuration, checks the connection to the server, regenerates the files and restarts the viper service. Instances that fail are skipped and listed at the end. Restart your applications afterwards so that they load the upgraded agent.

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instances` | Comma-separated instances to upgrade | all installed instances |
| `-s, --script-mode` | Don't print the logo | `false` |

```bash
sudo bash upgrade.sh                                  # all instances
sudo bash upgrade.sh -i orders,billing-viper          # only these

# Upgrade to a new version (sudo package)
sudo tar -Pzxf vfunction-controller-installation.v$VERSION.tgz   # the new version
sudo bash /opt/vfunction/controller-installation/upgrade.sh -s
```

### `restart-controller.sh`

Restarts the viper services of installed instances (after checking the connection to the server). Agent-mode instances have no service of their own; restart your application instead.

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instances` | Comma-separated instances | all installed instances |
| `-s, --script-mode` | Don't print the logo | `false` |
| `-h, --help` | Show the usage | – |

```bash
sudo bash restart-controller.sh -i billing-viper
```

### `delete-instance.sh`

Stops the instance's viper service and removes the instance: its `installation.yaml`, generated agent/viper configuration, data, service definition and logs. The backup under `etc/sysconfig/vfunction/installation/backup/instances/$INSTANCE/` is kept. **There's no confirmation prompt.**

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instance` | Instance to delete. Prompted for if missing | – |

```bash
sudo bash delete-instance.sh -i billing-viper
```

**Removing an agent-mode instance:** the script doesn't change your application. The application is still configured to load the agent, so after deleting the instance, remove the settings you added from its `vmargs-examples`, then restart the application. The script prints a reminder:
- **Java:** remove the `-agentpath:.../libJVMTIAgent.so`, `-javaagent:.../runtime-agent.jar` and `-Dcom.vfunction.instance=$INSTANCE` JVM arguments.
- **.NET:** remove the `VF_AGENT_CONF_LOCATION`, `CORECLR_PROFILER_PATH_64`, `CORECLR_ENABLE_PROFILING`, `CORECLR_PROFILER` and `DOTNET_TailCallOpt` environment variables from the application's start script / environment.

### `collect-logs.sh`

Collects everything vFunction support usually needs into a `.tgz` named after the version and the time (`…-controller-logs.tgz`):
- the installation log and the per-instance logs (including archived logs),
- each instance's generated `vfunction-runtime-override.properties`, `native-conf.json`, `instrconf.json`, `vmargs-examples`, viper `conf.json` and `repo-conf.yaml`,
- host information (`/proc/version`, `uname -a`).

In the copied viper `conf.json` and `repo-conf.yaml`, `client_secret`, the database password and the `Password=` / `Pwd=` value of connection strings are replaced with `*****`. Review the archive before you send it.

| Option | Description | Default |
|--------|-------------|---------|
| `-d` | Output folder for the archive | `/tmp` |

```bash
sudo bash collect-logs.sh -d ~/support
```

---

## Complete Example Configurations

**`global.yaml`:**
```yaml
general:
  custom_logs_folder: /data/vfunction/logs
  custom_sleep_after_service_start: 5
  custom_sleep_after_service_stop: 3

controller:
  poll_interval_secs: 5
  upload_interval_secs: 15

viper:
  use_machine_java_for_viper: false

proxy:
  http_proxy: http://proxy.example.com:3128
  https_proxy: http://proxy.example.com:3128
  no_proxy: localhost,127.0.0.1
```

**Java agent (`installation.yaml`):**
```yaml
controller:
  name: orders-service-prod-1
  host: https://vfunction.example.com
  org_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
  app_id: f0e1d2c3-b4a5-6789-0abc-def123456789
  client_id: 11111111-2222-3333-4444-555555555555
  client_secret: my-client-secret
  type: java
  instrconf_additions:
    inclusions:
      - com.acme.
    exclusions:
      - com.acme.generated.
  tags:
    - production
  client_certificate:
    crt: |
      -----BEGIN CERTIFICATE-----
      MIID...
      -----END CERTIFICATE-----
    key: |
      -----BEGIN PRIVATE KEY-----
      MIIE...
      -----END PRIVATE KEY-----

agent:
  disable_jdbc: false
  disable_spring: false
  application_server: tomcat
  application_java_version: 17
  add_pid_to_log_file: false
  override_properties:
    - com.vfunction.runtime.config.tracking.beans.ejb.mdb.enabled=false
```

**.NET agent (`installation.yaml`):**
```yaml
controller:
  name: billing-dotnet-1
  host: https://vfunction.example.com
  org_id: a1b2c3d4-...
  app_id: f0e1d2c3-...
  client_id: 11111111-...
  client_secret: my-client-secret
  type: dotnet

agent:
  log_level: info
  add_pid_to_log_file: true
  enable_rejit: false
```

**Java viper (`installation.yaml`):**
```yaml
controller:
  name: orders-viper
  host: https://vfunction.example.com
  org_id: a1b2c3d4-...
  app_id: f0e1d2c3-...
  client_id: 11111111-...
  client_secret: my-client-secret
  type: java

viper:
  archives:
    - /opt/orders/lib/**/*.jar
    - /opt/orders/orders.war
  spring:
    custom_context_roots:
      - config/app-context.xml
    root_bean_classes:
      - com.acme.orders.AppConfig
  jvm_memory_params: "-Xms500m -Xmx6g -Xss50m"
```

**.NET viper (`installation.yaml`):**
```yaml
controller:
  name: billing-viper
  host: https://vfunction.example.com
  org_id: a1b2c3d4-...
  app_id: f0e1d2c3-...
  client_id: 11111111-...
  client_secret: my-client-secret
  type: dotnet

viper:
  assemblies:
    - /opt/billing/bin
  detect_convention_routes: true
```

**Automatic application creation (`installation.yaml`):**
```yaml
controller:
  name: orders-service-prod-1
  host: https://vfunction.example.com
  org_id:
  app_id:
  client_id:
  client_secret:
  type: java

server_application:
  name: Orders Service
  include_classes: com.acme.
  allowed_users: dev1@example.com,dev2@example.com
  new_user_default_password: ChangeMe123!

agent:
  application_server: other
```
```bash
bash install.sh -i default-java -u admin@example.com   # the password is prompted for
```

---

## Minimal Required Configuration

**Agent (Java):**
```yaml
controller:
  name: my-controller
  host: https://vfunction.example.com
  org_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
  app_id: f0e1d2c3-b4a5-6789-0abc-def123456789
  client_id: 11111111-2222-3333-4444-555555555555
  client_secret: my-client-secret
agent:
  application_server: other
```

**Agent (.NET):** same `controller` block, no required `agent` options.

**Viper:** same `controller` block, plus at least one real path in `viper.archives` (Java) or `viper.assemblies` (.NET).

`global.yaml` has no required options.

---

## Configuration File Locations

`$BASE_DIR` is empty for the sudo package, and the extracted `vfunction` folder for the sudo-less packages.

| File | Path |
|------|------|
| Instance configuration | `$BASE_DIR/etc/sysconfig/vfunction/installation/instances/$INSTANCE/installation.yaml` |
| Global configuration | `$BASE_DIR/etc/sysconfig/vfunction/installation/global.yaml` |
| Backups (used on upgrade) | `$BASE_DIR/etc/sysconfig/vfunction/installation/backup/` |
| Generated agent files | `$BASE_DIR/etc/sysconfig/vfunction/agent/instances/$INSTANCE/` |
| Generated viper files | `$BASE_DIR/etc/sysconfig/vfunction/viper/instances/$INSTANCE/` |
| Logs | `$BASE_DIR/var/log/vfunction/` (or `general.custom_logs_folder`) |
| Templates (for new instances) | `$BASE_DIR/opt/vfunction/controller-installation/stuff/installation/agent/java/installation.yaml`, and the same for the other modes and types (mode: `agent`/`viper`, type: `java`/`dotnet`) |

---

## Important Notes

**Verify the package first.** Every vFunction installation package contains a signed list of its files
(`VFUNCTION-SHA256SUMS` and `VFUNCTION-SHA256SUMS.sig` in its top directory). Check it right after the download, before
you edit or run anything, with the public key `https://downloads.vfunction.com/cosign/vfunction-prod.pub` and the
commands of the [installation guide](controller-linux.md#3-verify-the-package-recommended). For the sudo package, which is installed with `tar -Pzxf`, extract a copy into an empty directory without `-P` for the check.
1. **Validation**: The installation fails if any of these is empty: `controller.name` or `controller.host`; `controller.org_id`, `app_id`, `client_id` or `client_secret` (unless a server username is provided); `agent.application_server` (Java agent); or `viper.archives`/`viper.assemblies` when `/opt/dummy` is the only entry (viper). The YAML syntax of both `installation.yaml` and `global.yaml` is validated with `yq` first, and the installation stops with `yq`'s error message (file, line and column). Tabs aren't removed silently, so tab indentation is reported as an error.

2. **Line endings / hidden characters**: Non-printable characters and trailing whitespace are stripped from `installation.yaml` before it's parsed. Keep the file in UTF-8/ASCII with Unix line endings.

3. **Upgrades keep your settings**: When a new package is extracted over an existing installation, all non-empty values from the backed-up `installation.yaml`/`global.yaml` are restored into the new templates. This includes lists (`tags`, `instrconf_additions`, `override_properties`, `viper.*` lists), `native_conf` and the client certificate. The legacy `controller.jolokia_port` and `viper.port` options are no longer used and are dropped.

4. **Applying changes**: After you edit the configuration of an installed instance, run `upgrade.sh` (or `install.sh -i $INSTANCE` again).

5. **Reinstalling**: Running `install.sh` on an instance that's already installed asks for a confirmation (unless `-y` is used) and regenerates the instance's files, like `upgrade.sh`. It only deletes the instance's cached server configuration (`dynConf.json`), which is downloaded again from the server.

6. **Sudo vs sudo-less**: The sudo package must run as root and registers `init.d`/`systemd` services. The sudo-less package must run as a regular user, keeps everything under the extracted folder, and runs viper as a background process.

7. **Booleans**: Use `true`/`false` (lowercase, unquoted).

8. **Secrets**: `client_secret`, `server_password` and private keys are stored in plain text. Restrict access to `etc/sysconfig/vfunction/`, or pass the values through environment variables.

---

## Troubleshooting: the Java agent

The application was restarted with the arguments from `vmargs-examples`, but the agent doesn't work or the controller doesn't appear in the vFunction UI. Check these, in this order ([KB](https://kb.vfunction.com/installations/general-troubleshooting/mono-dynamic-agent/java/host/linux)):

1. **Permissions:** the user and group that run the application should own the vFunction folder. Find them, stop the application, change the owner, and start the application again. For the sudo-less package:
   ```bash
   ps -ef | grep java                                     # the user that runs the application
   chown -R tomcat:tomcat "$BASE_DIR"      # the application's user and group, here tomcat
   ```
   The installation already makes the agent files, the agent configuration and the log folder writable for all users.
2. **The arguments:** use the file in `$BASE_DIR/etc/sysconfig/vfunction/agent/instances/$INSTANCE/vmargs-examples/` that matches `agent.application_server`, and copy its text exactly. The arguments change with `agent.application_server`, `agent.application_java_version` and the package (sudo or sudo-less), so run `upgrade.sh -i $INSTANCE` after you change them, and copy the arguments again.
3. **Java 11 and later:** the arguments must include `--add-opens=java.base/java.lang=ALL-UNNAMED`. It's generated when `agent.application_java_version` is `11`, `17`, `21` or `25`. If the application fails with `Unrecognized option: --add-opens`, the `=` is missing, for example after the arguments were retyped in `JAVA_TOOL_OPTIONS` ([KB](https://kb.vfunction.com/installations/known-issues/mono-dynamic-agent/java/application-unrecognized-option-add-opens)).
4. **Where the arguments are set:** if the application doesn't read its JVM options from the location in the example, find where its other JVM options (values that start with `-X`, `-D` or `-P`) are set, and add the vFunction arguments there, in the same format (for example XML). If the options are set through `JAVA_OPTS`, put the vFunction arguments in a separate variable, for example `VFUN_OPTS`, and add it to `JAVA_OPTS`. Then restart the application.
   ```bash
   ps -ef | grep java                                     # the running options
   grep -irnw /opt/tomcat -e '-Xmx'                 # where one of them is set (in the application's folder, here /opt/tomcat)
   ```

To give vFunction support more information:
- **Logs:** run [`collect-logs.sh`](#collect-logssh).
- **Debug logging:** add `-Dcom.vfunction.logging.level=DEBUG` to the vFunction arguments. For a suspected problem with beans tracking, also add `-Dcom.vfunction.logging.level.beanstracking=DEBUG`; with database tracking, `-Dcom.vfunction.logging.level.dbtracking=DEBUG`. Restart the application, reproduce the problem, collect the logs, and then remove the flags.
- **JVM crash:** send the `hs_err_pid*` file. The JVM writes it to the path of `-XX:ErrorFile` if that argument is set, otherwise to the JVM's working directory, or to a temporary directory if the working directory can't be written to.
- **Hanging or unresponsive application:** send a thread dump, taken with `jstack` from the JDK's `bin` folder (a JRE doesn't have it): `jstack "$(pgrep -f tomcat | head -1)" > /tmp/thread_dump.txt` (the application's process, here Tomcat).
