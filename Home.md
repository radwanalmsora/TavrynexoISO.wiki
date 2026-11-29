# Welcome to the Tavrynexo ISO Wiki

**Tavrynexo ISO** is a fast, lightweight, offline-first native Windows ISO image utility written in **C++20** using the **Win32 API** with zero third-party dependencies.

---

## Key Features

- **Full ISO 9660 + Joliet Support:** Create, open, edit, and save standard and Joliet ISO images.
- **Large File & Long Name Handling:** Supports long Unicode file names and files larger than 4 GB via multi-extent.
- **Intuitive Explorer Interface:** Navigate ISO contents effortlessly with a folder tree and file list view.
- **Easy File Management:** Add or extract files and folders via menu options, toolbar buttons, or drag-and-drop.
- **100% Offline & Native:** Runs completely locally on Windows with zero external runtime dependencies.
- **Multi-Language Interface:** Supports **English**, **العربية** (right-to-left), **Français**, **Español**, and **简体中文** (switch anytime from **Options → Language**).

---

## Installation & Download

1. **Microsoft Store:** Install directly from the official listing linked in the repository's **About** section.
2. **GitHub Releases:** Download the latest packaged release (`v1.0` or newer) from the [Releases](https://github.com/radwanalmsora/TavrynexoISO/releases) tab.
3. **Build from Source:** Clone the repository and build using **CMake** (`CMakeLists.txt`) with a C++20-compatible Windows compiler.

---

## Quick Usage Guide

1. **Open an Existing ISO:** Click **File → Open** (or drag and drop an `.iso` file into the window) to inspect its directory tree and contents.
2. **Create a New ISO:** Start a new image, add files or folders from your PC, and arrange the directory structure.
3. **Save / Export:** Save your changes or export the final `.iso` image to your desired location.
4. **Change UI Language:** Go to **Options → Language** to switch between English, Arabic, French, Spanish, and Simplified Chinese.

---

## Project Structure

- `src/` — Core C++20 and Win32 API source files
- `res/` — Application resources, icons, and localization assets
- `msix/` — Windows packaging configuration
- `tests/` — ISO image verification and unit tests
- `tools/` — Build and helper utilities

---

## License

This project is licensed under the **MIT License**. See the `LICENSE` file in the repository for full details.
