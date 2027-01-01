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
| The controller for Windows | `vfunction/vfunction-controller-windows-installation` | For Windows container images (the `dotnet-windows` example) |

## 1. Prerequisites

- Docker on the machine that builds the image.
- Outbound HTTPS from the container to the vFunction Server URL.
- In the vFunction Server: the application, and its controller settings (select the application, then **Learning** >
  **Select Controllers** > **Install Controller**, and copy the YAML). You can check the server from the build machine:
  `curl https://vfunction.example.com/config.js` (with your server's URL).

## 2. Download the packages

Download two packages of the same version: the examples, and the controller package for your image's base. Run the
download twice, once with each `PACKAGE`:

```bash
PACKAGE=vfunction-controller-docker-example                    # 1. the examples
```

```bash
PACKAGE=vfunction-controller-sudo-less-installation            # 2. the controller, for glibc-based images, or:
# PACKAGE=vfunction-controller-alpine-sudo-less-installation   #    for Alpine-based images
# PACKAGE=vfunction-controller-windows-installation            #    for Windows container images (a .zip)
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

Verify each of the two packages: set `PACKAGE` to it (step 2), then run the commands below.

Every vFunction package contains a signed list of its files: `VFUNCTION-SHA256SUMS` (the SHA-256 checksum of every
file) and `VFUNCTION-SHA256SUMS.sig` (its signature with the vFunction release key), in the package's top directory.
Check it right after the download, **before you edit any file or run anything from it**. Extract the package into an
empty folder for the check (the installation itself uses the extract command of the next step):

```bash
curl -fsSLO https://downloads.vfunction.com/cosign/vfunction-prod.pub     # the vFunction public key

FILE=$(ls "$PACKAGE".v5.2.2273.*)                  # the downloaded package (PACKAGE as in step 2)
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

## 4. Choose an example

```bash
tar -xzf vfunction-controller-docker-example.v5.2.2273.tgz
cd vfunction-controller-in-application-docker
```

| What it shows | Examples (their instructions) |
|---|---|
| A Java application with the agent | [`springboot`](docker-examples/springboot.md), [`springboot-alpine`](docker-examples/springboot-alpine.md), [`tomcat`](docker-examples/tomcat.md), [`wildfly`](docker-examples/wildfly.md), [`open-liberty`](docker-examples/open-liberty.md), [`was-liberty`](docker-examples/was-liberty.md) |
| A .NET application with the agent | [`dotnet-linux`](docker-examples/dotnet-linux.md), [`dotnet-linux-alpine`](docker-examples/dotnet-linux-alpine.md), [`dotnet-windows`](docker-examples/dotnet-windows.md) (a Windows container) |
| A viper container that analyzes your application's binaries | [`viper-only-java`](docker-examples/viper-only-java.md), [`viper-only-java-alpine`](docker-examples/viper-only-java-alpine.md), [`viper-only-dotnet`](docker-examples/viper-only-dotnet.md), [`viper-only-dotnet-alpine`](docker-examples/viper-only-dotnet-alpine.md) |
| The same, with viper in the foreground (its output in `docker logs`) | [`viper-only-direct-java`](docker-examples/viper-only-direct-java.md), [`viper-only-direct-java-alpine`](docker-examples/viper-only-direct-java-alpine.md), [`viper-only-direct-dotnet`](docker-examples/viper-only-direct-dotnet.md), [`viper-only-direct-dotnet-alpine`](docker-examples/viper-only-direct-dotnet-alpine.md) |
| Kubernetes: the agent from an init container, without changing the application image | [`sidecar-springboot`](docker-examples/sidecar-springboot.md) |

Each example has its own instructions (linked above, and `readme.md` in the example's folder) with its exact steps.
Follow them; the steps are in short, with `EXAMPLE` set to the example's folder:

1. Put the controller package in `$EXAMPLE/data/controller/`, and your application (or, for viper, its binaries) in
   `$EXAMPLE/data/application/`:

   ```bash
   EXAMPLE=springboot
   cp ../vfunction-controller-sudo-less-installation.v5.2.2273.tgz "$EXAMPLE/data/controller/"   # or the Alpine package
   ```

2. Replace the `controller:` values in `$EXAMPLE/config/installation.yaml` with the ones the vFunction Server gave you,
   for example:

   ```yaml
   controller:
     name: orders-agent                                  # a name for this controller
     host: https://vfunction.example.com                 # the vFunction Server URL
     org_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890        # these four: from the server
     app_id: f0e1d2c3-b4a5-6789-0abc-def123456789
     client_id: 11111111-2222-3333-4444-555555555555
     client_secret: my-client-secret
   ```

3. Build and run (the image and the container are named after the example here; use your own names):

   ```bash
   docker build --tag="vfunction-$EXAMPLE" --force-rm=true "$EXAMPLE"
   docker run --name "vfunction-$EXAMPLE" --restart=always -d "vfunction-$EXAMPLE"   # add your application's port, e.g. -p 8080:8080
   ```

## 5. Keep the credentials out of the image (recommended)

The container applies its configuration at every start, so you can pass the settings at run time instead of building
them in:

- **From an env file:** set `org_id`, `app_id`, `client_id` and `client_secret` in `installation.yaml` to a placeholder
  such as `set-at-run-time`, build, and run with `--env-file vfunction.env`. For an example with the instance
  `default-java`, the file holds `VF_CONTROLLER_DEFAULT_JAVA_CONTROLLER_ORG_ID=...`, `..._APP_ID=...`,
  `..._CLIENT_ID=...` and `..._CLIENT_SECRET=...` (the instance's name in capitals, with `-` and `.` as `_`; the
  example's `readme.md` has the exact names). Make the file readable only by the account that runs Docker
  (`chmod 600 vfunction.env`).
- **From mounted files:** mount your filled `installation.yaml` and `global.yaml` over the ones in the image, with the
  paths in the example's `readme.md`.

## 6. Verify

- `docker logs "vfunction-$EXAMPLE"` shows the controller installation at the start of the container.
- In the vFunction Server, the controller shows as connected for the application.

## 7. Day 2

- **Configuration change:** with run-time settings, restart the container with the new env file or mounted files;
  otherwise rebuild the image and recreate the container.
- **Upgrade to a new version:** replace the controller package in `$EXAMPLE/data/controller/` (remove the old one),
  rebuild the image and recreate the container.
- **Logs for vFunction support:**
  `docker exec "vfunction-$EXAMPLE" bash /tmp/vfunction/opt/vfunction/controller-installation/collect-logs.sh -d /tmp`,
  then copy the archive out with `docker cp`.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with its packages and their
installation guides. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.

## Support

Contact [vFunction support](mailto:support@vfunction.com).
