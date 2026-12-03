# Cross-Platform Qt6 Build Pipeline (`Build.ps1`)

This repository centralizes the automated build and packaging script used to generate, from a **Windows** host paired with **WSL (`AlmaLinux-9`)**, the following artifacts inside the `Deploy/` directory:

* **Windows (`x64`)**: Static or dynamic executable (`windeployqt`) + **Inno Setup** installer (`.exe`).
* **Linux (`x86_64`)**: Portable **AppImage** package generated via `linuxdeploy` and pruned of unused Qt plugins and libraries.
* **Linux (`aarch64` / ARM64)**: Portable **AppImage** package cross-compiled via CMake/Ninja, an ARM64 sysroot, and `appimagetool`.

> **Important Note:** This guide is calibrated to match the **exact** paths, usernames, and tools hardcoded in `Build.ps1`. Follow every step in order so the script runs out of the box without any modifications.

## Table of Contents

1. [Overall Architecture](#1-overall-architecture)
2. [Windows Environment Setup](#2-windows-environment-setup)
3. [WSL (`AlmaLinux-9`) Installation and Setup](#3-wsl-almalinux-9-installation-and-setup)
4. [Installing Packages and Tools in WSL](#4-installing-packages-and-tools-in-wsl)
5. [Preparing the ARM64 Sysroot (`~/sysroot-aarch64`)](#5-preparing-the-arm64-sysroot-sysroot-aarch64)
6. [Required Structure for a Compatible Project](#6-required-structure-for-a-compatible-project)
7. [Using the Script](#7-using-the-script)
8. [Quick Environment Verification](#8-quick-environment-verification)

---

## 1. Overall Architecture

The script runs on **Windows (PowerShell)** from the root directory of the target project:

1. It cleans and recreates the local `Deploy/` directory.
2. It compiles the Windows target using **Visual Studio 2022 (MSVC v143)** and builds the Inno Setup installer if requested.
3. It invokes the **`AlmaLinux-9`** WSL distribution under the **`echo`** user (`wsl --distribution AlmaLinux-9 --user echo`).
4. Inside WSL, it builds the Linux `x86_64` and `aarch64` targets in `/home/echo/Projet/<ProjectName>/`, assembles the `AppDir` folders, strips unused Qt plugins and libraries, packages the `.AppImage` files, and exports them back into `Deploy/`.

---

## 2. Windows Environment Setup

Install the following tools in the exact locations expected by `Build.ps1`:

### 2.1. Visual Studio 2022 and CMake

* Install **Visual Studio 2022** with the **Desktop development with C++** workload.
* Make sure the **MSVC v143** toolset (`-T v143`) and **CMake** (available in the Windows `PATH`) are installed.

### 2.2. Qt `6.10.2`

The script expects two separate installations of Qt `6.10.2`:

| Build Mode | Path Expected by `Build.ps1` | Notes |
| :--- | :--- | :--- |
| **Dynamic** | `C:/Qt/6.10.2/msvc2022_64` | Must contain `bin/windeployqt.exe`. |
| **Static** | `C:/Qt/6.10.2/Static/msvc` | Required only when using the `all_static` target. |

### 2.3. vcpkg (for Static OpenSSL on Windows)

If you use the `-OpenSSL` option on Windows, install `vcpkg` in `C:/dev/vcpkg` and build OpenSSL statically:

```powershell
git clone https://github.com/microsoft/vcpkg.git C:\dev\vcpkg
C:\dev\vcpkg\bootstrap-vcpkg.bat
C:\dev\vcpkg\vcpkg.exe install openssl:x64-windows-static
```

The directory `C:/dev/vcpkg/installed/x64-windows-static` must exist.

### 2.4. Inno Setup 6

* Install **Inno Setup 6** in its default directory so the compiler is available at:
  ```text
  C:\Program Files (x86)\Inno Setup 6\ISCC.exe
  ```

---

## 3. WSL (`AlmaLinux-9`) Installation and Setup

### 3.1. Install AlmaLinux 9 on WSL 2

Open PowerShell as Administrator and run:

```powershell
wsl --install -d AlmaLinux-9
```

*(If the distribution was registered under a different name, check `wsl --list --verbose` to verify it is registered under the exact name **`AlmaLinux-9`**.)*

### 3.2. Create the `echo` User

During the initial setup of AlmaLinux 9, set the username to **`echo`** (with `sudo` / `wheel` privileges).

If you already initialized the distribution with another account, create the `echo` user inside WSL:

```bash
sudo useradd -m -G wheel echo
sudo passwd echo
```

Verify from PowerShell that connecting works without blocking prompts and points to `/home/echo`:

```powershell
wsl --distribution AlmaLinux-9 --user echo -- bash -lc 'whoami && echo $HOME'
```

Expected output:

```text
echo
/home/echo
```

---

## 4. Installing Packages and Tools in WSL

Open a shell inside `AlmaLinux-9` as the `echo` user:

```powershell
wsl --distribution AlmaLinux-9 --user echo
```

### 4.1. Repositories and Core Packages (Compilers, CMake, Ninja, Qt6, OpenSSL)

Enable the **EPEL** and **CRB** (CodeReady Builder) repositories, which are required on AlmaLinux 9 to install `ninja-build` and **Qt6** development packages:

```bash
sudo dnf install -y epel-release
sudo dnf config-manager --set-enabled crb
sudo dnf update -y
```

Next, install the build toolchain and required development libraries:

```bash
sudo dnf groupinstall -y "Development Tools"
sudo dnf install -y \
  cmake \
  ninja-build \
  openssl-devel \
  binutils \
  file \
  curl \
  fuse \
  fuse-libs \
  qt6-qtbase-devel \
  qt6-qtdeclarative-devel \
  qt6-qtsvg-devel \
  qt6-qttools-devel
```

> **Tip:** Add any extra `qt6-qt*-devel` modules used by your projects (e.g., `qt6-qtwebsockets-devel`, `qt6-qtnetworkauth-devel`, `qt6-qtwebengine-devel`, etc.).

Verify that `qmake6`, `ninja`, and the Qt6 CMake files exist at the exact paths expected by `Build.ps1`:

```bash
ls -l /usr/bin/qmake6 /usr/bin/ninja /usr/lib64/cmake/Qt6
```

### 4.2. Working Directory Layout in `/home/echo`

Create the directories expected by the script:

```bash
mkdir -p /home/echo/Projet
mkdir -p /home/echo/Tools/linuxdeploy
mkdir -p /home/echo/appimage-tools
```

### 4.3. Installing `linuxdeploy` and the Qt Plugin (`x86_64`)

`Build-Linux` invokes `/home/echo/Tools/linuxdeploy/usr/bin/linuxdeploy --appdir AppDir --plugin qt`.  
Because FUSE is not always enabled by default under WSL, extracting the AppImages into `/home/echo/Tools/linuxdeploy` ensures reliable execution without FUSE:

```bash
cd /tmp
curl -fLO https://github.com/linuxdeploy/linuxdeploy/releases/download/continuous/linuxdeploy-x86_64.AppImage
curl -fLO https://github.com/linuxdeploy/linuxdeploy-plugin-qt/releases/download/continuous/linuxdeploy-plugin-qt-x86_64.AppImage
chmod +x linuxdeploy-x86_64.AppImage linuxdeploy-plugin-qt-x86_64.AppImage

./linuxdeploy-x86_64.AppImage --appimage-extract
cp -r squashfs-root/* /home/echo/Tools/linuxdeploy/
rm -rf squashfs-root

./linuxdeploy-plugin-qt-x86_64.AppImage --appimage-extract
cp -r squashfs-root/* /home/echo/Tools/linuxdeploy/
rm -rf squashfs-root linuxdeploy-x86_64.AppImage linuxdeploy-plugin-qt-x86_64.AppImage
```

Verify that the binary runs properly:

```bash
/home/echo/Tools/linuxdeploy/usr/bin/linuxdeploy --list-plugins
```

---

## 5. Preparing the ARM64 Sysroot (`~/sysroot-aarch64`)

The `Build-Linux-Arm` function cross-compiles for `aarch64` using:

* `-DTARGET_ARM64=ON` (your project's CMake toolchain logic must handle this flag and point to an `aarch64-linux-gnu-gcc` / `g++` cross-compiler).
* `-DQT_HOST_PATH=/usr` and `-DQT_HOST_PATH_CMAKE_DIR=/usr/lib64/cmake` (the host `x86_64` Qt tools such as `moc`, `rcc`, and `uic`).
* `-DCMAKE_PREFIX_PATH=$HOME/sysroot-aarch64/usr`.

### 5.1. Host ARM64 Cross-Compiler

Install the `aarch64` cross-compilation toolchain on AlmaLinux 9 (or verify the toolchain referenced by `-DTARGET_ARM64=ON` in your `CMakeLists.txt`):

```bash
sudo dnf install -y gcc-aarch64-linux-gnu gcc-c++-aarch64-linux-gnu binutils-aarch64-linux-gnu
```

### 5.2. Expected Layout Inside `/home/echo/sysroot-aarch64`

Populate `/home/echo/sysroot-aarch64` (for example via `dnf --installroot=/home/echo/sysroot-aarch64 --forcearch=aarch64 ...` from AlmaLinux 9 ARM64 repositories or by syncing from an AlmaLinux 9 ARM64 system) so it matches this layout:

```text
/home/echo/sysroot-aarch64/
└── usr/
    ├── include/                  # System, OpenSSL, and Qt6 ARM64 headers
    ├── lib64/
    │   ├── cmake/Qt6/            # Qt6 ARM64 CMake config files
    │   ├── libssl.so*            # Required if using -OpenSSL
    │   ├── libcrypto.so*         # Required if using -OpenSSL
    │   ├── libQt6*.so.6          # Qt6 ARM64 shared libraries
    │   └── qt6/
    │       ├── plugins/          # platforms, imageformats, iconengines, styles, tls, etc.
    │       └── libexec/          # (Optional) QtWebEngineProcess
    └── share/
        └── qt6/                  # (Optional) resources/ and translations/qtwebengine_locales
```

> **Note on ARM64 AppImage Tools:** On the first run of `Build-Linux-Arm`, the script automatically downloads `appimagetool-x86_64.AppImage` and `runtime-aarch64` into `/home/echo/appimage-tools/`.

---

## 6. Required Structure for a Compatible Project

To be built with `Build.ps1`, an application repository must follow these conventions:

```text
MyProject/
├── CMakeLists.txt          # Defines APP_VERSION, APP_AUTHOR, APP_SUMMARY, and handles TARGET_ARM64
├── resources/
│   └── Icone.png           # Icon copied into build-linux/resources/Icone.png and build-linux-arm/resources/Icone.png
├── Installer/
│   └── setup.iss           # Inno Setup script (receives /dProjectName, /dProjectVersion, /dAppId)
└── AppId.txt               # (Auto-generated on the first Inno Setup build if missing)
```

### CMake Variables Read by `Build.ps1`

Define these variables in your `CMakeLists.txt` (default values are used if omitted):

```cmake
set(APP_VERSION "1.0.0")
set(APP_AUTHOR "Your Name")
set(APP_SUMMARY "Short description of the application")
```

---

## 7. Using the Script

From PowerShell, navigate to the root of your project repository and run `Build.ps1`:

```powershell
.\path\to\Build.ps1 -Target <Target> -ProjectName <ProjectName>
```

### Available Targets

| Target (`-Target`) | Windows | Inno Setup | Linux x64 AppImage | Linux ARM64 AppImage | OpenSSL |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `all_static` | Static | No | Dynamic | Dynamic | No |
| `all_dynamic` | Dynamic | Yes | Dynamic | Dynamic | No |
| `all_secure_dynamic` | Dynamic | Yes | Dynamic | Dynamic | Yes |

### Example

```powershell
.\Build.ps1 -Target all_secure_dynamic -ProjectName MyApplication
```

Once completed, the `Deploy/` folder will contain:

* `Deploy/Windows/MyApplication.exe` (+ Qt runtime DLLs via `windeployqt`)
* The Windows installer generated by `Installer/setup.iss`
* `Deploy/MyApplication-<version>-x64.AppImage`
* `Deploy/MyApplication-<version>-aarch64.AppImage`

---

## 8. Quick Environment Verification

Before running your first build, execute this diagnostic snippet in PowerShell to verify that all Windows and WSL prerequisites are properly configured:

```powershell
# 1. Check Windows paths
@(
  "C:\Qt\6.10.2\msvc2022_64",
  "C:\Qt\6.10.2\Static\msvc",
  "C:\dev\vcpkg\installed\x64-windows-static",
  "C:\Program Files (x86)\Inno Setup 6\ISCC.exe"
) | ForEach-Object {
  "{0,-52} : {1}" -f $_, (Test-Path $_)
}

# 2. Check WSL AlmaLinux-9 environment (echo user)
wsl --distribution AlmaLinux-9 --user echo -- bash -lc '
  echo "User: $(whoami) | HOME: $HOME"
  for bin in cmake ninja qmake6 openssl readelf file /home/echo/Tools/linuxdeploy/usr/bin/linuxdeploy; do
    printf "%-52s : %s\n" "$bin" "$(command -v "$bin" 2>/dev/null || echo MISSING)"
  done
  for dir in /home/echo/Projet /home/echo/appimage-tools /home/echo/sysroot-aarch64/usr/lib64/qt6/plugins; do
    printf "%-52s : %s\n" "$dir" "$([ -d "$dir" ] && echo OK || echo MISSING)"
  done
'
```
