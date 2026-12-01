# What the export produces

An export has two stages. Each stage writes plain files you can open and read, and each stage has its own folder next to
your project's `Assets/` folder:

```
<your Unity project>/
├── Assets/
├── UExport/                 ← stage 1: intermediate files (IR)
│   ├── project_report.json
│   ├── Fixtures/
│   │   └── ConfirmPanel/       ← one folder per prefab, same path as the prefab under Assets/
│   │       ├── ui_layout.json
│   │       ├── contract.json
│   │       ├── images_manifest.json
│   │       └── extraction_report.json
│   └── Screens/ …
└── UExport.ReactNative/     ← stage 2: React Native code
    ├── ConfirmPanelView.generated.tsx
    ├── ConfirmPanelView.tsx
    └── …
```

The two folders are separate on purpose: the files you own in stage 2 are never inside the folder that stage 1 may rewrite.

## Stage 1 — intermediate files (IR), in `UExport/`

For each prefab, a folder mirrors the prefab's path (the prefab `Assets/Fixtures/ConfirmPanel.prefab` becomes
`UExport/Fixtures/ConfirmPanel/`). It holds JSON files; which ones appear depends on what the prefab contains. They are the
shared input of every renderer. The React Native renderer reads them.

| File | What it holds |
|---|---|
| `ui_layout.json` | The node tree: names, rectangles, components and their fields. |
| `contract.json` | The script that wires the prefab: its public fields and methods, and which UI events call which methods. |
| `ui_animator.json` | Animator controllers and the animation clips that touch the prefab. |
| `ui_tweens.json` | DOTween animation components on the prefab. |
| `images_manifest.json` | The sprites and fonts the prefab uses, and whether each could be found in your project. |
| `extraction_report.json` | What was extracted, skipped or reported, with a status and a reason per component. |
| `project_report.json` | One summary for the whole run, written at the `UExport/` root: the prefabs that were `processed`, `skipped` and `failed`, and scanner diagnostics. |

The files are plain JSON. Their field names are readable and are not a stable public format, so treat them as an intermediate step.

### The numbers in the stage 1 dialog

`Extracted N / skipped N / failed N`

| Number | Meaning |
|---|---|
| **extracted** | Prefabs written to `UExport/`. |
| **skipped** | With **Export All Views**: prefabs that do not inherit `UGUIExportBehaviour`. With **Export All (no contract filter)** this is normally 0. |
| **failed** | Prefabs that could not be read. The reason is in the Console and in `project_report.json`. |

## Stage 2 — React Native code, in `UExport.ReactNative/`

Stage 2 reads `UExport/` and writes, for each prefab, two files in one flat folder:

- `<Name>.generated.tsx` — the screen. **Regenerated on every export.**
- `<Name>.tsx` — your file. **Created once, then left alone.**

`<Name>` is the class name of the prefab's contract script when it has one (`ConfirmPanelView`); otherwise the name of the
prefab's root object. Characters that cannot appear in a file or component name are replaced.

The generated file starts with `// NOTE:` lines. They are part of the result, not noise: they list what the renderer
approximated, which Unity fields it read but did not apply, and what it left out. Many nodes carry their own `{/* NOTE: … */}`
too. The common ones are explained in [troubleshooting](troubleshooting.md).

### The numbers in the stage 2 dialog

`Written N / owned preserved N / failed N / collisions N / write failures N`

| Number | Meaning | What to do |
|---|---|---|
| **written** | Screens whose `.generated.tsx` was written. | — |
| **owned preserved** | Of those, the screens whose `<Name>.tsx` already existed. The tool left your file untouched. | Nothing. This is the promise working. On the first export it is 0. |
| **failed** | Screens that could not be rendered because their stage 1 files were invalid or over a limit. The reason is in the Console. | Fix the cause and export again. |
| **collisions** | Two prefabs that map to the same screen name, including two prefabs with the same name in different folders, or names that differ only in capitalization (`Foo` and `foo`). **Neither is written**, because on Windows and macOS the second would silently overwrite the first. | The Console lists the prefab folders. Rename one prefab or contract class. |
| **write failures** | The screen was rendered, but writing a file failed (permissions, disk). The Console lists which files were already written. | Fix the cause and export again: `.generated.tsx` is overwritten, and your `.tsx` is only created if it is missing. |

### Limits

| Limit | Value |
|---|---|
| Size of one stage 1 JSON file | 16 MiB |
| Depth of the node tree | 64 levels |

A prefab over a limit is reported as failed; the rest of the export continues.

## What is *not* in the output

- **Images and fonts are not drawn from the Unity menu.** Nodes that show an image become colored rectangles, and a Text keeps the
  default React Native font. `images_manifest.json` still lists the sprites and fonts the prefab uses. See
  [limitations](limitations.md#images-and-fonts).
- **Logic.** The methods you wired in Unity appear as empty handlers with a `TODO`. See
  [getting started](getting-started.md#two-files-per-screen-which-one-is-yours).
