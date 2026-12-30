# 🛠️ DarkFetch

`DarkFetch` is a sleek, lightweight system information fetcher written in Python. It gathers key system details, hardware specs, and resource utilization metrics, displaying them in a beautifully formatted terminal output with custom ASCII progress bars and vibrant styling.

<div align="center">
<pre>
  ██████╗  █████╗ ██████╗ ██╗  ██╗    ███████╗███████╗████████╗ ██████╗██╗  ██╗
  ██╔══██╗██╔══██╗██╔══██╗██║ ██╔╝    ██╔════╝██╔════╝╚══██╔══╝██╔════╝██║  ██║
  ██║  ██║███████║██████╔╝█████╔╝     █████╗  █████╗     ██║   ██║     ███████║
  ██║  ██║██╔══██║██╔══██╗██╔═██╗     ██╔══╝  ██╔══╝     ██║   ██║     ██╔══██║
  ██████╔╝██║  ██║██║  ██║██║  ██╗    ██║     ███████╗   ██║   ╚██████╗██║  ██║
  ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝    ╚═╝     ╚══════╝   ╚═╝    ╚═════╝╚═╝  ╚═╝
</pre>
</div>

---

## ✨ Features

- **Rich Visual Output**: Utilizes the `rich` library for terminal colors, styles, and modern formatting. Automatically falls back to a clean plain-text renderer if `rich` is not installed.
- **Hardware & Resource Monitoring**:
  - **CPU**: Model info, core/thread count, and real-time usage indicator.
  - **RAM**: Memory usage and totals with visually dynamic bar charts.
  - **Swap**: Swap space utilization.
  - **Disk**: Partition usage and totals for root (`/`).
  - **GPU**: Auto-detection (supports exact Nvidia GPU details when `GPUtil` is available, falls back to `lspci`).
  - **Battery**: Battery charge percentage and charging status.
- **Software Environment Info**:
  - **OS & Kernel**: Detailed Linux distribution detection (reads `/etc/os-release`) or macOS versioning.
  - **Shell & Terminal**: Detects active shell, version, and current terminal emulator (via environment variables or process tree traversal).
  - **Package Counts**: Package details for `pacman`, `apt`, and `pip`.
  - **Python Environment**: Detects active virtual environment (`venv` or `Conda`).
- **Network**: Displays active local IP address.
- **Automatic Sandbox Loading**: Built-in logic checks for local virtual environments (`.venv/darkfetch`) and automatically inserts its `site-packages` into the search path.

---

## 🚀 Getting Started

### Prerequisites

DarkFetch runs on **Python 3.6+**. While it can run with no external dependencies (in plain-text mode), installing the recommended libraries unlocks full functionality and beautiful colors.

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/Fetch.git
   cd Fetch
   ```

2. **Set up a Virtual Environment** (Optional but Recommended):
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. **Install Dependencies**:
   To install all recommended packages for rich styling and full hardware inspection:
   ```bash
   pip install rich psutil GPUtil
   ```

---

## 💻 Usage

Run the script directly from your terminal:

```bash
python3 darkfetch.py
```

### Dependency Fallbacks

- If **`rich`** is missing, the script prints a standard plain-text version with a tip to install it.
- If **`psutil`** is missing, resource usage details (CPU, RAM, Swap, Disk) will fall back to OS-level checks (e.g. `/proc` systems on Linux) where possible.
- If **`GPUtil`** is missing, GPU details will fall back to standard Linux `lspci` graphics card listings.

---

## 🛠️ Architecture

DarkFetch is contained in a single, highly optimized script [darkfetch.py](file:///home/vinaal/Documents/Projects/Fetch/darkfetch.py). Here is how the gather-and-render flow works:

```mermaid
graph TD
    A[Start darkfetch.py] --> B{Check for Local venv}
    B -- Found --> C[Insert venv site-packages to sys.path]
    B -- Not Found --> D[Continue]
    C --> E[Import Libraries: psutil, rich, GPUtil]
    D --> E
    E --> F[Gather System Info, OS, Kernel, Shell, CPU, RAM, GPU...]
    F --> G{Is rich installed?}
    G -- Yes --> H[Render with render_rich Console]
    G -- No --> I[Render with render_plain stdout]
    H --> J[End]
    I --> J
```

---

## 📄 License

This project is released under the **Apache License 2.0**,

- ✔ You can use it
- ✔ You can modify it
- ✔ You can share it
- ✔ You can contribute
- ✔ Patent use is protected
- ℹ State any changes you make

---

## 👨‍💻 Author

**Vinaal R**

<p align="left">
  <a href="https://vinaalr.netlify.app/">
    <img src="https://img.shields.io/badge/View_Portfolio-1F0A0D?style=for-the-badge&logo=netlify&logoColor=EF4444" alt="View Portfolio"/>
  </a>
  <a href="https://darkxzz.netlify.app/">
    <img src="https://img.shields.io/badge/Explore_Linktree-1F0A0D?style=for-the-badge&logo=linktree&logoColor=F87171" alt="Explore Linktree"/>
  </a>
  <a href="https://www.linkedin.com/in/vinaal/">
    <img src="https://img.shields.io/badge/Connect_on_LinkedIn-1F0A0D?style=for-the-badge&logo=linkedin&logoColor=DC2626" alt="Connect on LinkedIn"/>
  </a>
  <a href="https://github.com/Dark-Vinaal">
    <img src="https://img.shields.io/badge/Open_GitHub_Profile-1F0A0D?style=for-the-badge&logo=github&logoColor=B91C1C" alt="Follow Me On GitHub Profile"/>
  </a>
</p>

---

> ⭐ *If you found this project useful, consider giving it a star and sharing it with fellow developers!*

---
