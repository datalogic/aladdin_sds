# Ubuntu Bundle Installer Guide

This guide covers the **Datalogic Aladdin SDS Ubuntu Bundle Installer** (`AladdinSDS_Bundle_Installer_<version>_Ubuntu.run`), a self-extracting shell installer that bundles and deploys the full suite of Aladdin SDS Debian packages on Ubuntu, Debian, and Mint systems.

---

## 1. Overview & Bundled Components

The Ubuntu Bundle Installer packages and deploys three core components:

| Component | Embedded Debian Package | Description |
| :--- | :--- | :--- |
| **SDS Update Service** | `sds-update-service_<version>_amd64.deb` | Background daemon responsible for firmware updates, manifests, and device staging. |
| **SDS Updater** | `sds-updater_<version>_amd64.deb` | Desktop GUI application interface for monitoring and managing software/firmware updates. |
| **Aladdin SDS Core** | `aladdin-sds_<version>_amd64.deb` | Core Aladdin SDS background service, device communications, and MQTT gateway client. |

---

## 2. Interactive Installation Mode

Launch the installer in terminal with `sudo`:

```bash
chmod +x AladdinSDS_Bundle_Installer_<version>_Ubuntu.run
sudo ./AladdinSDS_Bundle_Installer_<version>_Ubuntu.run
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
   * **Upgrade / Re-install:** If an existing custom address is detected, prompts:
     `Current Edge Gateway address detected: <detected_address>`
     `Configure Datalogic Edge Gateway IP or hostname [press Enter to keep '<detected_address>']:`
     * Press Enter to preserve your existing Edge Gateway address.
     * Enter a new address to update both services.
3. **Clean Install (when Aladdin SDS is selected):**
   * Prompts: `Remove all previous Aladdin SDS installation data before installing? [y/n]:`
   * Enter `n` to preserve existing configurations, logs, and packages; enter `y` to erase `/opt/AladdinSDS` data before installing.
4. **Execution:** Automatically installs selected components and applies the configuration before starting systemd daemons.

---

## 3. Silent / Unattended Installation (CLI)

For automated provisioning via Ansible, Puppet, SaltStack, cloud-init, CI/CD pipelines, or Docker, pass `--silent` (or `-y`) with `EDGE_HOST`:

### Silent Install with `EDGE_HOST` Argument
```bash
# Silent installation with custom Edge Gateway IP or hostname:
sudo ./AladdinSDS_Bundle_Installer_<version>_Ubuntu.run --silent EDGE_HOST="192.168.1.100"

# Using -y flag:
sudo ./AladdinSDS_Bundle_Installer_<version>_Ubuntu.run -y EDGE_HOST="edge-server.datalogic.local"
```

### Silent Install via Environment Variable
```bash
# Direct environment variable:
sudo EDGE_HOST="192.168.1.100" ./AladdinSDS_Bundle_Installer_<version>_Ubuntu.run --silent

# Exported in automation scripts:
export EDGE_HOST="192.168.1.100"
sudo -E ./AladdinSDS_Bundle_Installer_<version>_Ubuntu.run --silent
```

### Silent Install without `EDGE_HOST` (Default / Preservation)
```bash
sudo ./AladdinSDS_Bundle_Installer_<version>_Ubuntu.run --silent
```
* **Fresh Install:** Defaults to `localhost` in both services.
* **Upgrade:** Preserves your existing Edge Gateway configurations intact.

### Silent Clean Install (`CLEAN_INSTALL=1` / `--clean-install`)
```bash
# Via CLI argument:
sudo ./AladdinSDS_Bundle_Installer_<version>_Ubuntu.run --silent --clean-install
# or
sudo ./AladdinSDS_Bundle_Installer_<version>_Ubuntu.run --silent CLEAN_INSTALL=1

# Via environment variable:
sudo CLEAN_INSTALL=1 ./AladdinSDS_Bundle_Installer_<version>_Ubuntu.run --silent
```
* Erases existing Aladdin SDS runtime data under `/opt/AladdinSDS` (`config.toml`, logs, packages) before installing fresh files.

---

## 4. Configuration & Upgrade Preservation

The bundle installer protects user configurations across package upgrades:
* **Aladdin SDS:** Updates `host = "<value>"` under `[edge]` in `/opt/AladdinSDS/config.toml`. All custom telemetry intervals, serial port mappings, and logging configs are 100% preserved.
* **SDS Update Service:** Updates `ip = "<value>"` under `[edge]` in `/var/lib/datalogic/sds-update-service/config.toml`.
* Configuration updates take place **before** systemd services are started/restarted, ensuring immediate connectivity on initial startup.
