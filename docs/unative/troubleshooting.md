# Troubleshooting

Each problem below is a message you can see in the Unity console, in a dialog, in `extraction_report.json`, or in a
`// NOTE:` line of a generated file. Start with the symptom table if you are not sure which one you have.

## Symptoms

| What you see | Most likely cause | What to do |
|---|---|---|
| The menu shows **Skipped 17** (or any large number). | **Export All Views** skips prefabs that do not inherit `UNativeBehaviour`. | Expected. Use **Export All (no contract filter)** to include every prefab. |
| A text is missing from the generated screen. | The object uses **TextMeshPro** (Unity 6's default text menu creates it), or a Text has a `ContentSizeFitter` and its height resolved to 0. | Use `UnityEngine.UI.Text` (Legacy Text), or give the text an explicit height. See [limitations](limitations.md). |
| Images are plain colored rectangles. | The Unity menu does not emit images. | Known limit — see [limitations](limitations.md#images-and-fonts). |
| Text uses the default font. | The Unity menu does not apply custom fonts, or the text uses a Unity built-in font. | Same page. |
| My handler code disappeared after exporting again. | Handler stubs live in `<Screen>.generated.tsx`, which is overwritten. | See [getting started](getting-started.md#two-files-per-screen-which-one-is-yours). |
| **owned preserved** is not 0. | Your `<Screen>.tsx` files already exist and were left alone. | Nothing — that is the intended behavior. |
| **collisions** is not 0. | Two prefabs map to the same screen name. Neither was written. | Rename one; the Console lists the folders. |
| A screen is not where you expect in the folder. | Stage 2 writes one flat folder, `UExport.AppScreens/`, named after the contract class (or the root object). | See [output](output.md). |

## Report reasons (`extraction_report.json`)

| Reason | What it means | What to do |
|---|---|---|
| `component_out_of_scope` | The component is deliberately not converted (TextMeshPro, `Outline`). | Use the supported alternative in [limitations](limitations.md), or accept that it is missing. |
| `unsupported_component` | The component is not known to the exporter. | It is ignored. If it draws something, rebuild that part with a supported component. |
| `binary_serialized` | The prefab is saved as binary. | Set Asset Serialization to Force Text and re-save the prefab. |
| `multiple_roots` | The prefab file has more than one root. | Only one root is rendered; the others are named in a `// NOTE:`. Split the prefab or set the root in the contract. |

## Messages in generated files

The image and font messages below appear only when images and fonts are emitted at all, which the Unity menu path does not do
yet (see [limitations](limitations.md#images-and-fonts)).

| Message starts with | Meaning |
|---|---|
| `Image type=Sliced is drawn as a nine-slice only while the source image size can be read at run time` | A sliced image became nine pieces. If the image size cannot be read it is stretched like a Simple image. |
| `A Text on this screen has a ContentSizeFitter` | Text size cannot be measured at export time, so the text height can resolve to 0 and the text can disappear. Give the text an explicit height. |
| `Text on this screen uses a Unity built-in font` | The text is drawn with the default React Native font. Assign a font file from your project. |
| `A built-in image has no file in the project` | The image is a Unity built-in sprite; it is drawn as a color rectangle. |
| `This screen scales lengths with a CanvasScaler, but the nested prefab ...` | A nested prefab inside a scaled canvas keeps its own reference-size lengths. See [limitations](limitations.md). |
| `The Unity wiring of this handler carries at most 1 argument` | A method takes more arguments than Unity's event wiring can send. Check the generated handler stub. |

## Dialogs and console errors

| Message | What to do |
|---|---|
| `The IR folder does not exist — run Tools/UExport/UNative/Export All Views first.` | Run stage 1 before **Export App Screens**. |
| `The selected folder has no Assets folder — choose the root of a Unity project.` | Pick the project root, not a sub-folder. |
| `No prefab inherits the contract.` | Use **Export All (no contract filter)**, or inherit `UNativeBehaviour` in your prefab script. |
| `The app screen export was aborted: ...` | The message after the colon names the file and the problem (for example a file over the size limit or a tree deeper than 64 levels). |
| `... is not supported in unattended runs` | The menu commands need a person at the editor. Use the command-line tool for unattended runs. |

## Console warnings from stage 2

| Console line | Meaning |
|---|---|
| `UExport app screen name collision [Name] <folders>` | The listed prefab folders map to the same screen name; none of them was written. Rename one. |
| `UExport app screen write failed [Name] <reason> (files already written: …)` | The screen was rendered but a file could not be written (permissions, disk space). Fix the cause and export again. |

If a message here does not match what you see, please report it: see [feedback](feedback.md).
