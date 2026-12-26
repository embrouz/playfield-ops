# Deployment check

A static page for testing a GitHub → Coolify → Docker deployment. The release
marker in [index.html](index.html) identifies the page you received. Compare it
with the selected Git commit. The page has no external assets or runtime secrets.

## Run locally

From the repository root, with Docker Engine 28 or newer and Docker Compose:

```bash
cd deployment-check
docker compose up --build --wait
docker compose port web 8080
curl -fsS http://127.0.0.1:18080/healthz
curl -fsS http://127.0.0.1:18080/ | grep -F release-002
docker compose down
```

Expect `127.0.0.1:18080`, `ok` and a blue `release-002` badge in the browser.
The image runs Nginx as the `nginx` user. Its health check reads both the page
and the health endpoint. Other paths return 404.

## Deploy from GitHub with Coolify

1. Publish the reviewed files to GitHub. Record the full commit SHA and release
   marker. Create a Git-based **Application** in Coolify from the repository URL
   on branch `main`. Use a read-only deploy key if the repository is private.
2. Select **Docker Compose**. Set **Base Directory** to `/deployment-check`
   and **Docker Compose Location** to `/compose.yaml`. The build context is
   the directory containing the Compose file.
3. Choose **Raw (deploy file as-is)** if available. Keep domains, proxy routes,
   extra port mappings and environment variables empty. Disable previews and
   automatic deployments for this manual test. Check that the only published
   binding is `127.0.0.1:18080:8080`. Stop if the platform changes it.
4. Deploy manually. Verify the commit in the deployment log, container health,
   and the loopback binding on the host. Repeat the two HTTP checks above on
   the host. Allow a short interruption during redeploys on the fixed port.

## Tailnet access

After approval, check that the host has Tailscale, the tailnet policy allows
the intended clients, and port 18081 is unused in both Serve and Funnel.
Keep the Docker port on loopback. Run on the host:

```bash
sudo tailscale serve status
sudo tailscale funnel status
sudo tailscale serve --bg --http=18081 http://127.0.0.1:18080
sudo tailscale serve status
```

Use the reported HTTP URL from an authorized tailnet client. Check the release
and `/healthz` again. Confirm the application is unreachable via public IPv4
and IPv6 on both 18080 and 18081. Keep Funnel disabled for this app.

## Repeat and roll back

For the second deployment, use the existing application and Serve mapping.
Compare the new SHA in Coolify with GitHub and check that the green
`release-001` badge has changed to a blue `release-002` badge over the tailnet.
Repeat the health check at `/healthz`. To roll back, revert
that change in Git and deploy the reviewed revert. For a full teardown,
remove this Serve mapping first, then stop the application in Coolify.

```bash
sudo tailscale serve --http=18081 http://127.0.0.1:18080 off
sudo tailscale serve status
```

References checked 2026-12-26:
[GitHub sources](https://coolify.io/docs/applications/sources/github/overview),
[Coolify Compose](https://coolify.io/docs/applications/builds/docker-compose),
[Docker port publishing](https://docs.docker.com/engine/network/port-publishing/),
[Tailscale Serve](https://tailscale.com/docs/reference/tailscale-cli/serve).
