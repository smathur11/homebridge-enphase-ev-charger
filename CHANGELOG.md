# Changelog

## 0.6.7

- Fix duplicate custom characteristics when Homebridge restores cached accessories.
- Update the locked WebSocket dependency to address an npm audit finding.

## 0.6.6

- Declare Node.js 26 support.

## 0.6.5

- Update production dependencies to address npm audit findings.
- Keep livestream credentials and raw API responses out of plugin diagnostics.
- Require HTTPS for local Envoy polling, disable redirects and proxies, and support a trusted gateway certificate.

## 0.6.4

- Capture and log the full EV charger `chargeLevelDetails` metadata discovered from Enlighten.
- Validate configured `chargingLevel` against discovered min, max, and granularity where available before sending a start request.
- Add clearer start-control logging showing the requested current and discovered charge-level constraints when Enphase rejects a request.

## 0.6.3

- Use Enlighten's `/entrez-auth-token` endpoint for local Envoy token acquisition, matching the upstream Envoy plugin flow.
- Fix `Empty Username` errors from the incorrect Entrez token endpoint used in `0.6.1` and `0.6.2`.

## 0.6.2

- Pass the auto-discovered gateway serial from the charger summary into Utility Power local Envoy token requests.
- Improve Utility Power HTTP error messages so logs identify whether failures come from Enlighten login, Entrez token fetch, or local Envoy API calls.

## 0.6.1

- Automatically fetch and refresh the local Envoy/IQ Gateway bearer token for Utility Power polling using the existing Enlighten username, password, and gateway serial.
- Retry local Envoy requests once after refreshing the token when the gateway returns `401`.
- Keep manual `envoyToken` support as an optional override/fallback.

## 0.6.0

- Added an optional `Utility Power` Contact Sensor backed by local Envoy/IQ Gateway Ensemble/Enpower data.
- Added local grid-state polling with `/ivp/ensemble/relay`, `/ivp/ensemble/inventory`, and `/ivp/ensemble/status` fallbacks.
- Added debounced utility-state changes so transient relay transitions do not immediately flip HomeKit state.
- Retain the last known utility state when the Envoy is unreachable instead of treating communication failures as outages.
- Added Homebridge config options for enabling the sensor, debounce duration, and utility polling interval.

## 0.5.0

- Migrated the plugin source to TypeScript and added a build step that publishes compiled JavaScript from `dist`.
- Added one quiet retry for transient network failures such as DNS hiccups, timeouts, and connection resets.
- Added one Enlighten web-session refresh and retry when API requests return `401` or `403`.
- Start the livestream automatically when polling discovers the charger is already charging outside Apple Home.
- Track `pluggedIn` as an explicit state field and use it for adaptive polling decisions.
- Updated documentation for TypeScript, adaptive polling, and resilience behavior.

## 0.4.2

- Added adaptive polling to reduce idle Enlighten API traffic.
- Defaults are `300s` while idle, `60s` while plugged in, and `30s` while charging.
- Kept short post-command refresh bursts after Apple Home start/stop commands.
- Added `EV Charger Learnings.md` with reverse-engineering notes for future work.

## 0.4.1

- Added Apple Home screenshot to the README.
- Published the first public GitHub and npm release.
- Clarified that the light sensor reports estimated charging power using lux as a watt proxy.
