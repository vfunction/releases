# Installing the vFunction Controller on Linux

_For vFunction 5.2.2273. Last updated 2027-01-01._

The vFunction Controller connects your application to the vFunction Server. One installation package can hold several
**instances**, one for each monitored application or analysis, and each instance runs in one of two **modes**:

- **agent** - runtime analysis: an agent loaded into your running Java or .NET application. Nothing changes until you
  restart the application with the agent's arguments (step 7).
- **viper** - static analysis of your application's binaries (Java JAR / WAR / EAR files, .NET assemblies). The
  installation starts the viper process.

| Package | Docker Hub repository | Platform | Runs as |
|---|---|---|---|
| Controller, with sudo | `vfunction/vfunction-controller-installation` | Linux x86-64 | root (`sudo`) |
| Controller, without sudo | `vfunction/vfunction-controller-sudo-less-installation` | Linux x86-64 | a regular user |
| Controller ARM, with sudo | `vfunction/vfunction-controller-arm-installation` | Linux ARM64 | root (`sudo`) |
| Controller ARM, without sudo | `vfunction/vfunction-controller-arm-sudo-less-installation` | Linux ARM64 | a regular user |

Use a package without sudo when you can't run as root, and install it as the user that runs the application.

## 1. Prerequisites

- Outbound HTTPS from this machine to the vFunction Server URL. No inbound port is needed. Through a proxy: set it in
  `global.yaml` (`proxy.https_proxy`, `proxy.no_proxy`).
- `curl` or `wget`.
- In the vFunction Server: the application, and its controller settings (select the application, then **Learning** >
  **Select Controllers** > **Install Controller**, and copy the YAML).
- Java agent: the Java version of the application, and where its JVM options are set. Java viper needs no Java
  installation (a JRE is included).
- Run the scripts with `bash`. The configuration files must have Unix (LF) line endings and no tabs.

## 2. Download the package

Set `PACKAGE` to the package you install (the table above):

```bash
PACKAGE=vfunction-controller-installation                     # x86-64, with sudo, or:
# PACKAGE=vfunction-controller-sudo-less-installation         # x86-64, without sudo
# PACKAGE=vfunction-controller-arm-installation               # ARM64, with sudo
# PACKAGE=vfunction-controller-arm-sudo-less-installation     # ARM64, without sudo
```

The file is saved with its release name, for example `vfunction-controller-installation.v5.2.2273.tgz`.

The package is published on Docker Hub as an OCI artifact (not a container image, so `docker pull` can't fetch it). It
is the same file that vFunction can send you. With `PACKAGE` set (above), download it with one of these options, on a
machine with HTTPS access to `auth.docker.io`, `registry-1.docker.io` and `production.cloudflare.docker.com`. Without
internet access, ask vFunction for the file.

**Option 1 - `curl` and `jq`:**

```bash
TAG=5.2.2273

TOKEN=$(curl -fsS "https://auth.docker.io/token?service=registry.docker.io&scope=repository:vfunction/$PACKAGE:pull" | jq -r .token)
MANIFEST=$(curl -fsS -H "Authorization: Bearer $TOKEN" -H "Accept: application/vnd.oci.image.manifest.v1+json" \
    "https://registry-1.docker.io/v2/vfunction/$PACKAGE/manifests/$TAG")
FILE=$(jq -r '.layers[0].annotations["org.opencontainers.image.title"]' <<< "$MANIFEST")
DIGEST=$(jq -r '.layers[0].digest' <<< "$MANIFEST")
curl -fL -H "Authorization: Bearer $TOKEN" -o "$FILE" "https://registry-1.docker.io/v2/vfunction/$PACKAGE/blobs/$DIGEST"
echo "${DIGEST#sha256:}  $FILE" | sha256sum -c -
```

**Option 2 - [ORAS](https://oras.land):** `oras pull docker.io/vfunction/$PACKAGE:5.2.2273`

**Option 3 - [crane](https://github.com/google/go-containerregistry/tree/main/cmd/crane) and `jq`:**

```bash
REF=docker.io/vfunction/$PACKAGE
MANIFEST=$(crane manifest "$REF:5.2.2273")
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

With sudo:

```bash
sudo tar -Pzxf vfunction-controller-installation.v5.2.2273.tgz      # or the ARM package
cd /opt/vfunction/controller-installation
```

Without sudo, as the application's user, in a folder that user owns (not another user's home directory):

```bash
tar -zxf vfunction-controller-sudo-less-installation.v5.2.2273.tgz   # or the ARM package
cd vfunction/opt/vfunction/controller-installation
```

Below, `<base>` is `/` with sudo, and the extracted `vfunction/` folder without sudo. With sudo, run every script with
`sudo bash`, without sudo with `bash`.

## 5. Create an instance and configure it

The package includes the agent instances `default-java` and `default-dotnet`. For another instance, or for viper:

```bash
bash create-instance.sh -i <name> -t java -a        # agent mode   (-t dotnet for .NET)
bash create-instance.sh -i <name> -t java -v        # viper mode
```

Edit `<base>/etc/sysconfig/vfunction/installation/instances/<name>/installation.yaml`. It documents every option in
its comments, and the [configuration reference](controller-linux-configuration.md) describes all of them. Fill in the `controller:` values from the vFunction Server (step 1):

```yaml
controller:
  name: <a name for this controller>
  host: https://vfunction.example.com     # the vFunction Server URL
  org_id: <from the server>
  app_id: <from the server>
  client_id: <from the server>
  client_secret: <from the server>
```

- **Java agent:** `agent.application_server` (`tomcat`, `weblogic`, `websphere85`, `websphere9`, `liberty`, `wildfly`,
  `payara` or `other`) and `agent.application_java_version` (8, 11, 17, 21 or 25).
- **Java viper:** `viper.archives`, the paths of the application's JAR / WAR / EAR files (replace `/opt/dummy`).
- **.NET viper:** `viper.assemblies`, the folder(s) with the application's assemblies (for example its `bin` folder).
- **Create the application while installing** instead of copying the IDs: leave `org_id`, `app_id`, `client_id` and
  `client_secret` empty, set `server_application.name`, and install with `-u <server user> -p <password>` (step 6).
- `client_secret` is stored in plain text: restrict access to `<base>/etc/sysconfig/vfunction/`, or pass it as the
  environment variable `VF_CONTROLLER_<INSTANCE>_CONTROLLER_CLIENT_SECRET` (with sudo, use `sudo -E`).

## 6. Install

```bash
bash install.sh -i <name>
```

It checks the configuration and the connection to the server, and generates the agent files (agent) or starts viper
(viper). Running it again on an installed instance regenerates its files after a confirmation; for configuration
changes, use `upgrade.sh` (step 9).

## 7. Agent mode: load the agent into the application

The installation prints where it wrote the agent's arguments:
`<base>/etc/sysconfig/vfunction/agent/instances/<name>/vmargs-examples/` (examples for `raw`, Tomcat, WebLogic,
WebSphere, Liberty, WildFly, Payara and more). **Copy the exact text** of the matching file into the application's JVM
options (Java) or environment variables (.NET), then restart the application.

## 8. Verify

- The script ends without an error. The log is `<base>/var/log/vfunction/controller-installation.log`.
- Viper: with sudo, `sudo service vf-viper-<name> status`; without sudo, `ps -ef | grep viper`.
- In the vFunction Server, the controller shows as connected for the application (for an agent, after the application
  was restarted with the arguments).

## 9. Day 2

- **Configuration change:** edit `installation.yaml`, then `bash upgrade.sh -i <name>`.
- **Upgrade to a new version:** download and verify the new package, extract it over the installation with the same
  command as in step 4, then `bash upgrade.sh` (it upgrades all the instances and keeps your settings). Restart the
  applications that load the agent.
- **Restart viper:** `bash restart-controller.sh -i <name>`.
- **After a reboot (without sudo):** viper runs as a background process of the installation user and doesn't start
  again on its own. Add this line with `crontab -e` as that user:

  ```
  */10 * * * * ps xu | grep -v grep | grep -qw -- '--instance=<name>' || bash <extract-dir>/vfunction/opt/vfunction/controller-installation/restart-controller.sh -i <name> -s >> /tmp/vfunction-viper-watchdog.log 2>&1
  ```

  If you pass settings as environment variables, cron doesn't have them: put the `export` lines in a file only that user
  can read (for example `~/.vfunction-controller.env`) and start the line with `. $HOME/.vfunction-controller.env;`.
  With sudo, viper is a service that starts at boot.
- **Remove an instance:** `bash delete-instance.sh -i <name>` (no confirmation). For an agent, also remove its arguments
  from the application and restart it.
- **Logs for vFunction support:** `bash collect-logs.sh -d /tmp` creates one archive, with `client_secret` and the
  passwords masked. Review it before you send it.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with its packages and their
installation guides. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.

## Support

Contact [vFunction support](mailto:support@vfunction.com).
