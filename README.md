# 🖐️ GestureSense

> **Dual-hand gesture-based laptop controller for touchless screen brightness and system volume using OpenCV and MediaPipe.**

[![Python](https://img.shields.io/badge/Python-3.10%20%7C%203.11-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-5C3EE8?style=flat-square&logo=opencv&logoColor=white)](https://opencv.org/)
[![MediaPipe](https://img.shields.io/badge/MediaPipe-0.10.14-007ACC?style=flat-square&logo=google&logoColor=white)](https://developers.google.com/mediapipe)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=flat-square&logo=windows&logoColor=white)](https://microsoft.com/windows)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

---

## Visual Preview

GestureSense renders a dark-mode visual HUD directly over the mirrored webcam feed, displaying real-time 21-point hand landmarks, dynamic brightness and volume fill bars, live percentage readouts, and pinky-lock state indicators for both hands simultaneously.

---

## Existing Solutions & Critical Gaps

- **Physical Contact & Context Switching:** Hardware `Fn` keys and touchpad gestures require physical contact and interrupt workflow during presentations, media playback, or hands-free tasks.
- **Single-Parameter CV Prototypes:** Most open-source computer vision controllers track only one hand or one metric at a time, forcing users to switch modes.
- **Distance Sensitivity & Jitter:** Raw pixel-distance implementations break when the user moves closer to or farther from the webcam and suffer from frame-to-frame sensor jitter.
- **Accidental Drift:** Without a dedicated lock mechanism, lowering or resting a hand causes unintended jumps in volume or brightness.

---

## Proposed Solution

**GestureSense** turns a standard laptop webcam into a dual-hand spatial controller. By combining Google MediaPipe's `HandLandmarker` (`hand_landmarker.task`) with OpenCV, it tracks both hands concurrently: the **left hand** controls monitor backlight brightness via `screen-brightness-control`, and the **right hand** controls Windows master audio gain via `pycaw`. Palm-normalized Euclidean ratios (`0.20` to `1.00`), Exponential Moving Average (EMA) smoothing (`0.15`), and a 5-frame Pinky State Lock ensure stable, drift-free, 100% local execution.

---

## Technical Approach & System Architecture

```mermaid
flowchart TD
    A["Webcam Stream (OpenCV)"] --> B["Frame Mirroring & RGB Conversion"]
    B --> C["MediaPipe HandLandmarker (21 3D Landmarks)"]
    C --> D["Left Hand Pipeline"]
    C --> E["Right Hand Pipeline"]
    D --> F["Palm-Normalized Ratio & Pinky Lock"]
    E --> G["Palm-Normalized Ratio & Pinky Lock"]
    F --> H["EMA Smoothing (alpha = 0.15)"]
    G --> I["EMA Smoothing (alpha = 0.15)"]
    H --> J["Screen Brightness Control (SBC)"]
    I --> K["Windows Core Audio (Pycaw)"]
```

---

## Key Features

- **Independent Dual-Hand Control:** Left hand adjusts screen brightness (`0%–100%`) while the right hand independently adjusts master system volume (`0%–100%`).
- **Palm-Normalized Spatial Dynamics:** Computes thumb-to-index Euclidean distance normalized against palm size (wrist to middle MCP), keeping sensitivity consistent regardless of distance from the camera.
- **Pinky State Lock:** Raising the pinky finger above its PIP joint for 5 consecutive frames (`LOCK_THRESHOLD = 5`) freezes the current brightness or volume level to prevent accidental drift.
- **EMA Signal Smoothing:** Applies Exponential Moving Average filtering (`SMOOTHING_FACTOR = 0.15`) with update throttling (`BRIGHTNESS_UPDATE_DELAY = 0.08`, `VOLUME_UPDATE_THRESHOLD = 0.005`) for fluid transitions.
- **Real-Time Dark-Mode HUD:** Overlays live percentage metrics, dynamic fill bars, hand presence status, and lock indicators on the mirrored OpenCV window.
- **100% Local & Privacy-First:** Processes all webcam frames locally on-device with zero cloud telemetry or external API calls.

---

## Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Computer Vision** | OpenCV (`opencv-python`), NumPy | Webcam capture, frame mirroring, vector math, and HUD rendering |
| **Hand Tracking** | MediaPipe (`mediapipe==0.10.14`) | 21-point 3D hand landmark detection via `hand_landmarker.task` |
| **Display Control** | `screen-brightness-control` | Cross-monitor backlight brightness adjustment |
| **Audio Control** | `pycaw`, `comtypes` | Windows Core Audio master volume scalar control |
| **Language & Runtime** | Python 3.10 / 3.11 | Core application logic and real-time event loop |

---

## Impact

- Enables touchless, simultaneous adjustment of two core laptop hardware controls using only a built-in webcam.
- Eliminates calibration steps and distance sensitivity through palm-normalized spatial ratios and EMA smoothing.
- Demonstrates production-ready real-time computer vision integration with Windows system APIs.

---

## Author & Links

<table border="0" itemscope itemtype="https://schema.org/Person">
  <tr>
    <td width="130" align="center" valign="middle">
      <img src="https://github.com/Tharun4743.png" width="105" style="border-radius: 6px;" alt="Tharunkumar K — Full Stack Developer & AI Systems Engineer at V.S.B. Engineering College" title="Tharunkumar K — V.S.B. Engineering College (VSBEC)" itemprop="image" />
    </td>
    <td>
      <h3 itemprop="name">Tharunkumar K</h3>
      <p>
        <b itemprop="jobTitle">Full-Stack Systems Engineer &amp; AI/ML Developer</b> | <b>V.S.B. Engineering College (VSBEC)</b><br/>
        🎓 <b>B.Tech in Information Technology</b> — <b>V.S.B. Engineering College, Karur</b> (Batch 2024–2028)<br/>
        💼 <b>Full-Stack Engineering Intern</b> — <b>Neura Global</b> (Certificate ID: <code>NG/SIP/2026/015</code>) · <b>Software Intern</b> — <b>Infosys Springboard</b><br/>
        🏆 <b>1st Place Winner</b> — <b>Code Thugs 2K26</b> | 🥉 <b>3rd Prize</b> — <b>Neural Minds AI/ML Hackathon</b><br/>
        🇮🇳 <b>National Finalist</b> — <b>Odoo × NMIT 2026 &amp; India Innovates 2026</b> | 🚀 <b>SIH 2025 &amp; 2026 Top 50 Nominee</b>
      </p>
      <p>
        🚀 <b>Flagship Engineering Systems:</b><br/>
        • ⚡ <b>GOAT Code Editor (GOAT-CE)</b> — Real-Time Collaborative Web IDE, WebRTC Voice Mesh &amp; AI &nbsp;<a href="https://github.com/Tharun4743/GOAT-CE"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://goatcode-editor.onrender.com"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        • 🏛️ <b>VSBEC IT Vault (TaskManager)</b> — Institutional Task Governance, Coding Sandbox &amp; LeetCode/GitHub Sync &nbsp;<a href="https://github.com/Tharun4743/taskmanager"><img src="https://img.shields.io/badge/Code-181717?style=flat-square&logo=github&logoColor=white" alt="Code" /></a>&nbsp;<a href="https://taskmanagervsbec.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-10B981?style=flat-square&logo=vercel&logoColor=white" alt="Live Demo" /></a><br/>
        <a href="https://tharunkumark4743.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>&nbsp;
        <a href="https://github.com/Tharun4743"><img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" /></a>&nbsp;
        <a href="https://www.linkedin.com/in/tharunkumark4743"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>&nbsp;
        <a href="https://leetcode.com/u/Tharunkumar__K/"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=flat-square&logo=leetcode&logoColor=white" alt="LeetCode" /></a>&nbsp;
        <a href="mailto:tharunkumark42007@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
      </p>
    </td>
  </tr>
</table>

---

## License

This project is licensed under the MIT License.

<!--
SEO & Recruiter Metadata:
Project: GestureSense
Category: Computer Vision, Human-Computer Interaction (HCI), Windows Automation
Technologies: Python, OpenCV, MediaPipe, NumPy, Pycaw, Comtypes, screen-brightness-control
Author: Tharunkumar K (V.S.B. Engineering College, Karur)
Keywords: Dual-Hand Gesture Control, Touchless Laptop Controller, MediaPipe HandLandmarker, OpenCV Brightness Volume Control, Windows Core Audio, EMA Smoothing
-->