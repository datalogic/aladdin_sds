# SUSE Bundle Installer Guide

This guide covers the **Datalogic Aladdin SDS SUSE Bundle Installer** (`AladdinSDS_Bundle_Installer_<version>_SuSE.run`), a self-extracting shell installer that bundles and deploys the full suite of Aladdin SDS RPM packages on SUSE Linux Enterprise Server (SLES), openSUSE Leap/Tumbleweed, Red Hat Enterprise Linux (RHEL), Fedora, and CentOS/Rocky systems.

---

## 1. Overview & Bundled Components

The SUSE Bundle Installer packages and deploys three core components:

| Component | Embedded RPM Package | Description |
| :--- | :--- | :--- |
| **SDS Update Service** | `sds-update-service-<version>-<release>.x86_64.rpm` | Background daemon responsible for firmware updates, manifests, and device staging. |
| **SDS Updater** | `sds-updater-<version>-<release>.x86_64.rpm` | Desktop GUI application interface for monitoring and managing software/firmware updates. |
| **Aladdin SDS Core** | `aladdin-sds-<version>-<release>.x86_64.rpm` | Core Aladdin SDS background service, device communications, and MQTT gateway client. |

The installer automatically detects the appropriate RPM package manager available on your system, prioritizing `zypper` (primary on SUSE/openSUSE), with automatic fallback to `dnf` (Fedora/RHEL 8+), `yum` (CentOS/RHEL 7), or direct `rpm -Uvh`.

---

## 2. Interactive Installation Mode

Launch the installer in terminal with `sudo`:

```bash
chmod +x AladdinSDS_Bundle_Installer_<version>_SuSE.run
sudo ./AladdinSDS_Bundle_Installer_<version>_SuSE.run
```

The interactive wizard guides you step-by-step:
1. **Component Selection:**
   * `Install Aladdin SDS? [y/n]`
   * `Install SDS Update Service with SDS Updater GUI? [y/n]`
2. **Edge Gateway Configuration:**
   * **Fresh Install:** Prompts:
     `Configure Datalogic Edge Gateway IP or hostname [optional, press Enter for 'localhost']:`
     * Press Enter to leave default (`localhost`).
     * Enter an address (e.g. `192.168.1.100`) to configure both services.
   * **Upgrade / Re-install:** If an existing custom address is detected in `/opt/AladdinSDS/config.toml` or `/var/lib/datalogic/sds-update-service/config.toml`, prompts:
     `Current Edge Gateway address detected: <detected_address>`
     `Configure Datalogic Edge Gateway IP or hostname [press Enter to keep '<detected_address>']:`
     * Press Enter to preserve your existing Edge Gateway address.
     * Enter a new address to update both services.
3. **Clean Install (when Aladdin SDS is selected):**
   * Prompts: `Remove all previous Aladdin SDS installation data before installing? [y/n]:`
   * Enter `n` to preserve existing configurations, logs, and packages; enter `y` to erase `/opt/AladdinSDS` data before installing.
4. **Execution:** Automatically installs selected RPM packages and applies the configuration before starting systemd daemons.

---

## 3. Silent / Unattended Installation (CLI)

For automated provisioning via Ansible, Puppet, SaltStack, cloud-init, CI/CD pipelines, or Docker, pass `--silent` (or `-y`) with `EDGE_HOST`:

### Silent Install with `EDGE_HOST` Argument
```bash
# Silent installation with custom Edge Gateway IP or hostname:
sudo ./AladdinSDS_Bundle_Installer_<version>_SuSE.run --silent EDGE_HOST="192.168.1.100"

# Using -y flag:
sudo ./AladdinSDS_Bundle_Installer_<version>_SuSE.run -y EDGE_HOST="edge-server.datalogic.local"
```

### Silent Install via Environment Variable
```bash
# Direct environment variable:
sudo EDGE_HOST="192.168.1.100" ./AladdinSDS_Bundle_Installer_<version>_SuSE.run --silent

# Exported in automation scripts:
export EDGE_HOST="192.168.1.100"
sudo -E ./AladdinSDS_Bundle_Installer_<version>_SuSE.run --silent
```

### Silent Install without `EDGE_HOST` (Default / Preservation)
```bash
sudo ./AladdinSDS_Bundle_Installer_<version>_SuSE.run --silent
```
* **Fresh Install:** Defaults to `localhost` in both services.
* **Upgrade:** Preserves your existing Edge Gateway configurations intact.

### Silent Clean Install (`CLEAN_INSTALL=1` / `--clean-install`)
```bash
# Via CLI argument:
sudo ./AladdinSDS_Bundle_Installer_<version>_SuSE.run --silent --clean-install
# or
sudo ./AladdinSDS_Bundle_Installer_<version>_SuSE.run --silent CLEAN_INSTALL=1

# Via environment variable:
sudo CLEAN_INSTALL=1 ./AladdinSDS_Bundle_Installer_<version>_SuSE.run --silent
```
* Erases existing Aladdin SDS runtime data under `/opt/AladdinSDS` (`config.toml`, logs, packages) before installing fresh files.

---

## 4. Configuration & Upgrade Preservation

The bundle installer protects user configurations across package upgrades:
* **Aladdin SDS:** Updates `host = "<value>"` under `[edge]` in `/opt/AladdinSDS/config.toml`. All custom telemetry intervals, serial port mappings, and logging configs are 100% preserved.
* **SDS Update Service:** Updates `ip = "<value>"` under `[edge]` in `/var/lib/datalogic/sds-update-service/config.toml`.
* Configuration updates take place in RPM post-install scriptlets **before** systemd services are started/restarted, ensuring immediate connectivity on initial startup.
