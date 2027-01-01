# vFunction Docker example: .NET application with the .NET agent, on Alpine

_For vFunction 5.2.2273. Last updated 2027-01-01._

This example adds the vFunction Controller to your application's image, in agent mode: the agent runs inside your application and sends its runtime analysis to the vFunction Server. At every start, `files/startup.sh` applies the configuration, starts the controller, sets the agent's environment variables (the `standard-executables` example) and runs the executable. The Alpine controller package has the .NET agent for musl.

The files named below (`Dockerfile`, `config/`, `files/`) are in the folder `vfunction-controller-in-application-docker/dotnet-linux-alpine/` of the examples package `vfunction-controller-docker-example` (Docker Hub: `docker.io/vfunction/vfunction-controller-docker-example`). The installation guide of the controller in Docker, linked from each release at https://github.com/vfunction/releases, has the commands to download and verify the packages.

| | |
|---|---|
| Controller package | `vfunction-controller-alpine-sudo-less-installation`, of the same version as the examples package |
| Base image | `mcr.microsoft.com/dotnet/aspnet:11.0-alpine` |
| Controller instance | `default-dotnet` (agent mode) |
| Runs as | uid 1500 |
| Application port | 8080 |

## Steps

1. Extract the examples package, and go to its folder:

   ```bash
   tar -xzf vfunction-controller-docker-example.v*.tgz
   cd vfunction-controller-in-application-docker
   ```

2. Copy the controller package `vfunction-controller-alpine-sudo-less-installation` (the same version) to `dotnet-linux-alpine/data/controller/`:

   ```bash
   cp ../vfunction-controller-alpine-sudo-less-installation.v*.tgz dotnet-linux-alpine/data/controller/
   ```

3. Copy your application, published for Alpine as one executable file (`dotnet publish -c Release -r linux-musl-x64 --self-contained false -p:PublishSingleFile=true`) to `dotnet-linux-alpine/data/application/`. The build copies it to `/opt/application/bin/` in the image.

4. In `dotnet-linux-alpine/config/installation.yaml`, replace the `controller:` values with the ones from the vFunction Server (select the application, then **Learning** > **Select Controllers** > **Install Controller**), for example:

   ```yaml
   controller:
     name: orders-agent                                  # a name for this controller
     host: https://vfunction.example.com                 # the vFunction Server URL
     org_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890        # these four: from the vFunction Server
     app_id: f0e1d2c3-b4a5-6789-0abc-def123456789
     client_id: 11111111-2222-3333-4444-555555555555
     client_secret: my-client-secret
   ```

   The [configuration reference of the Linux controller](https://github.com/vfunction/releases) (linked from each release) describes every option. To keep the credentials out of the image, see [Controller settings at run time](#controller-settings-at-run-time).

5. Review `dotnet-linux-alpine/Dockerfile` (see [Notes](#notes)).

6. Build the image and run the container:

   ```bash
   docker build --tag=vfunction-dotnet-linux-alpine --force-rm=true dotnet-linux-alpine
   docker run --name vfunction-dotnet-linux-alpine -p 8080:8080 --restart=always -d vfunction-dotnet-linux-alpine
   ```

7. Check it: `docker logs vfunction-dotnet-linux-alpine` shows the controller configuration at the start, and in the vFunction Server the controller shows as connected once the application runs.

## Controller settings at run time

The container applies its configuration every time it starts (`install.sh -n`, which doesn't contact the server), so the settings can come from the run instead of the image:

- **From an env file.** In `dotnet-linux-alpine/config/installation.yaml`, set `org_id`, `app_id`, `client_id` and `client_secret` to a placeholder such as `set-at-run-time` (the build only checks that they aren't empty), and build. Then create `vfunction.env`, readable only by the account that runs Docker, and run with it:

  ```bash
  cat > vfunction.env <<'EOF'
  VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_ORG_ID=a1b2c3d4-e5f6-7890-abcd-ef1234567890
  VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_APP_ID=f0e1d2c3-b4a5-6789-0abc-def123456789
  VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_CLIENT_ID=11111111-2222-3333-4444-555555555555
  VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_CLIENT_SECRET=my-client-secret
  EOF
  chmod 600 vfunction.env
  docker run --name vfunction-dotnet-linux-alpine -p 8080:8080 --env-file vfunction.env --restart=always -d vfunction-dotnet-linux-alpine
  ```

  Any other setting works the same way, for example `VF_CONTROLLER_DEFAULT_DOTNET_CONTROLLER_HOST`. `docker inspect` shows the variables to anyone who can run Docker commands on the host.

- **From mounted files.** Mount your filled `installation.yaml` and `global.yaml` over the ones in the image:

  ```bash
  docker run --name vfunction-dotnet-linux-alpine -p 8080:8080 \
    -v "$PWD/installation.yaml:/tmp/vfunction/etc/sysconfig/vfunction/installation/instances/default-dotnet/installation.yaml" \
    -v "$PWD/global.yaml:/tmp/vfunction/etc/sysconfig/vfunction/installation/global.yaml" \
    --restart=always -d vfunction-dotnet-linux-alpine
  ```

  The user that runs the container (uid 1500) must be able to read and write the files: the installation scripts rewrite them.

## Notes

- The image is based on `mcr.microsoft.com/dotnet/aspnet:11.0-alpine`. That's only for the example: use your own application's image, with the same steps.
- `data/application/` must contain only that one file: `startup.sh` runs the only file it finds there.
- On ARM64, use `vfunction-controller-alpine-arm-sudo-less-installation` (the same version), change the controller package's `COPY` line in the Dockerfile, and publish with `-r linux-musl-arm64`.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with the packages, charts and
catalog of the version. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.
