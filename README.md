# OPNsense Monitor for Home Assistant

A Lovelace dashboard for monitoring OPNsense gateways, interface traffic, and system resources. An unofficial, security-focused fork of [Marlboro62/opnsense-card](https://github.com/Marlboro62/opnsense-card). Original design and copyright retained; licensed under AGPL-3.0.

![Dashboard preview (upstream design)](images/opnsense.png)

## Features

- Gateway status, latency, loss, and jitter; unknown gateway health is not marked healthy.
- Incoming/outgoing interface traffic and link status.
- CPU, memory, disk, swap, firewall state table, network buffers, and temperatures.
- Uptime, firmware status, DHCP lease counts and notices where available.
- English by default, French and Italian translations, or automatic profile language.
- Three themes and a visual editor; no external frontend libraries.
- Optional reboot/shutdown only with the integration, an explicitly selected firewall, and two-click confirmation. Disabled by default.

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

After a tested release is available, add [this repository](https://github.com/TheConAir/opnsense-card) as a Dashboard custom repository in HACS. Alternatively, save the release's `opnsense-card.js` in `/config/www/` and add `/local/opnsense-card.js` as a JavaScript module under Settings > Dashboards > Resources. If using both the upstream and fork manually, use different filenames.

```yaml
type: custom:opnsense-monitor
title: OPNsense
language: en
theme: ha
show_actions: false
```

### Integration backend (recommended)

1. Create a dedicated OPNsense API user under System > Access > Users.
2. Install [hass-opnsense](https://github.com/travisghansen/hass-opnsense) through HACS.
3. Restart HA and add the OPNsense integration under Settings > Devices & services.
4. Use an HTTPS hostname matching a certificate trusted by HA. Enable verification.
5. Grant only necessary privileges; do not grant power-control privileges for monitoring. Consult the integration's documentation and your OPNsense version's ACLs.

Select the desired device in the card editor if you have multiple firewalls. Power controls require explicit `show_actions: true` and a selected `device`; hiding controls does not revoke underlying API permissions.

### REST backend

The bundled [package](packages/opnsense.yaml) uses Home Assistant's built-in REST integration. The upstream permissions include Lobby: Dashboard, Diagnostics: System Activity, Reporting: Traffic, System: Gateways, and optionally System: Firmware. Gateway and firmware permissions may also allow changes; these are not strictly read-only. Remove the firmware block if you do not need it. Review privileges for your OPNsense version.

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

Replace all `https://192.168.1.1` URLs with the firewall's trusted HTTPS hostname. Keep `verify_ssl: true`. Check the configuration before restarting HA. The package targets OPNsense 25.7 or newer. Traffic appears after two samples or after history is retrieved. Latency/loss requires gateway monitoring enabled. Power controls are intentionally unsupported in REST mode.

## Options

| Option | Default | Description |
|---|---|---|
| `title` | Firewall name | Card heading |
| `icon` | `mdi:wall-fire` | Heading icon |
| `icon_color` | Theme accent | CSS color |
| `device` | First discovered | Firewall to display; explicit selection required for power controls |
| `prefix` | `opnsense` | REST sensor prefix |
| `interfaces` | All | Interface filter |
| `show_info` | `true` | Information |
| `show_resources` | `true` | Resource usage |
| `show_gateways` | `true` | Gateways |
| `show_interfaces` | `true` | Interface rates |
| `show_actions` | `false` | Optional integration power controls |
| `language` | `en` | en, fr, it, or auto |
| `theme` | `v2` | Midnight blue; auto or ha also supported |

Regional language tags are supported; unknown languages fall back to English. Entity names are preserved.

## Development

Plain JavaScript, HTML and CSS. The `TEXT` object contains translations; keep keys and interpolation placeholders consistent across languages. Run with Node.js 20+:

```sh
node --check opnsense-card.js
node --test
```

## Attribution and license

Original project: [Marlboro62/opnsense-card](https://github.com/Marlboro62/opnsense-card). Original design, screenshots, and source credited to Marlboro62. Report fork-specific issues here, not upstream. See [LICENSE](LICENSE) for AGPL-3.0 terms and retain the corresponding source and notices when distributing modifications.

## Backend security notes (hass-opnsense v1.4.2)

The integration defaults to TLS verification enabled. It uses the local polling client aiopnsense 1.6.3. The upstream [granular permissions guide](https://github.com/travisghansen/hass-opnsense/blob/v1.4.2/docs/granular_permissions.md) requires System: Firmware even for base setup; that ACL can authorize firmware-changing operations. Do not describe it as a strictly read-only account. For monitoring only, prefer the bundled REST package with optional firmware access removed if the remaining ACLs are acceptable. Never grant Diagnostics: Reboot System or Diagnostics: Halt system for monitoring. Actual privileges must be verified on your firewall. This is not a complete audit of the upstream integration or its dependencies.
