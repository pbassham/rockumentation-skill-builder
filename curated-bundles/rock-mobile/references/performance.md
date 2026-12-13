---
description: "Use when optimizing XAML layout performance, choosing between layout types, or reducing view hierarchy overhead in Rock Mobile apps"
source: "https://community.rockrms.com/developer/mobile-docs"
sourceLabel: Mobile Docs
---
> **Path:** 

Every view on a page (each Grid, Label and Border) costs time to build, measure and draw, and that cost adds up quickly in a list. Most slow pages come down to a few things: too many views, lists that draw every row, images far larger than they display, and blocks that call the server when they don't need to.

## Fewer Views

Keep the tree flat. A `Grid` with rows and columns is cheaper than layouts nested inside layouts, and a layout around a single control usually adds nothing. For which layout to use, see [XAML Best Practices](https://community.rockrms.com/developer/mobile-docs/essentials/xaml-best-practices).

## Layout Options

Leave `HorizontalOptions` and `VerticalOptions` at their defaults unless you need something else. Each change adds measuring work. The `AndExpand` options (`FillAndExpand`, `CenterAndExpand`) are obsolete in .NET MAUI, and `VerticalStackLayout` and `HorizontalStackLayout` ignore them. To make one area take the remaining space, use a `Grid` row or column sized `*`.

Prefer `*` sizing over `Auto` in a `Grid`. An `Auto` row has to measure its content before anything else can be placed.

## Lists

| List | Use |
| --- | --- |
| Long, or length unknown | `CollectionView`. It only builds the rows on screen and reuses them as you scroll. |
| Short, about 20 items or fewer | `BindableLayout` on a stack layout. It builds every row up front, which is fine at this size. |

Never put a `CollectionView` inside a `ScrollView` that scrolls the same direction. The outer scroll gives it unlimited height, so it builds every row and loses the benefit. Use the `CollectionView`'s own `Header` and `Footer` for content above and below the list.

`ListView` and `TableView` are obsolete in .NET 10. Use `CollectionView` instead.

For Helix lists that load more as you scroll, see [Data Lists and Paging](https://community.rockrms.com/developer/mobile-docs/helix-lava-applications/data-lists-and-paging).

## Images

Request images at about the size you show them. A full-resolution photo in a 64 pixel avatar wastes download time and memory. Rock's image handler resizes on the server:

```
<Rock:Image Source="{{ 'Global' | Attribute:'PublicApplicationRoot' }}GetImage.ashx?Guid={{ photoGuid }}&amp;width=400" />
```

Ask for about twice the displayed size so the image stays sharp on high-density screens.

## Text

Use one `Label` with `Spans` instead of several Labels side by side. It's one view instead of many, and the text wraps as a single paragraph.

## Animation

Animate `TranslationX`, `TranslationY`, `Scale`, `Rotation` and `Opacity`. They move the view without measuring the page again. Animating `Margin`, `WidthRequest` or `HeightRequest` re-runs layout on every frame.

## Caching

The fastest server call is the one that never happens.

- **Dynamic Content.** On a Content block whose XAML never changes, turn Dynamic Content off. The content then ships with the app and shows with no server call.
- **Cache Duration.** For content that changes now and then, set the block's Cache Duration so the app reuses its copy instead of asking the server on every visit.

For where each of these happens, see [Render Pipeline](https://community.rockrms.com/developer/mobile-docs/essentials/render-pipeline).

## More Reading

Microsoft's [Improve app performance](https://learn.microsoft.com/dotnet/maui/deployment/performance) covers the .NET MAUI side in more depth.
