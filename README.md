# LiveBuilds for League of Legends

## Real-Time ARAM Mayhem, Classic ARAM & Summoner's Rift Build Overlay

Official Windows distribution and public changelog repository for **LiveBuilds** — a transparent, fact-based adaptive item and augment companion for League of Legends.

- **Official Website & Overview:** [https://livebuilds.lol](https://livebuilds.lol)
- **Download Latest Windows Installer (v1.0.9-beta):** [LiveBuilds_Setup.exe (Latest Release)](https://github.com/RudolfBlodstrupmoen/livebuilds-releases/releases/latest)
- **Full Patch Notes:** [CHANGELOG.md](./CHANGELOG.md) · [livebuilds.lol/patch-notes/](https://livebuilds.lol/patch-notes/)

> **Note:** This repository hosts official Windows installer releases, SHA-256 checksums, and public patch notes only. It contains no source code.

---

## Key Capabilities

- **Near-Instant Adaptive Shop Recommendations:** Smart alive and death pre-warming prepares your next item path in the background when holding high gold or respawning, with built-in mid-flight race protection that strips items and boots you already purchased.
- **Real-Time Augment Card Math:** Evaluates offered ARAM Mayhem augments independently using live stats, curved Riot stat-growth scaling, owned items, and champion kit synergies.
- **Custom Off-Meta Build Directives:** Lock a build direction and steer both item recommendations and Augment cards together — including full converter augment support for picks like ADAPt and escAPADe.
- **Dedicated Game Mode Rules:** Summoner's Rift (Map 11), Classic ARAM, and ARAM Mayhem run separate map legality and coaching logic, backed by an automated Riot patch `16.24.1` item and champion database.
- **18-Language Support:** Built-in searchable language switcher across the desktop app and website.

---

## System Requirements

- Windows 10 or Windows 11 (64-bit)
- League of Legends desktop client

---

## Verify Your Installer (SHA-256)

After downloading `LiveBuilds_Setup.exe`, you can verify its integrity against the official checksum attached to each release (`LiveBuilds_Setup.exe.sha256`).

**Command Prompt:**
```cmd
certutil -hashfile LiveBuilds_Setup.exe SHA256
```

**PowerShell:**
```powershell
Get-FileHash .\LiveBuilds_Setup.exe -Algorithm SHA256
```

**Latest Release (`v1.0.9-beta`) SHA-256:**
```text
69c0dbf348d0c7375b9fc14f199c5dccc7da589e9b89e7e75efdcaead170ab30
```

---

## Links

- Official Website: [https://livebuilds.lol](https://livebuilds.lol)
- Download Portal: [https://livebuilds.lol/download/](https://livebuilds.lol/download/)
- Patch Notes: [https://livebuilds.lol/patch-notes/](https://livebuilds.lol/patch-notes/)
- Support: [support@livebuilds.lol](mailto:support@livebuilds.lol)

---

LiveBuilds isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.
