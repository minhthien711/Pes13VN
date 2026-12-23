# ⚽ PES13-VN | Nintendo Switch

<p align="center">
  <img src="https://raw.githubusercontent.com/minhthien711/Pes13VN/main/background.png" alt="PES13-VN Background" width="100%">
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/minhthien711/Pes13VN/main/Pes1.jpg" alt="PES13-VN Background" width="100%">
</p>
**PES 2013 — Vietnamese Edition / 2025–2026 Season**

PES13-VN is an unofficial Vietnamese customization and packaging project based on [Erikssen04/pes13-nx](https://github.com/Erikssen04/pes13-nx). The upstream project brings the Xbox 360 version of Pro Evolution Soccer 2013 to Nintendo Switch through ahead-of-time recompilation and a native Switch runtime.

- **Port & Packaging:** Minh Thien ([Facebook](https://www.facebook.com/minhthien0711/) · [LinkedIn](https://www.linkedin.com/in/minhthien0711))
- **Upstream Nintendo Switch Port:** [Erikssen04/pes13-nx](https://github.com/Erikssen04/pes13-nx)
- **Platform:** Nintendo Switch / Nintendo Switch Lite with Atmosphère custom firmware
- **Installation Path:** `sdmc:/switch/Pes13-VN/`

---
## 🎮 Features

- **60 FPS in-match at stock clocks:** Dynamic 3D resolution from 720p to 1080p with native 1080p HUD in Docked Mode, fixed native 720p in Handheld Mode, and SMAA 1× anti-aliasing.
- **Native 30/60 FPS pacing:** Smooth 60 FPS gameplay and 30 FPS replays, set pieces, and cutscenes with even 2-refresh cadence.
- **Full platform support:** Stereo audio and commentary, full video playback, game saves, Nintendo Switch software keyboard, and support for 1–4 local controllers.
- **Multi-region & DLC:** Supports both **EU** and **USA** base copies, importing commentary and text from other regions, and **Data Packs 1–6**.
- **In-game menu (Minus + R3):** Live settings, **Show FPS** counter, and controller layout.

Choose one of the following mirrors for the `switch.zip` installation package.

| Mirror | Download |
| --- | --- |
| Link 1 — Google Drive | [Download switch.zip](https://drive.google.com/file/d/1ojqjWvrpz9fLBUzazPge2TOTBmszMHDl/view?usp=sharing) |
| Link 2 — MediaFire | [Download switch.zip](https://www.mediafire.com/file/0lvek674votz1z4/switch.zip/file) |

> **Distribution notice:** These are maintainer-supplied links. Their contents have not been independently verified. Only publish or use archives that you are authorized to distribute. The upstream project requires a legally obtained copy of PES 2013 for Xbox 360 (EU or USA) and explicitly states not to distribute pre-built NRO binaries. Prepare your own NRO and game data with the upstream builder where required. Do not redistribute copyrighted game data, music, commentary, or patch assets without permission.

## 📋 Requirements

- A Nintendo Switch running Atmosphère custom firmware.
- A microSD card with sufficient free space.
- Your own legally obtained copy of Pro Evolution Soccer 2013 for Xbox 360 (EU or USA).
- HBMenu in Title Override mode, or [Sphaira](https://github.com/NaGaa95/sphaira) to create a HOME Menu Forwarder (optional).

## 🛠️ Installation

1. Download the authorized `switch.zip` package from one of the mirrors above.
2. Extract the ZIP archive on your computer.
3. Copy the extracted **`switch`** folder to the **root of your Nintendo Switch microSD card**.
4. If necessary, merge it with the existing `switch` folder. Do not create a nested `switch/switch/` directory.
5. Prepare the NRO and extracted game files from your legally obtained copy of PES 2013, following the [upstream build instructions](https://github.com/Erikssen04/pes13-nx#building), if they are not already available in your own local installation.
6. Safely eject the microSD card, insert it into your Nintendo Switch, and boot Atmosphère.

Your directory structure should look like this:

```text
sdmc:/
└── switch/
    └── Pes13-VN/
        ├── pes13-nx.nro
        ├── pes2013.toml
        ├── game_root/
        ├── dlc/             # optional Data Packs 1–6
        └── logs/            # startup and crash logs
```

The game executable and `game_root/` must remain next to each other. Keep the installation path free of spaces for Forwarder compatibility.

## 🎮 How to Play

### Method 1 — Launch from HBMenu (recommended for the first launch)

1. Return to the Nintendo Switch HOME Menu.
2. Press and hold the physical **R** button while launching an installed game.
3. Keep holding **R** until HBMenu opens in **Title Override mode**.
4. Select **PES13-VN** (or browse to `switch/Pes13-VN/pes13-nx.nro`).
5. Press **A** to start the game.

> **Important:** Do not launch PES13-VN through the Album in Applet Mode. The game requires the larger application memory allocation provided by Title Override or a properly configured Forwarder.

### Method 2 — Create a HOME Menu Forwarder (optional)

A Forwarder lets you start PES13-VN directly from an icon on the Nintendo Switch HOME Menu, without opening HBMenu each time.

1. Install or update [Sphaira](https://github.com/NaGaa95/sphaira/releases).
2. Open Sphaira through Title Override mode.
3. In the Homebrew menu, select `pes13-nx.nro`, then open its options menu and select **Install Forwarder**.
4. If the installation option is unavailable, check Sphaira's installation settings.
5. Set the Forwarder options as follows (labels may vary by Sphaira version):

   | Setting | Recommended Value |
   | --- | --- |
   | Display Name | PES13-VN by Minh Thien |
   | NRO Path | `sdmc:/switch/Pes13-VN/pes13-nx.nro` |
   | CPU Cores | 4 |
   | Address Space | 39-bit (64-bit) |
   | Icon | Use the NRO icon or an authorized custom icon |

6. Confirm the installation.
7. Return to the HOME Menu and launch the newly installed **PES13-VN** icon.

If you rename or move the game folder, recreate the Forwarder with the new NRO path. A Forwarder is a shortcut; it does not contain the full game.

## 📺 Video Tutorial

[Watch the installation and setup tutorial on YouTube](https://www.youtube.com/watch?v=4nlRkWoq4DI)

## 🔧 Troubleshooting

| Problem | Recommended Action |
| --- | --- |
| Game does not launch from Album | Use HBMenu in Title Override mode. |
| Game launches in HBMenu but not from the HOME Menu | Check the Forwarder path, CPU core count, address space, and Sphaira version. Recreate the Forwarder if required. |
| Forwarder points to an old location | Use the exact `sdmc:/switch/Pes13-VN/pes13-nx.nro` path and recreate the shortcut. |
| Black screen or crash after startup | Test in Title Override mode first; check your game data and the logs in `logs/`. |
| Settings need to be restored | Back up `pes2013.toml` before resetting configuration. Do not delete game data or saves. |

When reporting an issue, include the Switch model, firmware and Atmosphère versions, launch method, and relevant log files. Do not attach proprietary game files.

---

## ❤️ Support & Donate

If you enjoy PES13-VN and appreciate my work, please consider supporting this project with a voluntary donation.

Your support motivates me to continue improving the project, developing new features, and creating future updates for the Nintendo Switch community.

<p align="center">
  <img src="https://raw.githubusercontent.com/minhthien711/Pes13VN/main/Donate.jpg" alt="Donate to Minh Thien" width="350">
</p>

<p align="center">
  <b>Thank you for your support! ❤️</b>
</p>

You can also support this project by giving the repository a ⭐ Star and sharing it with the PES community.

---

## 👨‍💻 References & Credits

- **[Erikssen04/pes13-nx](https://github.com/Erikssen04/pes13-nx):** the original Nintendo Switch port, PES 2013 integration, runtime improvements, and local builder.
- **ChanseyIsTheBest:** Switch rendering backend, optimization work, and supporting tools.
- **xamphy:** PES13Recomp and research into the PES 2013 Xbox 360 engine.
- **ReXGlue, reNut, XenosRecomp, plume, and devkitPro:** upstream runtime, recompilation, graphics, and Switch toolchain components. See the upstream project for complete attribution.
- **[Sphaira](https://github.com/NaGaa95/sphaira):** optional HOME Menu Forwarder creation.
- **Minh Thien:** Vietnamese customization, packaging, and installation documentation.

## 🌐 Contact

- **Facebook:** [Minh Thien](https://www.facebook.com/minhthien0711/)
- **LinkedIn:** [Minh Thien](https://www.linkedin.com/in/minhthien0711)
- **GitHub:** [minhthien711](https://github.com/minhthien711)

## ⚖️ Legal & License

PES13-VN is an unofficial fan project and is not affiliated with or endorsed by KONAMI or Nintendo. All third-party game assets, trademarks, graphics, and music remain the property of their respective rights holders.

The source code of the upstream pes13-nx project is licensed under the [GNU General Public License v3.0](https://github.com/Erikssen04/pes13-nx/blob/main/LICENSE). Retain applicable notices and comply with all upstream and third-party license requirements when publishing modifications. Use your own legal game copy and follow the upstream distribution restrictions.

---

<p align="center">
  <b>⚽ PES13-VN | Nintendo Switch</b>
</p>

<p align="center">
  Made with ❤️ by Minh Thien
</p>
