# IPTV hub (Home Assistant app)

The headless hub of [iptv-app](https://github.com/msinhore/iptv-app) as a
Home Assistant app (add-on): it holds the Xtream catalog, the viewer
profiles and the watch progress, and lets Home Assistant (the IPTV hub
integration, its catalog card and Assist through MCP) play on the IPTV
players of the house.

- amd64 and aarch64; prebuilt private images on ghcr.io (add your registry
  credentials first, see the **Documentation** tab).
- The players connect to `ws://<Home Assistant IP>:8766`.
- Tokens are generated on the first start and the IPTV hub integration is
  discovered automatically.

See the **Documentation** tab (DOCS.md) for the options, connecting the
players and migrating from a Docker or LXC hub.
