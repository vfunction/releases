# vFunction Docker example: .NET application with the .NET agent, in a Windows container

_For vFunction 5.2.2284. Last updated 2027-01-01._

This example adds the vFunction Controller to your application's image, in agent mode: the agent runs inside your
application and sends its runtime analysis to the vFunction Server. At every start, `files\startup.ps1` applies the
configuration, sets the agent's environment variables (the `environment-variables` example) and runs the application.

The files named below (`Dockerfile`, `config\`, `files\`) are in the folder
`vfunction-controller-in-application-docker\dotnet-windows\` of the examples package
`vfunction-controller-docker-example` (Docker Hub: `docker.io/vfunction/vfunction-controller-docker-example`). The
installation guides of the controller in Docker and on Windows, linked from each release at https://github.com/vfunction/releases, have the
commands to download and verify the packages (in PowerShell too).

| | |
|---|---|
| Controller package | `vfunction-controller-windows-installation` (the `.zip`), of the same version as the examples package |
| Base image | `mcr.microsoft.com/dotnet/aspnet:11.0-windowsservercore-ltsc2025` (Windows Server 2025) |
| Controller instance | `default-dotnet` (agent mode) |
| Runs as | ContainerAdministrator (the base image's default) |
| Application port | 8080 |

## Requirements

- A Windows machine that runs Windows containers (Docker in Windows containers mode).
- Without `--isolation=hyperv`, the host must run the Windows version of the base image: Windows Server 2025 for
  `ltsc2025`. On a Windows Server 2022 host, build with a .NET image for `ltsc2022`, for example
  `--build-arg BASE_IMAGE=mcr.microsoft.com/dotnet/aspnet:10.0-windowsservercore-ltsc2022`.

## Steps

Run the commands in PowerShell.

1. Extract the examples package, and go to its folder:

   ```powershell
   tar -xzf (Get-Item vfunction-controller-docker-example.v*.tgz).Name
   cd vfunction-controller-in-application-docker
   ```

2. Copy the controller package `vfunction-controller-windows-installation` (the same version) to `dotnet-windows\data\controller\`:

   ```powershell
   Copy-Item ..\vfunction-controller-windows-installation.v*.zip dotnet-windows\data\controller\
   ```

3. Publish your application for Windows as one executable file, and copy it to `dotnet-windows\data\application\`
   (the folder must contain only that `.exe`). The build copies it to `C:\application\` in the image:

   ```powershell
   dotnet publish -c Release -r win-x64 --self-contained false -p:PublishSingleFile=true -o publish
   Copy-Item publish\*.exe dotnet-windows\data\application\
   ```

4. In `dotnet-windows\config\installation.yaml`, replace the `controller:` values with the ones from the vFunction
   Server (select the application, then **Learning** > **Select Controllers** > **Install Controller**), for example:

   ```yaml
   controller:
     name: orders-agent                                  # a name for this controller
     host: https://vfunction.example.com                 # the vFunction Server URL
     org_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890        # these four: from the vFunction Server
     app_id: f0e1d2c3-b4a5-6789-0abc-def123456789
     client_id: 11111111-2222-3333-4444-555555555555
     client_secret: my-client-secret
   ```

   `agent.environment` is `command`: the container runs the application directly. The
   [configuration reference of the Windows controller](https://github.com/vfunction/releases) (linked from each release) describes every option. To
   keep the credentials out of the image, see [Controller settings at run time](#controller-settings-at-run-time).

5. Review `dotnet-windows\Dockerfile` (see [Notes](#notes)).

6. Build the image and run the container:

   ```powershell
   docker build --tag=vfunction-dotnet-windows --force-rm=true dotnet-windows
   docker run --name vfunction-dotnet-windows -p 8080:8080 --restart=always -d vfunction-dotnet-windows
   ```

7. Check it: `docker logs vfunction-dotnet-windows` shows the controller configuration at the start, and in the vFunction
   Server the controller shows as connected once the application runs.

## Controller settings at run time

The container applies its configuration every time it starts (`install.ps1 -noServices true`, which doesn't contact
the server), so the settings can come from the run instead of the image. In
`dotnet-windows\config\installation.yaml`, set `org_id`, `app_id`, `client_id` and `client_secret` to a
placeholder such as `set-at-run-time` (the build only checks that they aren't empty), and build. Then create
`vfunction.env`, readable only by you and the account that runs Docker, and run with it:

```powershell
Set-Content vfunction.env @(
    'VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_ORG_ID=a1b2c3d4-e5f6-7890-abcd-ef1234567890'
    'VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_APP_ID=f0e1d2c3-b4a5-6789-0abc-def123456789'
    'VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_CLIENT_ID=11111111-2222-3333-4444-555555555555'
    'VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_CLIENT_SECRET=my-client-secret'
)
icacls vfunction.env /inheritance:r /grant:r "${env:USERNAME}:(R,W)"
docker run --name vfunction-dotnet-windows -p 8080:8080 --env-file vfunction.env --restart=always -d vfunction-dotnet-windows
```

Any other setting works the same way, for example `VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_HOST`. `docker inspect`
shows the variables to anyone who can run Docker commands on the host. Windows containers can't mount single files, so
the Linux examples' mounted `installation.yaml` isn't available here; use the env file.

## Notes

- The image is based on `mcr.microsoft.com/dotnet/aspnet:11.0-windowsservercore-ltsc2025`. That's only for the
  example: use your own application's image (Windows Server Core, which has PowerShell), with the same steps.
- Without `agent.application_name` and `agent.application_command`, the agent profiles every .NET process that has
  its environment variables. In this container, only the application has them: `startup.ps1` sets them just before it
  starts it.
- For an application that runs in IIS, use an IIS base image (for example `mcr.microsoft.com/dotnet/framework/aspnet`),
  set `agent.environment: iis` and `agent.application_name` to the application pool, and add the variables of the
  `IIS` example to the application pool instead of starting the application from `startup.ps1`.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with the packages, charts and
catalog of the version. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.
