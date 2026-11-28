# t2can-no-reboot

Based on upstream [t2can-universal-unlock](https://github.com/06066060606060/t2can-universal-unlock) v3.30.3 (commit `7463e08`), with **only the "0x331 replay" no-reboot fix added**. No other features (no lighting, no automatic shifting, no CAN pin remapping).

> ⚠️ This is research / educational firmware only. It interacts with a Tesla vehicle CAN bus and sends signals directly to vehicle controllers. **Do not use it on public roads or in any situation where unsafe behavior could put people or property at risk.** Testing, wiring, configuration and compliance are your own responsibility.

## What it fixes

Upstream uses a pass-through rewrite: the car sends a `0x331` frame, we modify one frame. But the MCU reads the DAS configuration only once at startup and latches it — if no modified `0x331` is on the bus at that moment, it latches a blocked state and needs a manual MCU reboot. That is why every power-on / sleep-wake cycle needed a poke.

This build adds a standalone module `tlssc_replay.h`: it caches the last successfully patched `0x331` payload, then during a 60-second window after power-on actively replays it at 10 Hz **without waiting for the car to send first**. As soon as the car starts sending `0x331` itself, replay stops and stock follow mode resumes. The window re-arms after sleep-wake.

Technical details, safety design and diagnostics are in [NO_REBOOT.md](NO_REBOOT.md).

## Downloads

Four binaries on [Releases](https://github.com/baicyber/t2can-no-reboot/releases/tag/v3.30.3-no-reboot):

| File | Use |
|---|---|
| `T2CAN-no-reboot-v3.30.3-en-ota.bin` | English UI, web OTA upgrade |
| `T2CAN-no-reboot-v3.30.3-zh-ota.bin` | Chinese UI, web OTA upgrade |
| `T2CAN-no-reboot-v3.30.3-en-full.bin` | English UI, full flash (16 MB) |
| `T2CAN-no-reboot-v3.30.3-zh-full.bin` | Chinese UI, full flash (16 MB) |

Use the OTA build for everyday upgrades, the full build for first flashing or recovery. SHA-256 digests are in [dist/manifest.json](dist/manifest.json).

## Quick start

- Hardware: LilyGO / T-2CAN (CAN A = MCP2515 / Body, CAN B = TWAI / Chassis, 16 MB Flash)
- After power-on join Wi-Fi: `SSID T2CAN-****`, password `12345678`
- Open `http://192.168.4.1` in a browser for the dashboard
- If not needed for your wiring, remove the two `120 Ω` termination resistors to avoid CAN signal errors

## Build

Requires Arduino CLI + esp32 core 3.3.12 + `autowp/arduino-mcp2515`:

```powershell
powershell -File Compile-T2CAN-Variants.ps1 -ArduinoCli <arduino-cli.exe> -Python <python.exe>
```

It produces one OTA + one full build each for English and Chinese, into `Final-Build/`.

## Support

If this project helps you, you can buy me a coffee to keep it going.

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_alipay.jpg" width="220" alt="Alipay QR"><br><sub><b>Alipay</b></sub></td>
    <td align="center"><img src="docs/sponsor/wechat_reward_qr.jpg" width="220" alt="WeChat Reward QR"><br><sub><b>WeChat Reward</b></sub></td>
  </tr>
</table>

## 📮 Contact

Bug reports and more projects:

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_douyin.jpg" width="220" alt="Douyin QR"><br><sub><b>Douyin · @耶基大学懂事长</b><br>ID <code>yejiuni</code></sub></td>
  </tr>
</table>

## Credits & license

Based on upstream [t2can-universal-unlock](https://github.com/06066060606060/t2can-universal-unlock), keeping its LICENSE and disclaimer. This repository only adds the no-reboot fix above, for research / educational use.

---

[中文](README.md) · [Français](README.fr.md)
