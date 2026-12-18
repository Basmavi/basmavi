# Basmavi

Personal profile, hardware inventory, and software project archive of **İsmail** (`Basmavi`).

---

## 1. Identity & Lifestyle

- **Name:** İsmail
- **Location:** Yalova, Türkiye (1st floor apartment, rented)
- **Marital Status:** Single
- **Occupation (Profile Record):** Public sector, works within AFAD
- **Occupation (Memory Record):** 2nd Technology Teacher at ŞMİAİHO and ŞMİAAİHL (Çiftlikköy); students use school NFC (Mifare Classic 1K) cards
  - *Note:* Two separate occupation records exist.
- **Football:** Beşiktaş J.K. supporter
- **Gaming:** Only chess as a digital game (1300 Elo, tactical puzzles)
- **Reading Habit:** None
- **Search Engines:** Vuhuv and Google

---

## 2. Family & Circle

- **Father:** Works at AFAD, uses a black Samsung Galaxy A56 5G (256GB/8GB)
- **Mother:** Samsung Galaxy A26 5G (256GB/8GB)
- **Sibling:** Realme 12 Lite
- **Cousin:** Software developer; custom-built desktop PC with RTX 3080 and PS4 Pro
- **Aunt:** Redmi Note 13 Pro
- **Uncle-in-law (Aunt's Husband):** Transferred his Laser Blue POCO X4 Pro 5G (256GB/8GB) to İsmail (now İsmail's main phone); currently uses a Redmi Note 15 Pro 4G
- **Friend:** Owns a Samsung Galaxy Tab E (SM-T560) (belongs to friend, not İsmail)
- **Fenetkin Creator:** A close science teacher acquaintance whom İsmail helps

---

## 3. Hardware & Devices

### Desktop PC (Living Room)
- **Motherboard:** ASUS P5PL2-E (BIOS 1002 Beta)
- **CPU:** Intel Pentium D 3.1 GHz (7.5% overclocked)
- **RAM:** 1.5 GB DDR2 533 MHz
- **GPU:** Palit GeForce 7100 GS 128 MB (no display output for 6 months, planning to replace)
- **Storage:** 128 GB Samsung SSD
- **PSU:** 250W
- **OS:** Pardus 25.2 XFCE (with Btrfs zstd and ZRAM optimizations)
- **Maintenance:** Removed and cleaned the cooler, reapplied thermal paste; the PC is working
- **Previous OS:** Windows XP
- **Upgrade Plan:** E6700 CPU, 2x2 GB DDR2 667 MHz RAM (board officially supports max 2 GB, BIOS 1002 Beta sees 4 GB), light overclock, and either HD 7750 or GTX 750 Ti as GPU

### Laptops
- **GPS Laptop:** Laptop with Windows 11 26H2 and GPS support
- **Samsung ATIV Book 9 Lite (NP915S3G):** AMD A6-1450 APU, Radeon HD 8250, UEFI/Legacy boot, Pardus 25.2 XFCE; storage is mSATA (not M.2); primary test machine for ADAYIŞ OS

### Phones & Tablets
- **Xiaomi Redmi Note 10S:** White, 128GB/8GB, Indonesia variant (with NFC), unlocked bootloader, no root
  - AnTuTu v11 score: 560,800 (unrooted, 13% battery, while on MIUI 14.0.5)
  - Current record: MIUI 14.0.11 Global installed
  - Former main phone; plans to root it and use it as a modem-connected server
  - Previously lost IMEI and had it restored, causing two device entries on the Google account
  - *Older preference note:* Android 14 HyperOS 1 port ROM from Redmi Note 12S with custom Magisk scripts
- **POCO X4 Pro 5G:** New main phone; configured with Turnip v26.0.0 R7 (KIMCHI) Vulkan GPU driver package
- **Samsung Galaxy J7 (2016) SM-J710FQ:** Running NevaOS Pure v10 custom ROM
- **iPad Air 2:** 64 GB, iPadOS 15.8.8 (not jailbroken), UTM installed

### Accessories & Tools
- Frisby FGP-230U gamepad (reinforced with electrical tape, screws replaced)
- Redmi Buds 6 Lite
- Mr. DIY Type-C hub
- DT-830B multimeter
- Decathlon hand grippers
- Screenless Dekko DK-9913 emergency radio
- AFAD CBRN metal pens
- Ecovacs Deebot T30 Pro Omni robot vacuum
- Arduino and ESP32 prototyping kits
- micro:bit V2 (on Keyestudio expansion board), 2xAAA battery holder, mini breadboard, blue/red/green/yellow LEDs, water sensor, potentiometer, colored jumper wires
- *Note:* Loves Windows 7, though currently has no active connection to it

---

## 4. Basmavi Family (Software Projects)

- **GitHub Username:** `Basmavi`
- **Known Repositories:**
  - `hega-launcher` (`github.com/Basmavi/hega-launcher`)
  - `oyun-gezegeni` (`github.com/Basmavi/oyun-gezegeni`)
  - Legacy `hegaisland` repository (reused for FenEtkin APK)

### Hega Ecosystem
- **Hega Launcher:** Open-source Android launcher; developed and uploaded via the GitHub web interface without Termux
- **Expansion Plan:** Hega Music, Photos, Video, Browser, Services, OS
- **Hega Island:** Android APK version of Apple Dynamic Island; always-running standalone APK built via GitHub Actions; customizable size, charging animation, notifications, music controls
- **Hega Assistant & ADAYIŞ Store:** Planned as real, standalone applications for ADAYIŞ OS

### ADAYIŞ & NGCSLS
- **ADAYIŞ:** Brand concept for custom lightweight Linux distribution and software projects
- **NGCSLS:** Next Generation Core Systems Laboratory Services

### ADAYIŞ OS
- **Base:** Debian; custom-built ISO targeting Pentium D / 1.5 GB RAM PCs (512 MB minimum RAM)
- **Desktop Environment:** LXQt on ISO (XFCE, GNOME, KDE, LXDE, Openbox installable later via internet, each acting like a separate account)
- **Recommended Filesystem/Memory:** Btrfs `zstd:2` and `zram zstd 1` (tabbed selection during install)
- **Theme:** macOS-like UI, Liquid Glass style 35% transparency, "A" logo, ADAYIŞ OS wallpaper, red window bar, 5 red dots boot animation
- **GRUB:** Language selection first (Turkish and English), then Live and Install options, styled similar to Pardus
- **Installer:** ADAYIŞ-themed Calamares installer (reported crash issue during disk formatting)
- **Included Tools:** Wine preinstalled (default opener for `.exe`), built-in Heimdall, `adb`/`fastboot`, USB OS creator and formatter, Linux driver files on ISO
- **Localization:** ~100 languages (including Kurdish); everything added will also be in ADAYIŞ Store
- **Shortcuts:** Touchscreen `Ctrl+Alt+Shift+D`, Touchpad `Ctrl+Alt+Shift+T`, standard Windows shortcuts
- **ADAYIŞ Settings App:** 10 categories, 20 settings per category
- **Game Station:** Firefox-based, includes 5 HTML games (`aramizda`, `crownclash`, `Forza Mini`, `sapurtnite`, `voxelcraft`), custom game addition, custom logo
- **Build & Distribution:** Successfully built via GitHub Actions (36 min, 8.12 GB artifact); uploaded to `archive.org/details/adayis-os`; plans for zstd level 5 compression and reducing app count from 105 to ~60
- **ADAYIŞ Upgrader (ISO-based update):** Requires Debian terminal and Termux setup first; launch command: `bili bili hapşur`

### ADAYIŞ AI
- Two 1.5B parameter models: standard and coder editions
- Android APK built with GitHub Actions; simple APK capable of running GGUF models and being set as the default voice assistant
- **Hega AI:** Simple Q&A assistant concept similar to early Siri

### ADAYIŞ Benchmark
- Single `.html` browser benchmark based on `adayis-benchmark-2.html` (~55 KB)
- Goals: 50+ tests, at least 100 KB, keep all old tests, accurate display testing
- Device type selector on home screen (phone, tablet, TV, console, PC, smartwatch)
- POCO X4 Pro 5G must not be labeled as a "flagship"

### Games & Web Projects
- **Oyun Gezegeni:** `sites.google.com/view/oyun-gezegeni` | Repo: `Basmavi/oyun-gezegeni` (`aramizda.html`, `crownclash.html`, `index.html`, `sapurtnite.html`, `voxelcraft.html`); hosted on Render.com free Node web service (`server.js` and `package.json`); next feature: user accounts (sign up / login)
- **Among Us-like Offline Game:** 15 players, AI, chat, color/character customization, imposter/crewmate, LAN; v2: 10 maps, full main menu, online support, `.html` output
- **Arena Savaşçıları 3D:** Single-file Brawl Stars-style 3D game, 40 characters, multiple modes
- **Kup Dunyasi (`kup-dunyasi.html`):** Single-file WebGL Minecraft-like game, over 100 KB, feature-rich
- **Forza Racer (`forza.html`):** Cars and motorcycles, online & offline, races and missions, `server.js` `/forza` route
- **Forza for Legacy:** Based on Forza Mini, loads vehicles from `fbxler` folder via FBXLoader, power tuning via `liste.js`, server option, delivered as `.zip`
- **Dual Game Pack:** Single `.html` (~150 KB), 2-player, 10 mini-games
- **Others:** Mobile controller-friendly 3D simulations using HTML5/Canvas/Three.js and Web Gamepad API; earlier GTA project (FBX vehicle imports)

### Science (fenetkin)
- 5th-grade Science unit exam pages for `fenetkin.com.tr`: 30 questions, dynamic shuffling, score tracking, F.E.S. mode; Units 1 and 2 done, Unit 3 requested
- **FenEtkin APK (Online):** GeckoView-based app opening `fenetkin.com.tr` (no WebView), Android 5.1+ or 7+, zip + GitHub Actions; first build returned `"does not contain a Gradle build"` error
- **FenEtkin Offline:** Package name `offline.fenetkin.app`, magnifying glass with atom logo; site scraped with HTTrack (~164 MB without PDFs, ~350 MB with PDFs); full offline edition with PDFs chosen (APK 450-700 MB), 32-bit and 64-bit; YouTube videos redirect to YouTube app or browser; background update support requested

### VatsaBun
- Custom WhatsApp-like messaging app
- Security & Cryptography: SHA-512, AES-256, P-384, and G5B Max
- Fast and open-source
- Cloud storage/services via `render.com`, `neon.com`, and `brevo.com`

### Other Project Ideas
- Portable "code gun" APK for micro:bit V2 (block-only mechanism); exploring topics outside Hega and AFAD
- Android AVF Linux terminal environments, Debian/Pardus ARM64 rootfs
- Local Qwen 3.5 model quantizations with Ollama / LM Studio

### Redmi Note 10+ (Custom Series)
- Unofficial custom concept based on Redmi Note 10S (`rosemary`)
- HyperOS 2 (Hyperors 2), Android 15; Helio G95 Ultra 2.1 GHz CPU, Mali-G76 MC4 Ultra 950 MHz GPU; 12 GB RAM 2200 MHz, 160 GB storage; zram and f2fs zstd
- Concept specs: 3 years Android + 5 years security updates, 5 colors, 67W charging, 4K 30 fps / 1080p 60 fps video, 140° ultrawide, Snapdragon 778G 5G, microSD (up to 2 TB)
- Wallpaper theme: blue-purple fabric and sphere
- Thermal Magisk module `"Thermal throttling v8"` (`thermal_throttling_v8.zip`, id `custom_thermal_mod`): AnTuTu v12 improved from 645k to ~700k; CPU throttling step at 47°C, GPU 860 MHz at 49°C in v8; device name everywhere is `"Xiaomi Redmi Note 10+"`

---

## 5. Working Rules & Preferences

- **Shell scripts and Magisk modules:** No comment lines (`#`) anywhere except the shebang on the first line (to save bytes).
- **Formatting:** No fancy UI boxes, colored icons, or emoji numbering in responses; plain text, clear headings, separate code blocks.
- **Copy-paste blocks:** Every URL or command to be copied must be in its own separate code block (merging them causes issues when copying on mobile).
- **Workflow:** Works from mobile; uploads to GitHub via the web interface, inexperienced with Git CLI and creating folders via Git, and cannot install new programs on the laptop.
- **Security:** Does not download untrusted APKs.
