# LET IT DIE Vending Machine Enhancement

[Vending Enhancement 1.1.12 Standalone Windows ZIP](https://github.com/3bgdragon/let-it-die-vending-enhancement/releases/download/v1.1.12/let-it-die-vending-enhancement-v1.1.12-windows.zip)

**Steam build 27277371 · Standalone 1.1.12**

Extract the Windows ZIP and run `run-en.bat` for English or `run.bat` for Korean. Use one installation mode for all four mods. [Validation and update instructions](BUILD-27277371-VALIDATION.md)

> [Previous build 27024553](BUILD-27024553-VALIDATION.md)

> Candidate 1.1.10-rc.1: LET IT DIE 5.0.6.0 / Steam build 26639365 support. New Deathroid disassembly behavior is preserved. [Validation and limitations](BUILD-26639365-VALIDATION.md). Live gameplay is not yet verified. Standalone and TFC editions remain separate.

## Steam build 25923506 compatibility update (2026-10-23)

Uses separately reviewed native locations and/or build-specific UPK object/name references. Unknown instruction conflicts are still blocked; old-build support is retained. [Validation and limits](BUILD-25923506-VALIDATION.md).

If Steam replaced the game files but left old mod state, **do not delete state/backups or restore an old-build snapshot**. Read [safe update recovery](RECOVER-STEAM-UPDATE.md). This recovery requires all six files to match the reviewed new stock build and preserves the entire old state folder. It is never automatic.

TFC is a separate distribution. Generate a fresh TFC preparation folder for the new build; do not reuse an old prepared patch. File/engine tests are distinct from live gameplay verification.

## Reviewed reported Tick compatibility — v1.1.8-rc.1

Option 1 can now compose the exact reported SkillExchange.Tick function
(`66b852e2…`, 11,582 bytes) with the existing decal/ammo bridge. A reviewed delta
reconstructs that input; the installer preserves the external code and relocates
its 313 absolute branches for the additional vending bridge. Removing vending
restores that external function, **not the vanilla function**. Any unreviewed
variation or damaged installed bridge still stops. This is not a generic merger.

The actual diagnostic function is now available, replacing the earlier same-size
fixture limitation for this one function family. The full reporter package,
EXE/DB and in-game behavior are still not supplied/verified. Previously installed
M2G/independent edits are preserved in file-copy tests; older sibling tools may
still refuse a baseline their bundled recipes do not understand. Keep receipts
and backups and use this updated vending tool for removal. TFC is unchanged.

See [reported-function evidence and validation](REPORTED-TICK-VALIDATION.md).

## Previous: independent ammo UI — v1.1.7-rc.1 standalone RC

Option **10, materials + ammo**, adds no decal-management entry and patches only
six reviewed vending/shop functions. All three SkillExchange functions, including
Tick, and the unused vending Tick/Render remain byte-exact. Required ammo-function
conflicts still stop installation. Option 1 never silently falls back to this mode.
Pricing, safe-money payment and the existing save flow are unchanged.

At the time of 1.1.7 the reporter's actual 11,582-byte function was unavailable.
Its controlled same-size preservation tests did not certify that function.
TFC is unchanged. Older standalone tools may safely refuse settings changes while
this new configuration is active; selectively remove this layer using option 2 of
the updated vending tool first. Never delete shared state or backups to bypass it.

> Steam build 25767944 RC: [validation and limitations](BUILD-25767944-VALIDATION.md). File/engine tests completed; new-build live gameplay pending. / 새 빌드 파일·처리 엔진 검증 완료, 실게임 검증 전.


## 2026-10-17 compatibility fix: vending/91836

Preserves eligible independent UI edits in the reviewed uninstalled vending
function instead of rejecting another mod's installation. Actual owned-byte,
partial/installed-preset and unsafe length-changing merge conflicts still stop.
TFC users must create a NEW preparation folder with this version, not reuse an
old prepared package. [Exact scope and tests](FOREIGN-UI-VALIDATION.md).
No gameplay settings or DB recipes were changed by this fix.

TFC edition: [separate download](https://github.com/3bgdragon/let-it-die-vending-enhancement/releases). The repository's `tfc/` is isolated; it is NOT included in the standalone ZIP. Do not mix installation modes.

Previous standalone candidate **1.1.6-rc.1**: validates the actual material catalog before
skipping reapplication, repairs missing owned rows with a backup, and clearly
reports the real shared backup location. [Rules and test evidence](COMPATIBILITY-VALIDATION.md).

### Standalone UI-conflict recovery and diagnostics

When every vending UI function is an exact reviewed stock/bridge body, old
unmanaged bridge fragments can be rebuilt for the requested preset. The real
pre-operation image is backed up; unknown UI bytes are NOT overwritten or
silently replaced with stock. Loss of a bridge owned by an existing receipt
still stops instead of being auto-repaired. This is not a generic bytecode merger.

Option 5 installs materials only and preserves an unknown vending UI exactly;
it does not enable decals/ammo. All-feature failure never silently falls back.
UI errors show actual/expected sizes and SHA-256 and automatically save a
`logs/diagnostic-*.json` with bounded UI bytecode, requested features, selected
game folder, tool location and installed-state evidence. No saves, DB rows,
credentials or full game binaries are included. Paths are included; review
them before sharing. Read-only collection: `node tool.js diagnose --game "GAME"`.

The reporter's actual package is still unavailable. Supported recovery tests
are controlled fixtures, not confirmation that their particular case is fixed.
This standalone change does not update the separate TFC runtime or other mods.
[Recovery rules and test evidence](UI-RECOVERY-VALIDATION.md).

Compatibility candidate, 2026-10-04; reviewed Steam build 25386710. Actual Nico DB Mod Manager 0.10.1 and TFC Installer 2.5.6.0 engines were tested separately from S3er0i9ng Mod Manager 1.3.20. File-copy tests passed; this update has NOT been retested through the GUI or in live gameplay. Unknown/conflicting layouts remain blocked. External managers can still overwrite files from cached originals; detected preset loss requires selected-feature reinstallation, not an old whole-file restore.

## Experimental UPK editor-compatible layout

After applying your chosen mods, run `upk-compat.bat` (Node.js 22.13+).
For English: `upk-compat.bat --lang=en`. You can also pass the installation
folder or `BrgGame-Steam.exe` path in quotes. Confirm only with the game closed.

This optional conversion packs existing LZO chunks contiguously and updates
only their EXE digest links. It does not change compressed payloads, game logic,
save data or database contents. Before conversion it creates a full shared backup
under `GAME/LID-Mod-State`; keep this folder. Use versions of **all four tools**
containing this feature. Subsequent managed edits preserve the contiguous layout.

For exact pre-conversion restoration use `upk-compat.bat --restore`.
Restoration refuses later changes. Unknown edits made by an external UPK editor
are deliberately blocked, not silently discarded. Reading/exporting a package
does not imply support for arbitrary external writes or Nico's vanilla replacement.
Actual Nico/TFC engine read/apply and recovery tests passed on disposable copies.
GUI and gameplay retesting remain pending; this is a compatibility prerelease.
Nico file-check OFF is preserved. Recorded guard/M2G preset loss can be repaired
with `upk-compat.bat "<game folder>" --reapply=guard` or `--reapply=m2g`.
Unknown edits still stop. Do not use old whole-UPK backups to repair one feature.



## EXE validation and manual installation paths

The tool does not require an unchanged whole-file EXE hash for guard/M2G
package relinking: the old package hash entries must match the current UPK,
and only the owned links are rewritten. Package validation and full-backup
restore safeguards remain enabled.

The bundled vending native builder also supports a reviewed build-25386710
fallback using PE layout and native dependency bytes instead of a whole-file
EXE hash. Unrelated edits in that layout survive; hook/dependency conflicts,
changed sections, overlays and unknown structures are still rejected.

If discovery fails, interactive mode accepts the installation folder or
BrgGame-Steam.exe path, retries invalid paths, and lets Enter cancel.
Non-interactive CLI use requires a valid --game path. This is not a blanket
no-validation mode or a guarantee of compatibility with every EXE mod.

## Shared composition preview — 1.1.1-dev

Update **all four tools** together. Each ZIP bundles the same Node.js composition
kernel; no other checkout or Python is required. For build 25386710, vending is
validated and separated in a temporary copy, the requested warp/JG/M2G operation
runs there, and vending is recomposed before verified installation. Independent
changes are preserved, not overwritten with an old whole-file image. Unknown
code, damaged receipts and overlapping changes still stop safely.

Keep the visible **`LID-Mod-State` inside the game installation**. It contains
baselines, recipes, shared backups and deduplicated snapshots; replacing a tool
folder does not delete it. Old sibling backups are also retained. For an old
vending installation, close the game and use **option 8** to register a matching
old backup without modifying game files. Missing/different originals cannot be
guessed. Other tools discover matching sibling vending backups; the environment
variable `LID_VENDING_BACKUP_DIR` selects that folder explicitly.

**Option 2 removes vending only**, including its verified 106 material rows while
preserving other DB rows and mods. Options 1/5/6 change its feature set; identical
settings do nothing. **Option 9 restores a complete shared snapshot** and refuses
later changes. Selective removal is different from full restoration. Save files
and purchase/refill history are never rewritten or reset.

Keep all tools current; old tools do not participate in this protocol. File-copy
and failure-safety tests do not replace gameplay verification of the new paths.
Legacy build support remains, but vending composition targets build 25386710.

Historical v1.0.1 fixed executable rejection when package hash links changed after applying verified
Tengoku/JG/M2G patches on the same build. Native code remains fingerprint-checked and
linked package files are validated. Full apply/restore and existing-script preservation
were tested on file copies; this does not guarantee compatibility in every install order.
Full backup restore still refuses later file changes; current option 2 is selective removal instead.

[English](README.md) | [한국어](README.ko.md)

Kill Coin material bundles, decal equip/remove management and ammunition refills at vending machines.

## Requirements

- Steam offline edition of LET IT DIE on Windows.
- Node.js 22.13 or newer. No npm install is needed for normal use.
- Support is determined by file/schema checks, not just the displayed game version. Never bypass an unsupported-file error.

## Installation

1. Use **Code → Download ZIP**, then extract the archive.
2. Back up your save separately and close the game completely.
3. Run `run-en.bat` for English, or use `run.bat --lang ko` for Korean. If Windows denies Steam-folder write access, run the launcher as administrator.
4. Read confirmations carefully and keep every backup created by the tool.

Command-line entry: `node --no-warnings tool.js --lang en`.

## Language

Choose **한국어 / English** on first interactive launch, or use menu 7 to change it later.
`--lang en` and `--lang ko` explicitly select and remember a language.
The preference is stored in the visible sibling file `let-it-die-tool-settings.json`.
The selected language controls the installer and newly applied in-game decal/ammo labels. Translations keep string widths, script sizes and branch offsets unchanged; prices and purchase logic are unchanged. After registering an existing installation, apply in the desired language to rebuild its labels while preserving other mods. Do not bypass validation conflicts.

Legacy backups use the visible sibling folder `let-it-die-vending-enhancement-backups`; new shared snapshots use the game's `LID-Mod-State/backups`.
Keep it when replacing the tool. Existing internal backups are verified and copied on startup;
do this before deleting the old tool folder. Already-deleted backups cannot be recovered automatically.

### Standalone catalog verification and repair

Reapplying now verifies the actual master DB as well as the EXE/UPK layer; an old
installation receipt alone is not proof that the material shop is installed.
If an update or manager removed some or all recorded material rows, reapplying
repairs only the missing rows with an automatic shared pre-change backup. Other
shop entries and unrelated DB changes are preserved. Modified prices, quantities,
reserved-ID conflicts, incompatible material definitions or a damaged DB stop
instead of being silently overwritten. A normal identical reapplication creates
no new backup and clearly says so. The displayed backup location is the actual
shared `LID-Mod-State/backups` folder, not the legacy tool-relative folder.

일반판 재적용은 설치 기록만 믿지 않고 실제 DB·EXE·UPK를 검사합니다. 재료 상품이
누락됐다면 변경 전 공통 백업을 만든 뒤 누락분만 복구합니다. 다른 상품과 DB 변경은
유지하며, 가격·수량 변조나 상품 ID 충돌은 덮어쓰지 않고 중단합니다. 정상적인 동일
설정 재적용은 파일과 새 백업을 만들지 않으며 그 이유와 실제 백업 경로를 표시합니다.

Regression coverage: `tests/material-state.test.js` and `tests/apply-result.test.js`
run without game files. The optional `tests/material-repair-integration.test.js`
uses `LID_VENDING_GAME_FIXTURE` pointing to an unmodified supported game copy;
it creates independent temporary copies and never patches the supplied fixture.
This covers fresh-process reapplication, missing-row repair, conflicts, exact
pre-repair backup restoration, and the actual Korean/English menu flow. These
are installer/file tests, not a new claim of in-game daily-restock verification.

## Important behavior

Supported baseline: Steam build 25386710. Changes EXE, masters.db and BrgGame.upk, not saves directly. Up to seven material types from 106 candidates, five per bundle, rarity-based prices. Initial stock checks both availability and purchase history. Ammo refills cost 20% of the weapon’s purchase price at its upgrade level, rounded up, paid from the safe; durability is unchanged.

## Backups and compatibility

Do not delete an older tool folder until its backups have been preserved. Backups are local files, not stored on GitHub. Restoring game files does not undo purchased items, spent currency or subsequent save changes. Compatibility with every other mod or installation order is not guaranteed.

## Translation status

The installer menus, confirmations and known patch/restore errors support both languages.
Unknown system diagnostics are passed through unchanged and logs retain the original diagnostics.
Injected decal management, ammo refill and confirmation labels have English variants. Static bytecode tests pass; English in-game layout still needs visual confirmation. Day-change restocking, persistence after restart and individual decal-management behavior still require separate gameplay verification; initial material stock/purchases and ammo refills were user-confirmed. Full history remains in the [Korean guide](README.ko.md). Translation does not add support for new game builds.

For support, include tool version, game build, exact error and relevant logs. Avoid publishing your entire save or unnecessary account identifiers.
