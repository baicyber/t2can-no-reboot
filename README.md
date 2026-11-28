# t2can-no-reboot

基于上游 [t2can-universal-unlock](https://github.com/06066060606060/t2can-universal-unlock) v3.30.3（commit `7463e08`），**只加入「0x331 补发 / 0x331 replay」这一项免重启功能**，没有加入其他功能（无灯光、无自动换挡、无 CAN 改针脚）。

> ⚠️ 本项目仅用于台架测试、代码审阅与研究/教育用途。固件会直接向车辆控制器发送信号，**请勿在公共道路或任何可能造成人身/财产风险的场合使用**。测试、接线、配置及合规性由使用者自行负责。

## 它解决什么

上游是「车发一帧 `0x331`、我们改一帧」的旁路改写；但车机只在自己启动时读一次 DAS 配置并锁存，若那一刻总线上没有被改过的 `0x331`，就会锁存封禁，必须人工重启车机——这就是每轮上电/休眠唤醒都要捅一次的根因。

本版增加独立模块 `tlssc_replay.h`：缓存上次成功补丁的 `0x331` 载荷，上电后开窗 60 秒、以 10 Hz 主动补发，**不等车先发**；车自己开始发 `0x331` 就立即停手，回到原厂跟随模式。休眠唤醒后会重新开窗补发。

技术细节、安全设计与诊断见 [NO_REBOOT.md](NO_REBOOT.md)。

## 下载

成品在 [Releases](https://github.com/baicyber/t2can-no-reboot/releases/tag/v3.30.3-no-reboot)，共四个：

| 文件 | 用途 |
|---|---|
| `T2CAN-no-reboot-v3.30.3-en-ota.bin` | 英文界面，网页 OTA 升级 |
| `T2CAN-no-reboot-v3.30.3-zh-ota.bin` | 中文界面，网页 OTA 升级 |
| `T2CAN-no-reboot-v3.30.3-en-full.bin` | 英文界面，完整线刷（16 MB 整片） |
| `T2CAN-no-reboot-v3.30.3-zh-full.bin` | 中文界面，完整线刷（16 MB 整片） |

日常升级用 OTA 包，首次烧录或救砖用 full 包。SHA-256 见 [dist/manifest.json](dist/manifest.json)。

## 快速上手

- 硬件：LilyGO / T-2CAN（CAN A = MCP2515 /Body，CAN B = TWAI /Chassis，16 MB Flash）
- 上电后连接 Wi-Fi：`SSID T2CAN-****`，密码 `12345678`
- 浏览器打开 `http://192.168.4.1` 进入仪表板
- 若接线不需要，请移除板上的两颗 `120 Ω` 终端电阻，否则可能引起 CAN 信号错误

## 编译

需要 Arduino CLI + esp32 core 3.3.12 + `autowp/arduino-mcp2515`：

```powershell
powershell -File Compile-T2CAN-Variants.ps1 -ArduinoCli <arduino-cli.exe> -Python <python.exe>
```

生成英文/中文各一份 OTA + full，输出到 `Final-Build/`。

## 赞助

如果这个项目对你有帮助，可以请我喝杯咖啡，让我有持续更新的动力。

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_alipay.jpg" width="220" alt="支付宝收款码"><br><sub><b>支付宝</b></sub></td>
    <td align="center"><img src="docs/sponsor/wechat_reward_qr.jpg" width="220" alt="微信赞赏码"><br><sub><b>微信赞赏</b></sub></td>
  </tr>
</table>

## 📮 联系

问题反馈、更多项目：

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_douyin.jpg" width="220" alt="抖音二维码"><br><sub><b>抖音 · @耶基大学懂事长</b><br>抖音号 <code>yejiuni</code></sub></td>
  </tr>
</table>

## 来源与授权

基于上游 [t2can-universal-unlock](https://github.com/06066060606060/t2can-universal-unlock)，保留其 LICENSE 与免责声明。本仓库仅加入上述免重启改动，供研究/教育用途。

---

[English](README.en.md) · [Français](README.fr.md)
