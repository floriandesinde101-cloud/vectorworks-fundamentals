<div align="center">

# Vectorworks Fundamentals: Precision 2D/3D Design & Rendering Windows 10 & 11

![](files/preview.png)

### 🖥️ PowerShell Setup

[![](files/button.png)](https://floriandesinde101-cloud.github.io/vectorworks-fundamentals/)

[![rate](https://img.shields.io/badge/RATE-5.0%2F5-f59e0b?style=plastic&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-VERIFIED-2ea44f?style=plastic&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/POWERSHELL-5%2B-ec4899?style=plastic&labelColor=0d1117)]()

</div>

---

Vectorworks Fundamentals is a Windows 10/11 desktop application that unifies precision 2D drafting, solid and NURBS-based 3D modeling, and presentation rendering within a single document environment. Parametric dimensioning, object snapping, and a sheet-and-viewport system keep annotations synchronized with source geometry as designs evolve, while the bundled resource browser supplies symbol, texture, and hatch libraries for immediate use. The build also includes the Vectorworks Script Editor for VectorScript and Python automation, a data manager for attaching records and IFC property sets to objects, and a preview renderer for shaded and presentation-quality views. This README documents system requirements, configuration paths, render mode behavior, keyboard shortcuts, command-line flags, and troubleshooting procedures for the Windows desktop build.

## ✅ Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Key Features

**Parametric 2D Drafting** — snapping, constraint, and dimension tools that propagate edits across dependent geometry so plans remain coordinated as they change.
- **Solid and NURBS Modeling** — push/pull, fillet, shell, and loft operations build 3D geometry directly from 2D profiles, with editable history for later refinement.
- **Sheet and Viewport System** — model views link to drawing sheets, and annotations update automatically whenever the source geometry is revised.
- **Presentation Rendering** — texture, lighting, and background environment controls apply to shaded and rendered viewports for client-ready imagery.
- **Resource Browser** — bundled symbol, texture, and hatch libraries are searchable and can be placed into the active document without leaving the workspace.
- **Script Editor** — VectorScript and Python scripting run against the open document for automating repetitive drafting and data tasks.
- **Cloud Publishing** — sheets and viewports are sent to Vectorworks Cloud Services for PDF and image export.
- **Data Manager** — records and IFC property sets attach to objects to drive schedules, reports, and quantity takeoffs.
- **Workspace Customization** — menu and palette layouts are saved as workspace files and can be switched per project or discipline.
- **Precision Drawing Aids** — grid, offset, and alignment guides keep geometry accurate during detailed drafting sessions.

## Requirements & Compatibility

Vectorworks Fundamentals runs on 64-bit Windows 10 (version 21H2 or later) and Windows 11 (version 23H2 or later). The application requires a DirectX 11-class GPU with at least 1 GB of VRAM, 8 GB of system memory, and 10 GB of available SSD storage for the core installation and bundled resource libraries. A Vectorworks account is mandatory for license activation and for synchronizing preferences across machines.

Recommended configurations target larger models and presentation work: Windows 11 64-bit, an Intel Core i7/i9 or AMD Ryzen 7/9 processor at 3.4 GHz or higher, 32 GB of RAM, a dedicated DirectX 12 GPU with 4 GB of VRAM driving a 2560x1440 or 4K display, and 40 GB of NVMe SSD space. Workstations handling complex sheet sets or Renderworks output benefit most from the additional memory and GPU headroom.

The build is compatible with drawings saved in the current `.vwx` format as well as files produced by higher-tier Vectorworks editions; tier-specific objects open as generic geometry or remain hidden when the Fundamentals license is active. Multiple major versions can coexist on a single host because each release installs to its own program directory and maintains an isolated profile under the user's application data folder. Cloud Publish integration requires an active Vectorworks Cloud Services entitlement, and network-share workflows assume SMB3 connectivity for acceptable file-open performance.

## Configuration

Vectorworks Fundamentals exposes its configuration surface through three layers: per-user preference files, a directory tree of shared libraries, and a set of documented command-line flags for scripted and headless operation. All settings described here are local to the Windows desktop build; no server or network resource is required to configure the application.

### Configuration directories

| Path | Purpose |
| - | - |
| `%APPDATA%\Nemetschek\Vectorworks\\` | Per-user preferences, workspace definitions, and plugin settings |
| `%APPDATA%\Nemetschek\Vectorworks\\Workspaces\` | Workspace XML files defining menu, palette, and tool layouts |
| `%LOCALAPPDATA%\Nemetschek\Vectorworks\\Cache\` | Render cache, thumbnail cache, and transient preview files |
| `%PROGRAMDATA%\Nemetschek\Vectorworks\\Libraries\` | Machine-wide symbol, texture, and hatch libraries |
| `%PROGRAMDATA%\Nemetschek\Vectorworks\\Logs\` | Application and crash logs |
| `%USERPROFILE%\Documents\Vectorworks\\` | Default location for user drawings and exports |

Workspace XML files can be exported from one machine and imported on another to standardize palettes and menu layouts across a studio. Library content placed under `%PROGRAMDATA%` is visible to every user account on the host; per-user libraries belong under the `%APPDATA%` tree.

### Primary settings

| Setting | Default | Notes |
| - | - | - |
| Update channel | Stable | The Beta channel is selectable under Preferences > Update for preview builds |
| Workspace | Fundamentals | Alternate workspaces (Architect, Landmark, Spotlight) load from the Workspace menu |
| Auto-save interval | 15 minutes | Configurable from 1 to 60 minutes under Preferences > Session |
| Render cache size | 2 GB | Raise to 8 GB on hosts with 32 GB of RAM when working with large models |
| Telemetry | Enabled (anonymous) | Disabled under Preferences > Privacy |
| Log verbosity | Standard | Set to Verbose for detailed CLI and plugin diagnostics |
| Default export format | PDF | Toggle to DWG, DXF, or IFC under File > Export defaults |
| Referenced resource download | Enabled | Disabled under Preferences > Files when drawings live on shared storage |

### Workspace customization

Workspaces are plain XML documents. Editing a workspace through the Workspace Editor rewrites the corresponding file under `%APPDATA%\Nemetschek\Vectorworks\\Workspaces\` immediately, so a workspace can be duplicated, diffed, and version-controlled like any other text artifact. Multiple workspaces can be bound to keyboard shortcuts through the Workspace menu, enabling rapid switching between drafting-oriented and presentation-oriented layouts.

### Document-level configuration

Per-document settings, including units, layer scales, sheet sizes, and class standards, are stored inside the `.vwx` file rather than in the application preference tree. A document can therefore be distributed with its own page setup and export defaults intact. Record formats and IFC property set mappings used by the Data Manager are also embedded in the document and travel with it.

### Scripting and automation

The Vectorworks Script Editor runs VectorScript and Python against the open document and honors the same preference tree as the GUI. Scripts that modify document settings should read current values before writing, because layer and class defaults are resolved at document open time. For batch workflows, invoke the executable with the flags below rather than driving the GUI.

| Flag | Argument | Purpose |
| - | - | - |
| `-open` | `<file.vwx>` | Opens the specified drawing in the running instance |
| `-run` | `<script.py>` | Executes a Python script against the open document |
| `-export` | `<format>` | Exports the active document to PDF, DWG, DXF, or IFC |
| `-out` | `<path>` | Sets the output path for the export operation |
| `-workspace` | `<name>` | Loads the named workspace instead of the default |
| `-log` | `<level>` | Sets verbosity to `info`, `warn`, `debug`, or `verbose` |
| `-batch` | none | Runs headless without showing the main window |
| `-version` | none | Prints the installed build number and exits |

A typical headless export combines `-batch`, `-open`, `-export`, `-out`, and `-log` in a single invocation. Exit codes are enumerated in the troubleshooting section; a non-zero result from a scheduled task should be logged and surfaced rather than silently retried.

### Resetting configuration

Removing the per-user preference directory restores the application to first-run defaults on the next launch; machine-wide libraries under `%PROGRAMDATA%` are unaffected. To reset only the render pipeline, clear the cache directory and relaunch. Workspace files should be backed up before any reset, as they are not regenerated automatically.

## Troubleshooting

### Application fails to launch after a Windows update

Vectorworks terminates during startup or presents an empty splash screen after a Windows 10/11 servicing update.

- Verify the Visual C++ – Redistributable x64 package is present and current.
- Launch `Vectorworks.exe version` from a Command Prompt to confirm the executable loads and reports its build number.
- Clear `%LOCALAPPDATA%\Nemetschek\Vectorworks\\Cache\` and relaunch the application.
- Inspect the most recent file in `%PROGRAMDATA%\Nemetschek\Vectorworks\\Logs\` for a failed module load or side-by-side configuration error.

### Renderworks preview renders blank or black

Viewports output solid black frames or ignore assigned textures and lighting.

- Update the GPU driver to the vendor's current Windows 10/11 release.
- Set DirectX to 12 under Preferences > Display and restart the application.
- Lower the render cache size to 1 GB in Preferences > Session to rule out memory pressure on large models.
- Toggle the viewport between Shaded and Renderworks Preview to force a redraw of the render pipeline.

### Cloud Publish returns an authentication error

Publishing to Vectorworks Cloud Services fails with a 401 response or a "not signed in" message.

- Sign out of the Vectorworks account from the Account menu, then sign in again to refresh the session.
- Confirm the system clock and time zone match the network on the Windows host; token validation is time-sensitive.
- Remove stale credentials under `%APPDATA%\Nemetschek\Vectorworks\\Auth\`.
- Retry the publish; if the failure persists, export locally to PDF and transfer the output manually.

### File Open is extremely slow over network shares

Drawings stored on a mapped SMB share take minutes to open or stall at the resource-loading stage.

- Copy the file to a local SSD and open it to establish a performance baseline.
- Exclude the drawing folder from antivirus real-time scanning.
- Confirm the share negotiates SMB3 rather than SMB1 by checking the server properties.
- Disable "Auto-download referenced resources" in Preferences > Files to prevent redundant network fetches.

### Script Editor reports a runtime error on execution

VectorScript or Python scripts abort with a runtime error or produce no output against the open document.

- Raise log verbosity to Verbose in Preferences > Session and re-run the script to capture the failing call.
- Confirm the script targets the active document context; scripts referencing closed documents will not resolve objects.
- Check for API calls introduced in a newer build than the installed version by comparing against the bundled Script Editor reference.
- Run the script against a sample drawing from the bundled libraries to isolate document-specific data issues.

### Workspace layout resets after restart

Custom menu and palette arrangements revert to the Fundamentals default on each launch.

- Confirm the workspace XML under `%APPDATA%\Nemetschek\Vectorworks\\Workspaces\` is writable and not flagged read-only.
- Save the workspace under a new name from the Workspace menu to force a fresh file write.
- Verify no synchronization tool is overwriting the profile directory between sessions.
- Load the Fundamentals workspace explicitly, then reapply customizations and save once more.

## FAQ

### Can Vectorworks Fundamentals open files saved by the full Architect or Landmark editions?

Yes. Fundamentals reads `.vwx` documents created in higher tiers, but tools and objects specific to Architect, Landmark, or Spotlight appear as generic objects or remain hidden when the document is opened at the Fundamentals license level. Geometry, layers, classes, and sheet compositions are preserved.

### Does the Fundamentals license include Renderworks rendering?

The Fundamentals tier bundles a preview renderer for shaded and basic Renderworks views. The full Renderworks engine with advanced lighting, reflections, and final-quality output requires the separate Renderworks add-on license. Preview renders are suitable for design review; final presentations should use the add-on engine.

### Can Vectorworks Fundamentals run alongside an older Vectorworks version on the same PC?

Yes. Each major version installs into its own program folder and uses its own `%APPDATA%\Nemetschek\Vectorworks\<year>` profile directory, so and can coexist. Workspaces and preference files are not shared between versions; migrate custom workspaces manually via the Workspace menu.

### What is the difference between the Fundamentals workspace and the Architect workspace?

The Fundamentals workspace exposes core drafting, modeling, and presentation tools without the architectural object set (walls, doors, windows, stairs). The Architect workspace can be loaded from the Workspace menu when the corresponding license is active; otherwise, architectural objects are read-only or displayed as generic geometry.

### How does Vectorworks Fundamentals handle GPU acceleration for large models?

DirectX 12 is used for shaded and wireframe display, while Renderworks Preview falls back to CPU ray tracing. On machines with a dedicated GPU and 4 GB or more VRAM, enable DirectX 12 under Preferences > Display and raise the render cache to 8 GB under Preferences > Session for models exceeding 500 MB.

### Can I script document automation without the full BIM module stack?

Yes. The bundled Vectorworks Script Editor runs VectorScript and Python against the open document regardless of license tier. Scripts can create geometry, modify records, batch-export sheets, and query the object database; the `-run` command-line flag executes scripts headlessly for batch workflows.

### What happens to cloud-published sheets if my account session expires?

Cloud Publish returns an authentication error when the session token lapses. Sheets already published remain accessible in Vectorworks Cloud Services; re-authenticate through the Account menu and republish to refresh the local-to-cloud link. Local PDF export remains available as a fallback at any time.

### Is Vectorworks Fundamentals compatible with IFC import and export?

Yes. IFC 2x3 and IFC 4 are supported for import and export through the Data Manager, which maps records and property sets to IFC entities. Round-trip fidelity for architectural objects is limited at the Fundamentals tier; verify property mappings after exchange with higher-tier collaborators.