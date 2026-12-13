---
description: "Use when styling buttons with color variants, outlines, link styles, or sizes in Rock Mobile applications"
source: "https://community.rockrms.com/developer/mobile-docs"
sourceLabel: Mobile Docs
---
> **Path:** 

The `.btn` classes turn a `Button` into a styled button that uses your app's colors and adapts to light and dark mode.

## Variants

Start every button with `.btn`, then add one variant class to set its colors.

![](https://community.rockrms.com/GetImage.ashx?Id=67108)

```
<Button Text="Primary"
    StyleClass="btn, btn-primary" />
<Button Text="Success"
    StyleClass="btn, btn-success" />
<Button Text="Info"
    StyleClass="btn, btn-info" />
<Button Text="Warning"
    StyleClass="btn, btn-warning" />
<Button Text="Danger"
    StyleClass="btn, btn-danger" />
<Button Text="Dark"
    StyleClass="btn, btn-dark" />
<Button Text="Light"
    StyleClass="btn, btn-light" />
<Button Text="Link"
    StyleClass="btn, btn-link" />
```

| Class | Background | Text |
| --- | --- | --- |
| .btn-primary | Primary Strong | Interface Softest |
| .btn-secondary | Secondary Strong | Interface Softest |
| .btn-success | Success Strong | Interface Softest |
| .btn-info | Info Strong | Interface Softest |
| .btn-warning | Warning Strong | Interface Softest |
| .btn-danger | Danger Strong | Interface Softest |
| .btn-brand | Brand Strong | Interface Softest |
| .btn-dark | Interface Strong | Interface Soft |
| .btn-light | Interface Soft | Interface Strong |
| .btn-softest | Interface Softest | Interface Strongest |
| .btn-default | Transparent, with a Primary Strong border | Primary Strong |

## Outline Buttons

Outline buttons have a transparent background with a one-unit border and text in the variant color. Use `.btn-outline-{variant}` with `primary`, `secondary`, `success`, `info`, `warning`, `danger`, `dark`, `light` or `brand`.

![](https://community.rockrms.com/GetImage.ashx?Id=67116)

```
<Button Text="Primary"
    StyleClass="btn, btn-outline-primary" />
<Button Text="Success"
    StyleClass="btn, btn-outline-success" />
<Button Text="Info"
    StyleClass="btn, btn-outline-info" />
<Button Text="Warning"
    StyleClass="btn, btn-outline-warning" />
<Button Text="Danger"
    StyleClass="btn, btn-outline-danger" />
<Button Text="Dark"
    StyleClass="btn, btn-outline-dark" />
<Button Text="Light"
    StyleClass="btn, btn-outline-light" />
```

## Link Buttons

Link buttons have no background or border, only colored text. `.btn-link` uses Primary Strong. For other colors, use `.btn-link-{variant}` with `secondary`, `success`, `info`, `warning`, `danger`, `dark`, `light` or `brand`.

```
<Button Text="Skip for now"
    StyleClass="btn, btn-link-secondary" />
```

## Sizes

Add `.btn-sm` or `.btn-lg` to change a button's padding. All sizes use a bold, 17-point label and an 8-unit corner radius.

| Class | Padding |
| --- | --- |
| .btn.btn-sm | 8 16 |
| .btn | 16 |
| .btn.btn-lg | 24 16 |

![](https://community.rockrms.com/GetImage.ashx?Id=67115)

```
<Button Text="Large"
    StyleClass="btn, btn-primary, btn-lg" />
<Button Text="Default"
    StyleClass="btn, btn-primary" />
<Button Text="Small"
    StyleClass="btn, btn-primary, btn-sm" />
```

## Inline Buttons

Buttons fill the full width of their container by default. Set `HorizontalOptions` to size a button to its label and position it.

### Centered

![](https://community.rockrms.com/GetImage.ashx?Id=67112)

```
<Button Text="Centered Justified"
    StyleClass="btn, btn-primary"
    HorizontalOptions="Center" />
```

### Left

![](https://community.rockrms.com/GetImage.ashx?Id=67113)

```
<Button Text="Left Justified"
    StyleClass="btn, btn-primary"
    HorizontalOptions="Start" />
```

### Right

![](https://community.rockrms.com/GetImage.ashx?Id=67114)

```
<Button Text="Right Justified"
    StyleClass="btn, btn-primary"
    HorizontalOptions="End" />
```

---

## Modals {#modals}

Modals are the popup pages that the [ShowPopup](https://community.rockrms.com/developer/mobile-docs/commands/showpopup) command opens, and each part of one carries a CSS class you can style.

## Classes

![](https://community.rockrms.com/GetImage.ashx?Id=67118)

| Class | Element |
| --- | --- |
| .modal | The rounded container around the whole modal. It is 300 wide on phones and 600 wide on tablets. |
| .modal-anchor-top | Added to `.modal` when the popup is anchored to the top of the screen. |
| .modal-anchor-bottom | Added to `.modal` when the popup is anchored to the bottom of the screen. |
| .modal-header | The bar that holds the title and close button. It is left out when the popup has no header. |
| .modal-title | The title label in the header. |
| .modal-close | The close icon in the header. |
| .modal-body | The area that holds the page content. |

```
.modal {
    width: 340;
}

.tablet .modal {
    width: 640;
}
```

## Backdrop

The backdrop is the dimmed layer behind a modal. Set its color with `-rock-modal-backdrop-color` on the `^popuppage` selector.

```
^popuppage {
    -rock-modal-backdrop-color: #80000000;
}
```

This is the default: black at 50% opacity. The first two digits set the opacity; see [Colors](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/colors) for the full table of alpha values.
