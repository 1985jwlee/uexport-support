# Getting started

UNative turns a Unity uGUI prefab (a Canvas and its children) into a React Native screen. You build the screen in
Unity the way you always do; the tool writes the layout, colors, text, controls and animation as `.tsx` code, and leaves
the *logic* as clearly marked `TODO` stubs for you to fill in.

This page takes you from an empty project to a screen running in React Native. It takes about ten minutes.

## What you need

| You need | Details |
|---|---|
| **Unity 6000.6 or newer** | uGUI 2.6.0. Older editors are outside this product's scope — see [limitations](limitations.md). |
| **Prefabs saved as text** | *Project Settings > Editor > Asset Serialization = Force Text*. A binary prefab is reported as `binary_serialized` and skipped. |
| **A React Native app** | Expo is the tested path. Add `expo-blur` if you use the glass effect. |
| **A person at the editor** | The menu commands do not run in batch mode or on a build server. |

## Install

1. In Unity, open Window > Package Manager, choose My Assets, find UNative for Unity, then Download and Import. The core package
   `com.unative.core` and the React Native package `com.unative.reactnative` are installed together.
2. Optional: in Package Manager, open the package and import the samples to try the tool on before you use your own.
   There are four, and each one is self-contained:

   | Sample | What it contains | Contract scripts |
   |---|---|---|
   | **Basic Panels** | Ten small prefabs (with their animation clips and controllers), one feature each. | 2 (`ConfirmPanel`, `InputPanel`) |
   | **Portal Home** | A portal-style home screen: search header, shortcut grid, banner, stock list, tab bar. | 1 |
   | **Showcase** | Three app screens: login, settings, profile list. Covers input fields, toggles, sliders, scrolling, glass panels and an animator toast. | 3 |
   | **Threadly** | A dark community feed app UI: a feed and a post detail with a comment tree. | 2 |

   **Export All Views** only extracts prefabs that have a contract script (see below), so with all four samples imported it extracts
   those eight screens and reports the other eight Basic Panels prefabs as skipped. To export every prefab, use
   **Export All (no contract filter)**.

After the editor recompiles you will see a new **Tools > UExport > UNative** menu with four entries:

| Menu entry | What it does |
|---|---|
| **Export All Views** | Stage 1 for the prefabs that inherit `UNativeBehaviour` (see below). |
| **Export All (no contract filter)** | Stage 1 for **every** prefab in the project. |
| **Export App Screens** | Stage 2: reads the stage 1 result and writes the React Native code. |
| **Open Output Folder** | Reveals the `UExport/` folder. |

## Export your first screen

### 1. Mark the prefabs you want

**Export All Views** only picks up prefabs whose script inherits `UNativeBehaviour`. That script is your *contract*: its
public fields and methods are what the generated screen can read and call, and the UI events you wired in Unity
(for example a Button's `OnClick`) become the handlers of the generated screen.

- Starting from scratch: make your view script inherit `UNativeBehaviour` and add it to the root of the prefab.
- Just want to see what happens to a prefab you already have: use **Export All (no contract filter)**.

### 2. Run stage 1 — extract

Choose **Tools > UExport > UNative > Export All Views**. A dialog reports the result:

```
Extracted 5 / skipped 17 / failed 0
Output path: <your project>/UExport
```

- **Extracted** — prefabs written to `UExport/`.
- **Skipped** — with *Export All Views*, the prefabs that do not inherit the contract. This is normal in a project with many
  prefabs. Use *Export All (no contract filter)* if you expected them to be included.
- **Failed** — prefabs that could not be read. The reason is in the Console and in `UExport/project_report.json`.

If you see *"No prefab inherits the contract"*, nothing matched; see [troubleshooting](troubleshooting.md).

### 3. Run stage 2 — generate React Native code

Choose **Tools > UExport > UNative > Export App Screens**. A second dialog reports the result:

```
Written 22 / owned preserved 0 / failed 0 / collisions 0 / write failures 0
IR: <your project>/UExport
Output: <your project>/UExport.AppScreens
```

The code is written to **`UExport.AppScreens/`**, a folder next to `Assets/`. Each prefab produces two files — see
[output](output.md) for exactly what is in them and what each number in the dialog means.

### 4. Use the screen in your app

The package does **not** include a React Native app. Create your own (Expo is the tested path, for example
`npx create-expo-app`), and add `expo-blur` if you use the glass effect.

1. Copy the `.tsx` files you want from `UExport.AppScreens/` into your React Native app's source folder.
2. Render the screen:

```tsx
import { ConfirmPanelView } from "./ConfirmPanelView";

export default function App() {
  return <ConfirmPanelView />;
}
```

The generated screen is an absolutely positioned tree sized from your Canvas. If the Canvas uses *Scale With Screen Size*,
the lengths follow the window with the same formula Unity uses (reference resolution and *Match*). If it uses *Constant
Pixel Size*, the lengths are the Canvas pixels as authored.

Two optional props are accepted by every generated screen:

| Prop | Use |
|---|---|
| `style` | Merged over the root style — position or size the screen from outside. |
| `safeAreaInsets` | `{ top, right, bottom, left }` — pass the device insets (for example from `react-native-safe-area-context`) to feed a Unity *SafeArea* component. |

## Two files per screen: which one is yours?

| File | Who owns it | On the next export |
|---|---|---|
| `<Screen>.generated.tsx` | The tool | **Overwritten.** Do not edit it. |
| `<Screen>.tsx` | You | Created once, **never overwritten**. This is what your app imports. |

`<Screen>.tsx` starts as a thin wrapper that renders the generated screen and forwards its props. Put anything that belongs to
your app — layout around the screen, data, navigation — here.

> **Where do the handlers go?** The handler stubs for the methods you wired in Unity are written **inside**
> `<Screen>.generated.tsx`, for example:
>
> ```tsx
> function OnConfirmClicked() {
>   // TODO: move the logic of Unity's OnConfirmClicked() here
> }
> ```
>
> They are the one place you fill in by hand, and the next export overwrites that file. Until handlers can be supplied from the
> wrapper, treat regeneration as a deliberate step: copy your handler bodies out before you export again, or export once and
> maintain the file yourself. See [limitations](limitations.md).

## Read the `// NOTE:` lines

The top of every generated file, and many nodes inside it, carry `// NOTE:` comments. They are part of the result: they list what
was approximated, what was not applied, and why. Read them before you compare the screen with Unity. The most common ones are
explained in [troubleshooting](troubleshooting.md).

## Next

- [What the export produces](output.md) — every file and every number in the dialogs.
- [Known limitations](limitations.md) — what is deliberately not converted (TextMeshPro, images and fonts from the menu path, and more).
- [Troubleshooting](troubleshooting.md) — messages and what to do.
- [Terms](terms.md) · [Feedback](feedback.md)
