# vFunction Releases

This repository announces new vFunction releases. It holds no code: each new official version of vFunction gets a
[release](https://github.com/vfunction/releases/releases) here, with links to what it publishes.

## Get notified of new versions

Every official vFunction release is announced here, with the packages, charts and catalog of the version. To get a
notification for each new version:

- **GitHub:** click **Watch → Custom → Releases → Apply** at the top of this page. GitHub notifies you by email or in
  the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.
- **Artifact Hub (Kubernetes / OpenShift, the Helm charts):** sign in to https://artifacthub.io, open
  [vfunction-server-operator](https://artifacthub.io/packages/helm/vfunction-server-operator/vfunction-server-operator)
  (or [vfunction-server](https://artifacthub.io/packages/helm/vfunction-server/vfunction-server)), click
  **Subscriptions** (the bell) and select **New releases**: Artifact Hub emails you for each new version. For automation,
  an Artifact Hub webhook (Control Panel → Settings → Webhooks, event "New package release") posts each new version to
  your URL.

## What each release contains

- The version number, for example `5.2.2284`
- Links to the installation packages, the operator Helm charts and the OLM catalog of that version on Docker Hub

## Installation packages (script installation)

The installation packages are published on Docker Hub, at `docker.io/vfunction/<package>`. They are OCI artifacts,
not container images, so `docker pull` can't fetch them. Download them with `curl`, [ORAS](https://oras.land) or
[crane](https://github.com/google/go-containerregistry/tree/main/cmd/crane) (below).

<!-- BEGIN packages: generated from vfunction/oci-packages.sh by vfunction/announce-release.sh - don't edit -->
### Servers

| Package | Docker Hub repository |
|---|---|
| Server on a Linux host (sudo) | [`vfunction/vfunction-server-installation`](https://hub.docker.com/r/vfunction/vfunction-server-installation/tags) |
| Server on a Linux host (without sudo) | [`vfunction/vfunction-server-sudo-less-installation`](https://hub.docker.com/r/vfunction/vfunction-server-sudo-less-installation/tags) |
| Server on Kubernetes, with the operator (recommended) | [`vfunction/vfunction-server-installation-kubernetes`](https://hub.docker.com/r/vfunction/vfunction-server-installation-kubernetes/tags) |
| Server on OpenShift, with the operator | [`vfunction/vfunction-server-installation-openshift`](https://hub.docker.com/r/vfunction/vfunction-server-installation-openshift/tags) |
| Server on Kubernetes, with Helm (without the operator) | [`vfunction/vfunction-server-installation-helm-kubernetes`](https://hub.docker.com/r/vfunction/vfunction-server-installation-helm-kubernetes/tags) |

### Controllers

| Package | Docker Hub repository |
|---|---|
| Controller for Linux x86-64 (sudo) | [`vfunction/vfunction-controller-installation`](https://hub.docker.com/r/vfunction/vfunction-controller-installation/tags) |
| Controller for Linux x86-64 (without sudo) | [`vfunction/vfunction-controller-sudo-less-installation`](https://hub.docker.com/r/vfunction/vfunction-controller-sudo-less-installation/tags) |
| Controller for Linux ARM64 (sudo) | [`vfunction/vfunction-controller-arm-installation`](https://hub.docker.com/r/vfunction/vfunction-controller-arm-installation/tags) |
| Controller for Linux ARM64 (without sudo) | [`vfunction/vfunction-controller-arm-sudo-less-installation`](https://hub.docker.com/r/vfunction/vfunction-controller-arm-sudo-less-installation/tags) |
| Controller for Windows | [`vfunction/vfunction-controller-windows-installation`](https://hub.docker.com/r/vfunction/vfunction-controller-windows-installation/tags) |
| Controller for Alpine Linux x86-64 (without sudo) | [`vfunction/vfunction-controller-alpine-sudo-less-installation`](https://hub.docker.com/r/vfunction/vfunction-controller-alpine-sudo-less-installation/tags) |
| Controller for Alpine Linux ARM64 (without sudo) | [`vfunction/vfunction-controller-alpine-arm-sudo-less-installation`](https://hub.docker.com/r/vfunction/vfunction-controller-alpine-arm-sudo-less-installation/tags) |
| Controller for restricted Linux hosts (without sudo) | [`vfunction/vfunction-controller-restricted-sudo-less-installation`](https://hub.docker.com/r/vfunction/vfunction-controller-restricted-sudo-less-installation/tags) |
| Controller inside an application's Docker image (examples) | [`vfunction/vfunction-controller-docker-example`](https://hub.docker.com/r/vfunction/vfunction-controller-docker-example/tags) |
<!-- END packages -->

For Kubernetes and OpenShift, see also [the operator, Helm charts and OLM catalog](#kubernetes-and-openshift-operator-helm-charts-and-olm-catalog)
below: they install vFunction straight from the registry.

Each repository has these tags:

| Tag | Points to |
|---|---|
| `<version>`, e.g. `5.2.2284` | That exact version |
| `<major>`, e.g. `5.2` | The newest release of that major version |
| `latest` | The current official release |

### Download with curl

Requires `curl` and `jq`:

```bash
PACKAGE=vfunction-server-installation   # a repository from the table above, without "vfunction/"
TAG=latest                              # or a version, e.g. 5.2.2284

TOKEN=$(curl -fsS "https://auth.docker.io/token?service=registry.docker.io&scope=repository:vfunction/$PACKAGE:pull" | jq -r .token)
MANIFEST=$(curl -fsS -H "Authorization: Bearer $TOKEN" -H "Accept: application/vnd.oci.image.manifest.v1+json" \
    "https://registry-1.docker.io/v2/vfunction/$PACKAGE/manifests/$TAG")
FILE=$(jq -r '.layers[0].annotations["org.opencontainers.image.title"]' <<< "$MANIFEST")   # e.g. vfunction-server-installation.v5.2.2284.tgz
DIGEST=$(jq -r '.layers[0].digest' <<< "$MANIFEST")

curl -fL -H "Authorization: Bearer $TOKEN" -o "$FILE" "https://registry-1.docker.io/v2/vfunction/$PACKAGE/blobs/$DIGEST"
echo "${DIGEST#sha256:}  $FILE" | sha256sum -c -   # check the download
```

### Download with ORAS

```bash
oras pull docker.io/vfunction/vfunction-server-installation:latest
```

### Download with crane

Use `crane blob`, not `crane pull` (`crane pull` saves an image tarball, not the package file). Requires `jq` too:

```bash
PACKAGE=vfunction-server-installation
TAG=latest

MANIFEST=$(crane manifest docker.io/vfunction/$PACKAGE:$TAG)
FILE=$(jq -r '.layers[0].annotations["org.opencontainers.image.title"]' <<< "$MANIFEST")
DIGEST=$(jq -r '.layers[0].digest' <<< "$MANIFEST")
crane blob docker.io/vfunction/$PACKAGE@$DIGEST > "$FILE"
echo "${DIGEST#sha256:}  $FILE" | sha256sum -c -   # check the download
```

### List the published versions, check the latest one

```bash
crane ls docker.io/vfunction/vfunction-server-installation | grep -v '^sha256-'   # or: oras repo tags ...
oras manifest fetch docker.io/vfunction/vfunction-server-installation:latest \
    | jq -r '.annotations["org.opencontainers.image.version"]'
```

## Kubernetes and OpenShift: operator, Helm charts and OLM catalog

> **vFunction strongly recommends the operator** (with OLM, the operator Helm chart or the operator installation
> package). The operator runs the vFunction Server for you like an autopilot: it keeps watching the installation and
> brings it back to the configured state when something changes or breaks, applies configuration changes, and runs
> each upgrade step by step until the new version is up. With the declarative Helm chart or the Helm installation
> package, each of these is a manual step.
>
> Use the Helm chart or the Helm installation package only if you can't use an operator, or aren't allowed to.

These are published on Docker Hub with every release, so you install vFunction straight from the registry without
downloading an installation package. All of them can be managed with GitOps tools such as Argo CD:

| What | Reference | Tags |
|---|---|---|
| vFunction Server operator, Helm chart (**recommended**) | `oci://registry-1.docker.io/vfunction/vfunction-server-operator` | `<version>`, e.g. `5.2.2284` |
| vFunction OLM catalog for Kubernetes (**recommended**; all published versions, channel `stable`) | `docker.io/vfunction/vfunction-server-operator-catalog-kubernetes` | `<version>`, `latest` |
| vFunction Server, declarative Helm chart (without the operator) | `oci://registry-1.docker.io/vfunction/vfunction-server` | `<version>` |

### Helm

```bash
# the operator (recommended), which then installs and upgrades the vFunction Server
helm install vfunction-operator oci://registry-1.docker.io/vfunction/vfunction-server-operator \
    --version <version> -n vfunction --create-namespace -f values.yaml
```

The declarative server chart installs the server without the operator. Use it only if you can't use an operator, or
aren't allowed to:

```bash
helm pull oci://registry-1.docker.io/vfunction/vfunction-server --version <version>
```

Both charts are on [Artifact Hub](https://artifacthub.io/packages/search?org=vfunction), with their documentation and
values.

### OLM (Kubernetes with Operator Lifecycle Manager)

1. Add the vFunction catalog, once per cluster. With `latest` and `registryPoll`, OLM sees each new version:

   ```yaml
   apiVersion: operators.coreos.com/v1alpha1
   kind: CatalogSource
   metadata:
     name: vfunction
     namespace: olm            # the OLM namespace of your installation
   spec:
     sourceType: grpc
     image: docker.io/vfunction/vfunction-server-operator-catalog-kubernetes:latest
     displayName: vFunction
     publisher: vFunction
     updateStrategy:
       registryPoll:
         interval: 60m
   ```

2. Install the operator in its namespace. The operator watches only its own namespace, so the OperatorGroup targets
   that namespace:

   ```yaml
   apiVersion: v1
   kind: Namespace
   metadata:
     name: vfunction
   ---
   apiVersion: operators.coreos.com/v1
   kind: OperatorGroup
   metadata:
     name: vfunction
     namespace: vfunction
   spec:
     targetNamespaces:
       - vfunction
   ---
   apiVersion: operators.coreos.com/v1alpha1
   kind: Subscription
   metadata:
     name: vfunction-server-operator
     namespace: vfunction
   spec:
     name: vfunction-server-operator
     channel: stable
     source: vfunction
     sourceNamespace: olm
     installPlanApproval: Manual   # or Automatic
   ```

   With `installPlanApproval: Manual`, approve the first installation and each upgrade:
   `kubectl -n vfunction get installplan`, then
   `kubectl -n vfunction patch installplan <name> --type merge -p '{"spec":{"approved":true}}'`.

The operator is also on [OperatorHub.io](https://operatorhub.io): if your cluster already uses that catalog, skip step 1
and set `source: operatorhubio-catalog` in the Subscription.

### OpenShift

The vFunction Server operator is in the **Red Hat certified operators** catalog: install it from OperatorHub in the
OpenShift console.

## Signatures

The installation packages, images, Helm charts and the OLM catalog are signed with the vFunction release key
([cosign](https://github.com/sigstore/cosign)). Download the public key and verify, for example:

```bash
curl -fsSLO https://downloads.vfunction.com/cosign/vfunction-prod.pub
cosign verify --key vfunction-prod.pub --insecure-ignore-tlog=true docker.io/vfunction/vfunction-server-installation:<version>
```

`--insecure-ignore-tlog=true` works for every release: vFunction signs with its own release key, and older releases
aren't recorded in the public Sigstore transparency log (Rekor). The signature is still checked against the vFunction
public key.

## Support

For installation help, contact [vFunction support](mailto:support@vfunction.com).
