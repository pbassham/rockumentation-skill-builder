---
description: "Use when building responsive applications in Rock Mobile and need to understand color theory, dark mode support, interface colors, or apply color utility classes"
source: "https://community.rockrms.com/developer/mobile-docs"
sourceLabel: Mobile Docs
---
> **Path:** 

Understand color theory in Rock Mobile and learn how to leverage built in colors to build truly responsive and beautiful applications.

Theming is a very important aspect of a mobile application. Nowadays, dark mode responsiveness is built-in to nearly every application. Rock Mobile was able to simplify this process whilst making the design and development of mobile applications much easier.

## Interface Colors

These are the bread and butter of your application. Every single built-in text component has one of these classes applied.

![](https://community.rockrms.com/GetImage.ashx?Id=67083)

Interface colors

The colors you set here are respected in light mode. On dark mode, the colors swap in strength, allowing for a seamless transition of light and dark. For example, take the default interface colors:

![](https://community.rockrms.com/GetImage.ashx?Id=67084)

Interface Colors

This is the light mode representation of the colors. In dark mode, the values will swap:

![](https://community.rockrms.com/GetImage.ashx?Id=67085)

Interface Colors Dark Mode

To better describe the transition, when transitioning from light to dark mode:

- Medium stays the same
- The value of strong becomes the value of soft
- The value of stronger becomes the value of softest
- The value of strongest becomes the value of softer

Keep in mind, this is all **dynamic**! Meaning this is all extremely easy to utilize. All you need to do is assign an interface color to an object through CSS, and it will automatically become dark mode responsive.

These are useful colors to use around your application.

![](https://community.rockrms.com/GetImage.ashx?Id=67086)

These colors are a little more straightforward. The `Strong` and `Soft` values simply switch when transitioning from light to dark mode (and vice versa).

![](https://community.rockrms.com/GetImage.ashx?Id=67087)

The `Strong` and `Soft` values simply switch when transitioning from light to dark mode (and vice versa).

## Usage

### Supported Colors

The following colors are available to you out of the box.

- Interface-Strongest
- Interface-Stronger
- Interface-Strong
- Interface-Medium
- Interface-Soft
- Interface-Softer
- Interface-Softest
- Primary-Strong
- Primary-Soft
- Secondary-Strong
- Secondary-Soft
- Brand-Strong
- Brand-Soft
- Success-Strong
- Success-Soft
- Info-Strong
- Info-Soft
- Danger-Strong
- Danger-Soft
- Warning-Strong
- Warning-Soft

The most primary method to utilize application colors are through CSS utility classes. The pattern for these classes is as follows:

| Class | Description |
| --- | --- |
| bg-{color} | Sets the background of the element. |
| text-{color} | Sets the text color of the element. |
| border-{color} | Sets the border color of the element. |

For example:

```
//- A frame with the "softest" background and a "soft" border.
<Rock:StyledBorder 
    StyleClass="bg-interface-softest, border, border-interface-soft"
    Padding="16">
    
    //- A label with the "stronger" text color.
    <Label Text="{{ CurrentPerson.FullName }}"
        StyleClass="text-interface-strong" />
</Rock:StyledBorder>
```

Important

Using this method for applying colors causes the colors to not automatically respond to light/dark mode changes.

You can access these color variables in your application styles by using the `?color-{value}` syntax.

For example:

```
.my-card {
  padding: 16;
  background-color: ?color-interface-softest;
}

.my-header-label {
  text-color: ?color-interface-stronger;
}
```

Important

Using this method for applying colors causes the colors to not automatically respond to light/dark mode changes.

Palette colors can be used with XAML properties of type `Color` using the following syntax.

```
<Rock:Tag Text="Custom Palette Color" 
  BackgroundColor="{Rock:PaletteColor App-Primary-Soft}"
  TextColor="{Rock:PaletteColor Interface-Stronger}" />
```

Note

Interface colors don't need the "App-" prefix.

## Hex Colors

Anywhere a color is accepted, in CSS or in XAML, you can give a hexadecimal value of 3, 4, 6 or 8 digits, with an optional `#` prefix. The full form is `AARRGGBB`: the first pair of digits is the alpha channel, then red, green and blue.

| Digits | Example | Expands to | Meaning |
| --- | --- | --- | --- |
| 3 | #123 | #FF112233 | RGB, fully opaque |
| 4 | #1234 | #11223344 | ARGB |
| 6 | #112233 | #FF112233 | RRGGBB, fully opaque |
| 8 | #80112233 | #80112233 | AARRGGBB |

### Alpha Transparency

Put one of these codes in front of a six-digit color to set its opacity. For example, `#80000000` is black at 50% opacity.

| HEX | % Opacity |  | HEX | % Opacity |
| --- | --- | --- | --- | --- |
| 00 | 0% |  | 80 | 50% |
| 03 | 1% |  | 82 | 51% |
| 05 | 2% |  | 85 | 52% |
| 08 | 3% |  | 87 | 53% |
| 0A | 4% |  | 8A | 54% |
| 0D | 5% |  | 8C | 55% |
| 0F | 6% |  | 8F | 56% |
| 12 | 7% |  | 91 | 57% |
| 14 | 8% |  | 94 | 58% |
| 17 | 9% |  | 96 | 59% |
| 1A | 10% |  | 99 | 60% |
| 1C | 11% |  | 9C | 61% |
| 1F | 12% |  | 9E | 62% |
| 21 | 13% |  | A1 | 63% |
| 24 | 14% |  | A3 | 64% |
| 26 | 15% |  | A6 | 65% |
| 29 | 16% |  | A8 | 66% |
| 2B | 17% |  | AB | 67% |
| 2E | 18% |  | AD | 68% |
| 30 | 19% |  | B0 | 69% |
| 33 | 20% |  | B3 | 70% |
| 36 | 21% |  | B5 | 71% |
| 38 | 22% |  | B8 | 72% |
| 3B | 23% |  | BA | 73% |
| 3D | 24% |  | BD | 74% |
| 40 | 25% |  | BF | 75% |
| 42 | 26% |  | C2 | 76% |
| 45 | 27% |  | C4 | 77% |
| 47 | 28% |  | C7 | 78% |
| 4A | 29% |  | C9 | 79% |
| 4D | 30% |  | CC | 80% |
| 4F | 31% |  | CF | 81% |
| 52 | 32% |  | D1 | 82% |
| 54 | 33% |  | D4 | 83% |
| 57 | 34% |  | D6 | 84% |
| 59 | 35% |  | D9 | 85% |
| 5C | 36% |  | DB | 86% |
| 5E | 37% |  | DE | 87% |
| 61 | 38% |  | E0 | 88% |
| 63 | 39% |  | E3 | 89% |
| 66 | 40% |  | E6 | 90% |
| 69 | 41% |  | E8 | 91% |
| 6B | 42% |  | EB | 92% |
| 6E | 43% |  | ED | 93% |
| 70 | 44% |  | F0 | 94% |
| 73 | 45% |  | F2 | 95% |
| 75 | 46% |  | F5 | 96% |
| 78 | 47% |  | F7 | 97% |
| 7A | 48% |  | FA | 98% |
| 7D | 49% |  | FC | 99% |
|  |  |  | FF | 100% |

## Palette Colors

Alongside the interface colors, Rock includes a fixed palette based on the [Tailwind CSS](https://tailwindcss.com/docs/customizing-colors) colors. There are ten families: `gray`, `red`, `orange`, `yellow`, `green`, `teal`, `blue`, `indigo`, `purple` and `pink`. Each comes in intensities `100` through `900`, from lightest to darkest. Orange also has a `550` intensity that matches the Rock brand orange.

Important

Palette colors are fixed values. They don't change between light and dark mode, so prefer the interface colors for anything that should adapt.

### Utility Classes

Palette classes follow the same pattern as the interface color classes, with the intensity added on the end.

| Class | Description |
| --- | --- |
| bg-{color}-{intensity} | Sets the background of the element. |
| text-{color}-{intensity} | Sets the text color of the element. |
| border-{color}-{intensity} | Sets the border color of the element. |

```
<Border StyleClass="bg-gray-100, border, border-gray-400, p-16">
    <Label Text="Lots of trouble. Lots of bubble."
        StyleClass="text-gray-600" />
</Border>
```

### CSS Variables

In your stylesheets, use `?color-{color}-{intensity}`, such as `?color-gray-400`.

```
.announcement {
    background-color: ?color-blue-100;
    border-color: ?color-blue-400;
}
```

### XAML Properties

The same `Rock:PaletteColor` markup extension shown above also accepts palette names, so you can set any property of type `Color` directly.

```
<Rock:Tag Text="Custom Palette Color"
    BackgroundColor="{Rock:PaletteColor pink-800}"
    TextColor="{Rock:PaletteColor pink-200}" />
```

### Swatches

#### Gray

![](https://community.rockrms.com/GetImage.ashx?Id=67105)

#### Red

![](https://community.rockrms.com/GetImage.ashx?Id=67104)

#### Orange

![](https://community.rockrms.com/GetImage.ashx?Id=67103)

#### Yellow

![](https://community.rockrms.com/GetImage.ashx?Id=67102)

#### Green

![](https://community.rockrms.com/GetImage.ashx?Id=67101)

#### Teal

![](https://community.rockrms.com/GetImage.ashx?Id=67100)

#### Blue

![](https://community.rockrms.com/GetImage.ashx?Id=67099)

#### Indigo

![](https://community.rockrms.com/GetImage.ashx?Id=67098)

#### Purple

![](https://community.rockrms.com/GetImage.ashx?Id=67097)

#### Pink

![](https://community.rockrms.com/GetImage.ashx?Id=67096)
