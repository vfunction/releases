# vFunction Docker example: the Java agent from an init container (Kubernetes)

_For vFunction 5.2.2284. Last updated 2027-01-01._

This example adds the vFunction Java agent to an application on Kubernetes without installing the controller in the
application's image: an init container copies the installed controller to a shared volume, and the application's
container loads the agent from there. The example application is a Spring Boot executable JAR.

The files named below (`Dockerfile-controller-init`, `Dockerfile-application`, `config/`, `files/`, `manifests/`) are in
the folder `vfunction-controller-in-application-docker/sidecar-springboot/` of the examples package
`vfunction-controller-docker-example` (Docker Hub: `docker.io/vfunction/vfunction-controller-docker-example`). The
installation guide of the controller in Docker, linked from each release at https://github.com/vfunction/releases, has the commands to download and
verify the packages.

| | |
|---|---|
| Controller package | `vfunction-controller-sudo-less-installation`, of the same version as the examples package |
| Images | the init image (`almalinux:9` with the controller) and the application image (`almalinux:9` with OpenJDK 8) |
| Controller instance | `default-java` (agent mode) |
| Runs as | uid 1500 (both containers) |
| Application port | 8080 |

## Steps

1. Extract the examples package, and go to its folder:

   ```bash
   tar -xzf vfunction-controller-docker-example.v*.tgz
   cd vfunction-controller-in-application-docker
   ```

2. Copy the controller package `vfunction-controller-sudo-less-installation` (the same version) to `sidecar-springboot/data/controller/`, and your
   application's executable JAR (one `.jar` file) to `sidecar-springboot/data/application/`:

   ```bash
   cp ../vfunction-controller-sudo-less-installation.v*.tgz sidecar-springboot/data/controller/
   cp ../orders.jar sidecar-springboot/data/application/      # your application's JAR
   ```

3. In `sidecar-springboot/config/installation.yaml`, replace the `controller:` values with the ones from the vFunction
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

4. Build the two images, and push them to a registry your cluster can pull from (here `registry.example.com`):

   ```bash
   docker build --tag=registry.example.com/vfunction-sidecar-controller-init --force-rm=true sidecar-springboot -f sidecar-springboot/Dockerfile-controller-init
   docker build --tag=registry.example.com/vfunction-sidecar-application --force-rm=true sidecar-springboot -f sidecar-springboot/Dockerfile-application
   docker push registry.example.com/vfunction-sidecar-controller-init
   docker push registry.example.com/vfunction-sidecar-application
   ```

5. In `sidecar-springboot/manifests/deployment.yaml`, set the two `image:` lines to these images, then apply it (the
   manifest uses the namespace `vfunction`):

   ```bash
   kubectl apply -f sidecar-springboot/manifests/deployment.yaml
   ```

6. Check it: `kubectl -n vfunction logs deploy/application-with-vfunction-controller -c init` shows the controller
   installation, and in the vFunction Server the controller shows as connected once the application runs.

## How it works

- The init container (`files/startup-init.sh`) moves the controller to the shared `emptyDir` volume `/shared/` and
  applies its configuration (`install.sh -n`, which doesn't contact the server).
- The application container (`files/startup-application.sh`) sets `JAVA_TOOL_OPTIONS` to the agent's arguments (the
  `raw` example) from `/shared/` and runs `java -jar` on the JAR.
- To keep the credentials out of the init image, set `org_id`, `app_id`, `client_id` and `client_secret` to a
  placeholder such as `set-at-run-time` before the build, and give the real values to the init container as environment
  variables, for example from a Kubernetes Secret: `VF_CONTROLLER_DEFAULT_JAVA_CONTROLLER_ORG_ID`, `..._APP_ID`, `..._CLIENT_ID`
  and `..._CLIENT_SECRET`.

## Notes

- The images are based on `almalinux:9`. That's only for the example: use your own application's image, with the same
  steps.
- `JAVA_TOOL_OPTIONS` is added to the options of every JVM in the container. It fits an executable ("uber") JAR; for an
  application started another way, add the arguments where that application sets its JVM options.

## Get notified of new versions

Every official vFunction release is announced at https://github.com/vfunction/releases, with the packages, charts and
catalog of the version. To get a notification for each new version:

- **GitHub:** open https://github.com/vfunction/releases and click **Watch → Custom → Releases → Apply**. GitHub
  notifies you by email or in the app, depending on your GitHub notification settings.
- **RSS / Atom feed:** subscribe to `https://github.com/vfunction/releases/releases.atom` in a feed reader, Slack
  (`/feed subscribe https://github.com/vfunction/releases/releases.atom`), Microsoft Teams or any tool that reads feeds.
