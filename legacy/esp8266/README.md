# Legacy firmware: ESP8266 (Wemos D1 mini)

These are the original ESPHome configs of the first build — Wemos D1 mini +
RobotDyn AC dimmer + ACS712 — moved here unchanged.

| File | Web-UI hints |
|------|--------------|
| `pump_controller.yaml` | English |
| `pump_controller_uk.yaml` | Ukrainian |

Pins: dimmer gate GPIO4 (D2), zero-cross GPIO5 (D1), LED GPIO2 (on-board,
active LOW), ACS712 on A0. Current is computed by a lambda with `analogRead(A0)`
against an idle baseline (`g_adc_idle`); dimmer method `leading_pulse`.

Use them only for the old ESP8266 build. New builds
(variants M and F) use `pump_controller_m*.yaml` / `pump_controller_f*.yaml` in
the repository root and the shared core in `firmware/`.

ESPHome version: these files read the operating mode as `id(pump_mode).state`,
which current ESPHome no longer has (2026.12.2 fails with "has no member named
'state'"). Build them with the older ESPHome release used for the first build,
or change the three occurrences to `id(pump_mode).current_option()` as the
ESP32-C3 core does.

Secrets are inline placeholders (`YOUR_WIFI_SSID` …) — replace them before
building, as described in the main README.

---

## Українською

Початкові конфігурації ESPHome першої збірки (Wemos D1 mini + димер RobotDyn +
ACS712), перенесені сюди без змін. Потрібні лише для старої збірки на ESP8266. Нові збірки (варіанти M і F) —
`pump_controller_m*.yaml` / `pump_controller_f*.yaml` у корені репозиторію.
Зверніть увагу: з ESPHome 2026.12.2 ці файли не збираються (`id(pump_mode).state`
прибрано з API) — потрібна старіша версія ESPHome або заміна на
`id(pump_mode).current_option()`, як у ядрі ESP32-C3.
