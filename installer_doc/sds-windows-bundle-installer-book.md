# Windows Bundle Installer Guide

This guide covers the **Datalogic Aladdin SDS Windows Bundle Installer** (`AladdinSDS_Bundle_Installer_<version>.exe`), an all-in-one setup executable built with NSIS (Nullsoft Scriptable Install System) that packages and deploys the full suite of Aladdin SDS components on Windows.

---

## 1. Overview & Bundled Components

The Windows Bundle Installer bundles and orchestrates the installation of four core components:

| Component | Embedded Installer Package | Description |
| :--- | :--- | :--- |
| **USB-COM Driver** | `Datalogic_USBComDriver_7.1.5_Windows_x64.msi` | Hardware virtual COM port driver for Datalogic handheld scanners and cradles. |
| **SDS Update Service** | `sds-update-service-<version>.msi` | Background service daemon responsible for firmware updates, manifests, and device staging. |
| **SDS Updater** | `SDSUpdater-<version>.msi` | Desktop GUI application interface for monitoring and managing software/firmware updates. |
| **Aladdin SDS Core** | `AladdinSDS-<version>.msi` | Core Aladdin SDS background service, device communications, and MQTT gateway client. |

---

## 2. Execution Behavior of Internal MSIs

To provide real-time feedback without interrupting the installation flow, **embedded MSI packages are executed with basic progress bars (`/qb! /norestart`) in GUI mode, or completely silent (`/qn /norestart`) in unattended mode (`/S`)**:

* **Live Installation Progress (`/qb!` in GUI mode):** Each component displays a native Windows Installer progress bar dialog showing actual actions (file copying, configuring services, starting daemons).
* **No Unnecessary Prompts or Cancels:** The `!` modifier suppresses the **Cancel** button, and wizard dialogs (Welcome, License, Next/Back) are entirely bypassed. Users cannot accidentally cancel mid-installation, and the progress window closes automatically upon completion.
* **Unattended Mode (`/qn` in `/S` mode):** When the bundle is launched with `/S`, all child MSIs automatically inherit silent execution (`/qn`), suppressing all progress windows and running completely headless.
* **Non-Interactive Background Deployment:** Each package is extracted to a secure temporary staging folder (`$PLUGINSDIR`) and launched sequentially via `msiexec`.
* **Reboot & Error Handling:**
  * If a component requires a restart, restarts are deferred (`/norestart`) until all components have finished installing.
  * If an installation error occurs, subsequent dependent component execution is halted cleanly.
* **Temporary Cleanup:** Extracted MSI payloads in `$PLUGINSDIR` are purged immediately after each component completes.

---

## 3. Installation Modes

### Interactive GUI Mode
Double-click `AladdinSDS_Bundle_Installer_<version>.exe` or execute from the command line:
```cmd
AladdinSDS_Bundle_Installer_<version>.exe
```
1. **Welcome Screen:** Displays setup information.
2. **Installation Directory:** Choose the base installation path (default: `C:\Program Files\Datalogic\AladdinSDS-Bundle`).
3. **Component Selection:** Choose which components to install:
   - *USB-COM Driver (7.1.5)* (optional, unselected by default)
   - *SDS Updater & SDS Update Service* (selected by default)
   - *Aladdin SDS* (selected by default)
4. **Installation Options (Edge Gateway Configuration & Clean Install):**
   * **Datalogic Edge Gateway IP address or hostname:**
     * *Fresh Installation:* The input field is **empty** by default.
       * Leave blank: Both services default to `localhost`.
       * Enter IP or Hostname (e.g. `192.168.1.100` or `edge-gateway.local`): The address will be configured across both services.
     * *Upgrade / Re-installation:* The installer automatically scans for existing settings and **pre-populates** the input field with your current Edge Gateway address.
       * Leave unchanged: Preserves your existing Edge Gateway address.
       * Enter a new value: Updates both services to the new address.
       * Clear the field (blank): Leaves existing settings untouched.
   * **Remove all previous installation data before installing (`CLEANINSTALL`):**
     * *Unchecked (default):* Keeps existing configurations, logs, and state files.
     * *Checked:* Skips `config.toml` preservation and deletes previous Aladdin SDS installation directories, configurations, packages, and logs for a completely clean installation.
   * *Automatic Bypass:* If neither Aladdin SDS nor SDS Update Service is selected on the Components page, this screen is automatically skipped (and the Clean Install checkbox is disabled if Aladdin SDS is unselected).
5. **Installation Progress:** The bundle installer tracks and displays progress. Underneath, each selected component shows a clean, non-interactive Windows Installer progress bar (`/qb!`) with no Cancel button.
6. **Finish Screen:** Reports completion. If any component required a restart, the Finish screen notifies the user and lets them choose between **Reboot now** and **I want to manually reboot later** (selected by default).

### Silent / Unattended Mode (`/S`)
For automated deployments via administrative scripts or enterprise management tools (such as Microsoft SCCM, Microsoft Intune, or Group Policy), run the bundle executable with the standard NSIS silent switch `/S`.

> [!NOTE]
> Because the installer is compiled as a Windows GUI application, executing it directly in an interactive console will launch it as a background process and immediately return the shell prompt. To ensure your terminal or deployment script **waits until all child components have completely finished installing**, use `Start-Process ... -Wait` in PowerShell or `start /wait` in CMD.

#### A. PowerShell (Recommended for Administrators & Automation Scripts)
```powershell
# Standard silent installation (SDS Update Service, SDS Updater, and Aladdin SDS Core; skips USB-COM Driver):
$process = Start-Process -FilePath ".\AladdinSDS_Bundle_Installer_<version>.exe" -ArgumentList "/S" -Wait -PassThru
Write-Host "Exit Code: $($process.ExitCode)"

# Full silent installation including USB-COM Driver (all 4 components):
$process = Start-Process -FilePath ".\AladdinSDS_Bundle_Installer_<version>.exe" -ArgumentList "/S", "/INSTALL_DRIVER" -Wait -PassThru
Write-Host "Exit Code: $($process.ExitCode)"

# Silent installation with custom Edge Gateway IP / Hostname:
$process = Start-Process -FilePath ".\AladdinSDS_Bundle_Installer_<version>.exe" -ArgumentList "/S", "/EDGE_HOST=192.168.1.100" -Wait -PassThru
Write-Host "Exit Code: $($process.ExitCode)"

# Silent clean installation (wipes previous Aladdin SDS data/config):
$process = Start-Process -FilePath ".\AladdinSDS_Bundle_Installer_<version>.exe" -ArgumentList "/S", "/CLEANINSTALL" -Wait -PassThru
Write-Host "Exit Code: $($process.ExitCode)"
```

#### B. Command Prompt (CMD / Batch Scripts)
```cmd
REM Standard silent installation (skips USB-COM Driver by default):
start /wait "" AladdinSDS_Bundle_Installer_<version>.exe /S
echo Exit Code: %ERRORLEVEL%

REM Full silent installation including USB-COM Driver (all 4 components):
start /wait "" AladdinSDS_Bundle_Installer_<version>.exe /S /INSTALL_DRIVER
echo Exit Code: %ERRORLEVEL%

REM Silent installation with custom Edge Gateway IP / Hostname:
start /wait "" AladdinSDS_Bundle_Installer_<version>.exe /S /EDGE_HOST="192.168.1.100"
echo Exit Code: %ERRORLEVEL%

REM Silent clean installation (wipes previous Aladdin SDS data/config):
start /wait "" AladdinSDS_Bundle_Installer_<version>.exe /S /CLEANINSTALL
echo Exit Code: %ERRORLEVEL%
```

#### C. Enterprise Distribution Platforms (Microsoft SCCM / Microsoft Intune)
In SCCM or Microsoft Intune (Win32 App), the deployment agent invokes the executable directly via the Windows `CreateProcess` API and automatically monitors the process handle until all internal installations complete:
```cmd
AladdinSDS_Bundle_Installer_<version>.exe /S /EDGE_HOST="192.168.1.100"
```
To include the USB-COM Driver in the silent deployment, append `/INSTALL_DRIVER`:
```cmd
AladdinSDS_Bundle_Installer_<version>.exe /S /INSTALL_DRIVER /EDGE_HOST="192.168.1.100"
```

#### Silent Mode Execution Details:
* Runs completely in the background without displaying any GUI dialogs or popups (`MessageBox` calls are suppressed).
* By default, `/S` installs **SDS Update Service, SDS Updater, and Aladdin SDS Core** sequentially and silently with `/qn /norestart` (USB-COM Driver is skipped by default, matching Interactive GUI mode). Pass `/INSTALL_DRIVER` (aliases: `/WITH_DRIVER`, `/INSTALL_DRIVER=1`) to install **all four components** including **USB-COM Driver (7.1.5)**.
* When `EDGE_HOST` is supplied on the CLI, it is automatically forwarded to both `sds-update-service.msi` and `AladdinSDS.msi`.
* Pass `/CLEANINSTALL` (aliases: `/CLEANINSTALL=1`, `CLEANINSTALL=1`) to wipe previous Aladdin SDS configuration, packages, and logs before installing.
* Reboots are deferred to the host system.
* **Automatic Verbose MSI Logging (`/l*v`):**
  * Silent installations automatically create and output verbose Windows Installer logs to `%ProgramData%\Datalogic\logs` (`C:\ProgramData\Datalogic\logs\`).
  * Each component writes to its own timestamped log file sharing the same bundle execution session timestamp:
    * `install-driver_<YYYYMMDD_HHMMSS>.log` (Datalogic USB-COM Driver, when `/INSTALL_DRIVER` is specified)
    * `install-sds-update-service_<YYYYMMDD_HHMMSS>.log` (Datalogic SDS Update Service)
    * `install-sds-updater_<YYYYMMDD_HHMMSS>.log` (Datalogic SDS Updater GUI)
    * `install-aladdin-sds_<YYYYMMDD_HHMMSS>.log` (Datalogic Aladdin SDS Core)
  * Allows administrators to remotely diagnose deployment or service configuration issues on headless endpoints.
  * Verify generated install logs in PowerShell:
    ```powershell
    Get-ChildItem "$env:ProgramData\Datalogic\logs\install-*.log" | Select-Object Name, Length, LastWriteTime
    ```
* **Standard Enterprise Return Codes:**
  * `0`: Installation completed successfully (no restart required).
  * `3010`: Installation completed successfully, but a system restart is required (`ERROR_SUCCESS_REBOOT_REQUIRED`).
  * `1603` (or child MSI return code): Installation failed or cancelled (`ERROR_INSTALL_FAILURE`). Headless deployment agents will register the failure immediately without hanging.

---

## 4. Configuration & Upgrade Preservation

The bundle installer protects user configurations across uninstalls and upgrades:
* **Aladdin SDS Configuration:** Preserves `C:\ProgramData\Datalogic\AladdinSDS\config.toml` across re-installs and upgrades. When an Edge address is provided, only `host = "..."` under `[edge]` is updated; all other ports, intervals, and comments remain intact.
* **SDS Update Service Configuration:** Preserves `C:\ProgramData\Datalogic\sds-update-service\config.toml` intact across upgrades. When an Edge address is provided, only `ip = "..."` under `[edge]` is updated.
* **Version Update:** The bundle updates the version string in `config.toml` while keeping all custom settings, communication filters, and ports untouched.

---

## 5. Uninstallation

The bundle installs a unified uninstaller executable to `C:\Program Files\Datalogic\AladdinSDS-Bundle\Uninstall.exe` and registers it in Windows **Installed Apps / Add or Remove Programs** (`HKLM\Software\Microsoft\Windows\CurrentVersion\Uninstall\Aladdin SDS`).

### A. Interactive GUI Uninstallation
Launch `Uninstall.exe` directly or click **Uninstall** in Windows Settings:
1. **Confirmation Screen:** Informs the user about the uninstallation of Aladdin SDS and its components.
2. **Component Selection Screen (`MUI_UNPAGE_COMPONENTS`):** All components are checked by default:
   - `[X] Aladdin SDS Core`
   - `[X] SDS Updater & SDS Update Service`
   - `[X] Datalogic USB-COM Driver`
   *(Desktop administrators or field engineers may uncheck the USB-COM Driver if barcode scanners or POS checkout software on the machine require it).*
3. **Execution & Progress:** Components are removed sequentially in reverse dependency order (Core -> Updater -> Update Service -> Driver).
4. **Finish Screen:** Reports completion and deferred restart status if required.

### B. Unattended Silent Uninstallation (`/S`)
For automated enterprise deprovisioning and fleet management via Microsoft SCCM, Microsoft Intune, PsExec, or remote PowerShell:

#### PowerShell Examples
```powershell
# Default: Uninstalls ALL components (Core, Updater, Update Service, and Driver):
$p = Start-Process -FilePath "C:\Program Files\Datalogic\AladdinSDS-Bundle\Uninstall.exe" -ArgumentList "/S" -Wait -PassThru
Write-Host "Uninstall Exit Code: $($p.ExitCode)"

# Safe POS Removal: Uninstalls services but PRESERVES the USB-COM Driver:
$p = Start-Process -FilePath "C:\Program Files\Datalogic\AladdinSDS-Bundle\Uninstall.exe" -ArgumentList "/S", "/KEEP_DRIVER" -Wait -PassThru
Write-Host "Uninstall Exit Code: $($p.ExitCode)"

# Selective: Remove ONLY the Core application (preserves Updater and Driver):
$p = Start-Process -FilePath "C:\Program Files\Datalogic\AladdinSDS-Bundle\Uninstall.exe" -ArgumentList "/S", "/ONLY_CORE" -Wait -PassThru
Write-Host "Uninstall Exit Code: $($p.ExitCode)"
```

#### Command Prompt (CMD) Examples
```cmd
REM Default: Uninstalls ALL components:
start /wait "" C:\Program Files\Datalogic\AladdinSDS-Bundle\Uninstall.exe" /S
echo Uninstall Exit Code: %ERRORLEVEL%

REM Safe POS Removal: Preserves the USB-COM Driver for active scanners:
start /wait "" "C:\Program Files\Datalogic\AladdinSDS-Bundle\Uninstall.exe" /S /KEEP_DRIVER
echo Uninstall Exit Code: %ERRORLEVEL%
```

---

### C. Uninstaller Command-Line Arguments & Rationale

To support complex enterprise retail environments and prevent unintended system disruption, the uninstaller provides targeted command-line switches:

| Argument | Aliases Supported | Target Removed | Retained Components | Primary Use Case & Rationale |
| :--- | :--- | :--- | :--- | :--- |
| **`/S`** | - | All (default) | None | **Silent Mode:** Suppresses all dialogs, wizards, and message boxes for headless execution in SCCM, Intune, or scripts. |
| **`/KEEP_DRIVER`** | `/NO_DRIVER`<br>`/REMOVE_DRIVER=0` | Core, Updater, Update Service | **Datalogic USB-COM Driver** | **Hardware Protection:** Protects active barcode scanners in POS environments. *(See detailed rationale below)*. |
| **`/ONLY_CORE`** | - | Core only | **Updater, Update Service, Driver** | **Component Maintenance:** Strips only the Aladdin SDS Core service (e.g. for re-install or rollback) without killing the Updater service managing it. |
| **`/ONLY_UPDATER`** | - | Updater & Update Service | **Core, Driver** | **Change Freeze Compliance:** Removes background auto-update services during seasonal retail change freezes while leaving scanner configuration operational. |

#### Detailed Rationale for `/KEEP_DRIVER` (Hardware Protection)
In enterprise retail and Point of Sale (POS) environments:
1. **Shared Hardware Driver:** The Datalogic USB-COM driver is a kernel-mode device driver. Multiple applications on the same terminal frequently depend on it: POS checkout software (e.g., NCR, Toshiba, Oracle Retail), OPOS/JPOS driver layers, and legacy scanner configuration tools.
2. **Preventing Lane Outages:** If the Aladdin SDS bundle uninstaller automatically removed the USB-COM driver when decommissioning or resetting Aladdin SDS, the physical cash register barcode scanner would immediately disconnect and fail, halting store checkout operations.
3. **Scripting Flexibility:** Deployment tools have different convention preferences. The uninstaller accepts `/KEEP_DRIVER` (descriptive switch), `/NO_DRIVER` (concise switch), or `/REMOVE_DRIVER=0` (MSI property-style syntax) to fit standard enterprise packaging templates.

---

### D. Uninstallation Logging & Return Codes

* **Verbose Logs (`%ProgramData%\Datalogic\logs\`):** In silent mode (`/S`), uninstallation actions automatically output timestamped verbose logs:
  * `uninstall-aladdin-sds_<timestamp>.log`
  * `uninstall-sds-updater_<timestamp>.log`
  * `uninstall-sds-update-service_<timestamp>.log`
  * `uninstall-driver_<timestamp>.log`
* **Enterprise Exit Codes:**
  * `0`: All requested components uninstalled successfully (`ERROR_SUCCESS`).
  * `3010`: Uninstallation completed successfully, system restart required (`ERROR_SUCCESS_REBOOT_REQUIRED`).
  * `1603` (or child MSI return code): An error occurred during uninstallation (`ERROR_INSTALL_FAILURE`). Headless deployment tools immediately capture this without hanging.
  * `uninstall-driver_<timestamp>.log`
* **Enterprise Exit Codes:**
  * `0`: All requested components uninstalled successfully.
  * `3010`: Uninstallation completed successfully, system restart required (`ERROR_SUCCESS_REBOOT_REQUIRED`).
  * `1603` (or child MSI error code): An error occurred during uninstallation (`ERROR_INSTALL_FAILURE`).
