# vFunction Docker example: Java viper in the foreground

_For vFunction 5.2.2284. Last updated 2027-01-01._

This example builds a container that runs only the vFunction Controller in viper mode: the static analysis of your Java application's binaries, copied into the image. It doesn't run the application. The container runs viper in the foreground, so its output is in `docker logs` and the container stops when viper stops.

The files named below (`Dockerfile`, `config/`, `files/`) are in the folder `vfunction-controller-in-application-docker/viper-only-direct-java/` of the examples package `vfunction-controller-docker-example` (Docker Hub: `docker.io/vfunction/vfunction-controller-docker-example`). The installation guide of the controller in Docker, linked from each release at https://github.com/vfunction/releases, has the commands to download and verify the packages.

| | |
|---|---|
| Controller package | `vfunction-controller-sudo-less-installation`, of the same version as the examples package |
| Base image | `almalinux:9` |
| Controller instance | `default-java-viper` (viper mode) |
| Runs as | 1500 |

## Steps

1. Extract the examples package, and go to its folder:

   ```bash
   tar -xzf vfunction-controller-docker-example.v*.tgz
   cd vfunction-controller-in-application-docker
   ```

2. Copy the controller package `vfunction-controller-sudo-less-installation` (the same version) to `viper-only-direct-java/data/controller/`:

   ```bash
   cp ../vfunction-controller-sudo-less-installation.v*.tgz viper-only-direct-java/data/controller/
   ```

3. Copy your application's binaries (JAR, WAR or EAR files) to `viper-only-direct-java/data/application/`. The build copies them to `/opt/application/lib/` in the image.

4. In `viper-only-direct-java/config/installation.yaml`, replace the `controller:` values with the ones from the vFunction Server (select the application, then **Learning** > **Select Controllers** > **Install Controller**), for example:

   ```yaml
   controller:
     name: orders-agent                                  # a name for this controller
     host: https://vfunction.example.com                 # the vFunction Server URL
     org_id: a1b2c3d4-e5f6-7890-abcd-ef1234567890        # these four: from the vFunction Server
     app_id: f0e1d2c3-b4a5-6789-0abc-def123456789
     client_id: 11111111-2222-3333-4444-555555555555
     client_secret: my-client-secret
   ```

   Under `viper.archives`, replace `/opt/dummy` with the paths of the binaries in the image, for example `/opt/application/lib/*.war` or `/opt/application/lib/**/*.jar` (`*` and `**` wildcards work; the build fails if `/opt/dummy` is the only entry).

   The [configuration reference of the Linux controller](https://github.com/vfunction/releases) (linked from each release) describes every option. To keep the credentials out of the image, see [Controller settings at run time](#controller-settings-at-run-time).

5. Review `viper-only-direct-java/Dockerfile` (see [Notes](#notes)).

6. Build the image and run the container:

   ```bash
   docker build --tag=vfunction-viper-only-direct-java --force-rm=true viper-only-direct-java
   docker run --name vfunction-viper-only-direct-java --restart=always -d vfunction-viper-only-direct-java
   ```

7. Check it: `docker logs vfunction-viper-only-direct-java` shows the controller configuration at the start, and in the vFunction Server the controller shows as connected for the application.

## Controller settings at run time

The container applies its configuration every time it starts (`install.sh -n`, which doesn't contact the server), so the settings can come from the run instead of the image:

- **From an env file.** In `viper-only-direct-java/config/installation.yaml`, set `org_id`, `app_id`, `client_id` and `client_secret` to a placeholder such as `set-at-run-time` (the build only checks that they aren't empty), and build. Then create `vfunction.env`, readable only by the account that runs Docker, and run with it:

  ```bash
  cat > vfunction.env <<'EOF'
  VF_CONTROLLER_DEFAULT_JAVA_VIPER_CONTROLLER_ORG_ID=a1b2c3d4-e5f6-7890-abcd-ef1234567890
  VF_CONTROLLER_DEFAULT_JAVA_VIPER_CONTROLLER_APP_ID=f0e1d2c3-b4a5-6789-0abc-def123456789
  VF_CONTROLLER_DEFAULT_JAVA_VIPER_CONTROLLER_CLIENT_ID=11111111-2222-3333-4444-555555555555
  VF_CONTROLLER_DEFAULT_JAVA_VIPER_CONTROLLER_CLIENT_SECRET=my-client-secret
  EOF
  chmod 600 vfunction.env
  docker run --name vfunction-viper-only-direct-java --env-file vfunction.env --restart=always -d vfunction-viper-only-direct-java
  ```

  Any other setting works the same way, for example `VF_CONTROLLER_DEFAULT_JAVA_VIPER_CONTROLLER_HOST`. `docker inspect` shows the variables to anyone who can run Docker commands on the host.

- **From mounted files.** Mount your filled `installation.yaml` and `global.yaml` over the ones in the image:

  ```bash
  docker run --name vfunction-viper-only-direct-java \
    -v "$PWD/installation.yaml:/tmp/vfunction/etc/sysconfig/vfunction/installation/instances/default-java-viper/installation.yaml" \
    -v "$PWD/global.yaml:/tmp/vfunction/etc/sysconfig/vfunction/installation/global.yaml" \
    --restart=always -d vfunction-viper-only-direct-java
  ```

  The user that runs the container (1500) must be able to read and write the files: the installation scripts rewrite them.

## Notes

- The image is based on `almalinux:9`. That's only for the example: use your own application's image, with the same steps.
- Run one viper per vFunction application. To analyze several applications, build one image and run one container per application ([KB](https://kb.vfunction.com/installations/prerequisites/installation-best-practices)).
- Give the viper container 2 vCPUs, and free RAM by the number of classes in the application's namespaces: 2 GB under 8,000 classes, 4 GB for 8,000-20,000, and 8 GB for 20,000-100,000 ([KB](https://kb.vfunction.com/installations/prerequisites/mono-static-agent/java/container/linux-envvars)).
- The Java viper's heap is `-Xms300m -Xmx3g -Xss50m` by default. If the vFunction Server shows `Status: Viper is down` and the container log (`docker logs vfunction-viper-only-direct-java`) has `java.lang.OutOfMemoryError: Java heap space`, set `viper.jvm_memory_params` in `installation.yaml` to a larger `-Xmx` (for example `-Xms300m -Xmx6g -Xss50m`), below the memory of the container ([KB](https://kb.vfunction.com/installations/known-issues/mono-static-agent/java/viper-outofmemoryerror-java-heap-size)).
- The Dockerfile installs `util-linux`: the controller scripts need its `getopt`, which some base images (for example AlmaLinux 10) don't include. Keep it if you change the base image ([KB](https://kb.vfunction.com/installations/install/mono-static-agent/java/container/linux-envvars)).
- On ARM64, use `vfunction-controller-arm-sudo-less-installation` (the same version) and change the controller package's `COPY` line in the Dockerfile.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with the packages, charts and
catalog of the version. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.
