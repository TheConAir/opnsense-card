# OPNsense Monitor for Home Assistant

A Lovelace dashboard for monitoring OPNsense gateways, interface traffic, and system resources. An unofficial, security-focused fork of [Marlboro62/opnsense-card](https://github.com/Marlboro62/opnsense-card). Original design and copyright retained; licensed under AGPL-3.0.

**Original project copyright © Marlboro62.** This fork was modified by TheConAir on December 15, 2026; see [CHANGELOG.md](CHANGELOG.md) for the changes.

## Support the original developer

If you find this card useful, consider supporting Marlboro62, the creator of the original OPNsense card:

[Buy Me a Coffee](https://www.buymeacoffee.com/Marlboro62) · [Ko-fi](https://ko-fi.com/M4M2QL45X)

Both links support the upstream developer, not this fork.

[![CI](https://github.com/TheConAir/opnsense-card/actions/workflows/release.yml/badge.svg)](https://github.com/TheConAir/opnsense-card/actions/workflows/release.yml) [![Release](https://img.shields.io/github/v/release/TheConAir/opnsense-card)](https://github.com/TheConAir/opnsense-card/releases) [![License: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue)](LICENSE)

| Normal | Busy, update available | WAN offline |
| --- | --- | --- |
| ![Normal firewall](https://raw.githubusercontent.com/TheConAir/opnsense-card/main/images/opnsense.png) | ![Busy firewall](https://raw.githubusercontent.com/TheConAir/opnsense-card/main/images/opnsense-charge.png) | ![WAN offline](https://raw.githubusercontent.com/TheConAir/opnsense-card/main/images/opnsense-wan.png) |

| Light theme on desktop | REST package |
| --- | --- |
| ![Light theme](https://raw.githubusercontent.com/TheConAir/opnsense-card/main/images/opnsense-clair.png) | ![REST package](https://raw.githubusercontent.com/TheConAir/opnsense-card/main/images/opnsense-rest.png) |

These upstream screenshots use simulated data and may contain French labels. The fork defaults to English. See the [demo source](docs/demo.html) or the [upstream online demo](https://marlboro62.github.io/opnsense-card/docs/demo.html) for the interactive preview.

See [CHANGELOG.md](CHANGELOG.md) for the English release history.

## Features

- Gateway status, latency, loss, and jitter; unknown gateway health is not marked healthy.
- Incoming/outgoing interface traffic and link status, distinguishing disabled, disconnected, down, and unavailable interfaces.
- CPU, memory, disk, swap, firewall state table, network buffers, and temperatures.
- Uptime, firmware status, firewall DHCP lease counts and notices where available. External DHCP servers (such as Technitium) are not included in the firewall's count.
- English by default, French and Italian translations, or automatic profile language.
- Three themes and a visual editor; no external frontend libraries.
- Optional reboot/shutdown only with the integration, an explicitly selected firewall, and two-click confirmation. Disabled by default.

The card automatically discovers sensors and hides missing data. Click an available entity to open its details in Home Assistant. WAN gateways sort first; a down gateway adds a red border. No button-card or card-mod dependency is required.

## Data sources

Home Assistant retrieves data from OPNsense. The card reads Home Assistant entities; firewall API credentials never need to be provided to the card.

| Feature | OPNsense HACS integration | REST package |
|---|---|---|
| Setup | Home Assistant UI | YAML |
| Gateways/interfaces | Automatic | Automatic |
| Temperatures | All available | First probe |
| DHCP and notices | Yes | No |
| Power controls | Optional, off by default | Not supported |

Use only one backend to avoid duplicate sensors.

## Installation

This fork uses the distinct card type `custom:opnsense-monitor`. Do not install an unreleased development branch on a production dashboard.

In HACS, open the three-dot menu, select **Custom repositories**, add `https://github.com/TheConAir/opnsense-card`, and choose **Dashboard**. Search for **OPNsense Monitor (TheConAir)**, select a published release, and download it. Refresh the browser (Ctrl+F5).

For manual installation, download `opnsense-card.js` from a [published release](https://github.com/TheConAir/opnsense-card/releases), save it to `/config/www/`, and add `/local/opnsense-card.js` as a JavaScript module under Settings > Dashboards > Resources. If using both the upstream and fork manually, use different filenames.

```yaml
type: custom:opnsense-monitor
title: OPNsense
language: en
theme: ha
show_actions: false
```

### Integration backend (most complete)

1. Create a dedicated OPNsense API user under System > Access > Users.
2. Install [hass-opnsense](https://github.com/travisghansen/hass-opnsense) through HACS.
3. Restart HA and add the OPNsense integration under Settings > Devices & services.
4. Use an HTTPS hostname matching a certificate trusted by HA. Enable verification.
5. Grant only necessary privileges; do not grant power-control privileges for monitoring. Consult the integration's documentation and your OPNsense version's ACLs.

Select the desired device in the translated visual card editor if you have multiple firewalls. Interface rate and gateway sensors must be enabled in the integration; raw packet/error counters and additional disks are not required. Power controls require explicit `show_actions: true` and a selected `device`; hiding controls does not revoke underlying API permissions.

### REST backend

The bundled [package](packages/opnsense.yaml) uses Home Assistant's built-in REST integration. Create a dedicated user and API key under System > Access > Users. The upstream ACL requirements are:

| OPNsense privilege | Purpose |
| --- | --- |
| `Lobby: Dashboard` | Memory, disk, state table, buffers, swap, temperature, uptime and load |
| `Diagnostics: System Activity` | CPU |
| `Reporting: Traffic` | Interface rates |
| `System: Gateways` | Gateway status, latency and loss |
| `System: Firmware` (optional) | Firmware version and update availability |

Gateway and firmware permissions may also authorize changes; they are not strictly read-only. Remove the firmware REST block and corresponding firmware update template if you do not need them. Review privileges for your OPNsense version. Do not grant reboot or shutdown privileges for monitoring.

Add your dedicated key and secret to `secrets.yaml`:

```yaml
opnsense_api_key: "YOUR_KEY"
opnsense_api_secret: "YOUR_SECRET"
```

Copy the package to `/config/packages/` and enable packages if needed:

```yaml
homeassistant:
  packages: !include_dir_named packages
```

Replace all `https://192.168.1.1` URLs with the firewall's trusted HTTPS hostname. Keep `verify_ssl: true`. Check the configuration before restarting HA. The package targets OPNsense 25.7 or newer. Traffic appears after two samples (15-second polling) or after history is retrieved from `sensor.opnsense_traffic`. For latency, loss and jitter, enable gateway monitoring and configure a suitable monitor IP under System > Gateways > Configuration. The card indicates missing gateway metrics. With the integration backend, enable each gateway's delay, loss, and stddev entities in Home Assistant (disabled by default). Power controls are intentionally unsupported in REST mode.

## Options

| Option | Default | Description |
|---|---|---|
| `title` | Firewall name | Card heading |
| `icon` | `mdi:wall-fire` | Heading icon |
| `icon_color` | Theme accent | CSS color |
| `device` | First discovered | Firewall to display; explicit selection required for power controls |
| `prefix` | `opnsense` | REST sensor prefix |
| `interfaces` | All | Interface filter |
| `dhcp_entity` | Firewall leases | Optional explicit sensor entity ID from another DHCP server |
| `show_info` | `true` | Information |
| `show_resources` | `true` | Resource usage |
| `show_gateways` | `true` | Gateways |
| `show_interfaces` | `true` | Interface rates |
| `show_actions` | `false` | Optional integration power controls |
| `language` | `en` | en, fr, it, or auto |
| `theme` | `v2` | Midnight blue; auto or ha also supported |

For example, to show only WAN and LAN with the native Home Assistant theme:

```yaml
type: custom:opnsense-monitor
title: Firewall
language: en
theme: ha
interfaces:
  - WAN
  - LAN
show_actions: false
```

### External DHCP server

When another service (such as Technitium) manages DHCP, create or use an existing Home Assistant numeric lease-count sensor, then select it in the visual editor or configure:

```yaml
type: custom:opnsense-monitor
dhcp_entity: sensor.technitium_dhcp_leases
```

The selected sensor supplies the count and display name. The card reads only Home Assistant state; it never calls the external DHCP API or handles API tokens. Missing, invalid, or unavailable readings remain unavailable rather than falling back to the firewall's lease count.

Regional language tags (such as en-US, fr-FR or it-IT) are supported; unknown languages fall back to English. Select `auto` to follow the HA profile language. Custom names, gateway names and interface names are preserved. The editor updates the preview immediately.

## Development

Plain JavaScript, HTML and CSS. Add new languages to `TEXT` and `LANGUAGE_NAMES` in `opnsense-card.js`, preserving all existing keys, nested editor labels, and interpolation placeholders such as `{count}` and `{name}`. Language also controls number formatting and sorting. Run with Node.js 20+:

```sh
node --check opnsense-card.js
node --test
```

## Support and related projects

Report issues or feature requests in [this fork's Issues](https://github.com/TheConAir/opnsense-card/issues). Do not report fork-specific issues to the upstream maintainer. Related upstream projects: [HA Server Cards](https://github.com/Marlboro62/serveur-ha-card), [UPS Card](https://github.com/Marlboro62/onduleur-ups-card), and [Enedis Linky New](https://github.com/Marlboro62/content-card-linky-new).

## Attribution and license

Original project: [Marlboro62/opnsense-card](https://github.com/Marlboro62/opnsense-card). Original design, screenshots, and source credited to Marlboro62; multilingual support also credits Davide Vito Grammatica. The upstream author notes that versions published before December 12, 2026 remain MIT-licensed. This fork is AGPL-3.0. [Support the original developer](https://www.buymeacoffee.com/Marlboro62) if you find their work useful. Report fork-specific issues here, not upstream. See [LICENSE](LICENSE) for AGPL-3.0 terms and retain the corresponding source and notices when distributing modifications.

## Backend security notes (hass-opnsense v1.4.2)

The integration defaults to TLS verification enabled. It uses the local polling client aiopnsense 1.6.3. The upstream [granular permissions guide](https://github.com/travisghansen/hass-opnsense/blob/v1.4.2/docs/granular_permissions.md) requires System: Firmware even for base setup; that ACL can authorize firmware-changing operations. Do not describe it as a strictly read-only account. For monitoring only, prefer the bundled REST package with optional firmware access removed if the remaining ACLs are acceptable. Never grant Diagnostics: Reboot System or Diagnostics: Halt system for monitoring. Actual privileges must be verified on your firewall. This is not a complete audit of the upstream integration or its dependencies.
