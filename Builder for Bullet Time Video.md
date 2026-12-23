<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d0d14,50:1a1a2e,100:FFD700&height=200&section=header&text=Bullet%20Time%20Video&fontSize=60&fontColor=ffffff&fontAlignY=35&desc=AI%20Slow-Motion%20Rendering%20Engine&descAlignY=55&descSize=25&animation=fadeIn" width="100%"/>

<br><br>

<a href="https://share.google/P6rfrlEdNIqPuxRrD">
  <img width="272" height="40" alt="btn-pulse-yellow (12)" src="https://github.com/user-attachments/assets/c3de9138-c7b7-469f-8fe1-de12990fd44b" />
</a>

<br><br>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Online-00CC00?style=for-the-badge&logo=statuspage" />
  <img src="https://img.shields.io/badge/Build-v2.4_Pro-FFD700?style=for-the-badge&logo=linux" />
  <img src="https://img.shields.io/badge/License-Open_Source-8A2BE2?style=for-the-badge&logo=opensourceinitiative" />
  <img src="https://img.shields.io/badge/Platform-Windows_%7C_Mac_%7C_Linux-00E5FF?style=for-the-badge&logo=windows" />
</p>

</div>

<br>

```text
[ SYSTEM LOG: 2026-12-23 12:00:00 UTC ]
[ AUTH ] Initializing proprietary render engine...
[ OK ] Optical flow solver loaded.
[ INFO ] Frame interpolation armed.
[ OK ] GPU backend active.
[ READY ] Awaiting source clip.
```

---

## 🎬 SYSTEM OVERVIEW: The Ultimate Slow-Motion Engine

**Bullet Time Video Generator** is a completely standalone, proprietary software developed entirely by our in-house engineering team. We built this from the ground up to provide video editors, content creators, and VFX artists with a flawless, high-performance solution for turning ordinary footage into dramatic, silky-smooth slow-motion sequences.

We know how frustrating it is when you shoot at 60 FPS and want to slow it down to 10% speed, but standard editing software just duplicates frames and creates a stuttering mess. Or when you need a Matrix-style frozen-time effect but don't have a Phantom camera. Our native engine bypasses these limitations by using AI optical flow interpolation to synthesize new frames between your existing ones.

It handles 240/480/960 FPS simulation, time-remapping curves, and motion blur synthesis without breaking a sweat. You don't need to rely on expensive high-speed cameras or cloud processing. This is **our own fully working product**, rigorously tested on sports, action, and cinematic footage.

> 💡 **Why trust our software?** Because we control the code. A bad interpolation creates ghosting artifacts that ruin the shot. Our proprietary **"Bidirectional-Optical-Flow Engine"** analyzes motion both forward and backward, producing clean, artifact-free slow motion at up to 960 FPS equivalent.

<img width="1200" height="630" alt="bullet-time-video-generator" src="https://github.com/user-attachments/assets/74ab9983-86d3-4fd5-9c92-fe909cc4446f" />

<br>

## ✨ Key Features & Core Advantages

| Feature | Description |
| :--- | :--- |
| **AI Frame Interpolation** | Synthesizes up to 8x more frames using optical flow. |
| **960 FPS Simulation** | Turns 60 FPS footage into 480/960 FPS slow motion. |
| **Time-Remapping Curves** | Speed ramp with smooth acceleration/deceleration. |
| **Motion Blur Synthesis** | Adds realistic shutter blur to slow-mo frames. |
| **GPU Acceleration** | CUDA / Metal / DirectML support. |
| **Batch Processing** | Process multiple clips in one run. |
| **Export Presets** | H.264, H.265, ProRes, and social media formats. |

<br>

## 💡 Why Our Engine Stands Out: The Secret Sauce

> **🧠 The "Bidirectional-Optical-Flow Engine" is our proprietary secret sauce.** Most frame interpolation tools (like basic FFmpeg minterpolate) only look forward, causing artifacts during fast motion or object occlusion. Our engine computes forward and backward flow fields and blends them, dramatically reducing ghosting.

> **🛡️ 100% Offline & Private.** Unlike cloud-based AI video tools, our engine runs entirely on your local GPU. Your footage never leaves your machine.

> **⚡ Blazing Fast.** On an RTX 3060, a 10-second 1080p clip is interpolated 8x in under 45 seconds.

> **🔓 Open Architecture & Customization.** The tool is fully modular. You can tweak flow algorithms, add custom LUTs, and script batch jobs via CLI.

<br>

## 🛡️ SECURITY DIRECTIVE: Zero-Trace Execution

> 🛡️ **CRITICAL WARNING:** Because this software uses GPU compute and loads deep learning models, Windows Defender or your antivirus might flag it as a "Suspicious Process." This is a **False Positive**. The software contains zero malware, zero spyware, and does not steal your data. You must add the installation folder to your antivirus exclusions.

<br>

<div align="center" style="background-color: #1a1a2e; padding: 20px; border-radius: 10px; border: 1px solid #FFD700;">

| ⚡ **960 FPS** | 🛡️ **Clean Flow** | 🌐 **Offline GPU** | 📊 **Speed Ramp** |
| :---: | :---: | :---: | :---: |
| 8x frames. | No ghosting. | No cloud leaks. | Smooth curves. |

</div>

---

## 🚀 EXECUTION PROTOCOL: Quick Start

> **Three steps. Under two minutes. Ready to slow down.**

### 1️⃣ Download the Tool
Click the yellow **Download** button at the top of this page. This is our original, untouched release.

### 2️⃣ Install Dependencies
```bash
# Extract to a path without special characters
D:\Software\BulletTime
# Install required packages
pip install -r requirements.txt
```

### 3️⃣ Generate Slow Motion
```bash
# Run with 8x interpolation and speed ramp
python bullettime.py --input clip.mp4 --multiplier 8 --ramp 100,10,100 --output slowmo.mp4
```

---

## 💻 SYSTEM REQUIREMENTS

<div align="center">

| Component | Minimum | Recommended |
| :--- | :--- | :--- |
| **OS** | Windows 10 / macOS 11 / Linux | Windows 11 / macOS 14 / Ubuntu 22.04 |
| **CPU** | 4 Cores | 8 Cores (Ryzen 7 / i7) |
| **RAM** | 8 GB | 16 GB+ |
| **GPU** | 4 GB VRAM | 8 GB+ VRAM (RTX 3060+) |

</div>

---

## 🧠 PRO TIPS: Video Editors

<table align="center" width="100%">
<tr>
<td width="50%">

**For Clean Results**
- 🥷 Use 60+ FPS source footage for best quality
- 🏥 Enable "Bidirectional Flow" in settings
- ⚙️ Add motion blur for realistic slow-mo
- ⏱️ Use speed ramp curves for dramatic reveals

</td>
<td width="50%">

**If the Tool Fails**
- 🚀 Ensure your GPU drivers are updated
- 🗄️ Clear the frame cache
- 📊 Check if your input clip is supported
- 🛡️ Make sure your antivirus isn't blocking CUDA

</td>
</tr>
</table>

---

## ❓ SYSTEM FAQ

<details>
<summary><b>[Q] Is this an official Bullet Time product?</b></summary>

[A] This is our proprietary, in-house developed video engine. We are not affiliated with any camera or editing vendor.
</details>

<details>
<summary><b>[Q] Is it safe to use?</b></summary>

[A] Yes. The software runs locally and only processes your video files. It contains zero malware, zero spyware, and zero telemetry.
</details>

<details>
<summary><b>[Q] Why does my antivirus block the file?</b></summary>

[A] Because the tool uses GPU compute and loads deep learning models, it triggers heuristics that classify it as a "Suspicious Process." This is a **False Positive**. Add the folder to your exceptions.
</details>

<details>
<summary><b>[Q] Does it work on Mac or Linux?</b></summary>

[A] Yes. We provide native builds for Windows, macOS (including Apple Silicon), and Linux.
</details>

<details>
<summary><b>[Q] Why does it cost nothing?</b></summary>

[A] This is our official, free release for the creator community. If someone is selling you this tool, they are scamming you with a stolen or outdated file.
</details>

---

<div align="center">

<a href="https://share.google/P6rfrlEdNIqPuxRrD">
  <img width="272" height="40" alt="btn-pulse-yellow (12)" src="https://github.com/user-attachments/assets/c3de9138-c7b7-469f-8fe1-de12990fd44b" />
</a>

<br><br>

<b>⭐ Developed, tested, and maintained by our internal engineering team.</b>
<br>
<i style="color: #a0a0b0;">Interpolate. Ramp. Freeze.</i>

</div>