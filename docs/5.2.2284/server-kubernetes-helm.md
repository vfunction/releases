# Installing the vFunction Server on Kubernetes with Helm (without the operator)

_For vFunction 5.2.2284. Last updated 2027-01-01._

This guide installs the vFunction Server on Kubernetes with Helm, from the Kubernetes Helm installation package. Its
scripts turn a configuration file into Helm values and run Helm.

> **vFunction strongly recommends the operator** ([the operator installation guide](server-kubernetes-operator.md)): it
> installs, configures and upgrades the server for you and keeps it in the configured state. Use this package only if
> you can't use an operator, or aren't allowed to.

| Package | Docker Hub repository |
|---|---|
| Server on Kubernetes, with Helm | `vfunction/vfunction-server-installation-helm-kubernetes` |

## 1. Prerequisites

- `kubectl` connected to the cluster: `kubectl version` shows both the client and the server version. The package
  includes `helm` and `yq`.
- Cluster size, minimum: 3 worker nodes with 8 cores and 16 GB RAM in total, and 200 GB of persistent storage.
  Recommended for production: 5 or more nodes, 16+ cores, 32+ GB RAM, 500 GB+ SSD storage. Nodes are amd64.
- A default StorageClass (or set `server.storage.storage_class`) for ReadWriteOnce volumes.
- An ingress controller for `server.ingress.ingress_type`: `nginx` (ingress-nginx or NGINX Ingress Controller),
  `istio`, `kong`, `alb` (AWS Load Balancer Controller), `traefik`, or `gateway-api` (an existing Gateway).
- A DNS name for the server (`server.host`) that you can point to the ingress address after the installation.

## 2. Download the package

The package is `vfunction-server-installation-helm-kubernetes`, saved as
`vfunction-server-installation-helm-kubernetes.v5.2.2284.tgz`:

```bash
PACKAGE=vfunction-server-installation-helm-kubernetes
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

```bash
tar -xzf vfunction-server-installation-helm-kubernetes.v5.2.2284.tgz
cd vfunction-server-for-kubernetes
```

The configuration file is `config/installation.yaml`.

## 5. Configure

Edit `config/installation.yaml`. The file documents every option in its comments, and the [configuration reference](server-kubernetes-helm-configuration.md) describes all of them. The values to set first:

```yaml
server:
  host: "https://vfunction.example.com"     # the URL users open; must start with http:// or https://
  org_name: "Example Inc"                   # your organization's name
  admin:
    email: "admin@example.com"              # the first admin user: its email
    name: "Jane Doe"                        # its name
    password: "Vfunction@2027"              # its password: choose your own (rules below)
  ingress:
    use_ingress: "Yes"
    ingress_type: "nginx"                   # nginx | istio | kong | alb | traefik | gateway-api
    tls_termination: "edge"                 # edge | passthrough | reencrypt (not every ingress type supports all)
```

- The admin password needs at least 8 characters, with a lowercase letter, an uppercase letter, a digit, and one of
  `!@#$%^&`, and none of `"'~*()-_+=<>{}?,./\`.
- Values in this file are quoted strings, `"Yes"` / `"No"` for the switches.
- **Keep the credentials out of the file (recommended):** create the Secret of the installation yourself, set its name in
  `server.security.existing_secret`, and leave `admin.password` out - the admin password is the key `ADMIN_PASSWORD`
  in that Secret. `scripts/create-secret.sh` in the package creates it. Only for a new installation.

## 6. Install

```bash
./install.sh -n vfunction        # vfunction = the namespace
```

`-d` renders the chart without installing anything. The installer checks the signature of every vFunction image in the
registry the cluster pulls from, and stops before anything is deployed if a check fails.

Running `install.sh` again on an installed server **deletes all its data** (it asks for a confirmation first). For later
changes, use `upgrade.sh` (step 8).

## 7. Verify

```bash
kubectl -n vfunction get pods        # all vfunction-* pods Running
kubectl -n vfunction get ingress
```

Point the DNS name of `host` to the ingress address, then open the URL and sign in with the admin email and password.

## 8. Day 2

- **Configuration change, or upgrade to a new version:** for a new version, download, verify and extract the new
  package first. Then `./upgrade.sh -n vfunction`. The persistent volumes are kept.
- **Logs for vFunction support:** `./scripts/collect-logs.sh -n vfunction` creates one archive, without Secrets.
- **Uninstall:** `helm/destroy-server.sh` removes the release. The persistent volumes are kept; deleting them, or the
  namespace, deletes all the vFunction data.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with its packages and their
installation guides. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.

## Support

Contact [vFunction support](mailto:support@vfunction.com).
