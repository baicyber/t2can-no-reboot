# t2can-no-reboot

Basé sur [t2can-universal-unlock](https://github.com/06066060606060/t2can-universal-unlock) v3.30.3 (commit `7463e08`), avec **uniquement le correctif « 0x331 replay » (sans redémarrage) ajouté**. Aucune autre fonctionnalité (pas d'éclairage, pas de changement de rapport automatique, pas de remappage des broches CAN).

> ⚠️ Ce projet est un firmware de recherche / éducation uniquement. Il interagit avec le bus CAN d'un véhicule Tesla et envoie des signaux directement aux contrôleurs. **Ne l'utilisez pas sur la voie publique ni dans toute situation où un comportement dangereux pourrait mettre des personnes ou des biens en risque.** Les tests, le câblage, la configuration et la conformité relèvent de votre responsabilité.

## Ce que ça corrige

En amont, le principe est une réécriture « le véhicule envoie une trame `0x331`, nous modifions une trame ». Mais le MCU ne lit la configuration DAS qu'une seule fois au démarrage et la verrouille — si aucune trame `0x331` modifiée n'est présente sur le bus à ce moment, il verrouille un état bloqué et exige un redémarrage manuel du MCU. C'est pourquoi chaque cycle d'allumage / de réveil nécessitait une intervention.

Cette version ajoute un module indépendant `tlssc_replay.h` : il met en cache la dernière charge `0x331` patchée avec succès, puis pendant une fenêtre de 60 secondes après l'allumage, il la réémet activement à 10 Hz **sans attendre que le véhicule envoie en premier**. Dès que le véhicule commence à envoyer ses propres trames `0x331`, la réémission s'arrête et le mode suivi d'origine reprend. La fenêtre se réarme après le réveil.

Les détails techniques, la conception de sécurité et les diagnostics sont dans [NO_REBOOT.md](NO_REBOOT.md).

## Téléchargements

Quatre binaires sur [Releases](https://github.com/baicyber/t2can-no-reboot/releases/tag/v3.30.3-no-reboot) :

| Fichier | Usage |
|---|---|
| `T2CAN-no-reboot-v3.30.3-en-ota.bin` | Interface anglaise, mise à jour OTA |
| `T2CAN-no-reboot-v3.30.3-zh-ota.bin` | Interface chinoise, mise à jour OTA |
| `T2CAN-no-reboot-v3.30.3-en-full.bin` | Interface anglaise, flash complet (16 Mo) |
| `T2CAN-no-reboot-v3.30.3-zh-full.bin` | Interface chinoise, flash complet (16 Mo) |

Utilisez la version OTA pour les mises à jour courantes, la version full pour le premier flashage ou la récupération. Les empreintes SHA-256 sont dans [dist/manifest.json](dist/manifest.json).

## Démarrage rapide

- Matériel : LilyGO / T-2CAN (CAN A = MCP2515 / Body, CAN B = TWAI / Chassis, Flash 16 Mo)
- Après l'allumage, rejoignez le Wi-Fi : `SSID T2CAN-****`, mot de passe `12345678`
- Ouvrez `http://192.168.4.1` dans un navigateur pour le tableau de bord
- Si votre câblage ne les nécessite pas, retirez les deux résistances de terminaison `120 Ω` pour éviter les erreurs de signal CAN

## Compilation

Nécessite Arduino CLI + esp32 core 3.3.12 + `autowp/arduino-mcp2515` :

```powershell
powershell -File Compile-T2CAN-Variants.ps1 -ArduinoCli <arduino-cli.exe> -Python <python.exe>
```

Le script génère une version OTA et une version full pour l'anglais et le chinois, dans `Final-Build/`.

## Soutenir le projet

Si ce projet vous est utile, vous pouvez m'offrir un café pour m'encourager à continuer.

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_alipay.jpg" width="220" alt="QR Alipay"><br><sub><b>Alipay</b></sub></td>
    <td align="center"><img src="docs/sponsor/wechat_reward_qr.jpg" width="220" alt="QR Récompense WeChat"><br><sub><b>Récompense WeChat</b></sub></td>
  </tr>
</table>

## 📮 Contact

Rapports de bugs et autres projets :

<table>
  <tr>
    <td align="center"><img src="docs/sponsor/web_douyin.jpg" width="220" alt="QR Douyin"><br><sub><b>Douyin · @耶基大学懂事长</b><br>ID <code>yejiuni</code></sub></td>
  </tr>
</table>

## Origine et licence

Basé sur [t2can-universal-unlock](https://github.com/06066060606060/t2can-universal-unlock), en conservant sa LICENSE et sa clause de non-responsabilité. Ce repository n'ajoute que le correctif sans redémarrage ci-dessus, à des fins de recherche / éducation.

---

[中文](README.md) · [English](README.en.md)
