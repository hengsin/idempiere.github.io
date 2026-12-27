---
sidebar_label: Extension Management
sidebar_position: 1
description: It provides a centralized service to discover, validate, install, and update OSGi-based plugins and database extensions directly within the iDempiere environment.
---
# iDempiere Extension Management

* **Goal:** Technical  
* **Developer:** [hengsin](https://github.com/hengsin)([TrekGlobal](https://www.trekglobal.com/))
* **Feature Ticket:** [IDEMPIERE-6908](https://idempiere.atlassian.net/browse/IDEMPIERE-6908), [IDEMPIERE-7276](https://idempiere.atlassian.net/browse/IDEMPIERE-7276)

## Features

* **Centralized Registry:** Tracks all installed extensions and their current versions.
* **Dependency Resolution:** Automatically validates requirements and dependencies before installation.
* **Extension Lifecycle Control:** Provides services to install, uninstall, enable and disable dynamically.
* **Metadata Integration:** Parses and processes `metadata.json` and `info.md` files to provide a rich UI experience for administrators.
* **Secure Downloads:** Manages secure retrieval of artifacts from remote repositories and enforces mandatory SHA-256 verification before OSGi bundle installation.
* **OSGi Console Commands:** Manage extensions interactively from the Equinox OSGi console (`extlist`, `extinfo`, `extinstall`, `extupdate`, `extenable`, `extdisable`, `extuninstall`).
* **Startup Provisioning:** Declaratively install or update extensions in dependency order on server startup using `IDEMPIERE_INSTALL_EXTENSIONS`, running synchronously in fail-fast mode by default (configurable via `IDEMPIERE_INSTALL_EXTENSIONS_FAIL_FAST`).


## Changes

* **New Metadata Tables:**
   - `AD_Extension`: to store name, id, version and metadata of an extension. This includes external and bundled extensions (differentiated by the `bundled` flag).
   - `AD_ExtensionEntity`: to store database entity that belongs to an extension. This is used to disable/enable the corresponding database entities when user disables/enables/uninstalls an extension.
* **New Form:**
   - `Extension Management`: Form to browse and manage extensions from remote extension repository, extensions that have been installed locally and extensions that's bundled with the application. 
* **New Window:**
  - `Extension Registry`: Window to view and manage `AD_Extension` and `AD_ExtensionEntity`.
* **New Process:**
  - `Install Extension`: Install remote extension.
  - `Uninstall Extension`: Uninstall locally installed extension.
  - `Disable Extension`: Disable installed extension.
  - `Enable Extension`: Enable an extension that have been disabled.
  - Invoke from the `Extension Management`  form or `Extension Registry` window.
* **System Properties:**
   - `IDEMPIERE_EXTENSION_REPOSITORY`: Optional extension repository URL pointing to a compatible `index.json`.
   - `IDEMPIERE_INSTALL_EXTENSIONS`: Optional comma-separated list of extensions to install or update in dependency order on server startup.
   - `IDEMPIERE_INSTALL_EXTENSIONS_FAIL_FAST`: Optional boolean (`true`/`false`, default `true`) controlling whether startup provisioning runs synchronously and aborts server boot on failure, or runs asynchronously (`false`) and logs errors without blocking startup.
* **OSGi Console Commands (`ExtensionConsoleProvider`):** Registers Equinox `CommandProvider` commands (`extlist`, `extinfo`, `extinstall`, `extupdate`, `extenable`, `extdisable`, `extuninstall`) running under System Tenant (`AD_Client_ID=0`) context.
* **Mandatory SHA-256 Verification:** Requires a valid 64-character hexadecimal `sha256` hash for every downloadable bundle (with `downloadUrl`) in `metadata.json` and verifies the hash before OSGi bundle installation.
* **Default Extension Repository:**  
   - https://github.com/idempiere/idempiere-extension-repository/
   - See README.md at the site on how to submit new extension.
   - Structure and metadata of an extension: https://github.com/hengsin/idempiere-extension-repository-template/blob/main/extension-spec.md
* **Extension Repository Template:** 
   - https://github.com/hengsin/idempiere-extension-repository-template/ 
   - Template to create a new extension repository.

## Usage & Configuration

* **Configuration:**
    1. Configure the **Extension Provider URL** using the `IDEMPIERE_EXTENSION_REPOSITORY` System Property to point to a compatible metadata repository. For local development/testing, you can use `file:///path/to/your/extension-repository/` instead of a remote repository hosted at GitHub.com.
    2. Access the configured extension repository via the **Extension Management** form.
    3. View and manage installed extensions at the **Extension Registry** window.
* **Extension Management Form:** 
    - Left Pane: 
      - Extension Repository: list extensions hosted in the configured extension repository.
      - Installed Extension: list extensions that have been installed locally.
      - Filter text input: filter extensions by name or description. Use tag:`{filter text}` to filter by tags and category:`{filter text}` to filter by categories.
    - Right Pane:
      - Toolbar to install, uninstall, enable or disable an extension.
      - Download button to download an extension as an archive with .idext extension.
      - Registry button to open the corresponding extension record in the Extension Registry window.
      - Content area to display the details and change log (if available) of the selected extension.
      - The content area includes a right sidebar to show some metadata of the selected extension.
* **Extension Form: Browse Available Extensions**
![Extension Form: Browse Available Extensions](/img/docs/new-features/ExtensionForm_Browse_Available_Extension.png)

* **Extension Form: Browse Installed Bundled Extensions**
![Extension Form:Browse Installed Bundled Extension](/img/docs/new-features/ExtensionForm_Browse_Installed_Bundled_Extension.png)

* **Extension Form: Browse Installed External Extensions**
![Extension Form:Browse Installed External Extension](/img/docs/new-features/ExtensionForm_Browse_Installed_External_Extension.png)

* **Extension Registry Window:**
   - View and manage installed extension.
   - Header: Installed extension details (`AD_Extension`) .
   - Detail: Database entities that are managed by an extension (`AD_ExtensionEntity`).
   - Gear Dropdown: list of actions that can be applied to an extension (install, uninstall, disable or enable).

* **Extension Registry Window: Bundled Extension**
![Extension Registry: Bundled Extension](/img/docs/new-features/ExtensionRegistry_Bundled_Extension.png)

* **Extension Registry: External Extension**
![Extension Registry: External Extension](/img/docs/new-features/ExtensionRegistry_External_Extension.png)

## OSGi console commands

Administrators can manage extensions from the Equinox OSGi console using the following commands. All commands run under the "System" Tenant (`AD_Client_ID=0`) context.

| Command | Description |
| --- | --- |
| `extlist [repo\|installed]` | Lists repository and installed extensions. Defaults to both when no argument is given. When `IDEMPIERE_EXTENSION_REPOSITORY` is unset, prints a notice instead of an error. |
| `extinfo <id>` | Shows metadata, version, state, `idempiereVersion`, bundles, and dependencies for an extension. |
| `extinstall <id\|url> [version]` | Installs an extension from `IDEMPIERE_EXTENSION_REPOSITORY` (selecting the highest version if omitted) or from a direct `http(s)://` metadata URL. Also accepts `file:` metadata URLs when `IDEMPIERE_EXTENSION_REPOSITORY` uses `file:`. Updates when a newer version is requested, reinstalls or upgrades when the extension is currently disabled, and repairs missing OSGi bundles when the same version is already recorded as installed. |
| `extupdate <id> [version]` | Updates an already-installed extension to the latest or specified version from the repository. |
| `extenable <id>` | Enables and starts a disabled extension. |
| `extdisable <id>` | Verifies that no active extension depends on it, then disables and stops an installed extension. |
| `extuninstall <id>` | Verifies that the extension is not bundled and has no active dependents, then uninstalls it. |

## Startup provisioning

For automated and containerized deployments, iDempiere can install or update extensions on server startup without opening the UI or an OSGi console port. Both settings can be passed as JVM system properties (`-D...`) or environment variables.

| Property / environment variable | Default | Description |
| --- | --- | --- |
| `IDEMPIERE_INSTALL_EXTENSIONS` | unset | Comma-separated list of `<id>`, `<id>:<version>`, or direct `http(s)://` metadata URLs. Direct `file:` metadata URLs are also accepted when `IDEMPIERE_EXTENSION_REPOSITORY` starts with `file:`. |
| `IDEMPIERE_INSTALL_EXTENSIONS_FAIL_FAST` | `true` | When `true` (default), provisioning runs synchronously on `SERVER_START` and aborts server boot on the first resolution, dependency-cycle, or installation error. Set to `false` to run asynchronously after `SERVER_START` and log per-extension failures without blocking startup. |

Example configuration:

```bash
IDEMPIERE_EXTENSION_REPOSITORY=https://github.com/idempiere/idempiere-extension-repository
IDEMPIERE_INSTALL_EXTENSIONS=com.example.extA,com.example.extB:1.2.0
# Optional: set to false to log failures without aborting server startup
IDEMPIERE_INSTALL_EXTENSIONS_FAIL_FAST=false
```

Startup provisioning resolves the requested extensions, sorts them topologically by declared `dependencies`, and applies the following state rules:

* **Not installed or Error:** Validates compatibility and SHA-256 hashes, then installs and starts the extension.
* **Installed:** Updates when the target version is newer than the installed version (uninstalling previous bundles after validation succeeds). Repairs missing OSGi bundles on the current node when the target version matches the installed version. Skips when the target version is older.
* **Disabled, Uninstalled, or Installing:** Skipped during startup to respect administrator actions and avoid conflicting with an active installation.

## Bundle integrity verification

Every downloadable bundle entry in `metadata.json` (any entry that specifies `downloadUrl`) must include a 64-character hexadecimal `sha256` hash. Before `BundleContext.installBundle(...)` runs, iDempiere verifies that `sha256` is present, matches `^[0-9a-fA-F]{64}$`, and matches the computed SHA-256 digest of the downloaded JAR.

Bundled core extensions that omit `downloadUrl` may omit `sha256`. If a `sha256` value is present on any bundle entry, its 64-character hex format is validated.
