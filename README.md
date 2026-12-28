# NameKeeper: Naming Convention Audit & Batch Rename

Documentation for the Unreal Engine plugin by Studio Montelli.

NameKeeper is an editor-only plugin for Unreal Engine 5.8+ (Windows). It audits your project against a naming convention,
fixes prefixes by asset type and renames many assets at once, with references kept intact.
Nothing from the plugin is included in packaged games.

In the editor, the tool is called **Batch Renamer**.

## Installation
1. Install the plugin to your engine version from the Epic Games Launcher (Fab Library).
2. In Unreal, open **Edit > Plugins**, search for **NameKeeper** and enable it.
3. Restart the editor.

The project does not need any C++ code.

## Quick start: audit a folder
1. In the Content Browser, right-click a folder and choose **Audit Naming Convention...**
2. Review the list. Untick any asset you want to leave as it is.
3. Click **Rename**.
4. To undo, open **History** and choose the batch.

## Opening the tool
- **Tools > Batch Renamer**
- Right-click assets in the Content Browser > **Batch Renamer...**
- Right-click a folder > **Batch Rename Folder Contents...** or **Audit Naming Convention...**

## Workflow
1. Load assets: **Use Selection**, **Add Current Folder** (optionally with subfolders) or a context menu.
2. Add rules in the left panel. Rules run from top to bottom; untick a rule to disable it, drag to reorder.
3. Check the live preview. Each row shows the current name, the new name, the asset type, the folder and a status.
4. Untick rows you want to keep, then click **Rename**.

## Rules
| Rule | What it does |
|---|---|
| Prefix / Suffix | Adds text at the start or end (skips names that already have it, optional). |
| Find & Replace | Plain text or regular expression (ICU). Use `$1`..`$9` for capture groups, `$$` for a literal `$`. |
| Remove Characters | First N, last N or a range (start index + count). |
| Numbering | Start number, step, zero padding, position and separator. |
| Change Case | PascalCase (keeps underscores), lowercase or UPPERCASE. |
| Cleanup | Spaces, dashes and dots become `_`, accents are removed, invalid characters dropped, repeated `_` collapsed, duplicated prefixes (`SM_SM_`) fixed. |
| Prefix by Asset Type | Uses the naming convention table (for example `SM_` for Static Meshes) and replaces wrong or legacy prefixes (`Tex_Rock` becomes `T_Rock`). |

## Status column
- **OK**: will be renamed.
- **Unchanged**: the rules do not change this name.
- **Conflict**: another asset already has this name in the folder, or two assets of the batch would get the same name.
- **Invalid**: empty name or characters Unreal does not accept.
- **Blocked**: the file is checked out by another user in source control.

Hover the status to see the reason.

## Naming convention audit
**Audit Folder** (or the folder context menu) lists every asset whose name does not follow the convention table and
proposes the fixed name. Names are also converted to PascalCase (`big_rock` becomes `SM_Big_Rock`); turn this off with
**Audit Uses Pascal Case** in the Project Settings. Review the list and click **Rename**.

## Project Settings
**Edit > Project Settings > Plugins > Batch Renamer**
- **Naming Convention**: prefix (and optional suffix) per asset class. Child classes use the entry of their parent unless they have one of their own.
- **Legacy Prefixes**: old prefixes that Prefix by Asset Type may replace.
- **Audit Uses Pascal Case**: the audit also converts names to PascalCase.
- **Presets**: saved rule lists (also editable from the window with Save / Delete).
- **Fix Redirectors After Rename** and **Max History Entries**.

Settings are saved in `Config/DefaultEditor.ini`, so your team shares the same convention through version control.
Presets can also be exported and imported as JSON files.

## Default naming convention
| Asset type | Prefix |
|---|---|
| Static Mesh | `SM_` |
| Skeletal Mesh | `SK_` |
| Skeleton | `SKEL_` |
| Physics Asset | `PHYS_` |
| Physical Material | `PM_` |
| Texture | `T_` |
| Texture Render Target | `RT_` |
| Material | `M_` |
| Material Instance Constant | `MI_` |
| Material Function | `MF_` |
| Material Parameter Collection | `MPC_` |
| Blueprint | `BP_` |
| Widget Blueprint | `WBP_` |
| Anim Blueprint | `ABP_` |
| Anim Montage | `AM_` |
| Anim Sequence | `A_` |
| Blend Space | `BS_` |
| Niagara System | `NS_` |
| Niagara Emitter | `NE_` |
| Sound Wave | `S_` |
| Sound Cue | `SC_` |
| MetaSound Source | `MS_` |
| Sound Attenuation | `ATT_` |
| Data Table | `DT_` |
| Data Asset | `DA_` |
| Curve Float | `Curve_` |
| User Defined Enum | `E_` |
| User Defined Struct | `F_` |
| Font | `Font_` |
| Paper Sprite | `SPR_` |
| Paper Flipbook | `FB_` |
| Level Sequence | `LS_` |

Every entry can be changed or removed in the Project Settings.

## Safety
- Renaming uses the engine's own rename, which updates every reference.
- With **Fix up redirectors** ticked, redirectors that nothing uses are removed. If something still points to one,
  Unreal updates it and shows its redirector report, where you choose whether to delete the rest.
- **History** lists the last batches; choose one to rename its assets back.

## Blueprint and Python
`BatchRenamerLibrary` exposes: `PreviewRename`, `ApplyRename`, `RenameAssets`, `AuditFolder`, `GetPresetRules`,
`TransformName`, `FixRedirectors` and `OpenBatchRenamer`.

```python
import unreal
lib = unreal.BatchRenamerLibrary
items = lib.audit_folder("/Game/Props", True)
report = lib.apply_rename(items, True)
print(report.renamed, report.failed)
```

## Support
studiomontelliofc@gmail.com
# NameKeeper-Docs
Documentation for NameKeeper: Naming Convention Audit &amp; Batch Rename, an Unreal Engine editor plugin
