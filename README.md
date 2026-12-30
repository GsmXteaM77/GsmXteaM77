<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:00FF41&height=180&section=header&text=GsmXteaM&fontSize=60&fontColor=00FF41&fontAlignY=35&desc=Reverse%20Engineering%20%7C%20Android%20%7C%20Kernel&descAlignY=58&descSize=18" alt="GsmXteaM — Reverse Engineering"/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00FF41&center=true&vCenter=true&width=620&lines=Android+Reverse+Engineering;Kernel+%26+Root+Tooling;APK+Modding+%26+Localization;Malware+Analysis;Low-Level+Systems)](https://github.com/GsmXteaM77)

**`$ whoami` → someone who reads binaries like others read books.**

<p>
  <img src="https://img.shields.io/badge/Reverse_Engineering-00FF41?style=for-the-badge&logo=gnubash&logoColor=black" alt="Reverse Engineering"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android"/>
  <img src="https://img.shields.io/badge/KernelSU-0A0A0A?style=for-the-badge&logo=linux&logoColor=00FF41" alt="KernelSU"/>
  <img src="https://img.shields.io/badge/Termux-000000?style=for-the-badge&logo=gnometerminal&logoColor=00FF41" alt="Termux"/>
</p>

<p>
  <a href="https://github.com/GsmXteaM77?tab=followers"><img src="https://img.shields.io/github/followers/GsmXteaM77?label=Followers&style=for-the-badge&color=00FF41&logo=github&logoColor=black" alt="Followers"/></a>
  <a href="https://github.com/GsmXteaM77?tab=repositories"><img src="https://img.shields.io/github/stars/GsmXteaM77?label=Stars&style=for-the-badge&color=00FF41&logo=github&logoColor=black" alt="Stars"/></a>
  <img src="https://komarev.com/ghpvc/?username=GsmXteaM77&label=Profile%20views&color=00FF41&style=for-the-badge" alt="Profile views"/>
</p>

</div>

---

## 🧠 About

Reverse engineer dari Indonesia. Fokus membedah Android dari dalam: APK, DEX/Smali, kernel, dan root tooling — lalu mengubah hasil bedah jadi alat yang bisa dipakai orang lain, berbahasa Indonesia.

<div align="center">

<img src="assets/terminal.svg" alt="GsmXteaM terminal — struct GsmXteaM" width="880"/>

</div>

- 🔬 Sedang menggarap: KernelSU untuk Samsung, patcher bytecode, dan alat debloat Android
- 🛠️ Membangun: script Python/Termux, modul KernelSU/Magisk/LSPosed, APK berbahasa Indonesia
- 💬 Tanya saya soal: `jadx`, `apktool`, `Frida`, `Ghidra`, `Smali`, `KernelSU`
- ⚡ Fun fact: berjam-jam di disassembler itu hiburan, bukan beban

---

## 🚀 Featured Projects

| Project | Description | Stack |
| :--- | :--- | :--- |
| 👾 **[KernelSU Samsung](https://github.com/GsmXteaM77/KernelSU)** | Port KernelSU terbaru ke fork Samsung, keamanan **RKP / KDP / DEFEX** dipertahankan. Rilis **[samsung-v2.15](https://github.com/GsmXteaM77/KernelSU/releases/tag/samsung-v2.15)**: Manager, `ksud`, `ksuinit`, **9 varian LKM** (android12-5.10 s/d android17-6.18), **Smart Module Banner**. Teruji late-load di SM-X115 lewat DirtyFrag. | `KernelSU` `Samsung` `LKM` |
| 🧹 **[Android-Debloater](https://github.com/GsmXteaM77/Android-Debloater)** | Matikan bloatware bawaan dengan aman dan bisa dikembalikan. **2.311 aplikasi** multi-brand (SAFE / CAUTION / BLOCKED), root + Shizuku dalam satu script Termux, restore lengkap, preset, deteksi brand/ROM/region otomatis. | `Python` `Termux` `Shizuku` |
| 🪽 **[HermesPatch](https://github.com/GsmXteaM77/HermesPatch)** | Patcher Hermes bytecode React Native (`index.android.bundle`) untuk Termux: database 289 keyword, verifikasi re-disassemble setiap patch, file asli tidak pernah ditimpa, laporan JSON + HTML. Rilis final **v4.3**, ID/EN. | `Python` `Hermes` `Bytecode` |
| 🦋 **[FlutterPatch](https://github.com/GsmXteaM77/FlutterPatch)** | Patch boolean Dart AOT Flutter berbasis blutter dengan **11 model deteksi**. **v2.0.0**. | `Python` `Flutter` `Dart AOT` |
| ▶️ **[YouTube-GsmXteaM](https://github.com/GsmXteaM77/YouTube-GsmXteaM)** | Build modul KernelSU/Magisk dan APK non-root YouTube oleh GsmXteaM. | `KernelSU` `Magisk` `APK` |
| 🦉 **[morphshell-30-tema](https://github.com/GsmXteaM77/morphshell-30-tema)** | Tema Termux: **30 banner acak**, **30 motto bahasa Indonesia**, **37 efek animasi** dalam satu `config.fish`. | `Termux` `fish` `Starship` |
| 🔓 **[root-devices](https://github.com/GsmXteaM77/root-devices)** | Kurasi alat root Android berbahasa Indonesia: Magisk, KernelSU, APatch, LSPosed, ZygiskNext, TrickyStore, checklist sebelum root. | `Magisk` `KernelSU` `LSPosed` |

---

## 🛠️ Arsenal

**Reverse engineering** — Ghidra · IDA Pro · jadx · Apktool · Frida · objection · x64dbg · radare2/Cutter
**Android & root** — KernelSU · Magisk · LSPosed · Shizuku · MT Manager · Termux · adb
**Bahasa** — Python · C/C++ · Rust · Shell/fish · Smali · Assembly (ARM64/x86_64)
**Analisis** — Wireshark · mitmproxy · Burp Suite · YARA · Volatility · Linux


---

## 🧰 Reverse Engineering Tools

Klik nama tool untuk menuju halaman resmi / repo-nya. 👇

<details open>
<summary><b>🖥️ PC / Desktop</b> — debugger, disassembler & analisis binary</summary>

| Tool | Kegunaan |
| :--- | :--- |
| **[x64dbg](https://x64dbg.com/)** | Debugger open-source Windows x86/x64 |
| **[Ghidra](https://github.com/NationalSecurityAgency/ghidra)** | Disassembler & decompiler multi-arsitektur |
| **[IDA Pro](https://hex-rays.com/ida-pro/)** | Disassembler/decompiler profesional |
| **[Binary Ninja](https://binary.ninja/)** | Platform analisis binary modern |
| **[Cutter](https://cutter.re/)** | GUI RE berbasis Rizin |
| **[radare2](https://rada.re/)** | Framework RE command-line |
| **[WinDbg](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/)** | Debugger Windows & kernel resmi Microsoft |
| **[ImHex](https://github.com/WerWolv/ImHex)** | Hex editor untuk reverse engineer |
| **[Detect It Easy](https://github.com/horsicq/Detect-It-Easy)** | Identifikasi packer, compiler & format file |
| **[PE-bear](https://github.com/hasherezade/pe-bear)** | Analisis struktur PE |
| **[Wireshark](https://www.wireshark.org/)** | Analisis paket & protokol jaringan |
| **[Burp Suite](https://portswigger.net/burp)** | Proxy & pengujian keamanan web |
| **[mitmproxy](https://mitmproxy.org/)** | Proxy intersepsi HTTPS interaktif |
| **[YARA](https://github.com/VirusTotal/yara)** | Aturan deteksi malware |
| **[Volatility 3](https://github.com/volatilityfoundation/volatility3)** | Forensik memori |

</details>

<details open>
<summary><b>📱 Mobile / Android</b> — bedah APK langsung & dari PC</summary>

| Tool | Kegunaan |
| :--- | :--- |
| **[MT Manager](https://mt2.cn/)** | Editor APK langsung di HP: smali, arsc, tanda tangan |
| **[NP Manager](https://github.com/githubXiaowangzi/NP-Manager)** | Editor APK/DEX/Smali di HP |
| **[Apktool](https://github.com/iBotPeaches/Apktool)** | Decode & rebuild APK, resource dan smali |
| **[JADX](https://github.com/skylot/jadx)** | Decompile DEX ke Java |
| **[APKEditor](https://github.com/REAndroid/APKEditor)** | Gabung split APK & edit APK via CLI |
| **[Frida](https://frida.re/)** | Instrumentasi dinamis & hooking runtime |
| **[objection](https://github.com/sensepost/objection)** | Eksplorasi aplikasi mobile di atas Frida |
| **[Reqable](https://reqable.com/)** | Tangkap & analisis trafik HTTP(S) |
| **[ProxyPin](https://github.com/wanghongenpin/proxypin)** | Proxy tangkap paket open-source |
| **[Termux](https://github.com/termux/termux-app)** | Terminal Linux di Android |
| **[Shizuku](https://github.com/RikkaApps/Shizuku)** | Akses API sistem tanpa root penuh |
| **[adb](https://developer.android.com/tools/adb)** | Android Debug Bridge resmi |

</details>

<details open>
<summary><b>🧩 Module & Root Manager</b> — root, hooking & modul</summary>

| Tool | Kegunaan |
| :--- | :--- |
| **[KernelSU](https://github.com/tiann/KernelSU)** | Root berbasis kernel + Manager · fork Samsung saya di Featured Projects |
| **[Magisk](https://github.com/topjohnwu/Magisk)** | Root systemless + modul |
| **[APatch](https://github.com/bmax121/APatch)** | Root berbasis KernelPatch |
| **[LSPosed](https://github.com/LSPosed/LSPosed)** | Framework modul Xposed di Android modern |
| **[ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext)** | Implementasi Zygisk mandiri |
| **[TrickyStore](https://github.com/5ec1cff/TrickyStore)** | Keybox & attestation |
| **[Hide My App List](https://github.com/Dr-TSNG/Hide-My-Applist)** | Sembunyikan daftar aplikasi dari app tertentu |
| **[HMA-OSS](https://github.com/frknkrc44/HMA-OSS)** | Fork open-source Hide My App List |

</details>

---

## 📊 Stats

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com/?user=GsmXteaM77&theme=dark&hide_border=true&background=0d1117&ring=00FF41&fire=00FF41&currStreakLabel=00FF41" alt="GitHub streak"/>

</div>

---

<div align="center">

**Be ethical. Not a criminal. Enjoy.** 👾

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00FF41,100:0d1117&height=100&section=footer" alt="footer"/>

</div>
