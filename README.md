<div align="center">

```text
 ██████╗ ███████╗███╗   ███╗██╗  ██╗████████╗███████╗ █████╗ ███╗   ███╗
██╔════╝ ██╔════╝████╗ ████║╚██╗██╔╝╚══██╔══╝██╔════╝██╔══██╗████╗ ████║
██║  ███╗███████╗██╔████╔██║ ╚███╔╝    ██║   █████╗  ███████║██╔████╔██║
██║   ██║╚════██║██║╚██╔╝██║ ██╔██╗    ██║   ██╔══╝  ██╔══██║██║╚██╔╝██║
╚██████╔╝███████║██║ ╚═╝ ██║██╔╝ ██╗   ██║   ███████╗██║  ██║██║ ╚═╝ ██║
 ╚═════╝ ╚══════╝╚═╝     ╚═╝╚═╝  ╚═╝   ╚═╝   ╚══════╝╚═╝  ╚═╝╚═╝     ╚═╝
```

# 👾 GsmXteaM — Reverse Engineer

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=00FF41&center=true&vCenter=true&width=620&lines=Android+Reverse+Engineering;Kernel+%26+Root+Tooling;APK+Modding+%26+Localization;Malware+Analysis;Low-Level+Systems)](https://git.io/typing-svg)

**`$ whoami` → someone who reads binaries like others read books.**

<p>
  <img src="https://img.shields.io/badge/Reverse_Engineering-00FF41?style=for-the-badge&logo=gnubash&logoColor=black" alt="Reverse Engineering"/>
  <img src="https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=black" alt="Android"/>
  <img src="https://img.shields.io/badge/KernelSU-0A0A0A?style=for-the-badge&logo=linux&logoColor=00FF41" alt="KernelSU"/>
  <img src="https://img.shields.io/badge/Termux-000000?style=for-the-badge&logo=gnometerminal&logoColor=00FF41" alt="Termux"/>
</p>

<p>
  <a href="https://github.com/GsmXteaM77?tab=followers"><img src="https://img.shields.io/github/followers/GsmXteaM77?label=Followers&style=flat&color=00FF41" alt="Followers"/></a>
  <img src="https://komarev.com/ghpvc/?username=GsmXteaM77&label=Profile%20views&color=00FF41&style=flat" alt="Profile views"/>
</p>

</div>

---

## 🧠 About

Reverse engineer dari Indonesia. Fokus membedah Android dari dalam: APK, DEX/Smali, kernel, dan root tooling — lalu mengubah hasil bedah jadi alat yang bisa dipakai orang lain, berbahasa Indonesia.

```c
struct GsmXteaM {
    char *focus[] = { "Android RE", "KernelSU Samsung", "APK modding", "Termux tooling" };
    char *device  = "Samsung Galaxy Tab A9 4G (SM-X115) · Android 16 · kernel 6.12";
    char *motto   = "Every binary tells a story. I just read it in assembly.";
};
```

- 🔬 Sedang menggarap: KernelSU untuk Samsung, patcher bytecode, dan alat debloat Android
- 🛠️ Membangun: script Python/Termux, modul KernelSU/Magisk/LSPosed, APK berbahasa Indonesia
- 💬 Tanya saya soal: `jadx`, `apktool`, `Frida`, `Ghidra`, `Smali`, `KernelSU`
- ⚡ Fun fact: berjam-jam di disassembler itu hiburan, bukan beban

---

## 🚀 Featured Projects

### 👾 [KernelSU Samsung](https://github.com/GsmXteaM77/KernelSU)
Port KernelSU terbaru ke fork Samsung dengan keamanan **RKP / KDP / DEFEX** tetap dipertahankan. Rilis **[samsung-v2.14](https://github.com/GsmXteaM77/KernelSU/releases/tag/samsung-v2.14)**: Manager, `ksud`, `ksuinit`, dan **9 varian LKM** (android12-5.10 s/d android17-6.18) dalam satu paket universal, plus **Smart Module Banner**. Teruji late-load di SM-X115 lewat DirtyFrag.

`KernelSU` `Samsung` `RKP` `KDP` `DEFEX` `LKM`

### 🧹 [Android-Debloater](https://github.com/GsmXteaM77/Android-Debloater)
Matikan bloatware bawaan dengan aman dan bisa dikembalikan. **2.311 aplikasi** terdaftar multi-brand (SAFE / CAUTION / BLOCKED), root + Shizuku dalam satu script Termux, restore lengkap, preset, dan deteksi brand/ROM/region otomatis.

`Python` `Termux` `Shizuku` `Root` `Debloat`

### 🪽 [HermesPatch](https://github.com/GsmXteaM77/HermesPatch)
Patcher Hermes bytecode React Native (`index.android.bundle`) untuk Termux: database 289 keyword, verifikasi re-disassemble setiap patch, file asli tidak pernah ditimpa, laporan JSON + HTML. Rilis final **v4.3**, ID/EN.

`Python` `React Native` `Hermes` `Bytecode`

### 🦋 [FlutterPatch](https://github.com/GsmXteaM77/FlutterPatch)
Patch boolean Dart AOT Flutter berbasis blutter dengan **11 model deteksi**. **v2.0.0**.

`Python` `Flutter` `Dart AOT` `blutter`

### ▶️ [YouTube-GsmXteaM](https://github.com/GsmXteaM77/YouTube-GsmXteaM)
Build modul KernelSU/Magisk dan APK non-root YouTube oleh GsmXteaM.

`KernelSU` `Magisk` `APK`

### 🦉 [morphshell-30-tema](https://github.com/GsmXteaM77/morphshell-30-tema)
Tema Termux dengan **30 banner acak**, **30 motto bahasa Indonesia**, dan **37 efek animasi** dalam satu `config.fish` — tampilan berubah setiap Termux dibuka atau `clear` diketik.

`Termux` `fish` `Starship` `tte`

### 🔓 [root-devices](https://github.com/GsmXteaM77/root-devices)
Kurasi alat root Android berbahasa Indonesia: Magisk, KernelSU, APatch, LSPosed, ZygiskNext, TrickyStore, plus alat reverse engineering dan checklist sebelum root.

`Magisk` `KernelSU` `APatch` `LSPosed`

---

## 🛠️ Arsenal

**Reverse engineering** — Ghidra · IDA Pro · jadx · Apktool · Frida · objection · x64dbg · radare2/Cutter
**Android & root** — KernelSU · Magisk · LSPosed · Shizuku · MT Manager · Termux · adb
**Bahasa** — Python · C/C++ · Rust · Shell/fish · Smali · Assembly (ARM64/x86_64)
**Analisis** — Wireshark · mitmproxy · Burp Suite · YARA · Volatility · Linux

---

## 📊 Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=GsmXteaM77&show_icons=true&theme=tokyonight&hide_border=true&title_color=00FF41&icon_color=00FF41&text_color=c9d1d9&bg_color=0d1117" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=GsmXteaM77&layout=compact&theme=tokyonight&hide_border=true&title_color=00FF41&text_color=c9d1d9&bg_color=0d1117" alt="Top languages"/>

</div>

---

<div align="center">

**Be ethical. Not a criminal. Enjoy.** 👾

</div>
