# Decant for macOS

Decant Desktop runs the gateway and console together on one Mac. It opens straight to Home with local admin access. Keep the window open or minimized while installing packages or pulling images. Closing it or quitting Decant stops the gateway.

## Build and launch

On a Mac running macOS 14 or later, install Go (see [go.mod](https://github.com/OttawaCloudConsulting/decant/blob/main/go.mod)) and Xcode Command Line Tools. From the repository root run

```sh
scripts/desktop/build-macos.sh
open dist/Decant.app
```

The script builds a universal app for Apple silicon and Intel, signs it locally and also writes `dist/Decant-macOS.zip`. This is an ad hoc test build without Apple notarization. You can move the locally built app to Applications. It uses the checked-in web console. After changing its source, run `npm ci --ignore-scripts` and `npm run build` in `web/` before rebuilding the app.

Decant requires native execution. The build checks both architectures with `lipo`. For runtime tests, open the app normally and use an Intel Mac to test the Intel build. Forcing the executable to run with `arch -x86_64` on Apple silicon bypasses the app’s launch settings and can trigger the [macOS 28 Rosetta warning](https://support.apple.com/en-us/102527).

## Give your coding agent the Decant skill

1. On **Home**, open **Coding agent → Preview skill** to see what you’ll share.
2. Choose **Copy skill** and paste it into your agent’s chat. The copy uses the port Decant is listening on.
3. Add your request, such as “Install this project’s dependencies through Decant.” Keep Decant open and check **Pulled packages** for the downloads.

Preview and copy work offline. Decant reads the skill from the app and puts the text on your clipboard. It never serves the skill at a URL or sends it to an agent. Pasting into a hosted chat shares the text with that provider.

To share a file instead, right-click `Decant.app` in Finder, choose **Show Package Contents**, then copy `Contents/Resources/skills/decant/SKILL.md`. This file uses the default port (4874). If you changed the port, use **Copy skill** instead.

## Try a pull

Copy a command or endpoint from **Home → Local gateway**. Decant leaves your package manager settings alone. To test npm in a temporary directory, run

```sh
cd "$(mktemp -d)"
npm pack --registry=http://127.0.0.1:4874/npm/ --ignore-scripts is-number@7.0.0
```

Open **Pulled packages** to see the download, or **Audit trail** for its request ID. Use **Rules** and **Settings** to change policy. The desktop console also supports file checks, request lookup, dashboards and the security watchlist.

| Client setting | Default value |
|---|---|
| Docker Hub image | `127.0.0.1:4874/images/library/alpine:3.22` |
| npm registry | `http://127.0.0.1:4874/npm/` |
| pip index URL | `http://127.0.0.1:4874/pypi/simple/` |
| Maven mirror URL | `http://127.0.0.1:4874/maven/` |
| NuGet package source | `http://127.0.0.1:4874/nuget/v3/index.json` |

For NuGet, set `allowInsecureConnections="true"` on this local package source. To change the port, quit Decant and run `open dist/Decant.app --args -port 4875`. Update any client settings to match.

## Docker Hub

With a Docker engine that can reach the Mac’s loopback address, pull a public image without logging in.

```sh
docker pull 127.0.0.1:4874/images/library/alpine:3.22
```

Keep `/images/` before the Docker Hub path. Use `library/` for official images or the publisher’s namespace for other public images. Docker exchanges a short-lived anonymous token automatically. A remote Docker engine uses its own loopback interface.

Decant verifies image digests and applies image rules. **Trivy and its database are optional and are not bundled.** Without them, vulnerability scans stay pending. The default failure mode permits these pulls. For local scanning, provision the database as described in [the registry guide](registry.md) using `~/Library/Application Support/Decant/trivy` as the cache directory, then launch the app with `trivy` on its PATH.

### Using Colima

Colima’s Docker engine runs in a VM. To let the default profile reach Decant, run the following in a separate Mac terminal while Decant is open. It connects the VM’s loopback port to the Mac’s loopback port. Change both port numbers if you started Decant with a different port.

```sh
(
  config=$(mktemp) || exit 1
  trap 'rm -f "$config"' EXIT
  colima ssh-config > "$config" || exit 1
  ssh -F "$config" -S none -N -o ExitOnForwardFailure=yes -R 127.0.0.1:4874:127.0.0.1:4874 colima
)
```

Leave this terminal running during pulls. Press Control-C to close the connection when you’re done.

## Purge cache

Choose **Settings → Local cache → Purge cache**, then **Confirm purge**. Decant removes its cached Docker layers, image manifests, packages and registry metadata. It reports the size of the files removed. If a download or image scan is active, retry when it finishes. New requests wait during cleanup.

Future pulls can download the files again. Your rules, settings, audit history, advisory database and published scan findings stay in place. Docker’s image store and package managers’ own caches are separate.

## Local access and storage

- Only the package gateway listens on TCP, on IPv4 loopback. Any process or user on this Mac can pull without credentials. Use the exact address shown and omit credentials and forwarding headers. The admin API runs inside the app window.
- Decant keeps policy, audit history, advisory data and cached packages in `~/Library/Application Support/Decant/`. This directory is separate from a server installation. The console uses no account, password, bootstrap token or configuration file.
- Decant contacts the public upstream registries for requested packages, syncs OSV advisory data and fetches the CISA watchlist. First launch can take time to load advisory data. Refresh Home to check coverage. The default policy allows pulls when advisory data is unavailable and records the gap. Change this under **Settings**.
- This edition uses the five public sources above. Helm, private upstreams, user administration, token issuance, approval queues and audit snapshot downloads remain server features.
