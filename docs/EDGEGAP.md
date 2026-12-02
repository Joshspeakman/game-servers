# Running a server on Edgegap

Edgegap runs a server when you ask for one, in the city nearest your players, on a port of its own choosing. Each
one has its own address and port, like `abc123def456.pr.edgegap.net:31504`: that is what everyone pastes into their
launcher. A server stops itself after ten minutes with nobody on it, and Edgegap stops any server after its time
limit (an hour on the free tier). The free tier runs one server at a time and holds two apps.

## Once: the image

Edgegap runs a container image from its own registry. This repository's workflow builds it for you on GitHub:

1. Make an Edgegap account (app.edgegap.com) and fork this repository on GitHub.
2. In Edgegap's dashboard, open **Container Registry**: it shows a project name, a username and a token.
3. In your fork's **Settings, Secrets and variables, Actions**: add the secrets `EDGEGAP_REGISTRY_USERNAME` and
   `EDGEGAP_REGISTRY_TOKEN` (the username and token), and the variable `EDGEGAP_REGISTRY_PROJECT` (the project name).
4. In your fork's **Actions** tab: **Build server images**, Run workflow, pick a server. The run's summary names the
   image it pushed: `registry.edgegap.com/<project>/<image>:<tag>`.

## Once: the app and its version

In Edgegap's dashboard, **Applications**: create an app (the names below are suggestions), then a version for the
image, with the settings in the server folder's `edgegap.json`:

| Server | App | Image | Port (named `gameport`) | Port check |
|---|---|---|---|---|
| goldeneye-uplink | `goldeneye-uplink` | `goldeneye-uplink-server` | 2360 TCP | on |
| rainbow-six-relay | `rainbow-six-relay` | `rainbow-six-relay` | 2346 TCP | on |
| recompose-online-server | `recompose-online-server` | `recompose-online-server` | 27630 UDP | off |
| diablo-2-relay | `diablo-2-relay` | `diablo-2-relay` | 4000 TCP | on |
| delta-force-relay | `delta-force-relay` | `delta-force-relay` | 3568 UDP | off |

All of them: 0.25 vCPU (256 units), 512 MB, restart policy **never**, and the environment variable
`EDGEGAP_IDLE_MINUTES` = `10`.

## Each time you play

In the dashboard, deploy the app's version (Edgegap places it near the IP addresses you give, or yours). When it is
ready, the deployment shows its address and the external port of `gameport`: send `<address>:<port>` to your friends,
and everyone pastes it into their launcher. Stop the deployment when you are done (it also stops itself once nobody
has been on it for ten minutes).

Coding agents can do the same through Edgegap's MCP server (`https://mcp.edgegap.com/mcp`, signed in with your
Edgegap account): create the app and version, deploy, read the address, stop.
