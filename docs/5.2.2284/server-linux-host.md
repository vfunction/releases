# Installing the vFunction Server on a Linux host (Docker)

_For vFunction 5.2.2284. Last updated 2027-01-01._

This guide installs the vFunction Server on one Linux machine with Docker, from an online installation package: the
server containers are pulled from the vFunction registry during the installation.

| Package | Docker Hub repository | Runs as |
|---|---|---|
| Server, with sudo | `vfunction/vfunction-server-installation` | root (`sudo`) |
| Server, without sudo | `vfunction/vfunction-server-sudo-less-installation` | a regular user |

For a machine without internet access, a Podman host, or Red Hat UBI images, ask vFunction for the matching package.

## 1. Prerequisites

- A Linux machine with RHEL / CentOS / Fedora / Rocky / Alma, Ubuntu / Debian or SUSE / SLES. Other operating systems
  aren't supported by the installer.
- Docker installed and running (`docker ps` works for the user who installs).
- SELinux not in `enforcing` mode: check with `getenforce`. If it is, set `SELINUX=disabled` in `/etc/selinux/config`
  and reboot.
- IP forwarding on: `sysctl net.ipv4.ip_forward` must be `1` (`sudo sysctl -w net.ipv4.ip_forward=1`).
- A DNS name for the server (the `host` you configure) that resolves to this machine.
- For HTTPS: a certificate and key for that name, or Let's Encrypt (see step 5).
- Internet access to pull the vFunction images.
- Run the scripts with `bash`, not `sh`.

## 2. Download the package

Set `PACKAGE` to the package you install (the table above):

```bash
PACKAGE=vfunction-server-installation               # with sudo, or:
# PACKAGE=vfunction-server-sudo-less-installation   # without sudo
```

The file is saved with its release name, for example `vfunction-server-installation.v5.2.2284.tgz`.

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

FILE=$(ls "$PACKAGE".v5.2.2284.*)                  # the downloaded package (PACKAGE as in step 2)
mkdir pkg && case $FILE in *.zip) unzip -q "$FILE" -d pkg ;; *) tar xzf "$FILE" -C pkg ;; esac && cd pkg
m=$(find . -name VFUNCTION-SHA256SUMS | sed 's|^\./||')

# 1. the file list is signed by vFunction ("Verified OK")
openssl dgst -sha256 -verify ../vfunction-prod.pub -signature <(base64 -d $m.sig) $m

# 2. every file matches the list (no output = all match)
sha256sum -c --quiet $m

# 3. the package has no files that aren't in the list (no output = none)
comm -23 <(find . -type f ! -name 'VFUNCTION-SHA256SUMS*' | sed 's|^\./||' | LC_ALL=C sort) \
         <(sed 's/^[0-9a-f]\{64\} [ *]//' $m | LC_ALL=C sort)
```

All three checks must pass. Then delete the `pkg` folder.

## 4. Extract the package

With sudo (the package has absolute paths):

```bash
sudo tar -Pxzf vfunction-server-installation.v5.2.2284.tgz
cd /opt/vfunction/server-installation
```

The configuration file is `/etc/sysconfig/vfunction/installation/server-installation.yaml`.

Without sudo (extract it in the installing user's home, or any folder that user owns):

```bash
tar -xzf vfunction-server-sudo-less-installation.v5.2.2284.tgz
cd vfunction/opt/vfunction/server-installation
```

The configuration file is `../../../etc/sysconfig/vfunction/installation/server-installation.yaml` (under the
extracted `vfunction/` folder).

## 5. Configure

Edit `server-installation.yaml`. The file documents every option in its comments, and the [configuration reference](server-linux-host-configuration.md) describes all of them. The required values:

```yaml
server:
  host: https://vfunction.example.com      # the URL users open; must start with http:// or https://
  org_name: Example Inc                    # your organization's name
  admin:
    email: admin@example.com               # the first admin user: its email
    name: Jane Doe                         # its name
    password: Vfunction@2027               # its password: choose your own (rules below)
```

- The admin password needs at least 8 characters, with a lowercase letter, an uppercase letter, a digit, and one of
  `!@#$%^&`.
- HTTPS: put the certificate and key in `etc/sysconfig/vfunction/nginx/certs/server.crt` and `server.key` (under the
  same base folder as the configuration file), or set `tls.use_letsencrypt: true` under `server`.
- Booleans in this file are `true` / `false`, without quotes.
- The passwords in this file are in plain text: restrict access to the configuration folder.
- If you edit the file on Windows, save it with Unix (LF) line endings before you copy it to the server.

## 6. Install

```bash
sudo bash install.sh      # with sudo
bash install.sh           # without sudo
```

The installer checks the machine, checks the signature of every vFunction image before it pulls it (and stops if a
check fails), starts the server containers, and prints the URL of the dashboard.

Running `install.sh` again on an installed server **deletes all its data** (it asks for a confirmation first). For later
changes, use `upgrade.sh` (step 8).

## 7. Verify

- The installer ends with `You can now access vFunction's Dashboard at` and the `host` URL.
- `sudo docker ps` (or `docker ps` without sudo) shows the `vfunction-*` containers as `Up`.
- Open the `host` URL in a browser and sign in with the admin email and password.
- The installation log is `var/log/vfunction/server-installation.log` (under `/` with sudo, under `vfunction/` without).

## 8. Day 2

- **Configuration change:** edit `server-installation.yaml`, then run `upgrade.sh` (`sudo bash upgrade.sh` with sudo).
- **Upgrade to a new version:** download and verify the new package, extract it over the installation with the same
  command as in step 4, then run `upgrade.sh`. Your settings are kept, and a failed upgrade rolls back automatically.
- **Restart the server:** `restart-server.sh` (for example after a reboot, if the containers didn't start again).
- **Logs for vFunction support:** `collect-logs.sh -d /tmp` creates one archive and prints its path.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with its packages and their
installation guides. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.

## Support

Contact [vFunction support](mailto:support@vfunction.com).
