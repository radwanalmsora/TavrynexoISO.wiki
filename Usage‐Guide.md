# Installation & Usage Guide — Tavrynexo ISO

**Tavrynexo ISO** is an offline-first native Windows utility written in **C++20** and **Win32 API** with zero third-party dependencies[span_5](start_span)[span_5](end_span).

---

## 1. Installation Methods

### Method A: Microsoft Store
- Open the official **Microsoft Store** listing linked in the repository's **About** section[span_6](start_span)[span_6](end_span).
- Click **Install** (or **Get**) to install and receive updates automatically.

### Method B: GitHub Releases
- Go to the **Releases** section of the repository and open the latest version (`v1.0` or newer)[span_7](start_span)[span_7](end_span).
- Download the packaged release asset and run it on Windows.

### Method C: Build from Source (CMake)
- Clone the repository or download the source archive from **Code**[span_8](start_span)[span_8](end_span).
- Configure and build `CMakeLists.txt` using a C++20-capable Windows toolchain (`src/`, `res/`, `msix/`)[span_9](start_span)[span_9](end_span).

---

## 2. Working with ISO Images

- **Open an ISO:** Load an existing `.iso` image to browse its folder tree and file list[span_10](start_span)[span_10](end_span).
- **Create & Edit:** Add or extract files and folders via the menu, toolbar, or drag-and-drop[span_11](start_span)[span_11](end_span).
- **Large Files & Unicode Names:** Supports long Unicode names and files larger than 4 GB via multi-extent ISO 9660 + Joliet[span_12](start_span)[span_12](end_span).
- **Save Image:** Save changes to produce your updated `.iso` file[span_13](start_span)[span_13](end_span).

---

## 3. Language Switching

- Open **Options → Language** inside the application[span_14](start_span)[span_14](end_span).
- Switch between **English**, **العربية** (right-to-left), **Français**, **Español**, and **简体中文**[span_15](start_span)[span_15](end_span).
