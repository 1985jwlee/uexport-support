# What is not supported — known limitations

This page lists what the converter deliberately does **not** handle. These are scope decisions, not bugs.

## TextMeshPro (TMP)

**`TextMeshProUGUI` and other `TMPro.*` components are not converted.**

- **Why:** TMP's shader-based effects (outline, glow, gradients, and so on) cannot be reproduced in
  React Native. Converting only part of a TMP text would silently produce output that differs from
  your Unity screen, so TMP is excluded entirely.
- **Symptom:** an object that uses TMP produces **no text in the generated output.** Note that the
  default text menu in Unity 6 creates TMP objects.
- **Diagnostic:** the export report contains a `component_out_of_scope` entry for each affected
  object. It means "deliberately excluded", and it is reported separately from
  `unsupported_component`.
- **Workaround:** use **`UnityEngine.UI.Text` (Legacy Text)** on the prefabs you want to convert.
  Legacy Text converts text content, font size, color, alignment, and font.

## Outline

**`UnityEngine.UI.Outline` is not converted.** React Native has no text outline and its text shadow is a single layer, so the four-direction copies an Outline draws cannot be reproduced.

- **Diagnostic:** the export report contains a `component_out_of_scope` entry for each affected object (not `unsupported_component`).

## Images and fonts

**Exporting from the Unity menu does not draw images and does not apply custom fonts.** The stage 2 menu command
(**Tools > UExport > UNative > Export App Screens**) renders layout, colors, text, controls and animation, but it does not pass the
sprite and font information to the renderer.

- **Symptom:** a node that shows a sprite becomes a plain colored rectangle (the color of its `Image`), and every `Text` uses the
  default React Native font. The generated file notes that the `font` field is present but not applied.
- **What is still available:** `images_manifest.json` lists every sprite and font the prefab uses, so nothing is lost at stage 1.
- **Not part of this product:** the author's development repository has a separate command-line pipeline and an Expo host app that
  emit images and register fonts. Neither is included in this package, and this product does not depend on them. The package
  ships stage 1 and stage 2 only; you bring your own React Native (Expo) app.
- **Fonts and licensing:** a font file is covered by its own license, not by this product; see [terms](terms.md).

## Event handlers live in the generated file

The empty handlers for the methods you wired in Unity (`function OnConfirmClicked() { // TODO … }`) are written inside
`<Screen>.generated.tsx`, which is overwritten on every export. Your `<Screen>.tsx` is a wrapper that is never overwritten, but
the wrapper cannot supply the handlers yet. Copy your handler bodies somewhere safe before you export again.

## Rich text, text size fitters, `CanvasGroup` on text and button nodes, instance overrides, nested-prefab scaling

These are known limits, decided as scope rather than bugs. Each one is a deliberate trade-off, and each can be revisited if real projects need it.

- **Rich text tags** (`<color>`, `<b>` and so on in a `Text`) are not interpreted. The tags appear as literal characters in the generated text, so the problem is visible on screen.
- **`ContentSizeFitter` on a `Text`:** the converter cannot measure text, so the node's height resolves to 0 and **the text can disappear**. Give the text an explicit height. The generated code carries a `NOTE` comment on every text that has a `ContentSizeFitter`, including the ones where you already set a height.
- **`CanvasGroup` on a text or button node** is not applied to that node (a plain wrapper node is). The generated code carries a `NOTE` comment.
- **Prefab instance overrides** other than the position and size of the `RectTransform` (for example a changed text, a swapped sprite) are not merged: every instance shows the prefab's default content. The generated code lists the overrides in a comment.
- **Nested prefabs under a scaling canvas:** when the screen uses a Canvas Scaler with a scale other than 1, a nested prefab instance's **box** is scaled but the nested prefab's own content keeps reference-resolution lengths. The generated code carries a `NOTE` comment.

## Button, slider, scrollbar and input-field states

**State colors (pressed, disabled, focused), sprite swap, and disabled `CanvasGroup` inheritance are generated for buttons, toggles, sliders, scrollbars and input fields. We watched them work on an Android emulator, but a person has not yet judged how they look and feel.**

- **Status:** the converter emits the state colors, the matching touch handlers, the sprite swap, and the disabled state inherited from parent `CanvasGroup` components. Automated tests confirm the generated code, and we checked the pressed color, the release back to the normal color, the input-field focus color, the sprite swap and the group inheritance on an Android emulator (API 30). Treat the look and feel (how dark the pressed color is, how quickly it changes) as unverified until someone has judged it.
- **What is applied:** pressed, disabled and (for input fields) focused colors; a single-sprite (PNG) swap for the pressed, focused or disabled state; a disabled parent `CanvasGroup` disables the controls below it, and `ignoreParentGroups` and a disabled (unchecked) `CanvasGroup` component follow Unity's rules.
- **Approximations you may notice:**
  - A control revived by `ignoreParentGroups` under a group that blocks interaction shows its normal color but **does not respond to touches**, because React Native cannot undo the parent's blocked input. The generated code carries a `NOTE` comment.
  - A dropdown, or a prefab instance nested inside another prefab, under a group that blocks interaction is **drawn as if it were enabled**; touches are still blocked by the group. The generated code carries a `NOTE` comment on the group.
  - Parent group opacity still multiplies down to children, as in React Native generally. The opacity of an unchecked `CanvasGroup` is left as authored, because we could not confirm what Unity does there.
  - Highlighted (hover) sprites and colors are not drawn, and neither are selected ones except the focus color and sprite of an input field — a touch screen has no hover. Sprite sheets (a slice of a sheet), built-in sprites and sprites that were not imported keep the normal image, and the generated code says why in a `NOTE` comment.
  - A read-only input field never shows the focus color: React Native does not focus a non-editable text input. We read this from React Native's source and did not watch it on a device.
  - We did not observe the case where a scrolling parent takes over a touch and releases a pressed slider or scrollbar (no sample screen has one), nor a read-only input field.
- **Not covered here:** `Animation` transitions are not played. The generated code carries a `NOTE` comment for each affected object.

## Supported Unity versions

This product targets **Unity 6000.6 or newer** (uGUI 2.6.0, which adds the built-in SafeArea component). Unity 6000.5 and older are
outside the product's scope: the SafeArea support depends on the uGUI 2.6.0 component, and we do not test older editors.

## Platforms we have verified (and the ones we have not)

**The generated React Native output has been run and checked on one platform: the Android emulator with Expo Go.** Everything else is untested, so treat it as unverified rather than as broken.

- **Verified:** Android emulator (API 37.1, Expo Go). Screens render, pressed/disabled button states work, toggle backgrounds change color while pressed (a disabled toggle ignores presses; its disabled color was not visually observed), dropdowns open and select, standalone scrollbars drag, Canvas Scaler layouts follow the window size.
- **Not verified:** iOS (any device or simulator), physical Android devices, and Android versions below 12 (API 31) beyond the fallback described below.
- **Glass blur:** the glass (backdrop blur) effect uses `expo-blur`. On Android 11 and below the generated code skips the blur and keeps only the semi-transparent fill. On Android 12 and above the blur is softer and less crisp than the system glass on iOS; we could not compare against iOS.
- **Older Android and glass borders/shadows:** the glass border (inset ring) needs Android 10+ and its outer shadow Android 9+, because they use the `boxShadow` style. We did not verify behavior below those versions.
- **Drag inside a scrolling parent:** if a draggable `EventTrigger` area sits inside a `ScrollView` that can scroll, the parent may take over the touch and end the drag early.
