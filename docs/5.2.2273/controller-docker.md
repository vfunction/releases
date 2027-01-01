# Running the vFunction Controller inside your application's Docker image

_For vFunction 5.2.2273. Last updated 2027-01-01._

When your application runs in a container, the vFunction Controller is built into the application's image: the
Dockerfile extracts the controller package (without sudo) into the image and installs it, and the container applies
the controller configuration every time it starts. The examples package has a ready Dockerfile and configuration for
each common case.

| Package | Docker Hub repository | Use |
|---|---|---|
| The examples | `vfunction/vfunction-controller-docker-example` | Dockerfiles, configuration and startup scripts |
| The controller, without sudo | `vfunction/vfunction-controller-sudo-less-installation` | For images based on glibc Linux (for example AlmaLinux, Debian, Ubuntu) |
| The controller for Alpine | `vfunction/vfunction-controller-alpine-sudo-less-installation` | For Alpine-based images |

## 1. Prerequisites

- Docker on the machine that builds the image.
- Outbound HTTPS from the container to the vFunction Server URL.
- In the vFunction Server: the application, and its controller settings (select the application, then **Learning** >
  **Select Controllers** > **Install Controller**, and copy the YAML). You can check the server from the build machine:
  `curl https://<server>/config.js`.

## 2. Download the packages

Download two packages of the same version: the examples, and the controller package for your image's base. Run the
download twice, once with each `PACKAGE`:

```bash
PACKAGE=vfunction-controller-docker-example                    # 1. the examples
```

```bash
PACKAGE=vfunction-controller-sudo-less-installation            # 2. the controller, for glibc-based images, or:
# PACKAGE=vfunction-controller-alpine-sudo-less-installation   #    for Alpine-based images
```

The files are saved with their release names, for example `vfunction-controller-docker-example.v5.2.2273.tgz`.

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

## 3. Verify the packages (recommended)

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

## 4. Choose an example

```bash
tar -xzf vfunction-controller-docker-example.v5.2.2273.tgz
cd vfunction-controller-in-application-docker
```

| Example | What it shows |
|---|---|
| `springboot`, `springboot-alpine`, `tomcat`, `wildfly`, `open-liberty`, `was-liberty` | A Java application with the agent |
| `dotnet-linux`, `dotnet-linux-alpine` | A .NET application with the agent |
| `viper-only-java`, `viper-only-java-alpine`, `viper-only-dotnet`, `viper-only-dotnet-alpine` | A viper container that analyzes your application's binaries |
| `viper-only-direct-java`, `viper-only-direct-dotnet` (and `-alpine`) | The same, with viper in the foreground (its output in `docker logs`) |
| `sidecar-springboot` | Kubernetes: the agent from an init container, without changing the application image |

Each example folder has a `readme.md` with its exact steps. Follow it; the steps are in short:

1. Put the controller package in `<example>/data/controller/`, and your application (or, for viper, its binaries) in
   `<example>/data/application/`.
2. Fill in `<example>/config/installation.yaml` with the values from the vFunction Server:

   ```yaml
   controller:
     name: <a name for this controller>
     host: https://vfunction.example.com     # the vFunction Server URL
     org_id: <from the server>
     app_id: <from the server>
     client_id: <from the server>
     client_secret: <from the server>
   ```

3. Build and run:

   ```bash
   docker build --tag=<image> --force-rm=true <example>
   docker run --name <name> --restart=always -d <image>     # add your application's port, e.g. -p 8080:8080
   ```

## 5. Keep the credentials out of the image (recommended)

The container applies its configuration at every start, so you can pass the settings at run time instead of building
them in:

- **From an env file:** set `org_id`, `app_id`, `client_id` and `client_secret` in `installation.yaml` to a placeholder
  such as `set-at-run-time`, build, and run with `--env-file <file>`. The file holds
  `VF_CONTROLLER_<INSTANCE>_CONTROLLER_ORG_ID=...`, `..._APP_ID=...`, `..._CLIENT_ID=...` and `..._CLIENT_SECRET=...`
  (`<INSTANCE>` is the instance of the example in capitals, for example `DEFAULT_JAVA`; the example's `readme.md` has
  the exact names). Make the file readable only by the account that runs Docker.
- **From mounted files:** mount your filled `installation.yaml` and `global.yaml` over the ones in the image, with the
  paths in the example's `readme.md`.

## 6. Verify

- `docker logs <name>` shows the controller installation at the start of the container.
- In the vFunction Server, the controller shows as connected for the application.

## 7. Day 2

- **Configuration change:** with run-time settings, restart the container with the new env file or mounted files;
  otherwise rebuild the image and recreate the container.
- **Upgrade to a new version:** replace the controller package in `<example>/data/controller/` (remove the old one),
  rebuild the image and recreate the container.
- **Logs for vFunction support:**
  `docker exec <name> bash /tmp/vfunction/opt/vfunction/controller-installation/collect-logs.sh -d /tmp`, then copy the
  archive out with `docker cp`.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with its packages and their
installation guides. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.

## Support

Contact [vFunction support](mailto:support@vfunction.com).
