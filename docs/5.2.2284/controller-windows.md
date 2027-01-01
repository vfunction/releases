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
`vfunction-controller-windows-installation.v5.2.2284.zip`. It is published on Docker Hub as an OCI artifact (not a
container image, so `docker pull` can't fetch it). It is the same file that vFunction can send you. Download it on a
machine with HTTPS access to `auth.docker.io`, `registry-1.docker.io` and `production.cloudflare.docker.com`, and copy it
to the Windows machine if you downloaded it elsewhere. Without internet access, ask vFunction for the file.

**PowerShell** (Windows PowerShell 5.1 or PowerShell 7):

```powershell
$ProgressPreference = 'SilentlyContinue'        # much faster downloads in Windows PowerShell 5.1
$Repo = 'vfunction/vfunction-controller-windows-installation'
$Token = (Invoke-RestMethod "https://auth.docker.io/token?service=registry.docker.io&scope=repository:${Repo}:pull").token
$Auth = @{ Authorization = "Bearer $Token" }
$Response = Invoke-WebRequest "https://registry-1.docker.io/v2/$Repo/manifests/5.2.2284" -UseBasicParsing `
    -Headers ($Auth + @{ Accept = 'application/vnd.oci.image.manifest.v1+json' })
$Layer = ([Text.Encoding]::UTF8.GetString($Response.RawContentStream.ToArray()) | ConvertFrom-Json).layers[0]
$File = $Layer.annotations.'org.opencontainers.image.title'
Invoke-WebRequest "https://registry-1.docker.io/v2/$Repo/blobs/$($Layer.digest)" -Headers $Auth -OutFile $File -UseBasicParsing
if ((Get-FileHash $File -Algorithm SHA256).Hash -eq $Layer.digest.Substring(7)) { "${File}: OK" } else { "${File}: the checksum doesn't match" }
```

**bash** (Linux, macOS, or Git Bash / WSL on Windows):

```bash
PACKAGE=vfunction-controller-windows-installation
```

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
empty folder for the check (the installation itself uses the extract command of the next step).

**PowerShell** (Windows PowerShell 5.1 with .NET Framework 4.7 or later, or PowerShell 7), in the folder of the `.zip`:

```powershell
$File = 'vfunction-controller-windows-installation.v5.2.2284.zip'
Invoke-WebRequest https://downloads.vfunction.com/cosign/vfunction-prod.pub -OutFile vfunction-prod.pub -UseBasicParsing
Expand-Archive $File -DestinationPath pkg
$List = (Get-ChildItem pkg -Recurse -Filter VFUNCTION-SHA256SUMS | Select-Object -First 1).FullName
$Root = (Resolve-Path pkg).Path

# 1. the file list is signed by vFunction ("Verified OK")
$Key = [Convert]::FromBase64String(((Get-Content vfunction-prod.pub) -notmatch '-----') -join '')
$Ec = [Security.Cryptography.ECDsa]::Create([Security.Cryptography.ECParameters]@{
    Curve = [Security.Cryptography.ECCurve+NamedCurves]::nistP256
    Q     = [Security.Cryptography.ECPoint]@{ X = [byte[]]$Key[-64..-33]; Y = [byte[]]$Key[-32..-1] } })
$Der = [Convert]::FromBase64String((Get-Content "$List.sig" -Raw).Trim())     # DER (r, s) -> r | s
$RLen = $Der[3]; $R = $Der[4..(3 + $RLen)]; $S = $Der[(6 + $RLen)..($Der.Length - 1)]
$Sig = [byte[]](@(@(0) * 32 + $R)[-32..-1] + @(@(0) * 32 + $S)[-32..-1])
if ($Ec.VerifyData([IO.File]::ReadAllBytes($List), $Sig, [Security.Cryptography.HashAlgorithmName]::SHA256)) { 'Verified OK' } else { 'SIGNATURE CHECK FAILED' }

# 2. every file matches the list (no output = all match)
$Expected = @{}
foreach ($Line in Get-Content $List) { if ($Line -match '^([0-9a-f]{64}) [ *](.+)$') { $Expected[$Matches[2]] = $Matches[1] } }
foreach ($Path in $Expected.Keys) {
    $Full = Join-Path $Root $Path
    if (-not (Test-Path -LiteralPath $Full)) { "MISSING: $Path" }
    elseif ((Get-FileHash -LiteralPath $Full -Algorithm SHA256).Hash -ne $Expected[$Path]) { "CHANGED: $Path" } }

# 3. the package has no files that aren't in the list (no output = none)
Get-ChildItem pkg -Recurse -File | Where-Object { $_.Name -notlike 'VFUNCTION-SHA256SUMS*' } |
    ForEach-Object { $_.FullName.Substring($Root.Length + 1).Replace('\', '/') } |
    Where-Object { -not $Expected.ContainsKey($_) } | ForEach-Object { "NOT IN THE LIST: $_" }
```

All three checks must pass. Then delete the `pkg` folder (`Remove-Item pkg -Recurse -Force`).

**bash** (Git Bash or WSL on Windows, or any Linux or macOS machine), with
`PACKAGE=vfunction-controller-windows-installation` (step 2):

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

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force      # allows the scripts in this window only
Expand-Archive vfunction-controller-windows-installation.v5.2.2284.zip -DestinationPath C:\
cd C:\vfunction\controller-installation
```

## 5. Create an instance and configure it

Set `$Instance` to the instance's name (letters, digits, `.`, `-` and `_`), and create it. The package already has the
agent instances `default-java` and `default-dotnet`: to use one of them, set `$Instance` to it and skip
`create-instance.ps1`.

```powershell
$Instance = 'orders-agent'
.\create-instance.ps1 -instance $Instance -type dotnet -agentMode true       # agent mode (-type java for Java), or:
# .\create-instance.ps1 -instance $Instance -type dotnet -viperMode true     # viper mode
notepad "C:\vfunction\config\installation\instances\$Instance\installation.yaml"
```

The file documents every option in its comments, and the [configuration reference](controller-windows-configuration.md)
describes all of them. Replace the `controller:` values with the ones the vFunction Server gave you (step 1), for
example:

```yaml
controller:
  name: orders-agent                                  # a name for this controller
  host: https://vfunction.example.com                 # the vFunction Server URL
  org_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890        # these four: from the server
  app_id: f0e1d2c3-b4a5-6789-0abc-def123456789
  client_id: 11111111-2222-3333-4444-555555555555
  client_secret: my-client-secret
```

- **.NET agent:** `agent.version` (`dotnet` or `framework`), `agent.environment` (`iis`, `service` or `command`), and
  for IIS `agent.application_name` (the application pool).
- **Java agent:** `agent.application_server` and `agent.application_java_version` (8, 11, 17, 21 or 25).
- **Java viper:** `viper.archives`, the paths of the application's JAR / WAR / EAR files.
- **.NET viper:** `viper.assemblies`, the folder(s) with the application's assemblies (for example its `bin` folder).
- **Create the application while installing** instead of copying the IDs: leave the four IDs empty, set
  `server_application.name`, and install with a vFunction Server user (step 6).
- `client_secret` is stored in plain text: restrict access to `C:\vfunction\config`, or leave it empty and pass it as
  an environment variable of the PowerShell window that runs the scripts:

  ```powershell
  $Secret = [Net.NetworkCredential]::new('', (Read-Host 'client_secret' -AsSecureString)).Password
  Set-Item "env:VF_CONTROLLER_$($Instance.ToUpper() -replace '[.-]', '_')_CONTROLLER_CLIENT_SECRET" $Secret
  ```

## 6. Install

```powershell
.\install.ps1 -instance $Instance
```

To create the application while installing (step 5), give a vFunction Server user:

```powershell
$Credential = Get-Credential -Message 'vFunction Server user'
.\install.ps1 -instance $Instance -serverUsername $Credential.UserName -serverPassword $Credential.GetNetworkCredential().Password
```

It checks the configuration and the connection to the server, and generates the agent files (agent) or installs and
starts the viper service (viper). `-runAsServices false` runs viper as a process instead of a service.

## 7. Agent mode: load the agent into the application

The installation writes the agent's settings to examples:

```powershell
Get-ChildItem "C:\vfunction\config\agent\instances\$Instance\vmargs-examples"
```

**Copy the exact text** of the matching example:

- **Java:** into the application's JVM options, then restart the application.
- **.NET in IIS:** the environment variables of the application pool (`appcmd`, IIS Manager's Configuration Editor, or
  `applicationHost.config`), then recycle the pool or run `iisreset`. The `IIS` example also has the PowerShell commands
  (option D, with the WebAdministration module) and `Restart-WebAppPool`.
- **.NET Windows service:** the service's `Environment` value under
  `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\` and the service's name, then restart the service. In an
  elevated PowerShell, this sets them from the `windows-services` example and keeps the service's other variables
  (set `$Service` to the service's name, as `Get-Service` shows it):

  ```powershell
  $Service = 'OrdersService'
  $Example = "C:\vfunction\config\agent\instances\$Instance\vmargs-examples\windows-services"
  $Key = "HKLM:\SYSTEM\CurrentControlSet\Services\$Service"
  $New = @((Get-Content $Example) -match '^\s+[A-Za-z_0-9]+=' | ForEach-Object { $_.Trim() })
  $Names = $New | ForEach-Object { $_.Split('=')[0] }
  $Old = @((Get-ItemProperty $Key -Name Environment -ErrorAction SilentlyContinue).Environment |
      Where-Object { $_ -and ($Names -notcontains $_.Split('=')[0]) })
  Set-ItemProperty $Key -Name Environment -Type MultiString -Value ([string[]]($Old + $New))
  Restart-Service $Service
  ```

## 8. Verify

- The script ends without an error.
- Viper: `Get-Service "viper-$Instance"` shows it running.
- In the vFunction Server, the controller shows as connected for the application (for an agent, after the application
  was restarted with the agent's settings).

## 9. Day 2

The commands run in `C:\vfunction\controller-installation`, with `$Instance` set (step 5).

- **Configuration change:** edit `installation.yaml`, then `.\upgrade.ps1 -instances $Instance`.
- **Upgrade to a new version:** download and verify the new package, extract it over the installation
  (`Expand-Archive vfunction-controller-windows-installation.v5.2.2284.zip -DestinationPath C:\ -Force` with the new
  version), then `.\upgrade.ps1` (it upgrades all the instances and keeps your settings). Restart the applications
  that load the agent.
- **Restart viper:** `.\restart-controller.ps1 -instances $Instance`.
- **Remove an instance:** `.\delete-instance.ps1 -instance $Instance`. For an agent, also remove its settings from the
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
