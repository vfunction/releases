# Controller Installation Configuration Reference — Alpine Linux

_For vFunction 5.2.2273. Last updated 2027-01-01._

This document is a reference for the configuration options used by the vFunction controller on **Alpine Linux** (musl), packages `vfunction-controller-alpine-sudo-less-installation.v$VERSION.tgz` (x86-64) and `vfunction-controller-alpine-arm-sudo-less-installation.v$VERSION.tgz` (ARM64). It's a sudo-less package, and everything is installed under the extracted `vfunction/` folder.

The file format, option names, defaults and environment variables are the same as on [standard Linux](controller-linux-configuration.md). This document lists **what Alpine supports and where it differs**. For full descriptions, see the Linux reference.

In the commands and paths below, `$BASE_DIR` is the extracted `vfunction` folder, `$LOG_DIR` the logs folder
(`$BASE_DIR/var/log/vfunction`, or `general.custom_logs_folder`), `$INSTANCE` the name of an instance and `$VERSION`
the version of the package, as in its file name. Set them in your shell to run the commands as they are, for
example:

```sh
VERSION=5.2.2273
INSTANCE=orders-agent
BASE_DIR=/opt/apps/vfunction                # the extracted vfunction folder
LOG_DIR=$BASE_DIR/var/log/vfunction
```

## Scope

| | Supported |
|---|---|
| Java agent | ✅ x86-64 only (there's no musl ARM64 Java agent; the ARM64 package refuses Java agent instances) |
| Java viper | ✅ |
| .NET agent | ✅ (`libvfagent.net.so` built for musl) |
| .NET viper | ✅ (self-contained `Viper.net` built for musl; needs `apk add libstdc++ libgcc icu-libs` as root) |

Both packages have the same scripts. The ARM64 package has no `default-java` instance; it ships with `default-dotnet` only.

Create instances with `sh create-instance.sh -i $INSTANCE -t java -a` (`-t dotnet` for .NET, `-v` for viper mode) (long options `--instance`, `--type`, `--agent-mode`, `--viper-mode` also work).

## How Alpine Reads the Configuration

Alpine reads `installation.yaml` and `global.yaml` with a built-in POSIX `awk` YAML reader, so **`yq` isn't needed** for any option. The reader supports the YAML used in the templates:

- nested sections at any depth (for example `controller.instrconf_additions.inclusions`),
- scalar values, including values with spaces, quoted values (`'...'` / `"..."`) and trailing ` # comments`,
- block lists (`- item`) and flow lists (`[a, b]`),
- block scalars (`key: |`) for the client certificate and `agent.native_conf`.

Anchors, aliases, tags, lists of mappings (`- key: value`) and multi-line values or flow collections aren't supported. Keep the file in the block style shown in the templates.

**Syntax validation:** before anything else, `install.sh` and `upgrade.sh` check the syntax of `installation.yaml` and `global.yaml` and stop with the line number of each problem, for example:
```
There is an error in the configuration file .../installation/instances/orders/installation.yaml:
  line 3: missing ":" after "host" (or this line continues a value, which is not supported)
```
They check for: tabs in the indentation, lines that aren't `key: value` / `- item` / a comment, indentation that doesn't match the structure, duplicate keys, list items without a parent key, unterminated quotes or flow lists, an unquoted `": "` inside a value (quote such values: `client_secret: 'a: b'`), and the unsupported features above.

If you edited the generated `native-conf.json` by hand (and don't use `agent.native_conf`), your edits are merged into the new file on reinstall and upgrade, with the same rules as on Linux.

## Supported Options

**🌍 Global (`global.yaml`)** – all options, same defaults as Linux:
`general.custom_logs_folder`, `general.custom_sleep_after_service_start` (`1`), `general.custom_sleep_after_service_stop` (`1`), `general.skip_server_certificate_check` (`true`: the installer doesn't check the server certificate; `false` checks it; see the Linux reference), `controller.poll_interval_secs` (`5`), `controller.upload_interval_secs` (`15`), `viper.use_machine_java_for_viper` (`false` = bundled musl JRE | `true` | path to `java`), `proxy.http_proxy`, `proxy.https_proxy`, `proxy.no_proxy`.

**🔌 Controller**

| Option | Required | Notes |
|--------|----------|-------|
| `controller.name` | ✅ | |
| `controller.host` | ✅ | Connectivity is checked (unless `-n`) |
| `controller.org_id` / `app_id` / `client_id` / `client_secret` | ✅ (unless a server username is given) | |
| `controller.json_auth` | | Default `false` |
| `controller.tags` | | List. Env var: space-separated |
| `controller.instrconf_additions.inclusions` / `exclusions` | | Lists (agent). Env var: comma-separated |
| `controller.client_certificate.crt` / `key` | | PEM block scalars (mTLS). Used for the connectivity check and written to `conf.json` |

**🏗️ Server Application** – automatic application creation works as on [Linux](controller-linux-configuration.md#server-application-section): `server_application.name`, `include_classes`, `allowed_users`, `new_user_default_password`, `server_username`, `server_password` (or `-u`/`-p`). Needs `wget` or `curl`.

**☕ Agent — Java**

| Option | Type | Default | Notes |
|--------|------|---------|-------|
| `agent.application_server` | String | `other` | Required. `weblogic`, `websphere85`, `websphere9`, `liberty`, `tomcat`, `wildfly`, `payara`, `other` |
| `agent.disable_jdbc` | Boolean | `false` | |
| `agent.disable_spring` | Boolean | `false` | |
| `agent.application_java_version` | Integer | `8` | `11`/`17`/`21`/`25` add `--add-opens` to the `vmargs-examples` |
| `agent.add_pid_to_log_file` | Boolean | `false` | |
| `agent.override_properties` | List of `key=value` | – | Existing keys are updated, new keys appended. Env var: comma-separated |
| `agent.native_conf` | String (JSON, block scalar) | – | Replaces `native-conf.json`. Without it, hand edits to the generated `native-conf.json` are kept |

The agent native library is `libJVMTIAgent-musl.so`. Use the paths from the generated `vmargs-examples`.

**🔍 Viper — Java**

| Option | Type | Notes |
|--------|------|-------|
| `viper.archives` | List (Required) | Replace `/opt/dummy`. Env var: comma-separated |
| `viper.spring.custom_context_roots` | List | Env var: `VF_CONTROLLER_` + instance + `_VIPER_SPRING_CUSTOM_CONTEXT_ROOTS` (comma-separated) |
| `viper.spring.root_bean_classes` | List | Env var: `VF_CONTROLLER_` + instance + `_VIPER_SPRING_ROOT_BEAN_CLASSES` (comma-separated) |
| `viper.jvm_memory_params` | String | Default `-Xms300m -Xmx3g -Xss50m` |
| `viper.debug_mode` / `viper.trace_mode` | Boolean | Default `false` |

**Stored procedures:** the database connection for the stored procedure analysis isn't set in `installation.yaml`. Set it in the vFunction UI, on the controllers screen under **Advanced** > **DB connection**.

For backward compatibility, the older Alpine-only variable names `..._VIPER_CUSTOM_CONTEXT_ROOTS` and `..._VIPER_ROOT_BEAN_CLASSES` (without `SPRING_`) are still accepted.

**🔷 Agent — .NET**

| Option | Type | Default | Notes |
|--------|------|---------|-------|
| `agent.log_level` | String | `debug` | `trace`, `debug`, `info`, `warning`, `error`, `critical` |
| `agent.add_pid_to_log_file` | Boolean | `false` | |
| `agent.enable_rejit` | Boolean | `false` | |
| `agent.disable_db` / `disable_files` / `disable_sockets` | Boolean | `false` | Only when vFunction support asks for it: disables the tracking of DB calls / files / sockets (`tracking_conf` in `conf.json`). See the Linux reference |

`install.sh` writes `conf.json` and `vmargs-examples/standard-executables` with the environment variables to set in the application's start script (`CORECLR_PROFILER_PATH_64=.../opt/vfunction/agent/libvfagent.net.so`, `VF_AGENT_CONF_LOCATION`, ...).

**🔍 Viper — .NET**

| Option | Type | Notes |
|--------|------|-------|
| `viper.assemblies` | List (Required) | Replace `/opt/dummy`. Env var: comma-separated |
| `viper.detect_convention_routes` | Boolean | Optional. Report MVC actions without a routing attribute as convention-routed endpoints |

**Stored procedures:** the database connection for the stored procedure analysis isn't set in `installation.yaml`. Set it in the vFunction UI, on the controllers screen under **Advanced** > **DB connection**.

The .NET viper needs the Alpine packages `libstdc++`, `libgcc` and `icu-libs`. `install.sh` and `upgrade.sh` print a warning when they're missing; install them as root with `apk add libstdc++ libgcc icu-libs`, then run `sh restart-controller.sh -i $INSTANCE`.

---

## Environment Variable Overrides

The naming is the same as on Linux: `VF_GLOBAL_` + section + `_` + key and `VF_CONTROLLER_` + instance + `_` + section + `_` + key, where `.` and `-` become `_`, upper-cased. Environment variables take precedence over the file. Lists are comma-separated, except `controller.tags` (space-separated). `controller.client_certificate.*` can't be set with environment variables. `agent.native_conf` can (the JSON as one string).

---

## Scripts Reference

All scripts are in `$BASE_DIR/opt/vfunction/controller-installation/`. Run them as a regular user (it's a sudo-less package). The Alpine-specific scripts are POSIX `sh`. `delete-instance.sh` and `collect-logs.sh` are shared with Linux and need `bash` (`apk add bash`). Every run is appended to `$LOG_DIR/controller-installation.log`, and all scripts exit with `0` on success and `1` on failure.

| Script | What it does |
|--------|--------------|
| `create-instance.sh` | Creates a new Java or .NET instance (agent or viper mode) from a template |
| `install.sh` | Installs (or reinstalls) one instance |
| `upgrade.sh` | Re-applies the configuration of installed instances, and upgrades them after a new package is extracted |
| `restart-controller.sh` | Restarts the viper processes of installed instances |
| `delete-instance.sh` | Stops and removes an instance (needs `bash`) |
| `collect-logs.sh` | Collects logs and generated configuration for vFunction support (needs `bash`) |

**Typical flow:**
```sh
tar -zxf vfunction-controller-alpine-sudo-less-installation.v$VERSION.tgz
cd vfunction/opt/vfunction/controller-installation

sh create-instance.sh -i orders -t java -a                                        # 1. create
vi ../../../etc/sysconfig/vfunction/installation/instances/orders/installation.yaml   # 2. configure
sh install.sh -i orders                                                           # 3. install
sh upgrade.sh -i orders                                                           # 4. after later configuration changes
```

**`create-instance.sh`**

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instance` | Instance name (letters, digits, `.`, `-`, `_`; can't start or end with `.`; other names are rejected). Prompted for if missing | – |
| `-t, --type java` | Instance type (only `java` is supported on Alpine; any other value is rejected) | `java` |
| `-a, --agent-mode` / `-v, --viper-mode` | Mode (exactly one is required) | – |
| `-s, --script-mode` | Don't print the logo | `false` |

The script refuses to create an instance that already exists, so an existing `installation.yaml` is never overwritten. To change an existing instance, edit its `installation.yaml` and run `sh upgrade.sh -i $INSTANCE`. To recreate it, run `bash delete-instance.sh -i $INSTANCE` first.

**`install.sh`** – validates the configuration, checks the connection to the server, optionally creates the application, and generates the agent/viper files. In viper mode it starts the viper process. Reinstalling an installed instance asks for a confirmation, regenerates its files like `upgrade.sh`, and deletes only its cached server configuration (`dynConf.json`), which is downloaded again.

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instance` | Instance to install | `default-java` |
| `-u, --server-username` | Server user for automatic application creation | – |
| `-p, --server-password` | Password for `-u` (prompted for if missing, unless `-s`) | – |
| `-s, --script-mode` | Non-interactive | `false` |
| `-n, --no-services` | Skip the connectivity check, application creation and process start | `false` |
| `-q, --dont-use-yq` | Ignored (kept for compatibility: `yq` isn't used any more) | – |
| `-y, --yes` | Answer "yes" to all confirmations | `false` |

```sh
sh install.sh -i orders -u admin@example.com          # create the application, prompt for the password
sh install.sh -i orders -s -y                         # unattended
```

**`upgrade.sh`** – for each instance: restores your settings (after a new package is extracted), validates, regenerates the configuration and restarts the viper process. Restart your applications afterwards so that they load the upgraded agent.

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instances` | Comma-separated instances | all installed instances |
| `-s, --script-mode` | Don't print the logo | `false` |
| `-q, --dont-use-yq` | Ignored (kept for compatibility) | – |

```sh
# Upgrade to a new version: extract the new package over the existing folder, then
tar -zxf vfunction-controller-alpine-sudo-less-installation.v$VERSION.tgz   # the new version
sh vfunction/opt/vfunction/controller-installation/upgrade.sh -s
```

**`restart-controller.sh`** – checks the connection to the server and restarts the viper process of each instance (agent-mode instances: restart your application instead). Options: `-i, --instances` (default: all), `-s, --script-mode`, `-h, --help`.

**`delete-instance.sh`** – `bash delete-instance.sh -i $INSTANCE`. Stops the viper process and removes the instance's configuration, generated files, data and logs (the backup is kept). **There's no confirmation prompt.** For an agent-mode instance, the application is still configured to load the agent: remove the vFunction JVM arguments (`-agentpath:.../libJVMTIAgent-musl.so`, `-javaagent:.../runtime-agent.jar`, `-Dcom.vfunction.instance=$INSTANCE`), then restart the application. The script prints a reminder.

**`collect-logs.sh`** – `bash collect-logs.sh [-d /tmp]` (default `/tmp`). Creates a `.tgz` named after the version and the time (`…-controller-logs.tgz`) with the logs and each instance's generated configuration. In the viper `conf.json` and `repo-conf.yaml`, `client_secret`, the database password and the `Password=` / `Pwd=` value of connection strings are replaced with `*****`. Review it before you send it.

---

## Example Configuration

```yaml
controller:
  name: orders-alpine-1
  host: https://vfunction.example.com
  org_id: a1b2c3d4-...
  app_id: f0e1d2c3-...
  client_id: 11111111-...
  client_secret: my-client-secret
  type: java
  instrconf_additions:
    inclusions:
      - com.acme.
  tags:
    - production

agent:
  disable_jdbc: false
  disable_spring: false
  application_server: tomcat
  application_java_version: 17
  override_properties:
    - com.vfunction.runtime.config.tracking.beans.ejb.mdb.enabled=false
```

Viper instance:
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
  spring:
    root_bean_classes:
      - com.acme.orders.AppConfig
  jvm_memory_params: -Xms500m -Xmx4g -Xss50m
```

---

## Configuration File Locations

| File | Path |
|------|------|
| Instance configuration | `$BASE_DIR/etc/sysconfig/vfunction/installation/instances/$INSTANCE/installation.yaml` |
| Global configuration | `$BASE_DIR/etc/sysconfig/vfunction/installation/global.yaml` |
| Generated agent / viper files | `.../etc/sysconfig/vfunction/{agent,viper}/instances/$INSTANCE/` |
| Logs | `$BASE_DIR/var/log/vfunction/` (or `general.custom_logs_folder`) |

---

## Important Notes

**Verify the package first.** Every vFunction installation package contains a signed list of its files
(`VFUNCTION-SHA256SUMS` and `VFUNCTION-SHA256SUMS.sig` in its top directory). Check it right after the download, before
you edit or run anything, with the public key `https://downloads.vfunction.com/cosign/vfunction-prod.pub` and the
commands of the [installation guide](controller-alpine.md#3-verify-the-package-recommended). Alpine has `sha256sum` and `openssl` (`apk add openssl` if needed); or verify the archive on another Linux machine.
1. **Validation**: `controller.name` and `controller.host` are required. `org_id`/`app_id`/`client_id`/`client_secret` are required unless a server username is given. `agent.application_server` is required for Java agent instances. `viper.archives` (Java) or `viper.assemblies` (.NET) can't be empty or contain only `/opt/dummy`. The YAML syntax of `installation.yaml` and `global.yaml` is validated first (see [the syntax check](#how-alpine-reads-the-configuration)).
2. **Upgrades keep your settings**: When a new package is extracted, all non-empty values, lists, the client certificate and `agent.native_conf` from the backed-up `installation.yaml`, and all values from `global.yaml`, are restored into the new templates. The legacy `controller.jolokia_port` and `viper.port` options are no longer used and are dropped.
3. **Secrets** are stored in plain text. Restrict access to `etc/sysconfig/vfunction/`, or use environment variables.
4. **Which application instances to profile**: each profiled application instance needs its own agent-mode instance, also when several run on the same machine (for example several Tomcat instances). If the application runs as several identical instances behind a load balancer, the agent is needed on only one of them. If the application's instances each do a different job, install the agent on each instance ([best practices](https://kb.vfunction.com/installations/prerequisites/installation-best-practices)).
