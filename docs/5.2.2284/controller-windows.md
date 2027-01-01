# Installing the vFunction Controller on Windows

_For vFunction 5.2.2284. Last updated 2027-01-01._

The vFunction Controller connects your application to the vFunction Server. One installation package can hold several
**instances**, one for each monitored application or analysis, and each instance runs in one of two **modes**:

- **agent** - runtime analysis: an agent loaded into your running Java or .NET application. Nothing changes until you
  restart the application with the agent's settings (step 7).
- **viper** - static analysis of your application's binaries (Java JAR / WAR / EAR files, .NET assemblies). The
  installation starts viper as a Windows service.

| Package | Docker Hub repository | Platform |
|---|---|---|
| Controller for Windows (`.zip`) | `vfunction/vfunction-controller-windows-installation` | Windows x64 |

## 1. Prerequisites

- Outbound HTTPS from this machine to the vFunction Server URL. No inbound port is needed. Through a proxy: set it in
  `global.yaml` (`proxy.https_proxy`, `proxy.no_proxy`).
- In the vFunction Server: the application, and its controller settings (select the application, then **Learning** >
  **Select Controllers** > **Install Controller**, and copy the YAML).
- An **elevated PowerShell** (Run as Administrator) for viper instances, which run as a Windows service. Agent instances
  install without Administrator rights, if the package is in a folder you can write to - but attaching the .NET agent
  to IIS or a Windows service (step 7) usually needs Administrator rights.
- Java agent: the Java version of the application, and where its JVM options are set.
- The configuration files must have no tabs.

## 2. Download the package

The package is `vfunction-controller-windows-installation`, saved as
`vfunction-controller-windows-installation.v5.2.2284.zip`. Download it on any machine with the commands below (in
Git Bash or WSL on Windows), then copy the `.zip` to the Windows machine:

```bash
PACKAGE=vfunction-controller-windows-installation
```

The package is published on Docker Hub as an OCI artifact (not a container image, so `docker pull` can't fetch it). It
is the same file that vFunction can send you. With `PACKAGE` set (above), download it with one of these options, on a
machine with HTTPS access to `auth.docker.io`, `registry-1.docker.io` and `production.cloudflare.docker.com`. Without
internet access, ask vFunction for the file.

**Option 1 - `curl` and `jq`:**

```bash
TAG=5.2.2284

TOKEN=$(curl -fsS "https://auth.docker.io/token?service=registry.docker.io&scope=repository:vfunction/$PACKAGE:pull" | jq -r .token)
MANIFEST=$(curl -fsS -H "Authorization: Bearer $TOKEN" -H "Accept: application/vnd.oci.image.manifest.v1+json" \
    "https://registry-1.docker.io/v2/vfunction/$PACKAGE/manifests/$TAG")
FILE=$(jq -r '.layers[0].annotations["org.opencontainers.image.title"]' <<< "$MANIFEST")
DIGEST=$(jq -r '.layers[0].digest' <<< "$MANIFEST")
curl -fL -H "Authorization: Bearer $TOKEN" -o "$FILE" "https://registry-1.docker.io/v2/vfunction/$PACKAGE/blobs/$DIGEST"
echo "${DIGEST#sha256:}  $FILE" | sha256sum -c -
```

**Option 2 - [ORAS](https://oras.land):** `oras pull docker.io/vfunction/$PACKAGE:5.2.2284`

**Option 3 - [crane](https://github.com/google/go-containerregistry/tree/main/cmd/crane) and `jq`:**

```bash
REF=docker.io/vfunction/$PACKAGE
MANIFEST=$(crane manifest "$REF:5.2.2284")
FILE=$(jq -r '.layers[0].annotations["org.opencontainers.image.title"]' <<< "$MANIFEST")
DIGEST=$(jq -r '.layers[0].digest' <<< "$MANIFEST")
crane blob "$REF@$DIGEST" > "$FILE"
echo "${DIGEST#sha256:}  $FILE" | sha256sum -c -
```

## 3. Verify the package (recommended)

Every vFunction package contains a signed list of its files: `VFUNCTION-SHA256SUMS` (the SHA-256 checksum of every
file) and `VFUNCTION-SHA256SUMS.sig` (its signature with the vFunction release key), in the package's top directory.
Check it right after the download, **before you edit any file or run anything from it**. Extract the package into an
empty folder for the check (the installation itself uses the extract command of the next step):

```bash
curl -fsSLO https://downloads.vfunction.com/cosign/vfunction-prod.pub     # the vFunction public key

mkdir pkg && tar xzf <package file> -C pkg && cd pkg     # .zip: unzip <package file> -d pkg
m=$(find . -name VFUNCTION-SHA256SUMS | sed 's|^\./||')

# 1. the file list is signed by vFunction ("Verified OK")
openssl dgst -sha256 -verify ../vfunction-prod.pub -signature <(base64 -d $m.sig) $m

# 2. every file matches the list (no output = all match)
sha256sum -c --quiet $m

# 3. the package has no files that aren't in the list (no output = none)
comm -23 <(find . -type f ! -name 'VFUNCTION-SHA256SUMS*' | sed 's|^\./||' | LC_ALL=C sort) \
         <(sed 's/^[0-9a-f]\{64\} [ *]//' $m | LC_ALL=C sort)
```

All three checks must pass. Then delete the `pkg` folder. On Windows, run the commands in Git Bash or WSL.

## 4. Extract the package

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force      # allows the scripts in this window only
Expand-Archive vfunction-controller-windows-installation.v5.2.2284.zip -DestinationPath C:\
cd C:\vfunction\controller-installation
```

## 5. Create an instance and configure it

The package includes the agent instances `default-java` and `default-dotnet`. For another instance, or for viper:

```powershell
.\create-instance.ps1 -instance <name> -type dotnet -agentMode true     # agent mode   (-type java for Java)
.\create-instance.ps1 -instance <name> -type dotnet -viperMode true     # viper mode
```

Edit `C:\vfunction\config\installation\instances\<name>\installation.yaml`. It documents every option in its comments, and the [configuration reference](controller-windows-configuration.md) describes all of them.
Fill in the `controller:` values from the vFunction Server (step 1):

```yaml
controller:
  name: <a name for this controller>
  host: https://vfunction.example.com     # the vFunction Server URL
  org_id: <from the server>
  app_id: <from the server>
  client_id: <from the server>
  client_secret: <from the server>
```

- **.NET agent:** `agent.version` (`dotnet` or `framework`), `agent.environment` (`iis`, `service` or `command`), and
  for IIS `agent.application_name` (the application pool).
- **Java agent:** `agent.application_server` and `agent.application_java_version` (8, 11, 17, 21 or 25).
- **Java viper:** `viper.archives`, the paths of the application's JAR / WAR / EAR files.
- **.NET viper:** `viper.assemblies`, the folder(s) with the application's assemblies (for example its `bin` folder).
- **Create the application while installing** instead of copying the IDs: leave the four IDs empty, set
  `server_application.name`, and install with `-serverUsername <server user> -serverPassword <password>`.
- `client_secret` is stored in plain text: restrict access to `C:\vfunction\config`, or pass it as the environment
  variable `VF_CONTROLLER_<INSTANCE>_CONTROLLER_CLIENT_SECRET`.

## 6. Install

```powershell
.\install.ps1 -instance <name>
```

It checks the configuration and the connection to the server, and generates the agent files (agent) or installs and
starts the viper service (viper). `-runAsServices false` runs viper as a process instead of a service.

## 7. Agent mode: load the agent into the application

The installation writes the agent's settings to `C:\vfunction\config\agent\instances\<name>\vmargs-examples\`. **Copy
the exact text** of the matching example:

- **Java:** into the application's JVM options, then restart the application.
- **.NET in IIS:** the environment variables of the application pool (`appcmd`, IIS Manager's Configuration Editor, or
  `applicationHost.config`), then recycle the pool or run `iisreset`.
- **.NET Windows service:** the service's `Environment` value under
  `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\<service name>`, then restart the service.

## 8. Verify

- The script ends without an error.
- Viper: `Get-Service viper-<name>` shows it running (display name `vFunction Viper <name>`).
- In the vFunction Server, the controller shows as connected for the application (for an agent, after the application
  was restarted with the agent's settings).

## 9. Day 2

- **Configuration change:** edit `installation.yaml`, then `.\upgrade.ps1 -instances <name>`.
- **Upgrade to a new version:** download and verify the new package, extract it over the installation
  (`Expand-Archive ... -DestinationPath C:\ -Force`), then `.\upgrade.ps1` (it upgrades all the instances and keeps
  your settings). Restart the applications that load the agent.
- **Restart viper:** `.\restart-controller.ps1 -instances <name>`.
- **Remove an instance:** `.\delete-instance.ps1 -instance <name>`. For an agent, also remove its settings from the
  application and restart it.
- **Logs for vFunction support:** `.\collect-logs.ps1 -outputDir C:\support` creates one zip, with `client_secret` and
  the passwords masked. Review it before you send it.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with its packages and their
installation guides. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.

## Support

Contact [vFunction support](mailto:support@vfunction.com).
