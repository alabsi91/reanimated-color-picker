# `<Preview />`

<p>
  <img
    src="@assets/images/preview.png"
    alt="Initial and selected colors shown side by side with their hex values"
    width="300"
    height="50"
  />
</p>

A preview of the selected and initial color.

> [!tip]
> For a text-only preview, use the [`<PreviewText />`](https://alabsi91.github.io/reanimated-color-picker/components/preview/preview-text/) component instead.

## Props

### `colorFormat`

The color format displayed in the preview.

`type: ColorFormat` · `default: "hex"`

```ts
type ColorFormat = "hex" | "rgb" | "rgba" | "hsl" | "hsla" | "hsv" | "hsva" | "hwb" | "hwba";
```

---

### `hideInitialColor`

Hides the initial color section of the preview.

`type: boolean` · `default: false`

---

### `hideText`

Hides the preview text.

`type: boolean` · `default: false`

---

### `disableOpacityTexture`

Hides the background texture that appears when the color has an opacity less than 1.

`type: boolean` · `default: false`

---

### `style`

The preview container style.

`type: ViewStyle`[^style-override]

---

### `textStyle`

The preview text style.

`type: TextStyle`[^style-override]

[^style-override]: Certain style properties will be overridden.
