<h1 align="center">Manifold - Interactive Theorem Proving Environment for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a65c2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Manifold - dependent type checking, proof scripting, library search, formal verification</i></p>

<p align="center"><img src="./assets/cover.png" alt="Manifold on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Windows Installer</h2>

<p align="center">
  <a href="https://jacquelinerocha24.github.io/manifold/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Manifold

Manifold is an interactive theorem proving environment from the Manifold Project for mathematicians and formal verification researchers. It combines dependent type checking, proof scripting, and library search in a single desktop application for Windows.
​
## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz |
| RAM | 4 GB | 16 GB |
| GPU or network | DirectX 10 GPU | DirectX 12 GPU |
| Storage | 1 GB free space | 5 GB SSD free space |
| Proof library | Core library only | Full library with search index |

## Recipes

### Recipe 1: Check a definition with the type checker

Verify that a new definition type-checks before building on it.
​
1. Open the file in the editor pane and place the cursor on the definition.
2. Press Ctrl+Shift+C or choose Proof > Type Check Selection.
3. Read the diagnostics panel at the bottom for inferred type and errors.

**Gotcha:** Definitions depending on unfinished proofs report unresolved holes, not syntax errors.

### Recipe 2: Start a proof with a tactic script

Begin an interactive proof and drive it with tactic commands.

1. Type `theorem name : statement := by` and press Enter to open a proof block.
2. Enter tactics such as `intro`, `apply`, or `simp` one line at a time.
3. Press Ctrl+Enter to execute up to the cursor and inspect open goals.

**Gotcha:** Tactic execution stops at the first failing line, so unmatched goals may hide below it.

### Recipe 3: Search the library for a lemma

Locate an existing lemma by name pattern or conclusion shape.

1. Press Ctrl+F or choose Search > Library Search.
2. Enter a name fragment or a type pattern such as `_ + _ = _ + _`.
3. Click a result to insert its name at the cursor.

**Gotcha:** Indexed search skips files outside the active project unless you add them in Project > Libraries.
​
### Recipe 4: Toggle goal state view during a proof

Track remaining subgoals while editing a long proof.

1. Choose View > Goal State to open the goals panel.
2. Step through the proof with Ctrl+Down line by line.
3. Click any goal to jump to the tactic that introduced it.

**Gotcha:** The panel shows goals only at the cursor position, not for the whole file.

### Recipe 5: Import and audit a third-party library

Add an external library and confirm its proofs check in your environment.

1. Choose File > Import Library and select the library package or folder.
2. Pick a target project in the dialog and click Import.
3. Run Proof > Check Project and review the report window.

**Gotcha:** Libraries pinned to a different core version fail checking until you switch the project's core in Project > Settings.

### Recipe 6: Export a proof script for sharing

Produce a clean, self-contained proof file for a collaborator.

1. Select the theorem and choose File > Export > Proof Script.
2. Enable "Include dependencies" in the export dialog.
3. Choose the save location and confirm the `.mfd` file.

**Gotcha:** Exports omit comments by default unless you check "Preserve annotations".

## FAQ

### How do I enable or disable automatic checking while I type?

Open Settings > Editor and toggle "Check on edit". Turning it off keeps the type checker manual via Ctrl+Shift+C.
​
### Can Manifold open files created in other proof assistants?

Import supports common script and library package formats, but tactic syntax differs. Expect manual porting of proof steps.

### Where does Manifold store the library search index?

The index lives in the workspace cache folder next to your project. Rebuild it from Search > Rebuild Index after large library imports.

### Does the proof engine run locally or on a remote server?

Type checking and proof scripting execute locally on your machine. No account or network connection is required.

## Notes

Manifold is a product of the Manifold Project. Windows is a trademark of Microsoft Corporation. Other product and library names are the property of their respective owners.

<!-- m:28ffc5b681 -->

