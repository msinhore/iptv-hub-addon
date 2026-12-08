# IPTV hub

The hub sits between Home Assistant and the IPTV players of the house (this
project's app on Android TV and macOS). It keeps the Xtream catalog, the
viewer profiles, favourites and watch progress, and sends each command to
the right player. It never streams video: every player still fetches its
streams from the panel. Full reference: [docs/hub.md](https://github.com/msinhore/iptv-app/blob/main/docs/hub.md).

This app is one way to run the hub. The Docker image (`docker/hub/`) and the
systemd unit for an LXC still work; use one of them, never two hubs for the
same players.

## Requirements

- Home Assistant OS or Supervised (the app store), amd64 or aarch64.
- Access to the app's **private** container images on GitHub's registry
  (`ghcr.io/msinhore/iptv-hub-addon-amd64` and `-aarch64`): a GitHub
  account that can read them and a personal access token (classic) with
  only the `read:packages` scope. The store itself is the **public**
  repository `https://github.com/msinhore/iptv-hub-addon`, which holds only
  this app's description (`config.yaml`, these docs, translations); the
  hub's source repository stays private and nothing is built on your
  device. The owner grants read access to other GitHub accounts in each
  package's settings, under **Manage access**.

## Install

1. **Registry credentials.** Supervisor must log in to `ghcr.io` to pull
   the image. Either in the UI: **Settings → Apps → Install app** (the app
   store), menu (⋮) top right → **Registries** → add a registry with
   server `ghcr.io`, your GitHub username and the token as password (the
   menu entry may need **Advanced mode** on in your user profile); or from
   the SSH / Terminal app:
   `ha docker registries add ghcr.io --username <github user> --password <token>`
   (the token then sits in that shell's history: prefer the UI, or clear
   the history). Without it, installing fails with an authentication or
   "not found" error from ghcr.io.
2. **Settings → Apps → Install app**, menu (⋮) → **Repositories**, add
   `https://github.com/msinhore/iptv-hub-addon` and close.
3. Find **IPTV hub** in the store (reload the page if it is not listed) and
   install it. Supervisor pulls the prebuilt image for your architecture;
   nothing is compiled on the device.
4. **Configuration** tab: fill in the Xtream server, username and password.
   Leave the two tokens empty to have them generated (or paste the ones of
   your old hub, see [Migrating](#migrating-from-a-docker-or-lxc-hub)).
5. Start the app and check the **Log** tab: it ends with
   `starting the hub on port 8766` and then the hub's own lines
   (`catalog ready`, players connecting).

## Options

| Option | Hub setting | Notes |
|---|---|---|
| Xtream server / username / password | `IPTV_HUB_XTREAM_SERVER`, `_USERNAME`, `_PASSWORD` | required; the password is a hidden field and never logged |
| Live stream format | `IPTV_HUB_XTREAM_STREAM_FORMAT` | `ts` (default) or `m3u8` |
| Player token | `IPTV_HUB_PLAYER_TOKEN` | empty: generated on the first start |
| Client token | `IPTV_HUB_CLIENT_TOKEN` | empty: generated; must differ from the player token |
| Port | `IPTV_HUB_PORT` | default 8766, on the Home Assistant host |
| Default player | `IPTV_HUB_DEFAULT_DEVICE` | optional |
| Default profile | `IPTV_HUB_DEFAULT_PROFILE` | default `default` |
| Catalog refresh | `IPTV_HUB_CATALOG_REFRESH` | e.g. `6h` (default), `90m`, `1d`; at least `5m` |
| History retention (days) | `IPTV_HUB_HISTORY_RETENTION_DAYS` | 0 keeps it forever (default), up to 3650 |
| Player wait (seconds) | `IPTV_HUB_DEVICE_WAIT_SECONDS` | default 20, 0 to 120 |
| Players control each other | `IPTV_HUB_RELAY` | default on |
| Share the Xtream account | `IPTV_HUB_SHARE_ACCOUNT` | default on |
| IMDb ratings | `IPTV_HUB_IMDB_RATINGS` | default off; see [IMDb ratings](#imdb-ratings) |
| TMDB key | `IPTV_HUB_TMDB_API_KEY` | optional, hidden field, never logged |
| Log level | `IPTV_HUB_LOG_LEVEL` | `debug`, `info` (default), `warn`, `error` |

Fixed by the app: the hub listens on every address (`0.0.0.0`), keeps its
data in `/data/hub` and authenticates MCP with the client token in the URL
(`IPTV_HUB_MCP_AUTH=token`, what Home Assistant's MCP client needs).
Changes take effect when the app restarts.

## Tokens

When a token option is empty on start, the app uses the one it stored
before (`/data/tokens.json`) or, the first time, generates one (64 random
hex characters). It then writes the tokens into its options, so the
**Configuration** tab shows them: the token fields are hidden, click the eye
icon to read the **player token** you type into each player. Only the two
tokens are changed there: the other options are kept as saved, so a
`!secret` reference stays a reference. The log only
says where each token came from (`player token: generated`, `stored` or
`options`), never the token itself.

To change a token, type a new one (at least 32 characters
`A-Z a-z 0-9 . _ ~ -`, the two must differ) and restart the app. A new
player token means typing it again on every player; a new client token is
sent to the IPTV hub integration through discovery, but the MCP
integration (voice) must be removed and added again with the new URL.

## Home Assistant

When the hub is up, the app announces itself to Home Assistant. With the
**IPTV hub** integration 0.8.0 or newer installed (`custom_components`, see
its [README](https://github.com/msinhore/iptv-app/blob/main/homeassistant/README.md)),
**Settings → Devices & services** shows "IPTV hub app found": confirm and
the entry is created with the hub's address and client token, nothing to
type. If an entry for this hub already exists (same address or same client
token), it is updated instead when the address or the token changed.

The app posts the announcement on every start; Supervisor keeps one per
app and updates it in place, and Home Assistant only accepts it from this
app (`<id>_iptv_hub`). The announced address is the host's primary IPv4 address (the one the
players use), from Supervisor's network information; when Supervisor cannot
tell, `127.0.0.1` (Home Assistant shares the host network with the app).

For Assist (voice), add the **Model Context Protocol** integration by hand
with `http://<Home Assistant IP>:8766/mcp?token=<client token>` (README,
"Conectar o Home Assistant").

## Connecting the players

The players need the address of the hub, which is now the **IP address of
the Home Assistant host** and the port (default 8766), plus the **player
token** from the Configuration tab:

- a new player: on its first screen choose **Conectar à central**, enter
  `<Home Assistant IP>:8766`, the player token and a name for the device
  (e.g. `sala`); the Xtream account comes from the hub;
- an existing player: **Configurações → Central (hub)**, change
  **Endereço do hub** to `<Home Assistant IP>:8766` and, if it changed, the
  **Token do hub**.

Players find the hub by its address only (there is no mDNS discovery), so
they can be on another subnet as long as it is routed: for example a
Home Assistant VM at `10.0.20.10` and players on `10.0.10.x` work when
the router forwards between the two networks and no firewall blocks TCP
port 8766 towards the VM.

## Migrating from a Docker or LXC hub

Moving the data keeps profiles, watch progress, favourites, known players
and aliases; keeping the tokens avoids pairing every player again.

The app's config folder, where the old data goes, only exists after the
app has started once, so the order matters:

1. On the old hub, find its data directory: `/data` in the Docker volume
   (`docker compose cp iptv-hub:/data ./hub-data`) or `/var/lib/iptv-hub`
   with systemd. The hub's files are `progress.json`, `library.json`,
   `profiles.json`, `devices.json`, `aliases.json`, the `cache/` folder (the
   catalog, rebuilt if missing) and `imdb/` (IMDb ratings, downloaded again
   if missing).
2. Note the old `IPTV_HUB_PLAYER_TOKEN` and `IPTV_HUB_CLIENT_TOKEN` (`.env`
   or `/etc/iptv-hub/hub.env`).
3. **Stop the old hub** (`docker compose down`, or
   `systemctl disable --now iptv-hub`). Two hubs with the same players fight
   over them.
4. Install this app. In the Configuration tab fill in the Xtream account
   and paste the **old** player token and client token.
5. **Start the app once**, then **stop it**. This first start creates its
   config folder, `/addon_configs/<id>_iptv_hub/` (Samba share or the SSH
   app; `<id>` is the short code of this repository, shown in the folder
   name), and a fresh, empty set of hub files.
6. Create `migrate/` in that folder and copy the old files into it, e.g.
   `migrate/progress.json`, `migrate/cache/...`. Copying the whole old
   folder also works (`migrate/hub-data/progress.json`): when `migrate/`
   holds none of the hub's files and a single folder, the app looks inside
   it. Only the files named in step 1 are imported; anything else (an
   `.env`, for instance) is ignored.
7. **Start the app again.** The log lists what was imported
   (`imported the old hub's data: progress.json cache ...`). The import
   **overwrites the files of the same name that the first start created**;
   the others are kept. The folder is then renamed
   `migrate.imported-<date>` (delete it once everything works), so the
   import runs again only when a new `migrate` folder appears.
8. Point the players at `<Home Assistant IP>:8766` (the token is the same).
   Update the IPTV hub integration's address (discovery does it; or
   **Reconfigure**) and the MCP integration's URL.

## Backups

The app's data (`/data`: the hub's files, the stored tokens and the
options) is part of Home Assistant backups (hot backup, the hub keeps
running). The tokens are in it: treat backups as secrets.

## Trade-offs

- The hub restarts whenever Home Assistant's host, Supervisor or this app
  restarts or updates; players reconnect on their own, but during the
  restart voice commands and the card do not work. A separate LXC or Docker
  hub keeps running while Home Assistant restarts.
- Port 8766 is opened on the Home Assistant host for the whole LAN (host
  network): the players need it. The REST, MCP and player routes all need a
  token.
- The images are private: if the registry token expires or is revoked,
  installs and updates fail until you add a new one under **Registries**
  (the running app keeps working). Links in these docs to `docs/hub.md`
  and the integration's README point at the private source repository.

## IMDb ratings

Off by default. When on, the hub downloads IMDb's `title.ratings` dataset
itself, once a day (never bundled). IMDb licenses that data for **personal
and non-commercial use only**; turning it on is your acceptance of
[IMDb's terms](https://developer.imdb.com/non-commercial-datasets/). The
optional TMDB key is yours, used only to find IMDb ids. Details in
[docs/hub.md](https://github.com/msinhore/iptv-app/blob/main/docs/hub.md#imdb-ratings).
