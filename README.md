<!-- markdownlint-disable-next-line first-line-heading no-inline-html  -->
<img align="left" width="128" height="128" src="README%20Resources/App%20Icon.png" alt="App Icon">

# MisCraft - performance tool to allow data exchanges



A Miscraft to allow data pooling performance.

![Example Screenshot](README%20Resources/Example.png)

## Features

- [x] List all available macOS:
  - Display names, versions, builds, release dates and sizes
  - Optionally show beta versions of macOS
  - Filter macOS versions that are compatible with the Mac the app is being run from
  - Export lists as **CSV**, **JSON**, **Property List** or **YAML**
- [x] Download available macOS Installers:
  - For Apple Silicon Macs:
    - Copy firmware URLs to clipboard
  - For Intel based Macs (Universal for macOS Big Sur and later):
    - Generate an Application Bundle (.app)
    - Generate a Disk Image (.dmg)
    - Generate a Bootable Disk Image (.iso)
      - For use with virtualization software (ie. Parallels Desktop, UTM, VMware Fusion, VirtualBox)
    - Generate a macOS Installer Package (.pkg)
      - Supports packages on **macOS Big Sur and newer** with a massive 12GB+ payload!
    - Optionally codesign Disk Images and macOS Installer Packages
    - Cache downloads to speed up build operations
  - Automatic retries for failed downloads!

**Note:** Depending on what **Mist** downloads, you may require allowing **Full Disk Access** for **Mist** via [System Settings]


## Build Requirements

- Swift **5.10** | Xcode **15.0**.
- Runs on macOS Monterey **12.0** and later.
