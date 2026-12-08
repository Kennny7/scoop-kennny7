<div align="center">

# scoop-kennny7

**A personal Scoop bucket for installing and updating selected Windows applications**

*Curated application manifests by Kennny7*

<br />

<a href="https://github.com/Kennny7/scoop-kennny7/tree/main/bucket"><img src="https://img.shields.io/badge/Browse-Manifests-2563eb?style=for-the-badge" alt="Browse manifests" /></a>
<a href="https://github.com/Kennny7/sysmaint"><img src="https://img.shields.io/badge/Featured_App-SysMaint-0f766e?style=for-the-badge" alt="SysMaint project" /></a>
<a href="https://github.com/ScoopInstaller/Scoop"><img src="https://img.shields.io/badge/Package_Manager-Scoop-64748b?style=for-the-badge" alt="Scoop" /></a>

<br /><br />

![Platform](https://img.shields.io/badge/platform-Windows-0078D4)
![Manifest Format](https://img.shields.io/badge/manifests-JSON-64748b)
![Bucket](https://img.shields.io/badge/type-Scoop%20Bucket-5c4ee5)

</div>

---

## About

`scoop-kennny7` is a personal [Scoop](https://scoop.sh/) bucket containing JSON manifests for selected Windows applications and service utilities. It provides a consistent way to install and update the software included in the bucket, including Kennny7 projects such as SysMaint.

Instead of manually downloading release archives, extracting files, and managing executable paths, users can add this bucket to Scoop and install supported applications with a single command. Scoop uses each manifest to locate the application release, verify its download when a checksum is provided, and expose its command-line executables.

The repository is intended to grow as more applications and services are packaged for Scoop. Each application is maintained as an independent manifest under `bucket/`.

> [!NOTE]
> This repository contains Scoop manifests, not the application source code or the application binaries themselves. Downloads are served from the release locations declared in each manifest.

---

## Available Applications

| Application | Version | Package Platform | Description | Manifest | Upstream Project |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **SysMaint** | `0.1.1` | Windows x64 | Cross-platform system maintenance, security, and data recovery toolkit with a terminal interface and FastAPI microservice | [`sysmaint.json`](bucket/sysmaint.json) | [Kennny7/sysmaint](https://github.com/Kennny7/sysmaint) |

The catalog will be expanded as additional application manifests are added to the repository.

---

## Quick Start

### 1. Install Scoop

Scoop must be installed before adding this bucket. Follow the [official Scoop installation guide](https://github.com/ScoopInstaller/Install#readme) if it is not already available on your system.

### 2. Add the Kennny7 bucket

Open PowerShell and run:

```powershell
scoop bucket add kennny7 https://github.com/Kennny7/scoop-kennny7
```

### 3. Install an application

For example, install SysMaint:

```powershell
scoop install sysmaint
```

That is all that is required. Scoop downloads the release archive, checks the manifest's SHA-256 hash, extracts the application, and makes the declared executable available through Scoop's command shims.

> [!TIP]
> The bucket only needs to be added once. After that, install any application listed in the catalog by using its manifest name.

---

## Installation Workflow

The bucket acts as the distribution link between Scoop and the individual application releases. Application source code and release assets remain in their respective upstream repositories.

```mermaid
flowchart LR
    USER[User] --> CLI[Scoop CLI]
    CLI --> BUCKET[Kennny7 Bucket]
    BUCKET --> MANIFEST[JSON Manifest]
    MANIFEST --> RELEASE[Application Release]
    RELEASE --> VERIFY[Download and Hash Verification]
    VERIFY --> INSTALL[Extract and Register Executable]
    INSTALL --> RUN[Run Application]
```

For SysMaint, the manifest currently packages the **Windows x64 build**. It points to the versioned ZIP published in the [SysMaint GitHub Releases](https://github.com/Kennny7/sysmaint/releases) and declares `sysmaint.exe` as the executable exposed by Scoop. The SysMaint application itself is cross-platform, but this Scoop manifest does not currently package a Linux build.

---

## Usage Guides

The following examples use the currently available `sysmaint` manifest. Replace `sysmaint` with another manifest name as the catalog grows.

<details>
<summary><strong>1. Add the bucket and install SysMaint</strong></summary>

```powershell
# Register the bucket with Scoop
scoop bucket add kennny7 https://github.com/Kennny7/scoop-kennny7

# Search for the application
scoop search sysmaint

# Install SysMaint
scoop install sysmaint

# Check the installed applications
scoop list
```

</details>

<details>
<summary><strong>2. Launch SysMaint</strong></summary>

After installation, open PowerShell or Windows Terminal and run either command:

```powershell
# Launch the interactive terminal dashboard
sysmaint tui

# Start the SysMaint FastAPI microservice
sysmaint serve
```

The service's default command-line behavior and available options are documented in the [SysMaint User Guide](https://github.com/Kennny7/sysmaint/blob/main/USER_GUIDE.md).

</details>

<details>
<summary><strong>3. Update the bucket and installed applications</strong></summary>

```powershell
# Update Scoop and refresh configured buckets
scoop update

# Update SysMaint to the version available in the refreshed manifest
scoop update sysmaint

# Check for available application updates
scoop status
```

The SysMaint manifest includes GitHub-based `checkver` metadata for maintainers and a version-aware release URL under `autoupdate`. Publishing a newer SysMaint release does not by itself change the version installed by Scoop: the bucket manifest must first be updated with the new version, download URL, and matching SHA-256 hash.

</details>

<details>
<summary><strong>4. Inspect or uninstall an application</strong></summary>

```powershell
# Display manifest and package information
scoop info sysmaint

# Show the installed application list
scoop list

# Uninstall SysMaint
scoop uninstall sysmaint
```

Uninstalling an application does not remove the bucket configuration. The bucket can continue to be used for other applications.

</details>

---

## Repository Structure

```text
scoop-kennny7/
├── bucket/
│   └── sysmaint.json       # Scoop manifest for SysMaint
└── README.md               # Bucket overview and installation guide
```

Each application is represented by its own JSON manifest inside `bucket/`. The manifest filename is also the application name used with Scoop commands, without the `.json` extension.

For example:

```text
bucket/<application-name>.json
```

---

## About the SysMaint Manifest

The current `bucket/sysmaint.json` manifest contains the following package information:

| Manifest Field | Current Configuration |
| :--- | :--- |
| `version` | `0.1.1` |
| `description` | Cross-Platform System Maintenance, Security & Data Recovery Microservice by Kennny7 Microservices |
| `homepage` | [github.com/Kennny7/sysmaint](https://github.com/Kennny7/sysmaint) |
| `license` | `MIT` (application license declared by the manifest) |
| `architecture` | `64bit` |
| `download` | SysMaint v0.1.1 Windows x64 ZIP release |
| `checksum` | SHA-256 hash declared for the release archive |
| `executable` | `sysmaint.exe` |
| `version checking` | GitHub (`checkver`) |
| `autoupdate` | Version-aware GitHub release URL |

The manifest is intentionally small: it tells Scoop where to obtain the application and how to expose its executable. The application itself is documented and maintained in the [SysMaint repository](https://github.com/Kennny7/sysmaint).

<details>
<summary><strong>View the current SysMaint manifest</strong></summary>

```json
{
  "version": "0.1.1",
  "description": "Cross-Platform System Maintenance, Security & Data Recovery Microservice by Kennny7 Microservices",
  "homepage": "https://github.com/Kennny7/sysmaint",
  "license": "MIT",
  "architecture": {
    "64bit": {
      "url": "https://github.com/Kennny7/sysmaint/releases/download/v0.1.1/sysmaint-v0.1.1-windows-x64.zip",
      "hash": "9986E69835C8916B8C25796BE23193A95DFE6AAE25303E70C9CB71E4894E27AB"
    }
  },
  "bin": "sysmaint.exe",
  "notes": [
    "Run 'sysmaint tui' for the terminal dashboard or 'sysmaint serve' to start the microservice."
  ],
  "checkver": "github",
  "autoupdate": {
    "architecture": {
      "64bit": {
        "url": "https://github.com/Kennny7/sysmaint/releases/download/v$version/sysmaint-v$version-windows-x64.zip"
      }
    }
  }
}
```

</details>

---

## Adding More Applications

To publish another application through this bucket, add a new manifest under `bucket/` using the application's Scoop package name:

```text
bucket/
├── sysmaint.json
├── <application-one>.json
└── <application-two>.json
```

A good manifest should define the application's version, description, project homepage, license, supported architecture, download URL, and checksum. Add a `bin` entry when the package exposes a command that should be available on the user's `PATH`. Where upstream releases support predictable versioned downloads, include `checkver` and `autoupdate` configuration.

Before publishing a new or modified manifest, check the following:

- The JSON is valid and follows Scoop's manifest format.
- The download URL points to the intended release asset.
- The checksum matches the exact downloaded file.
- The declared executable path exists inside the extracted package.
- Installation and update commands work with a clean Scoop installation.
- The application catalog in this README reflects the new manifest.

For manifest fields and package behavior, refer to the [Scoop documentation](https://github.com/ScoopInstaller/Scoop/wiki) and the [Scoop manifest reference](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests).

---

## Useful Links

| Resource | Link |
| :--- | :--- |
| Scoop package manager | [ScoopInstaller/Scoop](https://github.com/ScoopInstaller/Scoop) |
| Scoop installation | [Official installation guide](https://github.com/ScoopInstaller/Install#readme) |
| Scoop bucket documentation | [Buckets](https://github.com/ScoopInstaller/Scoop/wiki/Buckets) |
| Scoop manifest documentation | [App manifests](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) |
| SysMaint source code | [Kennny7/sysmaint](https://github.com/Kennny7/sysmaint) |
| SysMaint releases | [GitHub Releases](https://github.com/Kennny7/sysmaint/releases) |
| SysMaint user guide | [USER_GUIDE.md](https://github.com/Kennny7/sysmaint/blob/main/USER_GUIDE.md) |
| Report a bucket issue | [GitHub Issues](https://github.com/Kennny7/scoop-kennny7/issues) |

---

<div align="center">

**scoop-kennny7**  
**Kennny7**

[Browse Manifests](https://github.com/Kennny7/scoop-kennny7/tree/main/bucket) | [SysMaint](https://github.com/Kennny7/sysmaint) | [Report an Issue](https://github.com/Kennny7/scoop-kennny7/issues)

</div>
