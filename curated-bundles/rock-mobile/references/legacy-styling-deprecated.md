---
description: "Use when migrating Rock mobile apps from Legacy or Blended style frameworks to Default, or styling mobile components with colors, borders, and CSS utility classes"
source: "https://community.rockrms.com/developer/mobile-docs"
sourceLabel: Mobile Docs
---
> **Path:** 

Warning

The Legacy and Blended options of the Mobile Style Framework setting are retired in Rock Core 21. Switch your app to Default (.NET MAUI) before then. The [Migrating](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/migrating) guide covers the move.

This page documents the utility classes and CSS variables that the Legacy and Blended style frameworks provide.

## Colors

*The world is much brighter with color.*

Application Colors are the colors you define for your app. The names should look familiar, since they come from the [Bootstrap](https://getbootstrap.com/) framework. Hex values, alpha transparency and the palette colors work in every style framework, and are covered on [Colors](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/colors).

### Interface Colors

There are several interface colors that can be set through the mobile application settings. The follow CSS notation can be used to access these colors in your application's stylesheets.

- `?color-background` - the background color for the application.
- `?color-heading` - the text color for headings.
- `?color-text` - the general text color.

### Application Colors

The following colors are available for you to use and customize for your application. You can access these colors in your CSS using the notation `?color-colorname` (e.g. `?color-primary`).

![](https://community.rockrms.com/GetImage.ashx?Id=67106)

Application colors can be used with XAML properties of type `Color` using the following syntax.

```
<Rock:Tag Text="Custom Pallette Color" 
        BackgroundColor="{Rock:PaletteColor pink-800}"
        TextColor="{Rock:PaletteColor App-Primary}" />
```

## Borders

Border radius and border width classes work in every style framework and are covered on [Utilities](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/utilities).

### Border Color

Applies to: [Button](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.button?view=xamarin-forms), [Frame](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.frame?view=xamarin-forms), [ImageButton](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.imagebutton?view=xamarin-forms)

The application colors can be used to set border colors. Palette border classes such as `.border-gray-400` work in every framework and are covered on [Colors](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/colors).

#### Application Colors

Note that the actual colors you select will be substituted for the `?color-value`.

| Class | Property |
| --- | --- |
| .border-primary | color: ?color-primary; |
| .border-secondary | color: ?color-secondary; |
| .border-success | color: ?color-success; |
| .border-danger | color: ?color-danger; |
| .border-warning | color: ?color-warning; |
| .border-info | color: ?color-info; |
| .border-light | color: ?color-light; |
| .border-dark | color: ?color-dark; |
| .border-white | color: ?color-white; |

## Text

These are the text classes the legacy frameworks provide. Alignment, line height, bold, italic and the `.link` class work in every framework and are covered on [Typography](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/typography); text shadows are on [Utilities](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/utilities).

### Background Color

Applies to: [VisualElement](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.visualelement?view=xamarin-forms)

The application colors can be used to set background colors. Palette background classes such as `.bg-gray-400` work in every framework and are covered on [Colors](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/colors).

#### Application Colors

Note that the actual colors you select will be substituted for the `?color-value`.

| Class | Property |
| --- | --- |
| .bg-primary | color: ?color-primary; |
| .bg-secondary | color: ?color-secondary; |
| .bg-success | color: ?color-success; |
| .bg-danger | color: ?color-danger; |
| .bg-warning | color: ?color-warning; |
| .bg-info | color: ?color-info; |
| .bg-light | color: ?color-light; |
| .bg-dark | color: ?color-dark; |
| .bg-white | color: ?color-white; |

### Text Size

Applies to: [Button](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.button?view=xamarin-forms), [DatePicker](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.datepicker?view=xamarin-forms), [Editor](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.editor?view=xamarin-forms), [Entry](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.entry?view=xamarin-forms), [Label](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.layout?view=xamarin-forms), [Picker](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.picker?view=xamarin-forms), [SearchBar](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.searchbar?view=xamarin-forms), [TimePicker](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.timepicker?view=xamarin-forms), [Span](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.span?view=xamarin-forms)

Several utility classes have been created to help you size your text. Apple and Google both have styling standards for various types of text in your application. We've provided a set of classes for their UI patterns as well as a general set if you prefer to go your own way.

Regardless of how you proceed, it's recommended to consider the font scaling set by the user in their device settings. For those that are hard of sight, they may increase the overall font size to easily read the content. Setting a fixed font size in XAML or CSS won't respect the scale setting, so things could look a bit wonky or be difficult to read with scaling enabled.

#### Named Sizes

The following classes allow you to size your text the way that Apple and Google intended. Using these classes will also allow your app to respect an individual's settings to scale the fonts larger or smaller on their device.

| Class | iOS | Android |
| --- | --- | --- |
| .text | 16 | 14 |
| .text-xs | 11 | 10 |
| .text-sm | 13 | 14 |
| .text-md | 16 | 17 |
| .text-lg | 20 | 22 |
| .text-body | 17 | 16 |
| .text-title | 28 | 24 |
| .text-subtitle | 22 | 16 |
| .text-caption | 12 | 12 |

These classes correspond to [Named Font Sizes](https://learn.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/text/fonts#understand-named-font-sizes) in Xamarin Forms, which you can set directly via CSS if you desire. Your CSS definition might look like: `.custom-label {font-size: large;}`

#### Heading Sizes

Not to add yet another sizing pattern, but we've added utility classes for headings. These are helpful when using content that is being converted from HTML or Markdown. You can easily override these sizes in your own CSS. Note that these do not respect scale by default.

| Class | Property |
| --- | --- |
| .h1 | 27 |
| .h2 | 20 |
| .h3 | 18 |
| .h4 | 16 |
| .h5 | 14 |
| .h6 | 14 |

### Color

Applies to: [Button](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.button?view=xamarin-forms), [DatePicker](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.datepicker?view=xamarin-forms), [Editor](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.editor?view=xamarin-forms), [Entry](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.entry?view=xamarin-forms), [Label](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.layout?view=xamarin-forms), [Picker](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.picker?view=xamarin-forms), [SearchBar](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.searchbar?view=xamarin-forms), [TimePicker](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.timepicker?view=xamarin-forms), [Span](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.span?view=xamarin-forms)

The application colors can be used to color text. Palette text classes such as `.text-gray-400` work in every framework and are covered on [Colors](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/colors).

#### Application Colors

Note that the actual colors you select will be substituted for the `?color-value`.

| Class | Property |
| --- | --- |
| .text-primary | color: ?color-primary; |
| .text-secondary | color: ?color-secondary; |
| .text-success | color: ?color-success; |
| .text-danger | color: ?color-danger; |
| .text-warning | color: ?color-warning; |
| .text-info | color: ?color-info; |
| .text-light | color: ?color-light; |
| .text-dark | color: ?color-dark; |
| .text-white | color: ?color-white; |

### Weights & Styles

Applies to: [Button](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.button?view=xamarin-forms), [DatePicker](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.datepicker?view=xamarin-forms), [Editor](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.editor?view=xamarin-forms), [Entry](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.entry?view=xamarin-forms), [Label](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.layout?view=xamarin-forms), [Picker](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.picker?view=xamarin-forms), [SearchBar](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.searchbar?view=xamarin-forms), [TimePicker](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.timepicker?view=xamarin-forms), [Span](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.span?view=xamarin-forms)

The following two weights are available as utility classes.

#### Bold

Use the `.font-weight-bold` utility class to bold text.

```
<Label StyleClass="font-weight-bold" Text="Lots of trouble. Lots of bubble." />
```

#### Italic

Use the `.font-italic` utility class to make the text italic.

```
<Label StyleClass="font-italic" Text="Lots of trouble. Lots of bubble." />
```

#### Underline

Use the `.text-underline` utility class to underline text.

```
<Label StyleClass="text-underline" Text="Lots of trouble. Lots of bubble." />
```

#### Strikethrough

Use the `.text-strikethrough` utility class to place a line through your text.

```
<Label StyleClass="text-strikethrough" Text="Lots of trouble. Lots of bubble." />
```

## Components

Button and modal styling works in every framework and is covered on [Buttons](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/buttons) and [Modals](https://community.rockrms.com/developer/mobile-docs/styling/style-guide/modals).

### Tags

Tags are amazing as they come, but you can style them with just a bit of CSS.

#### Tag Selectors

Tags can be selected in CSS using the `.tag` class. There are several additional hooks available to limit your selections.

| Selector | Description |
| --- | --- |
| .tag-sm | Selects only small tags. |
| .tag-md | Selects the default sized tags. |
| .tag-lg | Selects only large tags. |
| .tag-\[type\] | Selects tags by their type. Options include:   .tag-primary   .tag-secondary   .tag-success   .tag-info   .tag-warning   .tag-danger |

#### Example

```
.tag.tag-sm.tag-info {
    /* would select small tags of type info */
}
```

#### Styling the Tag's Text

To style the text of the tag use the `.tag-text` child selector.

```
.tag .tag-text {
    color: #ee7625;
}
```

### Bible

The Bible Reader element renders all the child elements in a StackLayout. In many cases we use the standard style class names, so if you need to modify how something looks you should probably constrain it to the [Bible Reader](https://community.rockrms.com/developer/mobile-docs/essentials/controls/content-controls/bible-reader) itself, such as `^BibleReader .paragraph`.

#### Headings

There are a few different types of headings in the Bible. They all render as a Label with the style class `heading`.

Psalms also has one additional header type that you will encounter. There are 5 "sub-books" in Psalms. These are treated as headings that get an additional style class of psalm-book.

#### Sub heading

Subheadings are primarily used in Psalms and Song of Solomon and are rendered as a Label with the style class `subheading`. There are some additional classes that will be applied in certain use cases:

- **psalm-title** – An introduction to the Psalm, usually giving the author or circumstances of its composition (e.g., Psalm 23)
- **speaker** – Used only in Song of Solomon. In the printed text, appears centered in small caps.
- **psalm-acrostic-title** – Only in Psalm 119. Contains the Hebrew letter for that section.
- textual-note – Appears only before John 8 and Mark 16.

#### Block

There are places where one or more verses are supposed to be shown "blocked off" from other verses. In a physical Bible, this is denoted by vertical space before and after the block of verses. In the mobile rendering of the Bible this is handled by an empty ContentView before and after the block of verses. Both of these ContentView's have the style class block.

#### Text

Finally there is the normal paragraph text that contains the content of the verses. These are also rendered as Label elements and have the style class text.

#### Copyright

The default copyright text is rendered in a [Html](https://community.rockrms.com/developer/mobile-docs/essentials/controls/content-controls/html) container and will have the copyright class applied to it. The individual inside will have the paragraph class applied to them.

Note

When using a custom font in the BibleReader, ensure that the following unicode characters are provided: \\x2070, \\x00b9, \\x00b2, \\x00b3, \\x2074, \\x2075, \\x2076, \\x2077, \\x2078, \\x2079.

## Legacy CSS Variables

These variables are replaced only when the app uses the Legacy or Blended style framework. Their values come from the Text Color, Heading Color and Background Color fields in the app's Style settings.

| Variable | Replaced with |
| --- | --- |
| ?color-text | Text Color |
| ?color-heading | Heading Color |
| ?color-background | Background Color |

---

## 👨‍💻 Developers {#developers}

# 👨‍💻 Developers

---

## Fundamentals {#fundamentals}

*We all have to start somewhere, so why not start at the beginning.*

## Important Note for Developers

Adding a new block type into the mobile application itself is not supported at this time. It has been discussed but there are various issues that come up with making changes to the mobile application, even for the core team. Therefore at the moment pull requests will not be supported to the mobile application itself. Though if you have ideas bring them up, it's not that we don't want to add new features, they are just more complex to implement as it requires synchronizing the rollout between your users and your server. That said there are various ways to add new functionality to the mobile application without having to modify the application itself.

First, you can re-use existing block types and simply provide different configuration options. While some block types that wouldn't do much, for example a Workflow Entry block, others allow you great flexibility depending on what configuration you send them. Two blocks that excel at customization are the `Content` and `Dynamic Content` block types. Before we get to those, lets talk about some commands that are available to all blocks.

## Pages and Blocks

First, the content in the app is provided via pages and blocks from your Rock server. Each Rock page represents a page in your mobile application and the blocks on that Rock page define the content that is displayed on the page. A page can contain either a single block or multiple blocks. For example, you might have a block that provides a banner image at the top and then a second block that shows a scrolling list of content channel items.

Because a block that provides information for a mobile application does not have a web presence, a new block type was created. Part of the reason for this was performance. It takes a long time to instantiate a regular `RockBlock` because we have to initialize the entire page and ASP.NET stack to do it properly. For these reasons, a new base block type was created: `IRockBlockType`. This interface provides the minimal required bits and pieces in order to have a block exist in the system. There is also a base class that provides a a number of helper methods for your blocks: `RockBlockType`.

The next piece of the block puzzle is a new interface that defines that an `IRockBlockType` can be used for mobile applications: `IRockMobileBlockType`. This defines a few properties and methods that must exist for a block to be able to provide the required information to a mobile application:

- RequiredMobileAbiVersion - This defines the minimum "Abi" (no that's not a typo) version that the mobile application must support in order for the block to function correctly. For example, if we add a new supported block type in the mobile app, this number would increase.
- MobileBlockType - This instructs the mobile application which class to instantiate to handle displaying and interacting with the block data.
- GetMobileConfigurationValues() - Returns a customized object that is JSON encoded and passed to an instance of the MobileBlockType above. This allows you to return a custom set of configuration values based on the block's settings. For example, you might have a block setting where the user selects a Defined Value. The value is stored as a Guid which isn't too helpful for display purposes, so you might use this method to send over the display value of the Defined Value instead.

### Block Actions

Another aspect of these new block types is that they support their own API actions. This allows your block to respond to API requests without having to build a new API endpoint. A block's action has a name and set of parameters. The action name does not have to be unique in the system.

In the context of a mobile application, you might have a block that displays a large set of data but you only want to load 5 items at a time. Instead of creating a new API endpoint to deal with loading those next pages of items, you simply define an action on your block type that takes a parameter of "page number" and returns the set of 5 items for that page.

A block type can have any number of actions, each taking their own set of parameters.

### Custom Settings

Most blocks have a pretty simple configuration UI and can just use the standard Attribute Values configuration view. A few blocks might need a more custom UI to handle dynamically showing and hiding elements based on the user's selection. Don't worry, we've got you covered. There is a way to build a custom UI that is displayed in the Block Settings popup in either pure C# code or with an .ascx file.

A custom setting UI is declared by creating a subclass of `RockCustomSettingsProvider` or `RockCustomSettingsUserControlProvider`. The former allows you to build the UI in pure C# while the latter uses an `ascx` user control to build the UI. Whichever class you inherit from, you would then add a `[TargetType( typeof( nnn ) )]` decorator on your subclass. This `TargetType` identifies the class type that it targets. In other words, the block type class you are building a custom settings UI for.

You can define more than one custom settings UI for your block by creating multiple sub-classes. Each implementation specifies the title used on the tab the UI is housed inside. This means if you have a rather complex UI that would be easier in multiple tabs, you can do just that (though they cannot interact with each other).

As a bonus, if all of your settings are custom settings, meaning the `Basic Settings` tab would normally be empty, you can define the title of your custom settings tab to be `Basic Settings` and it will put placed in the `Basic Settings` tab rather than a new tab.

## Dates and Times

Generally speaking, any dates that travel over the wire (network) should be passed in a DateTimeOffset object. This allows us to capture the original time zone data. Once we have it captured we can decide if we need to discard the time zone info or not. But if we don't have it, our hand is forced.

When exposing the date to the user, via Lava or some other means the user would be interacting with, it should be converted to the device's time zone. This can be easily done by the `DateTimeOffset.LocalDateTime` property.

One notable exception to this rule is anytime you are working with a "concrete" date. That is a date that shouldn't change across time zones. For example, a person's Birth Date. We don't say "I was born on June 3rd, UTC-07:00". We just say "June 3rd". It doesn't matter what time zone you are in, you celebrate your birthday when the calendar says it's June 3rd. In these cases, you especially need to use DateTimeOffset on the wire but you can discard the time zone information by accessing the `DateTimeOffset.Date` property. If you just use a DateTime object then it will be converted to local time zone and you won't know what the original value was.

A related example of a concrete date is group attendance. The group meets on "Wednesdays at 7pm", not "Wednesdays at 7pm UTC-07:00". So when the leader takes attendance and says "John was here on Wednesday at 7pm", we discard any time zone information and just take the date and time as a concrete date. Even though this might not be a technically correct timestamp.

Working with multiple time zones requires some judgement calls. Sometimes we need to convert, sometimes we don't. If you are unsure, ask the product owner.

---

## Versioning {#versioning}

Every feature in Rock Mobile depends on up to three versions: the Mobile shell your app runs, the Rock server it connects to, and the operating system on the phone. The tags at the top of each page tell you which of these a feature needs, so you can tell at a glance whether it will work for your church.

## Three Versions

| Version | What it is | Who controls it |
| --- | --- | --- |
| **Mobile** | The app people install, built from the Rock Mobile shell | Your church, when you publish through App Factory |
| **Core** | Your Rock server, which sends the app its pages, blocks and data | Your church, when you update Rock |
| **iOS / Android** | The operating system on each phone | Each person, on their own device |

A feature works only when all three are new enough. A block that needs Mobile19.1  Core19.1 won’t show up for a church on Mobile 19.1 that still runs Rock 18.

## Shell Versions

**Since 19.1, the shell’s version number matches Rock’s.** Shell versions 1.0 through 7.0 were numbered on their own. After 7.0 the shell switched to Core’s numbering, so a Mobile 20.0 shell pairs with Rock 20.0.

- **Match your shell to your server.** We recommend publishing a shell at or below your Rock version. A newer shell often works but isn’t officially supported. See [Shell Update Requirements](https://community.rockrms.com/developer/mobile-docs/app-factory/shell-update-requirements).
- **Release lines follow Rock.** Each shell release line, such as 20.0 or 20.1, gets fixes the same way the matching Rock line does.
- **Try a version before publishing it.** Pre-release builds of the Rock Core app are opt-in test versions you can install through TestFlight or Firebase App Distribution. See [Pre-Release Testing](https://community.rockrms.com/developer/mobile-docs/app-factory/pre-release-testing).

## Minimum OS

Starting with Mobile 19.4, Rock Mobile supports iOS 15 and Android 7 or later. Anything without a platform tag works on both platforms at those versions. Older shells have different minimums, listed in [OS Version Requirements](https://community.rockrms.com/developer/mobile-docs/developers/shell-platform-support).

## Reading Tags

Each page lists the versions it needs in tags on its first line. You’ll see them on blocks, controls, commands and settings.

| Tag | Meaning |
| --- | --- |
| Mobile6.0 | Needs shell 6.0 or later. |
| Core17.0 | Needs Rock 17.0 or later on the server. |
| Mobile19.1  Core19.1 | Needs both. Mobile always comes first, since nearly everything needs a shell version. |
| iOS16.1 | iOS 16.1 or later only. Not available on Android. |
| Android | Android only, on any supported version. |
| iOS17  Android12 | Works on both, but each needs a newer OS than the app’s minimum. |
| No tags | Works on any supported shell, server and OS. |

Tags show only the minimum versions. Differences in how a feature behaves on iOS and Android are explained on its own page.
