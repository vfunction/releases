# Controller Installation Configuration Reference — Restricted (Legacy) Linux

_For vFunction 5.2.2284. Last updated 2027-01-01._

This document is a reference for the configuration options used by the **restricted** Linux package, `vfunction-controller-restricted-sudo-less-installation.v$VERSION.tgz`. It's meant for old or locked-down Linux machines where the bundled `yq` can't run. It's a sudo-less package, and everything is installed under the extracted `vfunction/` folder.

The restricted package supports a subset of the [standard Linux](controller-linux-configuration.md) options, with the same names and meanings.

In the commands and paths below, `$BASE_DIR` is the extracted `vfunction` folder, `$LOG_DIR` the logs folder
(`$BASE_DIR/var/log/vfunction`, or `general.custom_logs_folder`), `$INSTANCE` the name of an instance and `$VERSION`
the version of the package, as in its file name. Set them in your shell to run the commands as they are, for
example:

```bash
VERSION=5.2.2284
INSTANCE=orders-agent
BASE_DIR=/opt/apps/vfunction                # the extracted vfunction folder
LOG_DIR=$BASE_DIR/var/log/vfunction
```

## Scope

| | Supported |
|---|---|
| Java agent | ✅ |
| Java viper | ✅ |
| .NET agent | ✅ |
| .NET viper | ✅ |

- Create instances with `bash create-instance.sh -i $INSTANCE -t java -a` (`-t dotnet` for .NET, `-v` for viper mode). The package includes the `default-java` and `default-dotnet` agent-mode instances.
- Install with `bash install.sh -i $INSTANCE`.
- Upgrade with `bash upgrade.sh -i orders-agent,orders-viper`.

## How the Restricted Package Reads the Configuration

The configuration is read with a built-in POSIX `awk` YAML reader (no `yq`). It supports:

- nested sections at any depth,
- scalar values, including values with spaces, quoted values and trailing ` # comments`,
- block lists (`- item`) and flow lists (`[a, b]`),
- block scalars (`key: |`) for the client certificate and `agent.native_conf`.

Anchors, aliases, tags, lists of mappings (`- key: value`) and multi-line values or flow collections aren't supported. Every option can also be set with an [environment variable](#environment-variable-overrides).

**Syntax validation:** before anything else, `install.sh` and `upgrade.sh` check the syntax of `installation.yaml` and `global.yaml` and stop with the line number of each problem, for example:
```
There is an error in the configuration file .../installation/instances/orders/installation.yaml:
  line 3: missing ":" after "host" (or this line continues a value, which is not supported)
```
They check for: tabs in the indentation, lines that aren't `key: value` / `- item` / a comment, indentation that doesn't match the structure, duplicate keys, list items without a parent key, unterminated quotes or flow lists, an unquoted `": "` inside a value (quote such values: `client_secret: 'a: b'`), and the unsupported features above.

## Supported Options

**🌍 Global (`global.yaml`)** – all options, same defaults as Linux:
`general.custom_logs_folder`, `general.custom_sleep_after_service_start` (`1`), `general.custom_sleep_after_service_stop` (`1`), `general.skip_server_certificate_check` (`true`: the installer doesn't check the server certificate; `false` checks it; see the Linux reference), `controller.poll_interval_secs` (`5`), `controller.upload_interval_secs` (`15`), `viper.use_machine_java_for_viper` (`false` | `true` | path to `java`), `proxy.http_proxy`, `proxy.https_proxy`, `proxy.no_proxy`.

**🔌 Controller**

| Option | Required | Notes |
|--------|----------|-------|
| `controller.name` | ✅ | |
| `controller.host` | ✅ | Connectivity is checked (unless `-n`) |
| `controller.org_id` / `app_id` / `client_id` / `client_secret` | ✅ (unless a server username is given) | `client_id`/`client_secret` are verified against the server (unless `-n`) |
| `controller.json_auth` | | Default `false` |
| `controller.tags` | | List |
| `controller.instrconf_additions.inclusions` / `exclusions` | | Lists (agent) |
| `controller.client_certificate.crt` / `key` | | PEM block scalars (mTLS), written to `conf.json` |

**🏗️ Server Application** – automatic application creation works as on [Linux](controller-linux-configuration.md#server-application-section): leave `org_id`/`app_id`/`client_id`/`client_secret` empty, set `server_application.name`, and give the server user with `-u`/`-p` (or `server_application.server_username`/`server_password`, or the interactive prompt). Options: `server_application.name`, `include_classes` (default `com.`), `allowed_users`, `new_user_default_password`, `server_username`, `server_password`. Needs `wget` or `curl`. Skipped with `-n`.

**☕ Agent — Java**

| Option | Type | Default | Notes |
|--------|------|---------|-------|
| `agent.application_server` | String | `other` | Required. `weblogic`, `websphere85`, `websphere9`, `liberty`, `tomcat`, `wildfly`, `payara`, `other` |
| `agent.disable_jdbc` | Boolean | `false` | |
| `agent.disable_spring` | Boolean | `false` | |
| `agent.application_java_version` | Integer | `8` | `11`/`17`/`21`/`25` add `--add-opens` to the `vmargs-examples` |
| `agent.add_pid_to_log_file` | Boolean | `false` | |
| `agent.override_properties` | List of `key=value` | – | Existing keys are updated, new keys appended |
| `agent.native_conf` | String (JSON, block scalar) | – | Replaces `native-conf.json`. Without it, your hand edits to the generated `native-conf.json` are kept on reinstall and upgrade (see [Important Notes](#important-notes)) |

**🔍 Viper — Java**

| Option | Type | Notes |
|--------|------|-------|
| `viper.archives` | List (Required) | Replace `/opt/dummy` |
| `viper.spring.custom_context_roots` | List | |
| `viper.spring.root_bean_classes` | List | |
| `viper.jvm_memory_params` | String | Default `-Xms300m -Xmx3g -Xss50m` |
| `viper.debug_mode` / `viper.trace_mode` | Boolean | Default `false` |

**Stored procedures:** the database connection for the stored procedure analysis isn't set in `installation.yaml`. Set it in the vFunction UI, on the controllers screen under **Advanced** > **DB connection**.

**🟣 Agent — .NET** (`controller.type: dotnet`)

| Option | Type | Default | Notes |
|--------|------|---------|-------|
| `agent.log_level` | String | `debug` | `trace`, `debug`, `info`, `warning`, `error`, `critical` |
| `agent.add_pid_to_log_file` | Boolean | `false` | Log file `vfagent.net.{pid}.log` |
| `agent.enable_rejit` | Boolean | `false` | `tracking_conf.rejit` in the agent `conf.json` |

`controller.*` options (tags, `instrconf_additions`, client certificate) work as for Java. The Java agent options (`application_server`, `native_conf`, `override_properties`, ...) don't apply. The environment variables to set in the application's start script are in `etc/sysconfig/vfunction/agent/instances/$INSTANCE/vmargs-examples/standard-executables`.

**🟣 Viper — .NET** (`controller.type: dotnet`, runs the bundled `Viper.net`)

| Option | Type | Notes |
|--------|------|-------|
| `viper.assemblies` | List (Required) | Replace `/opt/dummy` |
| `viper.detect_convention_routes` | Boolean | Written to `repo-conf.yaml` when `true`/`false` |

**Stored procedures:** the database connection for the stored procedure analysis isn't set in `installation.yaml`. Set it in the vFunction UI, on the controllers screen under **Advanced** > **DB connection**.

---

## Environment Variable Overrides

The naming is the same as on [Linux](controller-linux-configuration.md#environment-variable-overrides). Environment variables take precedence over the file, for every option at any nesting level.

| File | Variable name pattern | Example |
|------|-----------------------|---------|
| `global.yaml` | `VF_GLOBAL_` + section + `_` + key | `VF_GLOBAL_PROXY_HTTPS_PROXY=http://proxy:3128` |
| `installation.yaml` | `VF_CONTROLLER_` + instance + `_` + section + `_` + key | For instance `orders-viper`: `VF_CONTROLLER_ORDERS_VIPER_CONTROLLER_CLIENT_SECRET=secret` |

- `.` and `-` become `_`, and the result is upper-cased.
- List options take a **comma-separated** value (`viper.archives`, `viper.assemblies`, `viper.spring.*`, `controller.instrconf_additions.*`, `agent.override_properties`). The exception is `controller.tags`, which is **space-separated**.
- `controller.client_certificate.*` can't be set with environment variables. `agent.native_conf` can (the JSON as one string).

```bash
export VF_CONTROLLER_ORDERS_CONTROLLER_CLIENT_SECRET='my-secret'
export VF_CONTROLLER_ORDERS_CONTROLLER_TAGS="production eu-west"
bash install.sh -i orders -s -y
```

---

## Scripts Reference

All scripts are in `$BASE_DIR/opt/vfunction/controller-installation/`. Run them with `bash` as a regular user (it's a sudo-less package). Every run is appended to `$LOG_DIR/controller-installation.log`, and all scripts exit with `0` on success and `1` on failure.

| Script | What it does |
|--------|--------------|
| `create-instance.sh` | Creates a new Java or .NET instance (agent or viper mode) from a template |
| `install.sh` | Installs (or reinstalls) one instance |
| `upgrade.sh` | Re-applies the configuration of installed instances, and upgrades them after a new package is extracted |
| `restart-controller.sh` | Restarts the viper processes of installed instances |
| `delete-instance.sh` | Stops and removes an instance |
| `collect-logs.sh` | Collects logs and generated configuration for vFunction support |

**Typical flow:**
```bash
tar -zxf vfunction-controller-restricted-sudo-less-installation.v$VERSION.tgz
cd vfunction/opt/vfunction/controller-installation

bash create-instance.sh -i orders -t java -a                                        # 1. create
vi ../../../etc/sysconfig/vfunction/installation/instances/orders/installation.yaml   # 2. configure
bash install.sh -i orders                                                           # 3. install
bash upgrade.sh -i orders                                                           # 4. after later configuration changes
```

**`create-instance.sh`**

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instance` | Instance name (letters, digits, `.`, `-`, `_`; can't start or end with `.`; other names are rejected). Prompted for if missing | – |
| `-t, --type` | Instance type (any other value is rejected) | `java` |
| `-a, --agent-mode` / `-v, --viper-mode` | Mode (exactly one is required) | – |
| `-s, --script-mode` | Don't print the logo | `false` |

The script refuses to create an instance that already exists, so an existing `installation.yaml` is never overwritten. To change an existing instance, edit its `installation.yaml` and run `bash upgrade.sh -i $INSTANCE`. To recreate it, run `bash delete-instance.sh -i $INSTANCE` first.

**`install.sh`** – validates the configuration, checks the connection to the server, optionally creates the application, and generates the agent/viper files. In viper mode it starts the viper process. Reinstalling an installed instance asks for a confirmation (unless `-y`), regenerates its files like `upgrade.sh`, and deletes only its cached server configuration (`dynConf.json`), which is downloaded again.

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instance` | Instance to install | `default-java` |
| `-u, --server-username` | Server user for automatic application creation | – |
| `-p, --server-password` | Password for `-u` (prompted for if missing, unless `-s`) | – |
| `-s, --script-mode` | Non-interactive (no logo, no prompts) | `false` |
| `-n, --no-services` | Skip the connectivity check, application creation and process start | `false` |
| `-y, --yes` | Answer "yes" to all confirmations | `false` |

```bash
bash install.sh -i orders -u admin@example.com       # create the application, prompt for the password
bash install.sh -i orders -s -y                      # unattended
```

**`upgrade.sh`** – for each instance: restores your settings (after a new package is extracted), validates, checks the connection to the server, regenerates the configuration and restarts the viper process. Restart your applications afterwards so that they load the upgraded agent.

| Option | Description | Default |
|--------|-------------|---------|
| `-i, --instances` | Comma-separated instances | all installed instances |
| `-s, --script-mode` | Don't print the logo | `false` |

```bash
# Upgrade to a new version: extract the new package over the existing folder, then
tar -zxf vfunction-controller-restricted-sudo-less-installation.v$VERSION.tgz   # the new version
bash vfunction/opt/vfunction/controller-installation/upgrade.sh -s
```

**`restart-controller.sh`** – `bash restart-controller.sh [-i orders-agent,orders-viper] [-s]`. Checks the connection to the server and restarts the viper process of each instance (agent-mode instances: restart your application instead).

**`delete-instance.sh`** – `bash delete-instance.sh -i $INSTANCE`. Stops the viper process and removes the instance's configuration, generated files, data and logs (the backup is kept). **There's no confirmation prompt.** For an agent-mode instance, the application is still configured to load the agent: remove the vFunction JVM arguments (`-agentpath:.../libJVMTIAgent.so`, `-javaagent:.../runtime-agent.jar`, `-Dcom.vfunction.instance=$INSTANCE`) or, for .NET, the `VF_AGENT_CONF_LOCATION` / `CORECLR_*` / `DOTNET_TailCallOpt` environment variables, then restart the application. The script prints a reminder.

**`collect-logs.sh`** – `bash collect-logs.sh [-d /tmp]` (default `/tmp`). Creates a `.tgz` named after the version and the time (`…-controller-logs.tgz`) with the logs and each instance's generated configuration. In the viper `conf.json` and `repo-conf.yaml`, `client_secret`, the database password and the `Password=` / `Pwd=` value of connection strings are replaced with `*****`. Review it before you send it.

---

## Example Configuration

```yaml
controller:
  name: legacy-app-1
  host: https://vfunction.example.com
  org_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
  app_id: f0e1d2c3-b4a5-6789-0abc-def123456789
  client_id: 11111111-2222-3333-4444-555555555555
  client_secret: my-client-secret
  tags:
    - legacy

agent:
  application_server: weblogic
  disable_jdbc: false
  disable_spring: false
  application_java_version: 8
  override_properties:
    - com.vfunction.runtime.config.tracking.beans.ejb.mdb.enabled=false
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
commands of the [installation guide](controller-restricted-linux.md#3-verify-the-package-recommended). On an old system without these tools, verify the archive on another Linux machine before you copy it.
1. **Validation**: `controller.name` and `controller.host` are required. `org_id`, `app_id`, `client_id` and `client_secret` are required unless a server username is given (automatic application creation). `agent.application_server` is required for Java agent instances. `viper.archives` (Java) / `viper.assemblies` (.NET) can't be empty or contain only `/opt/dummy`. `controller.type` must be `java` or `dotnet`. The YAML syntax of `installation.yaml` and `global.yaml` is validated first (see [the syntax check](#how-the-restricted-package-reads-the-configuration)).
2. **Upgrades keep your settings**: When a new package is extracted, all non-empty values, lists, the client certificate and `agent.native_conf` from the backed-up `installation.yaml`, and all values from `global.yaml`, are restored into the new templates. If you edited the generated `native-conf.json` by hand (and don't use `agent.native_conf`), your edits are merged into the new file, with the same rules as on Linux: keys you set or uncommented keep your values, list values are combined, and keys that are new in the package are added. The legacy `controller.jolokia_port` and `viper.port` options are no longer used and are dropped.
3. **Secrets** are stored in plain text. Restrict access to `etc/sysconfig/vfunction/`, or pass them as environment variables.
4. **Which application instances to profile**: each profiled application instance needs its own agent-mode instance, also when several run on the same machine (for example several Tomcat instances). If the application runs as several identical instances behind a load balancer, the agent is needed on only one of them. If the application's instances each do a different job, install the agent on each instance ([best practices](https://kb.vfunction.com/installations/prerequisites/installation-best-practices)).
