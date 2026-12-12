<div align="center">

# 🛡️ Ultimate XSS Lab — Interactive XSS Simulator

**A modern, interactive security sandbox for visualizing Reflected, Stored, and DOM-based Cross-Site Scripting (XSS) attacks in real time.**

[![Live Simulator](https://img.shields.io/badge/Launch_Simulator-Live_on_GitHub_Pages-38bdf8?style=for-the-badge&logo=googlechrome&logoColor=white)](https://samubin.github.io/interactive-xss-simulator/)
[![XSS Modules](https://img.shields.io/badge/Labs-Reflected_%7C_Stored_%7C_DOM-fb7185?style=for-the-badge&logo=shield&logoColor=white)](https://samubin.github.io/interactive-xss-simulator/)
[![Stack](https://img.shields.io/badge/Built_With-HTML5_%E2%80%A2_Tailwind_%E2%80%A2_JS-34d399?style=for-the-badge&logo=javascript&logoColor=white)](#-tech-stack)

### 🌐 Access the Live Simulator
You can launch and use the simulator directly in your browser—no installation required:

👉 **[https://samubin.github.io/interactive-xss-simulator/](https://samubin.github.io/interactive-xss-simulator/)**

</div>

---

> [!TIP]
> **Instant Browser Access:** Open **[samubin.github.io/interactive-xss-simulator](https://samubin.github.io/interactive-xss-simulator/)** to start simulating XSS payloads immediately in a safe, isolated client-side sandbox (`vuln-shop.com`).

## ✨ Overview

**Ultimate XSS Lab** (`Web & XSS Security Lab`) walks learners and security instructors step by step through how untrusted user input crosses the boundary from plain data into executable HTML or JavaScript. Every simulation synchronizes a live network flow diagram, a simulated victim browser, vulnerable source code with one-click remediation diffs, and an expandable HTTP/DOM traffic inspector.

---

## 🧪 Interactive Lab Modules

| Module | Level | Attack Vector | Simulated File | Visualized Flow |
| :--- | :---: | :--- | :--- | :--- |
| **Reflected XSS** | `EASY` | `GET` query parameter (`?q=`) reflected immediately | `search.php` | Input Captured → HTTP Request → Server Echoes → HTTP Response → Browser Executes |
| **Stored XSS** | `MEDIUM` | `POST` form saved to database (`reviews`) & served later | `reviews.php` | Input Captured → `POST` to Server → Saved to DB → Victim Loads Page → Script Executes |
| **DOM-based XSS** | `HARD` | Client-side `window.location.hash` assigned to `innerHTML` | `profile.js` | Hash Crafted → JS Reads Hash → `innerHTML` Sink → DOM Mutated → Script Executes |

---

## 🚀 Key Features

- **⚡ Animated Network Flow Visualizer** — Watch laser packets and live HTTP request/response data cards travel between **Victim's Browser**, **Web Server**, and **Database** (in Stored XSS).
- **🌐 Simulated Browser Sandbox** — Features live URL bar updates, a DOM-parsing scanline overlay, browser shake feedback, a safe simulated JavaScript `alert()` popup, and a **Reload** button in Stored XSS to demonstrate persistent exploitation across visitors.
- **💻 VS Code-Style Vulnerable Code & Fix Diff Viewer** — Highlights the exact vulnerable line during execution and provides a **Fix / Vulnerable** toggle comparing insecure code with secure remediation (`htmlspecialchars()`, PDO prepared statements, and `textContent`).
- **🔍 Real-Time Network & Event Inspector** — Logs color-coded `GET`, `POST`, `SQL`, `JS`, `DOM`, `200`, and `302` events with timestamps, inline expansion, and a full-screen inspector modal.
- **🚨 Threat Severity & Attack Impact Summary** — Displays live severity status (`NONE`, `LOW`, `CRITICAL`) and an **Attack Successful!** breakdown of simulated compromised assets (session cookies, phishing overlays, keylogging) with a one-click jump to the code fix.
- **🧱 Core Web Fundamentals Guide** — Built-in **How Web Apps Work** overview and modal explaining how **HTML** (Structure), **CSS** (Styling), and **JavaScript** (Logic) relate to injection boundaries.
- **🎯 One-Click Quick Payloads & Custom Input** — Test safe baseline inputs alongside ready-made payloads (`<script>`, `<img src=x onerror=...>`) or write your own custom strings.

<details>
<summary>🖼️ <strong>Preview: Web Fundamentals Concept Diagram (HTML • CSS • JS)</strong></summary>
<br>
<div align="center">
  <img src="./html_css_js_concept.png" alt="HTML CSS JS Core Concepts Diagram" width="520" />
</div>
</details>

---

## ⌨️ Instructor & Keyboard Controls

Built for live classroom walkthroughs and cybersecurity demonstrations—freeze any animation mid-flight to explain HTTP headers, server sinks, or DOM mutations:

| Shortcut | Action |
| :---: | :--- |
| <kbd>Space</kbd> | Pause / Resume active simulation & packet animations |
| <kbd>Esc</kbd> | Close any open modal (Network Inspector, Impact Card, Concept Guide, Shortcuts) |
| <kbd>?</kbd> or <kbd>/</kbd> | Open the Keyboard Shortcuts reference modal |
| <kbd>H</kbd> | Return to the Home lab selector (when simulation is idle) |

*(Shortcuts are active whenever focus is outside text input fields.)*

---

## 🛠️ Running Locally (Optional)

You can use the hosted version anytime at **[https://samubin.github.io/interactive-xss-simulator/](https://samubin.github.io/interactive-xss-simulator/)**. If you prefer to run it offline or modify the lab:

```bash
# 1. Clone the repository
git clone https://github.com/samubin/interactive-xss-simulator.git
cd interactive-xss-simulator

# 2. Open index.html directly in your browser, or serve locally:
python -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

---

## 📁 Project Structure

```text
interactive-xss-simulator/
├── .github/
│   └── workflows/
│       └── static.yml         # Automated GitHub Pages deployment on push to main
├── index.html                 # Complete SPA simulator (UI, animations, modules & inspector)
├── html_css_js_concept.png    # Web fundamentals visual diagram
└── README.md                  # Project documentation
```

---

## 🧰 Tech Stack

- **Core:** Semantic HTML5 & Vanilla JavaScript (Web Animations API)
- **Styling:** Tailwind CSS (CDN) & custom CSS keyframe animations
- **Icons & Typography:** Font Awesome 6.4, Google Fonts (`Inter` & `Fira Code`)
- **Hosting:** GitHub Pages via GitHub Actions

---

## ⚠️ Educational Use Notice

All simulated URLs (`vuln-shop.com`), SQL queries, session tokens, and JavaScript alert dialogs run **100% client-side inside a visual sandbox**. No real backend servers are queried and no actual browser exploitation takes place. Designed strictly for cybersecurity education, secure coding workshops, and ethical hacking demonstrations.
