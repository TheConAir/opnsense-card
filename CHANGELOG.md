# Changelog

English release history for OPNsense Monitor. Upstream entries summarize the original release notes and commit history; the original Git history remains unchanged.

## 0.4.2 - External DHCP and gateway data

- Allow an explicit external lease-count sensor in the visual editor or YAML.
- Treat unavailable external DHCP readings as unavailable instead of displaying a false zero.
- Clarify that missing gateway metrics do not prove monitoring is disabled.

## 0.4.1 - Interface status accuracy

- Distinguish disabled, disconnected, down, unknown, and unavailable interfaces.
- Keep intentionally inactive ports neutral rather than marking them as faults.
- Label the DHCP count as firewall leases to avoid confusion with external DHCP servers.
- Cover the interface state distinctions in regression tests.

## 0.4.0 - TheConAir fork

- English default and fallback, documentation, demo, issue templates and CI labels.
- Distinct card name and type: `custom:opnsense-monitor`.
- TLS verification enabled in the bundled REST package; REST power controls removed.
- Integration power controls off by default, explicit device targeting, validation of live targets and a bounded two-click confirmation.
- Conservative gateway health reporting, CSS color validation, prototype-safe maps and improved render invalidation.
- Pinned GitHub Action references, restricted workflow permissions and gated release publication.
- Regression tests for language defaults, wrong targets, missing services, confirmation expiry, reserved map keys and hostile display values.
- Documented backend API privileges and the limitations of the targeted security review.

## Upstream releases

### [0.3.1](https://github.com/Marlboro62/opnsense-card/releases/tag/v0.3.1)
- Corrected language emission in demo YAML, improved compatibility with older browsers, clarified test error messages, and updated README examples and localization documentation.

### [0.3.0](https://github.com/Marlboro62/opnsense-card/releases/tag/v0.3.0)
- Added French, English and Italian translations for the card and editor, documented language selection, and preserved temperature warning thresholds across display units.
- Contributor: Davide Vito Grammatica.

### [0.2.1](https://github.com/Marlboro62/opnsense-card/releases/tag/v0.2.1)
- Escaped offline gateway names and enabled complete HACS validation.

### [0.2.0](https://github.com/Marlboro62/opnsense-card/releases/tag/v0.2.0)
- Published the stable Home Assistant theme-color option; accent colors follow the HA theme when configured.

### [0.2.0-beta.1](https://github.com/Marlboro62/opnsense-card/releases/tag/v0.2.0-beta.1)
- Prerelease preceding the stable theme update.

### [0.1.1](https://github.com/Marlboro62/opnsense-card/releases/tag/v0.1.1)
- Updated screenshot URLs for marketplace rendering.

### [0.1.0](https://github.com/Marlboro62/opnsense-card/releases/tag/v0.1.0)
- Initial stable release.

### [0.1.0-beta.1](https://github.com/Marlboro62/opnsense-card/releases/tag/v0.1.0-beta.1)
- First standalone OPNsense dashboard, supporting the HACS integration and a REST package, gateway and interface monitoring, system resources, firmware information and confirmed power actions.
- Included a demo, README, HACS checks and automated releases.

### Licensing
- Upstream changed to AGPL-3.0 on December 12, 2026; earlier published versions remain under MIT according to upstream documentation. This fork retains AGPL-3.0.

[Original upstream releases](https://github.com/Marlboro62/opnsense-card/releases) | [Original commit history](https://github.com/Marlboro62/opnsense-card/commits/main/)
