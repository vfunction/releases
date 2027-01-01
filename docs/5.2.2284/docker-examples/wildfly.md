# vFunction Docker example: WildFly application with the Java agent

_For vFunction 5.2.2284. Last updated 2027-01-01._

This example adds the vFunction Controller to your application's image, in agent mode: the agent runs inside your application and sends its runtime analysis to the vFunction Server. The build adds the agent's arguments (the `wildfly` example) to `bin/standalone.conf`, and commands that apply the configuration and start the controller at every WildFly start.

The files named below (`Dockerfile`, `config/`, `files/`) are in the folder `vfunction-controller-in-application-docker/wildfly/` of the examples package `vfunction-controller-docker-example` (Docker Hub: `docker.io/vfunction/vfunction-controller-docker-example`). The installation guide of the controller in Docker, linked from each release at https://github.com/vfunction/releases, has the commands to download and verify the packages.

| | |
|---|---|
| Controller package | `vfunction-controller-sudo-less-installation`, of the same version as the examples package |
| Base image | `jboss/wildfly:25.0.0.Final` |
| Controller instance | `default-java` (agent mode) |
| Runs as | jboss |
| Application port | 8080 |

## Steps

1. Extract the examples package, and go to its folder:

   ```bash
   tar -xzf vfunction-controller-docker-example.v*.tgz
   cd vfunction-controller-in-application-docker
   ```

2. Copy the controller package `vfunction-controller-sudo-less-installation` (the same version) to `wildfly/data/controller/`:

   ```bash
   cp ../vfunction-controller-sudo-less-installation.v*.tgz wildfly/data/controller/
   ```

3. Copy your application's WAR file(s) to `wildfly/data/application/`. The build copies it to `/opt/jboss/wildfly/standalone/deployments/` in the image.

4. In `wildfly/config/installation.yaml`, replace the `controller:` values with the ones from the vFunction Server (select the application, then **Learning** > **Select Controllers** > **Install Controller**), for example:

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

5. Review `wildfly/Dockerfile`.

6. Build the image and run the container:

   ```bash
   docker build --tag=vfunction-wildfly --force-rm=true wildfly
   docker run --name vfunction-wildfly -p 8080:8080 --restart=always -d vfunction-wildfly
   ```

7. Check it: `docker logs vfunction-wildfly` shows the controller configuration at the start, and in the vFunction Server the controller shows as connected once the application runs.

## Controller settings at run time

The container applies its configuration every time it starts (`install.sh -n`, which doesn't contact the server), so the settings can come from the run instead of the image:

- **From an env file.** In `wildfly/config/installation.yaml`, set `org_id`, `app_id`, `client_id` and `client_secret` to a placeholder such as `set-at-run-time` (the build only checks that they aren't empty), and build. Then create `vfunction.env`, readable only by the account that runs Docker, and run with it:

  ```bash
  cat > vfunction.env <<'EOF'
  VF_CONTROLLER_DEFAULT_JAVA_CONTROLLER_ORG_ID=a1b2c3d4-e5f6-7890-abcd-ef1234567890
  VF_CONTROLLER_DEFAULT_JAVA_CONTROLLER_APP_ID=f0e1d2c3-b4a5-6789-0abc-def123456789
  VF_CONTROLLER_DEFAULT_JAVA_CONTROLLER_CLIENT_ID=11111111-2222-3333-4444-555555555555
  VF_CONTROLLER_DEFAULT_JAVA_CONTROLLER_CLIENT_SECRET=my-client-secret
  EOF
  chmod 600 vfunction.env
  docker run --name vfunction-wildfly -p 8080:8080 --env-file vfunction.env --restart=always -d vfunction-wildfly
  ```

  Any other setting works the same way, for example `VF_CONTROLLER_DEFAULT_JAVA_CONTROLLER_HOST`. `docker inspect` shows the variables to anyone who can run Docker commands on the host.

- **From mounted files.** Mount your filled `installation.yaml` and `global.yaml` over the ones in the image:

  ```bash
  docker run --name vfunction-wildfly -p 8080:8080 \
    -v "$PWD/installation.yaml:/tmp/vfunction/etc/sysconfig/vfunction/installation/instances/default-java/installation.yaml" \
    -v "$PWD/global.yaml:/tmp/vfunction/etc/sysconfig/vfunction/installation/global.yaml" \
    --restart=always -d vfunction-wildfly
  ```

  The user that runs the container (jboss) must be able to read and write the files: the installation scripts rewrite them.

## Notes

- The image is based on `jboss/wildfly:25.0.0.Final`. That's only for the example: use your own application's image, with the same steps.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with the packages, charts and
catalog of the version. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.
