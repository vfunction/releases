# Controller Installation Configuration Reference — Windows

_For vFunction 5.2.2273. Last updated 2027-01-01._

This document is a complete reference for the configuration options used by the vFunction controller installation on **Windows** (`vfunction-controller-windows-installation.v$Version.zip`, installed with `install.ps1`).

For other platforms, see: [Linux](controller-linux-configuration.md), [Alpine](controller-alpine-configuration.md), [Restricted (legacy Linux)](controller-restricted-linux-configuration.md).

## Concepts

- **Instance** – one controller configuration, with its own `installation.yaml`, one **mode** and one **type**.
- **Mode** – `agent` (runtime agent attached to your application) or `viper` (static analysis of your binaries).
- **Type** – `java` or `dotnet`.
- The package ships two instances in **agent** mode: `default-java` and `default-dotnet`. Create more with:
  ```powershell
  .\create-instance.ps1 -instance $Instance -type dotnet -agentMode true   # -type java for Java
  .\create-instance.ps1 -instance $Instance -type dotnet -viperMode true   # -type java for Java
  ```
- Configuration files:
  - `installation.yaml` – per instance.
  - `global.yaml` – shared by all instances.
  - `client_certificate.crt` / `client_certificate.key` – per instance, optional (mTLS). On Windows these are **separate files**, not YAML keys.

In the commands and paths below, `$Root` is the vFunction folder (normally `C:\vfunction`), `$LogDir` the logs folder
(`$Root\log`, or `general.custom_logs_folder`), `$Instance` the name of an instance and `$Version` the version of the
package, as in its file name. Set them in PowerShell to run the commands as they are, for example:

```powershell
$Version = '5.2.2273'
$Instance = 'orders-agent'
$Root = 'C:\vfunction'
$LogDir = "$Root\log"
```

## Requirements for the .NET agent

From the vFunction knowledge base ([.NET Windows dynamic agent prerequisites](https://kb.vfunction.com/installations/prerequisites/mono-dynamic-agent/dotnet/host/windows-admin)):

- **Applications:** C# applications on .NET 6.0, 7.0 or 8.0 (`agent.version: dotnet`) or .NET Framework 4.x (`agent.version: framework`), 32-bit or 64-bit, started as an IIS web app, a Windows service or from the command line.
- **Free resources** for the agent on the application's machine: 1 vCPU and 1 GB RAM.
- **No other .NET profiler on the application.** .NET allows only one enabled profiler per process (for example Dynatrace OneAgent or Datadog). See [Running next to other .NET profilers](#running-next-to-other-net-profilers).
- **Startup time:** the agent can slow down the application's startup. If something restarts the application when it starts too slowly, double that timeout.
- **Network:** the machine must reach the vFunction server on the port the server uses (80 or 443).
- **One instance per application instance:** each profiled application instance needs its own vFunction instance, for example several IIS sites (each with its own application pool) or several Windows services on the same machine ([best practices](https://kb.vfunction.com/installations/prerequisites/installation-best-practices)).
- **Load-balanced applications:** if the application runs as several identical instances behind a load balancer, the agent is needed on only one of them. If the application's instances each do a different job, install the agent on each instance ([best practices](https://kb.vfunction.com/installations/prerequisites/installation-best-practices)).

## Requirements for the Java agent

From the vFunction knowledge base ([Java Windows dynamic agent prerequisites](https://kb.vfunction.com/installations/prerequisites/mono-dynamic-agent/java/host/windows-admin)):

- **Operating system:** Windows Server 2012 R2 or later.
- **Application servers:** Apache Tomcat 6+, Eclipse Jetty 9.4.20+, IBM WebSphere 8.5.5+, IBM WebSphere Liberty 22+, Open Liberty 21+, Oracle WebLogic 10.3.6+, Payara 5.2020+, Red Hat JBoss 7.2+ and WildFly 14.0.1+. Set [`agent.application_server`](#agentapplication_server) to the matching value, or to `other`.
- **JVMs:** Amazon Corretto 8, 11 and 17, Azul Zulu 8 and 11, IBM J9 8.0.3+, Oracle HotSpot / OpenJDK 8, 9, 11 and 17, OpenJ9 8, 11 and 17, and SAPMachine 8 and 11. Set [`agent.application_java_version`](#agentapplication_java_version) to the Java version of the application. For an application on Java 6 or 7, check with vFunction support before you install.
- **Free resources** for the agent on the application's machine: 1 vCPU and 1 GB RAM.
- **Network:** the machine must reach the vFunction server on the port the server uses (80 or 443).
- **Startup time:** the agent can slow down the application's startup. If something restarts the application when it starts too slowly, double that timeout.
- **JVM options:** know where the application's JVM options (or environment variables) are set. The agent's arguments from `vmargs-examples` are added there.
- **Permissions:** the account that runs the Java application (for example the account of the Tomcat service) needs Full Access to `$Root` and everything below it ([KB](https://kb.vfunction.com/installations/general-troubleshooting/mono-dynamic-agent/java/host/windows)).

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
- [`controller.json_auth`](#controllerjson_auth)
- [Client certificate files](#client-certificate-files)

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

**🟣 [Agent — .NET](#agent-section--net)**
- [`agent.version`](#agentversion)
- [`agent.environment`](#agentenvironment)
- [`agent.application_name`](#agentapplication_name)
- [`agent.architecture`](#agentarchitecture)
- [`agent.application_command`](#agentapplication_command)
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
- [Requirements for the .NET agent](#requirements-for-the-net-agent)
- [Requirements for the Java agent](#requirements-for-the-java-agent)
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
- [Troubleshooting: the .NET agent doesn't load](#troubleshooting-the-net-agent-doesnt-load)
- [Troubleshooting: the Java agent](#troubleshooting-the-java-agent)
- [Troubleshooting: Scripts Blocked by Windows](#troubleshooting-scripts-blocked-by-windows)

---

## Global Configuration (`global.yaml`)

### `general.custom_logs_folder`
- **Type:** String (path)
- **Description:** Custom folder for all controller logs (installation log and per-instance logs under `instances\$Instance\`). It's applied to the agent log path in the .NET agent `conf.json`, the Java `vmargs-examples`, the viper service `logpath`, the Java viper `-Dlogs_dir`, and the .NET viper `nlog.config`.
- **Example Values:** `"D:\vfunction-logs"`
- **Default:** `$Root\log`

### `general.custom_sleep_after_service_start`
- **Type:** Integer (seconds)
- **Description:** How long to wait after starting the viper service/process before checking that it's running.
- **Default:** `10`

### `general.custom_sleep_after_service_stop`
- **Type:** Integer (seconds)
- **Description:** How long to wait after stopping the viper service/process.
- **Default:** `1`

### `general.skip_server_certificate_check`
- **Type:** Boolean
- **Description:** Whether the installation's own requests to the server (the connectivity check of `install.ps1` / `upgrade.ps1` / `restart-controller.ps1` and the automatic application creation) skip the check of the server's TLS certificate. By default (`true`) the check is skipped, in both Windows PowerShell 5.1 and PowerShell 7, so servers with self-signed or internal-CA certificates work. Set it to `false` to check the certificate. This is more secure: the client credentials and the server password are then sent only to a server whose certificate this machine trusts. With `false`, a self-signed or internal-CA server certificate must be trusted on this machine (import the CA into **Trusted Root Certification Authorities**, Local Computer). Any value other than `false` skips the check.
- **Note:** Older packages skipped the check in PowerShell 7 but not in Windows PowerShell 5.1. Now both skip it by default. The scripts also enable TLS 1.2 in Windows PowerShell 5.1, which older Windows versions don't always use by default.
- **Example Values:** `true`, `false`
- **Default:** `true`

### `controller.poll_interval_secs`
- **Type:** Integer (seconds)
- **Description:** How often the agent/viper polls the vFunction server for instructions.
- **Default:** `5`

### `controller.upload_interval_secs`
- **Type:** Integer (seconds)
- **Description:** How often the agent uploads collected data.
- **Applies to:** agent mode
- **Default:** `15`

### `viper.use_machine_java_for_viper`
- **Type:** Boolean or String (path)
- **Description:** Which Java runtime runs a Java viper instance.
  - `false` – the bundled OpenJ9 JRE (`$Root\j9\jre\bin\java.exe`).
  - `true` – the `java.exe` found in `PATH`.
  - `C:\path\to\bin\java.exe` – this Java binary.

  If the requested Java can't be found, the installation of that instance fails.
- **Applies to:** viper mode, Java
- **Default:** `false`

### `proxy.http_proxy`
- **Type:** String (URL)
- **Description:** HTTP proxy used by the agent/viper to reach the server (`http_proxy_uri` in `conf.json`).
- **Example Values:** `"http://proxy.example.com:3128"`

### `proxy.https_proxy`
- **Type:** String (URL)
- **Description:** HTTPS proxy used by the agent/viper (`https_proxy_uri`).

### `proxy.no_proxy`
- **Type:** String
- **Description:** Hosts that bypass the proxy (`no_proxy`).
- **Example Values:** `"localhost,127.0.0.1"`

> The installation's own requests to the server (the connectivity check of `install.ps1` / `upgrade.ps1` / `restart-controller.ps1` and the automatic application creation) use the same settings: `https_proxy` for an `https://` server URL, `http_proxy` for an `http://` one. `no_proxy` is a comma-separated list: `*` matches all hosts, and `example.com` or `.example.com` matches the domain and its subdomains (ports are ignored). If the proxy for the server URL isn't set here, PowerShell keeps its default (the Windows proxy settings of the account, and in PowerShell 7 also the `HTTPS_PROXY` / `HTTP_PROXY` environment variables). When a check fails, the error message shows the proxy that was used.

---

## Controller Section

### `controller.name`
- **Type:** String (Required)
- **Description:** Display name of this controller in the vFunction server UI.

### `controller.host`
- **Type:** String (Required)
- **Description:** vFunction server URL, including the protocol. Checked for connectivity during installation (unless `-noServices true`).
- **Example Values:** `"https://vfunction.example.com"`

### `controller.org_id`
- **Type:** String (Required unless the application is created automatically)
- **Description:** Organization ID. To get `org_id`, `app_id`, `client_id` and `client_secret`: in the vFunction server UI, select the application, then **Learning** > **Select Controllers** > **Install Controller**, and copy the values from the YAML box ([KB](https://kb.vfunction.com/installations/install/mono-dynamic-agent/dotnet/host/core/windows-iis)).

### `controller.app_id`
- **Type:** String (Required unless the application is created automatically)
- **Description:** Application ID.

### `controller.client_id`
- **Type:** String (Required unless the application is created automatically)
- **Description:** Client ID used to authenticate to the server.

### `controller.client_secret`
- **Type:** String (Required unless the application is created automatically)
- **Description:** Client secret matching `client_id`.

### `controller.type`
- **Type:** String
- **Description:** Instance type, set by the template chosen when the instance was created. **Don't change it.**
- **Allowed Values:** `java`, `dotnet`
- **Default:** `java`

### `controller.tags`
- **Type:** Array of Strings
- **Description:** Tags attached to this controller in the server.
- **Env var format:** comma-separated

### `controller.instrconf_additions.inclusions`
- **Type:** Array of Strings (prefixes)
- **Description:** Extra prefixes added to `method_selection.inclusions` in the agent `instrconf.json`. Prefixes that are already in the list aren't added again.
- **Applies to:** agent mode
- **Env var format:** comma-separated

### `controller.instrconf_additions.exclusions`
- **Type:** Array of Strings (prefixes)
- **Description:** Extra prefixes added to `method_selection.exclusions` in the agent `instrconf.json`.
- **Applies to:** agent mode
- **Env var format:** comma-separated

### `controller.json_auth`
- **Type:** Boolean
- **Description:** Sets the `json_auth` flag in the generated `conf.json`: the token requests to the server are sent as `application/json` instead of `application/x-www-form-urlencoded`. Use it when a proxy between the application and the server accepts only `application/json` and the token request fails with `400 Bad Request` ([KB](https://kb.vfunction.com/installations/known-issues/mono-dynamic-agent/dotnet/controller-send-token-as-json)). Apply it with `upgrade.ps1 -instances $Instance`. Change it only when instructed by vFunction support.
- **Default:** `false`
- **Note:** Not in the template.

### Client certificate files
For mutual TLS with the server, put PEM files at:
```
$Root\config\installation\instances\$Instance\client_certificate.crt
$Root\config\installation\instances\$Instance\client_certificate.key
```
The package ships them empty. When both files have content, they're used for the connectivity check and referenced from `client_cert_path`/`client_key_path` in the agent/viper `conf.json`. They're backed up and restored on upgrade. The `controller.client_certificate` YAML block used on Linux isn't supported on Windows.

---

## Server Application Section

Optional automatic creation of the application on the server. It works the same way as on Linux:

1. Leave `controller.org_id`, `app_id`, `client_id` and `client_secret` empty.
2. Set `server_application.name`.
3. Provide credentials: username with `-serverUsername` or `server_application.server_username`, password with `-serverPassword`, `server_application.server_password`, or the interactive prompt.
4. Run `install.ps1`. The returned IDs are written into `installation.yaml`.

Skipped when `-noServices true` is used.

Instances that should connect to the **same application** on the server, for example an agent instance and a viper instance of that application, can use the same `server_application.name`. Instances that belong to different applications need different names, otherwise they all connect to the same application. If the application already exists on the server, the server returns its existing IDs instead of creating a new application. So you don't need to copy the four IDs from one instance to the other: set the same name in each instance and run `install.ps1` with the server credentials for each one.

### `server_application.name`
- **Type:** String (Required for automatic creation)
- **Description:** Application name to create or look up on the server.

### `server_application.include_classes`
- **Type:** String (comma-separated prefixes)
- **Description:** "Classes to include" setting of the new application: the top-level namespaces / packages of the application's own code (confirm them with the development team).
- **Note:** For a .NET application without a top-level namespace, set **Classes to include** to `no_namespace` in the server UI: **Learning** > **Select Controllers** > **Configure Packages** ([KB](https://kb.vfunction.com/installations/known-issues/mono-dynamic-agent/dotnet/how-to-dotnet-no-namespace)).
- **Default:** `"com."`

### `server_application.allowed_users`
- **Type:** String (comma-separated emails)
- **Description:** Users granted access to the new application.

### `server_application.new_user_default_password`
- **Type:** String
- **Description:** First-login password for users created through `allowed_users`. Required when `allowed_users` is set.

### `server_application.server_username`
- **Type:** String (email)
- **Description:** Server user that creates the application. When set, `org_id`/`app_id`/`client_id`/`client_secret` aren't required.
- **Note:** Not in the template.

### `server_application.server_password`
- **Type:** String
- **Description:** Password for `server_username`.
- **Note:** Not in the template. Prefer the prompt: the typed password isn't shown and doesn't appear on any command line. `-serverPassword` also works; `install.ps1` prints it as `********` in its list of parameters.

---

## Agent Section — Java

**Applies to:** agent mode, Java. Generated files: `$Root\config\agent\instances\$Instance\{conf.json, instrconf.json, native-conf.json, vfunction-runtime-override.properties, vmargs-examples\}`.

### `agent.application_server`
- **Type:** String (Required for Java agent)
- **Description:** Application server that runs your application. Any value other than `other` enables EJB tracking and server-specific AOP settings, and selects the `vmargs-examples` file.
- **Allowed Values:** `weblogic`, `websphere85`, `websphere9`, `liberty`, `tomcat`, `wildfly`, `payara`, `other`
- **Default:** `other`

### `agent.disable_jdbc`
- **Type:** Boolean
- **Description:** Disables JDBC-driver-level DB tracking.
- **Default:** `false`

### `agent.disable_spring`
- **Type:** Boolean
- **Description:** Disables Spring bean tracking and class-loader resource tracking.
- **Default:** `false`

### `agent.application_java_version`
- **Type:** Integer
- **Description:** Java version of the application. For `11`, `17`, `21` or `25`, `--add-opens=java.base/java.lang=ALL-UNNAMED` is added to the `vmargs-examples`.
- **Default:** `8`

### `agent.add_pid_to_log_file`
- **Type:** Boolean
- **Description:** Adds the process ID to the agent log file name in the `vmargs-examples`.
- **Default:** `false`

### `agent.override_properties`
- **Type:** Array of Strings (`key=value`)
- **Description:** Agent runtime properties merged into `vfunction-runtime-override.properties`. Existing keys (exact match) are updated and new keys are appended. The value can contain `=`.
- **Env var format:** comma-separated

> `native-conf.json` isn't managed from YAML on Windows (`agent.native_conf` is ignored). It's created once, and your edits to the file are kept across reinstalls.

---

## Agent Section — .NET

**Applies to:** agent mode, .NET.

### `agent.version`
- **Type:** String
- **Description:** .NET flavor of the application. Selects which set of `vmargs-examples` is generated.
- **Allowed Values:** `dotnet` (.NET / .NET Core), `framework` (.NET Framework)
- **Default:** `dotnet`

### `agent.environment`
- **Type:** String
- **Description:** How the application is hosted. Used in the final installation message to point you to the matching example.
- **Allowed Values:** `iis`, `service`, `command`
- **Default:** `iis`

### `agent.application_name`
- **Type:** String
- **Description:** IIS application pool to profile. Sets the agent `cmd` filter to `C:\Windows\System32\inetsrv\w3wp.exe -ap "OrdersAppPool"` for `application_name: OrdersAppPool` (`SysWOW64` instead of `System32`, depending on `agent.architecture`). Ignored if `agent.application_command` is set.
- **Example Values:** `"OrdersAppPool"`

> **In-process hosting only.** This filter matches the IIS worker process (`w3wp.exe`), so it fits .NET Framework apps and ASP.NET Core apps hosted **in-process** (`hostingModel="inprocess"`). With ASP.NET Core **out-of-process** hosting, IIS starts the app as a separate `dotnet.exe` or `Orders.exe` (the app's own executable) process, so this filter probably never matches. For these apps, set [`agent.application_command`](#agentapplication_command) to the app's full command line, or leave both fields empty to remove the filter. `cmd` must match the process's command line exactly (see [`agent.application_command`](#agentapplication_command)). We haven't confirmed whether the child process gets the app-pool variables, so check out-of-process setups with vFunction support.

### `agent.architecture`
- **Type:** String
- **Description:** Bitness of the IIS worker process, used with `application_name`. `x64` → `C:\Windows\System32\inetsrv\w3wp.exe` (64-bit). `x86` → `C:\Windows\SysWOW64\inetsrv\w3wp.exe` (32-bit application pools).
- **Allowed Values:** `x64`, `x86`
- **Default:** `x64`

### `agent.application_command`
- **Type:** String
- **Description:** Full command line of the process to profile. Written to `cmd` in `conf.json`. Takes precedence over `application_name`. If neither is set, the `cmd` filter is removed.
- **Matching:** the agent compares `cmd` with the process's command line as an exact string, including repeated spaces, so a value that differs only in spacing doesn't match. The agent writes the process's command line to `vfagent.net.log` as `cmd line: ...` (or to `%TEMP%\vfagent.net.log` of the account that runs the application, if it can't write to its log folder). Copy the value from there ([KB](https://kb.vfunction.com/installations/known-issues/mono-dynamic-agent/dotnet/dotnet-cmd-does-not-match-process)).
- **Example Values:** `"C:\\apps\\orders\\Orders.exe --port 5000"`

### `agent.log_level`
- **Type:** String
- **Allowed Values:** `trace`, `debug`, `info`, `warning`, `error`, `critical`
- **Default:** `debug`

### `agent.add_pid_to_log_file`
- **Type:** Boolean
- **Description:** Adds `.{pid}` to `vfagent.net.log`.
- **Default:** `false`

### `agent.enable_rejit`
- **Type:** Boolean
- **Description:** Enables ReJIT (`tracking_conf.rejit`). Required to run the vFunction agent next to the Datadog .NET tracer (see [Running next to other .NET profilers](#running-next-to-other-net-profilers)).
- **Default:** `false`

### `agent.disable_db` / `disable_files` / `disable_sockets`
- **Type:** Boolean
- **Description:** Disable the agent's tracking of database calls, file access or socket access (`tracking_conf.db` / `files` / `sockets` set to `false` in `conf.json`). Use them only when vFunction support asks for it, for example to find which component causes high CPU or memory ([KB](https://kb.vfunction.com/installations/known-issues/mono-dynamic-agent/dotnet/how-to-disable-db-file-socket-tracking)). Apply them with `upgrade.ps1 -instances $Instance`, then restart the application. Set them here rather than in `conf.json`, because `install.ps1` and `upgrade.ps1` regenerate `conf.json`.
- **Default:** `false` (everything is tracked)

### Running next to other .NET profilers

.NET allows only one enabled profiler per process. If another profiler is attached to the application, the vFunction agent doesn't load: no `vfagent.net.log` is written, and Process Explorer shows another `COR_PROFILER` / `CORECLR_PROFILER` value in the process's environment ([best practices](https://kb.vfunction.com/installations/prerequisites/installation-best-practices)).

- **Dynatrace OneAgent:** disable it for this application only, by adding these variables to the application's environment (for IIS, to the application pool next to the vFunction variables): `COMPlus_ReadyToRun=0`, `DT_AGENTACTIVE=true`, `DT_DISABLE_AGENT=true`. Or use the vFunction multiplexer to run both ([KB](https://kb.vfunction.com/installations/known-issues/mono-dynamic-agent/dotnet/dynatrace-prevents-agent-hook)).
- **Datadog:** set `agent.enable_rejit: true`, keep only `VF_AGENT_CONF_LOCATION` and `DOTNET_TailCallOpt=0` on the application, and register the vFunction profiler in Datadog's `loader.conf` ([KB](https://kb.vfunction.com/installations/known-issues/mono-dynamic-agent/dotnet/how-to-install-dotnet-agent-in-parallel-with-datadog)):
  ```
  CUSTOM;{cd7d4b53-96c8-4552-9c11-6e41df8eab8a};win-x64;$Root\agent\vfagent.net.dll
  CUSTOM;{cd7d4b53-96c8-4552-9c11-6e41df8eab8a};win-x86;$Root\agent\vfagent.net.x86.dll
  ```
- **Other profilers:** switch between them and the vFunction agent with a flag in the start script of the application, so that only one of them is enabled at a time.

---

## Viper Section — Java

**Applies to:** viper mode, Java. Runs as the `viper-$Instance` Windows service, display name `vFunction Viper orders-viper` (for the instance `orders-viper`) (or a process, with `-runAsServices false`).

**Stored procedures:** the database connection for the stored procedure analysis isn't set in `installation.yaml`. Set it in the vFunction UI, on the controllers screen under **Advanced** > **DB connection**.

### `viper.archives`
- **Type:** Array of Strings (paths / globs) (Required)
- **Description:** Application binaries to analyze. Replace the template's `C:\dummy` entry. **The installation fails if `C:\dummy` is the only entry.**
- **Example:**
  ```yaml
  viper:
    archives:
      - C:\apps\orders\lib\**\*.jar
  ```
- **Env var format:** comma-separated

### `viper.spring.custom_context_roots`
- **Type:** Array of Strings
- **Description:** Additional Spring XML context roots.
- **Env var format:** comma-separated

### `viper.spring.root_bean_classes`
- **Type:** Array of Strings
- **Description:** Classes to treat as Spring root beans.
- **Env var format:** comma-separated

### `viper.jvm_memory_params`
- **Type:** String
- **Description:** JVM memory flags for viper.
- **Default:** `"-Xms300m -Xmx1g -Xss50m"`
- **Note:** Not in the template.

### `viper.debug_mode`
- **Type:** Boolean
- **Description:** Enables `DEBUG` logging for viper.
- **Default:** `false`

### `viper.trace_mode`
- **Type:** Boolean
- **Description:** Enables `TRACE` logging for viper (takes precedence over `debug_mode`).
- **Default:** `false`

---

## Viper Section — .NET

**Applies to:** viper mode, .NET (`$Root\viper\dotnet\Viper.net.exe`).

**Stored procedures:** the database connection for the stored procedure analysis isn't set in `installation.yaml`. Set it in the vFunction UI, on the controllers screen under **Advanced** > **DB connection**.

### `viper.assemblies`
- **Type:** Array of Strings (paths / globs) (Required)
- **Description:** The folder(s) that contain the application's assemblies (DLLs, EXEs and resource files), such as its `bin` folder. Give folder paths, not file names ([KB](https://kb.vfunction.com/installations/configurable-settings/mono-static-agent/dotnet/windows)). Replace the template's `C:\dummy` entry. **The installation fails if `C:\dummy` is the only entry.**
- **Env var format:** comma-separated

### `viper.detect_convention_routes`
- **Type:** Boolean
- **Description:** Reports MVC actions without routing attributes as `{controller}/{action}` endpoints.
- **Default:** `false`

---

## Environment Variable Overrides

The naming is the same as on Linux: `.` and `-` become `_`, upper-cased. Environment variables take precedence over the file, for every option at any nesting level.

| File | Pattern | Example |
|------|---------|---------|
| `global.yaml` | `VF_GLOBAL_` + section + `_` + key | `VF_GLOBAL_PROXY_HTTPS_PROXY` |
| `installation.yaml` | `VF_CONTROLLER_` + instance + `_` + section + `_` + key | `VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_HOST`, `VF_CONTROLLER_ORDERS_VIPER_VIPER_SPRING_ROOT_BEAN_CLASSES` |

- The scopes are read in this order, and the first one that has the variable wins: **Process** (for example `$env:NAME = ...` in the same PowerShell window), **User** (of the account that runs the script), **Machine**. This is the same order Windows uses for a new process: a User value overrides a Machine value with the same name.
- User variables are those of the account that runs the script. If you elevate with another account's credentials, or run the script from a scheduled task or an automation account, set the variables for that account or in the **Machine** scope.
- For each variable that overrides the file, the script logs `Using environment variable VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_CLIENT_SECRET (Machine scope) instead of the configuration file.` (with the variable and its scope) The value isn't logged.
- List options take a **comma-separated** value (including `controller.tags`).

---

## Scripts Reference

All scripts are in `$Root\controller-installation\`. If Windows blocks them, see [Troubleshooting: Scripts Blocked by Windows](#troubleshooting-scripts-blocked-by-windows). Every run is appended to `$LogDir\controller-installation.log`.

**Administrator rights** (an elevated PowerShell: right-click PowerShell > **Run as administrator**) are needed only for instances that run viper as a Windows service, which is the default for viper mode. For these instances, `install.ps1`, `upgrade.ps1`, `restart-controller.ps1` and `delete-instance.ps1` stop before changing anything if they don't run as Administrator, and print `ERROR: Instance(s) orders-viper run viper as a Windows service, which needs Administrator rights.` Agent-mode instances, and viper instances installed with `-runAsServices false` (viper runs as a process), don't need Administrator rights. Without them, extract the package to a folder that your account can write to.

> **Attaching the .NET agent to the application usually needs Administrator rights, even in agent mode.** The scripts don't change your application: you add the variables from `vmargs-examples` yourself. For an IIS web app (`appcmd`, IIS Manager's Configuration Editor or `C:\Windows\System32\inetsrv\config\applicationHost.config`, then recycling the application pool or `iisreset`) and for a Windows service (the `Environment` value under `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\OrdersService` (the service's name, as `Get-Service` shows it), then restarting the service), this step needs an elevated prompt. Only an application that you start yourself, from a command line or a start script (the `standard-executables` example), can be attached without Administrator rights.

PowerShell parameters take string values, so switches are written `-scriptMode true`, not `-scriptMode` alone.

| Script | What it does |
|--------|--------------|
| [`create-instance.ps1`](#create-instanceps1) | Creates a new instance (mode + type) from a template |
| [`install.ps1`](#installps1) | Installs (or reinstalls) one instance from its `installation.yaml` |
| [`upgrade.ps1`](#upgradeps1) | Re-applies the configuration of installed instances, and upgrades them after a new package is extracted |
| [`restart-controller.ps1`](#restart-controllerps1) | Restarts the viper services / processes of installed instances |
| [`delete-instance.ps1`](#delete-instanceps1) | Stops and removes an instance |
| [`collect-logs.ps1`](#collect-logsps1) | Collects logs and generated configuration into one zip file for vFunction support |

**Typical flow:**
```powershell
# Allow scripts to run in this PowerShell window only (reset when the window is closed)
Set-ExecutionPolicy -Scope Process Bypass -Force

# Extract the package (creates C:\vfunction)
Expand-Archive vfunction-controller-windows-installation.v$Version.zip -DestinationPath C:\
cd C:\vfunction\controller-installation

.\create-instance.ps1 -instance orders -type dotnet -agentMode true           # 1. create
notepad C:\vfunction\config\installation\instances\orders\installation.yaml   # 2. configure
.\install.ps1 -instance orders                                                 # 3. install
.\upgrade.ps1 -instances orders                                                # 4. after later configuration changes
```

**Running the scripts without changing the execution policy of the window:**

Instead of running a script directly (`.\install.ps1 ...`), you can start it in a new PowerShell process that is allowed to run scripts. This is also the recommended way to call the scripts from automation, such as CI jobs, provisioning tools, or your own wrapper scripts.

```powershell
# Windows PowerShell 5.1
powershell -ExecutionPolicy Bypass -File C:\vfunction\controller-installation\install.ps1 -instance orders -scriptMode true

# PowerShell 7
pwsh -ExecutionPolicy Bypass -File C:\vfunction\controller-installation\install.ps1 -instance orders -scriptMode true
```

- `-ExecutionPolicy Bypass` applies only to that one PowerShell process. Nothing on the machine is changed permanently.
- It **doesn't help** if the execution policy is set by your IT department (`MachinePolicy` / `UserPolicy`). See [Troubleshooting: Scripts Blocked by Windows](#troubleshooting-scripts-blocked-by-windows).
- In automation, check whether the script succeeded right after the call, using `$?` or `$LASTEXITCODE` (non-zero means failure). Run the call as a standalone statement. If you assign it to a variable (`$out = powershell -File ...`), the script's console output goes into the variable and isn't printed.

### `create-instance.ps1`

Creates a new instance: copies the template for the chosen mode and type to `$Root\config\installation\instances\$Instance\installation.yaml`, creates empty `client_certificate.crt/.key` placeholders, and records the mode. Edit the file and then run `install.ps1`.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-instance` | Instance name (letters, digits, `.`, `-`, `_`; can't start or end with `.`; other names are rejected). Prompted for if missing | – |
| `-type` | Instance type (any other value is rejected). Prompted for if missing | – |
| `-agentMode true` | Agent mode (exactly one of the two modes is required; prompted for if missing) | – |
| `-viperMode true` | Viper mode | – |

```powershell
.\create-instance.ps1 -instance orders-iis -type dotnet -agentMode true
.\create-instance.ps1 -instance orders-viper -type java -viperMode true
```

`default-java` and `default-dotnet` (agent mode) already exist in the package.

The script refuses to create an instance that already exists, so an existing `installation.yaml` is never overwritten. To change an existing instance, edit its `installation.yaml` and run `upgrade.ps1 -instances $Instance`. To recreate it, run `delete-instance.ps1 -instance $Instance` first.

### `install.ps1`

Installs one instance. It validates `installation.yaml`, checks the connection to the server, optionally [creates the application](#server-application-section), and generates the agent or viper configuration.
- **Agent mode:** nothing is started. Configure your application (IIS, service, executable or JVM) with the generated `vmargs-examples` (the path is printed at the end).
- **Viper mode:** the `viper-$Instance` Windows service (display name `vFunction Viper orders-viper` (for the instance `orders-viper`); WinSW, automatic start, restarts on failure) is created and started, or a hidden process with `-runAsServices false`. Check it with `Get-Service "viper-$Instance"`.

Running it on an instance that's already installed asks for a confirmation (unless `-scriptMode true` is used), then regenerates the instance's files like `upgrade.ps1`. It deletes only the instance's cached server configuration (`dynConf.json`), which is downloaded again from the server.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-instance` | Instance to install | `default-java` (asks for confirmation; fails in script mode) |
| `-serverUsername` | Server user for automatic application creation | – |
| `-serverPassword` | Password for `-serverUsername` (prompted for if missing) | – |
| `-scriptMode true` | Non-interactive: no logo, no prompts | `false` |
| `-runAsServices false` | Run viper as a plain process instead of a Windows service. Remembered for later upgrades/restarts | `true` |
| `-noServices true` | Skip the connectivity check, application creation and service start | `false` |

```powershell
.\install.ps1 -instance orders
.\install.ps1 -instance orders -serverUsername admin@example.com                  # create the application
.\install.ps1 -instance orders-viper -scriptMode true                              # unattended
[Environment]::SetEnvironmentVariable("VF_CONTROLLER_ORDERS_CONTROLLER_HOST", "https://vf.example.com", "Machine")  # env override (Machine scope)
```

### `upgrade.ps1`

Re-applies the configuration of the installed instances. Use it for both of these:
- **After you edit** `installation.yaml` or `global.yaml` of an installed instance.
- **After you extract a new package** over `$Root`. Your settings and client certificate files are restored from the backup, the agent/viper binaries are updated, and the configuration is regenerated.

For each instance it validates the configuration, checks the connection to the server, regenerates the files and restarts the viper service/process. Restart your applications afterwards so that they load the upgraded agent.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-instances` | Instances to upgrade (PowerShell array) | all installed instances (always all right after a new package is extracted) |
| `-scriptMode true` | Don't print the logo / prompts | `false` |

```powershell
.\upgrade.ps1
.\upgrade.ps1 -instances orders,orders-viper

# Upgrade to a new version
Expand-Archive vfunction-controller-windows-installation.v$Version.zip -DestinationPath C:\ -Force
C:\vfunction\controller-installation\upgrade.ps1 -scriptMode true
```

### `restart-controller.ps1`

Restarts the viper service (or process) of installed instances, after checking the connection to the server. Agent-mode instances have no service of their own; restart your application (for IIS, `iisreset` or recycle the application pool).

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-instances` | Instances to restart | all installed instances |
| `-scriptMode true` | Don't print the logo | `false` |

```powershell
.\restart-controller.ps1 -instances orders-viper
```

### `delete-instance.ps1`

Stops and uninstalls the instance's viper service (or process), and removes the instance: its configuration, generated files, data and logs. The backup under `$Root\config\installation\backup\instances\$Instance\` is kept. **There's no confirmation prompt.**

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-instance` | Instance to delete. Prompted for if missing | – |

```powershell
.\delete-instance.ps1 -instance orders-viper
```

**Removing an agent-mode instance:** the script doesn't change your application. The application is still configured to load the agent, so after deleting the instance, remove the settings you added from its `vmargs-examples`, then restart the application. The script prints a reminder with the exact settings for the instance type:
- **.NET on IIS:** remove `VF_AGENT_CONF_LOCATION` and the profiler variables from the application pool's `<environmentVariables>` in `C:\Windows\System32\inetsrv\config\applicationHost.config`. For `version: dotnet` these are `CORECLR_PROFILER_PATH_64`, `CORECLR_PROFILER_PATH_32`, `CORECLR_ENABLE_PROFILING`, `CORECLR_PROFILER` and `DOTNET_TailCallOpt`. For `version: framework` they are `COR_PROFILER_PATH_64`, `COR_PROFILER_PATH_32`, `COR_ENABLE_PROFILING`, `COR_PROFILER` and `COMPlus_TailCallOpt`. Then run `iisreset` (or recycle the application pool).
- **.NET Windows service:** remove the same variables from the `Environment` value under `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\OrdersService` (the service's name, as `Get-Service` shows it), then restart the service.
- **.NET executable:** remove the same variables from the environment / start script of the process, then restart it.
- **Java:** remove the `-agentpath:...\JVMTIAgent.dll...`, `-javaagent:...\runtime-agent.jar...` and `-Dcom.vfunction.logging.logFile=...` JVM arguments, then restart the application.

### `collect-logs.ps1`

Collects everything vFunction support usually needs, for all instances, into a `.zip` named after the version and the time (`…-controller-logs.zip`):
- the installation log and the per-instance logs (including archived logs), from `$LogDir` (`general.custom_logs_folder` is used if it's set),
- each instance's generated `vfunction-runtime-override.properties`, `native-conf.json`, `instrconf.json`, `vmargs-examples`, agent `conf.json` (as `agent-conf.json`), and viper `conf.json`, `repo-conf.yaml`, `vfviper.xml` and `nlog.config`,
- an `info` file per instance: mode, whether it's installed, service or process, `controller.name`, `controller.host`, type and the main agent settings, and the status of the viper service / process,
- host information (`host-status`): Windows version, PowerShell version, memory, processors, and whether the script ran as Administrator.

In the copied files, `client_secret`, the passwords and the `Password=` / `Pwd=` value of connection strings are replaced with `*****`. `installation.yaml` and the client certificate files aren't collected. The script doesn't change the installation and doesn't need Administrator rights. Review the zip before you send it.

The agent writes `vfagent.net.log` to the `%TEMP%` folder of the account that runs the application when it can't write to its log folder. That file isn't collected: add it to the zip yourself if it exists.

| Parameter | Description | Default |
|-----------|-------------|---------|
| `-outputDir` (or `-d`) | Existing folder for the zip file | `%TEMP%` of the account that runs the script |

```powershell
.\collect-logs.ps1 -outputDir C:\support
```

---

## Complete Example Configurations

**`global.yaml`:**
```yaml
general:
  custom_logs_folder: D:\vfunction-logs
  custom_sleep_after_service_start: 10
  custom_sleep_after_service_stop: 1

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

**.NET agent on IIS:**
```yaml
controller:
  name: orders-iis-1
  host: https://vfunction.example.com
  org_id: a1b2c3d4-...
  app_id: f0e1d2c3-...
  client_id: 11111111-...
  client_secret: my-client-secret
  type: dotnet
  instrconf_additions:
    inclusions:
      - Acme.Orders.
    exclusions:
      - Acme.Generated.
  tags:
    - production

agent:
  version: framework
  environment: iis
  application_name: OrdersAppPool
  architecture: x64
  log_level: info
  add_pid_to_log_file: true
  enable_rejit: false
```

> `application_name` targets `w3wp.exe`, so this example only works for apps hosted in-process. For out-of-process ASP.NET Core apps, use `application_command` with the app's full command line instead, or leave both fields empty to remove the filter. See [`agent.application_name`](#agentapplication_name) and check with vFunction support if you are not sure.

**Java agent:**
```yaml
controller:
  name: orders-java-1
  host: https://vfunction.example.com
  org_id: a1b2c3d4-...
  app_id: f0e1d2c3-...
  client_id: 11111111-...
  client_secret: my-client-secret
  type: java

agent:
  disable_jdbc: false
  disable_spring: false
  application_server: tomcat
  application_java_version: 17
  override_properties:
    - com.vfunction.runtime.config.tracking.beans.ejb.mdb.enabled=false
```

**.NET viper:**
```yaml
controller:
  name: orders-viper
  host: https://vfunction.example.com
  org_id: a1b2c3d4-...
  app_id: f0e1d2c3-...
  client_id: 11111111-...
  client_secret: my-client-secret
  type: dotnet

viper:
  assemblies:
    - C:\apps\orders\bin
  detect_convention_routes: true
```

**Java viper:**
```yaml
controller:
  name: orders-java-viper
  host: https://vfunction.example.com
  org_id: a1b2c3d4-...
  app_id: f0e1d2c3-...
  client_id: 11111111-...
  client_secret: my-client-secret
  type: java

viper:
  archives:
    - C:\apps\orders\lib\**\*.jar
  spring:
    custom_context_roots:
      - config/app-context.xml
    root_bean_classes:
      - com.acme.orders.AppConfig
  jvm_memory_params: "-Xms500m -Xmx4g -Xss50m"
```

---

## Minimal Required Configuration

```yaml
controller:
  name: my-controller
  host: https://vfunction.example.com
  org_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890
  app_id: f0e1d2c3-b4a5-6789-0abc-def123456789
  client_id: 11111111-2222-3333-4444-555555555555
  client_secret: my-client-secret
```
Also required: `agent.application_server` (Java agent), and real paths in `viper.archives` / `viper.assemblies` (viper).

---

## Configuration File Locations

| File | Path |
|------|------|
| Instance configuration | `$Root\config\installation\instances\$Instance\installation.yaml` |
| Client certificate | `$Root\config\installation\instances\$Instance\client_certificate.{crt,key}` |
| Global configuration | `$Root\config\installation\global.yaml` |
| Backups | `$Root\config\installation\backup\` |
| Generated agent files | `$Root\config\agent\instances\$Instance\` |
| Generated viper files | `$Root\config\viper\instances\$Instance\` |
| Logs | `$Root\log\` (or `general.custom_logs_folder`) |
| Templates (for new instances) | `$Root\controller-installation\stuff\installation\agent\dotnet\installation.yaml`, and the same for the other modes and types (mode: `agent`/`viper`, type: `java`/`dotnet`) |

---

## Important Notes

**Verify the package first.** Every vFunction installation package contains a signed list of its files
(`VFUNCTION-SHA256SUMS` and `VFUNCTION-SHA256SUMS.sig` in its top directory). Check it right after the download, before
you edit or run anything, with the public key `https://downloads.vfunction.com/cosign/vfunction-prod.pub` and the
commands of the [installation guide](controller-windows.md#3-verify-the-package-recommended). On Windows, run the commands in Git Bash or WSL, on the `.zip` before you extract it for the installation.
1. **Validation**: `controller.name` and `controller.host` are always required. `org_id`/`app_id`/`client_id`/`client_secret` are required unless a server username is given. `agent.application_server` is required for a Java agent. For viper, `viper.archives`/`viper.assemblies` can't be empty or contain only `C:\dummy`.
2. **Upgrades keep your settings**: When a new package is extracted over an existing installation, every non-empty value in the backed-up `installation.yaml` and `global.yaml` is carried into the new templates. This includes nested sections and non-empty lists. The client certificate files are restored too. The legacy `controller.jolokia_port` and `viper.port` options are no longer used and are dropped.
3. **YAML parsing** uses the bundled PSYaml module. Line endings and trailing whitespace are normalized before parsing.
4. **Windows paths**: In YAML, unquoted backslash paths (`C:\apps\x`) are fine. Inside double quotes, escape them (`"C:\\apps\\x"`).
5. **Reinstalling** an installed instance asks for a confirmation (unless `-scriptMode true` is used) and regenerates its files, like `upgrade.ps1`. It deletes only the instance's cached server configuration (`dynConf.json`), which is downloaded again.
6. **Secrets** are stored in plain text under `$Root\config`. Restrict access to that folder.

---

## Troubleshooting: the .NET agent doesn't load

No `vfagent.net.log` in `$LogDir\instances\$Instance\`, and no controller in the vFunction UI after the application was restarted with the variables from `vmargs-examples`. Check these, in this order ([KB](https://kb.vfunction.com/installations/general-troubleshooting/mono-dynamic-agent/dotnet/host/windows/agent-not-loading)):

1. **IIS: is there a worker process?** IIS starts the application pool's worker process (`w3wp.exe`) only when the application gets a request, and stops it when it's idle. Send a request to the application, then check **Worker Processes** in IIS Manager.
2. **`%TEMP%\vfagent.net.log`.** If the agent can't write to its log folder, it writes the log to the `%TEMP%` folder **of the account that runs the application** (for IIS, the application pool identity). The log shows errors such as a DLL that can't be read, or a `cmd` filter (`agent.application_name` / `agent.application_command`) that doesn't match the process.
3. **Permissions:** the account that runs the application must be able to read `$Root\agent\` and `$Root\config\agent\instances\$Instance\`, and write to the log folder.
4. **The variables:** a typo, or variables that don't match the runtime: .NET 6/7/8 uses `CORECLR_*` and `DOTNET_TailCallOpt`, .NET Framework uses `COR_*` and `COMPlus_TailCallOpt`. If you aren't sure which runtime the application uses, set both sets. If the paths still aren't found, try double backslashes in them.
5. **Another profiler:** see [Running next to other .NET profilers](#running-next-to-other-net-profilers).
6. **Microsoft Sysinternals tools:**
   - **Process Explorer:** open the application's process > **Environment** tab, and check that the vFunction variables are there and that `COR_PROFILER` / `CORECLR_PROFILER` is `{cd7d4b53-96c8-4552-9c11-6e41df8eab8a}`.
   - **DebugView** (run as Administrator, capture Win32 and Global Win32, then restart the application): shows the Windows errors when the profiler is loaded.
   - **Process Monitor:** filter on the application's process and check that it opens `vfagent.net.dll`.

For high CPU with the agent, compare the application's CPU and memory with the agent disabled (`COR_ENABLE_PROFILING=0` / `CORECLR_ENABLE_PROFILING=0`), enabled, and enabled with learning started in the vFunction UI ([KB](https://kb.vfunction.com/installations/general-troubleshooting/mono-dynamic-agent/dotnet/host/windows/high-cpu)). The [tracking options](#agentdisable_db--disable_files--disable_sockets) help to find the cause.

---

## Troubleshooting: the Java agent

The application was restarted with the arguments from `vmargs-examples`, but the agent doesn't work or the controller doesn't appear in the vFunction UI. Check these, in this order ([KB](https://kb.vfunction.com/installations/general-troubleshooting/mono-dynamic-agent/java/host/windows)):

1. **Permissions:** find the account that runs the application, stop the application, give that account Full Access to `$Root` and everything below it, and start the application again.
2. **The arguments:** use the file in `$Root\config\agent\instances\$Instance\vmargs-examples\` that matches `agent.application_server`, and copy its text exactly. The arguments change with `agent.application_server` and `agent.application_java_version`, so run `upgrade.ps1 -instances $Instance` after you change them, and copy the arguments again.
3. **Java 11 and later:** the arguments must include `--add-opens=java.base/java.lang=ALL-UNNAMED`. It's generated when `agent.application_java_version` is `11`, `17`, `21` or `25`. If the application fails with `Unrecognized option: --add-opens`, the `=` is missing, for example after the arguments were retyped in `JAVA_TOOL_OPTIONS` ([KB](https://kb.vfunction.com/installations/known-issues/mono-dynamic-agent/java/application-unrecognized-option-add-opens)).
4. **Where the arguments are set:** if the application doesn't read its JVM options from the location in the example, find where its other JVM options (values that start with `-X`, `-D` or `-P`) are set, and add the vFunction arguments there, in the same format (for example XML). If the options are set through `JAVA_OPTS`, put the vFunction arguments in a separate variable, for example `VFUN_OPTS`, and add it to `JAVA_OPTS`. Then restart the application.

To give vFunction support more information:
- **Logs:** run [`collect-logs.ps1`](#collect-logsps1). The agent's logs are in `$LogDir\instances\$Instance\`.
- **Debug logging:** add `-Dcom.vfunction.logging.level=DEBUG` to the vFunction arguments. For a suspected problem with beans tracking, also add `-Dcom.vfunction.logging.level.beanstracking=DEBUG`; with database tracking, `-Dcom.vfunction.logging.level.dbtracking=DEBUG`. Restart the application, reproduce the problem, collect the logs, and then remove the flags.
- **JVM crash:** send the `hs_err_pid*` file. The JVM writes it to the path of `-XX:ErrorFile` if that argument is set, otherwise to the JVM's working directory, or to a temporary directory if the working directory can't be written to.

---

## Troubleshooting: Scripts Blocked by Windows

### What you see

The script stops with:

```
ERROR: Failed to load the PSYaml module: ... is not digitally signed. You cannot run this script on the current system.
```

Older versions of the scripts don't stop there. They keep running and print many follow-up errors, such as `The term 'ConvertFrom-YAML' is not recognized` and `Cannot bind argument to parameter 'yaml' because it is null`. All of these come from that first error. The installation did not succeed and must be run again after the fix below.

### What it means

Windows has a security setting, the **PowerShell execution policy**, that decides which scripts are allowed to run. Windows marks files that were downloaded from the internet (for example, the files extracted from the installation zip). With a strict policy, Windows refuses to run those marked files.

### Step 1: Find out who controls this setting on your machine

Open PowerShell and run:

```powershell
Get-ExecutionPolicy -List
```

Look at the first two lines, `MachinePolicy` and `UserPolicy`:

- **Both are `Undefined`**: you control the setting yourself. Go to **Option A**.
- **Either one has another value** (for example `AllSigned` or `RemoteSigned`): your organization's IT department controls the setting centrally. It can't be changed from your machine, not even by a local administrator. Go to **Option B**.

The installation scripts do this check for you and print only the option that applies.

### Option A: Fix it yourself

1. Open PowerShell as Administrator (right-click PowerShell > **Run as administrator**).
2. Run these two commands in that window, with `$Root` set to the vFunction installation folder (for example `$Root = 'D:\vfunction'`):
   ```powershell
   Get-ChildItem -Path $Root -Recurse -File | Unblock-File
   Set-ExecutionPolicy -Scope Process Bypass -Force
   ```
   The first command removes the "downloaded from the internet" mark from the installation files. The second allows scripts to run in **this window only**. The setting is reset when the window is closed, so nothing on the machine is changed permanently.
3. Run the installation script again from the same window.

### Option B: Ask your IT department

1. Send this request to your IT administrator:
   > Please allow PowerShell scripts to run on machine `APP-SERVER-01`. In Group Policy, set
   > **Computer Configuration > Administrative Templates > Windows Components > Windows PowerShell > Turn on Script Execution**
   > to **Allow local scripts and remote signed scripts** (or **Not Configured**).
2. After IT confirms the change, open PowerShell as Administrator and run:
   ```powershell
   gpupdate /force
   ```
3. Follow **Option A** to remove the "downloaded from the internet" mark from the files, then run the installation script again.
