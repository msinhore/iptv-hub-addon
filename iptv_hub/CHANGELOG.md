# Changelog

## 0.2.0

- Per-profile live quality filter (4K, FHD, HD, SD, untagged): the hub
  stores `liveQualities` on each profile, applies it to the channel list,
  voice commands and Home Assistant browse/search, and prefers FHD > HD >
  SD > 4K when a channel exists in several qualities. Needs the IPTV hub
  integration 0.9.0 to filter in Home Assistant.

## 0.1.0

- First release: the hub (`bin/iptv_hub.dart`) as a Home Assistant app for
  amd64 and aarch64, with options for every hub setting, tokens generated
  on the first start, discovery of the IPTV hub integration (0.8.0 or
  newer) and import of an old hub's data from `/config/migrate/`.
- Installs a prebuilt image (`ghcr.io/msinhore/iptv-hub-addon-{arch}`,
  private: needs ghcr.io credentials under the store's **Registries**)
  instead of building on the device; the store is the public repository
  `msinhore/iptv-hub-addon`, the source repository stays private.
