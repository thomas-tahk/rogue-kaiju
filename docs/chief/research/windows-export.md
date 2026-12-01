# Windows .exe export from headless Linux (Godot 4.7.2)

Verdict: yes. Project pins 4.7.2-stable (tools/setup-godot.sh); no export_presets.cfg exists yet (must be created in the editor once and committed).

## 1. Command + preset
- `godot --headless --path . --export-release "Windows Desktop" build/RogueKaiju.exe` - https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html
- `--export-*` needs a preset name matching export_presets.cfg; target dir must exist; relative path resolves from the project.godot folder, not cwd - same URL.
- `--headless` on export: not on the export page; UNVERIFIED there (standard CLI flag, in command-line page).
- Commit export_presets.cfg (safe); do NOT commit .godot/export_credentials.cfg (secrets) - https://docs.godotengine.org/en/stable/tutorials/export/exporting_projects.html
- Preset option `binary_format/embed_pck=true` gives a single .exe; `binary_format/architecture` = x86_32/x86_64/arm64 - https://docs.godotengine.org/en/stable/classes/class_editorexportplatformwindows.html
- Preset "Windows Desktop" must be created in editor (Project > Export); hand-writing the cfg is UNVERIFIED.

## 2. Templates
- Must be installed to export - exporting_projects URL above. Source: TPZ from https://godotengine.org/download (mirror: GitHub release assets).
- Release 4.7.2-stable exists, 36 assets - https://github.com/godotengine/godot/releases/tag/4.7.2-stable . Exact tpz filename (Godot_v4.7.2-stable_export_templates.tpz) UNVERIFIED (asset list failed to load).
- Install dir (Linux `~/.local/share/godot/export_templates/4.7.2.stable/`): UNVERIFIED; unzip tpz and move `templates/*` there. Version string must match engine exactly (UNVERIFIED claim, standard behavior).

## 3. rcedit / wine
- Optional. rcedit only sets icon/metadata when `application/modify_resources` is true - https://docs.godotengine.org/en/stable/classes/class_editorexportplatformwindows.html
- Setting `modify_resources=false` to skip rcedit/wine: UNVERIFIED (inferred). On Linux, rcedit needs wine + export/windows/rcedit editor setting: UNVERIFIED in docs I could reach; firebelley action confirms wine is used for rcedit icons - https://github.com/firebelley/godot-export
- Source shows icon failure only warns ("Invalid icon file") - https://github.com/godotengine/godot/blob/master/platform/windows/export/export_plugin.cpp
- Recommendation: start with modify_resources=false (no wine); add icon later.

## 4. Handoff
- Release asset: each file < 2 GiB, up to 1000 assets, no total/bandwidth limit - https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases . Private repo needs read access (stated); anonymous public download not stated (UNVERIFIED).
- Actions artifact: found via Actions > run > Artifacts; requires repo read access; zip format and default retention not stated on fetched pages (UNVERIFIED; max set by repo/org) - https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-workflow-runs/downloading-workflow-artifacts , https://docs.github.com/en/actions/using-workflows/storing-workflow-data-as-artifacts
- Recommend Release (stable URL on github.com/<repo>/releases, no run-digging, no expiry). Zip the exe first (.exe attachments are fine, zip is safer for browsers).

## 5. Workflow outline (no community action needed)
1. on: workflow_dispatch / push tag `v*`; runs-on ubuntu-latest; permissions: contents: write.
2. checkout; run `tools/setup-godot.sh`.
3. curl `https://github.com/godotengine/godot/releases/download/4.7.2-stable/Godot_v4.7.2-stable_export_templates.tpz` (name UNVERIFIED); unzip; move `templates` -> `~/.local/share/godot/export_templates/4.7.2.stable`.
4. `godot --headless --path . --import`; `mkdir build`; export command from section 1.
5. zip build/; publish via `gh release create` or ncipollo/release-action (named in firebelley's example; 4.x status of ncipollo not checked).
- Community option: firebelley/godot-export - README shows Godot 4.0 examples + `use_godot_3` flag, inputs need headless exe URL + tpz URL; does not create releases; latest shown v8.0.0; 4.7 compatibility UNVERIFIED. Plain script is simpler and uses our pinned script.

## 6. SmartScreen
- Files not known/with no reputation get a warning advising caution; unsigned = no cert reputation - https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/
- Expected UI: "Windows protected your PC" > More info > Run anyway: UNVERIFIED (not on that page). Mark-of-the-web comes from browser download; unzip-then-run also triggers it.
- Signing: Godot supports osslsigncode on Linux but needs a paid cert - https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_windows.html . Skip for a personal build.
