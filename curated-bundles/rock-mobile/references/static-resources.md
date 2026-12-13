---
description: Use when building reusable data resources with Lava or creating shared templates for Rock mobile views
source: "https://community.rockrms.com/developer/mobile-docs"
sourceLabel: Mobile Docs
---
> **Path:** 

Mobile1.0

A static resource is a value defined once in a page's XAML and reused by name with `{StaticResource Key}`. Rock pages use them for two things: data built with Lava, and templates shared by several views. Define the resource in the `Resources` of an element that contains the views using it, above them in the markup. XAML sent from the server can't refer forward.

## Dynamic JSON

Build a JSON array with Lava from any content, such as Content Channel items, and turn it into a bindable object with [From Json](https://community.rockrms.com/developer/mobile-docs/essentials/controls/xaml-extensions/from-json). Since you write the JSON structure yourself, the whole result doesn't need `ToJSON`. It does still need `XamlWrap`, and the `{}` prefix keeps XAML from reading the opening brace as a markup extension.

```
{% contentchannelitem where:'ContentChannelId == 21 && StartDateTime <= "{{ 'Now' | Date }}"' sort:'StartDateTime desc' securityenabled:'false' %}
{% assign closeCurly = '}' -%}
{%- capture seriesJSON -%}
[
    {%- for item in contentchannelitemItems -%}
    {
        "Id": {{ item.Id | ToJSON }},
        "Title": {{ item.Title | ToJSON }},
        "Summary": {{ item | Attribute:'Summary' | ToJSON }},
        "ImageId": {{ item | Attribute:'SeriesImage','RawValue' | ToJSON }},
        "MessageCount": {{ item.ChildItems | Size | ToJSON }}
    {% if forloop.last %}{{ closeCurly -}}{% else %}{{ closeCurly | Append:', ' -}}{%- endif -%}
    {%- endfor -%}
]
{%- endcapture -%}
{% endcontentchannelitem %}

<VerticalStackLayout>
    <VerticalStackLayout.Resources>
        <Rock:FromJson x:Key="Series">
            {}{{ seriesJSON | XamlWrap }}
        </Rock:FromJson>
    </VerticalStackLayout.Resources>

    <CarouselView ItemsSource="{StaticResource Series}">
        <CarouselView.ItemTemplate>
            <DataTemplate>
                <Label Text="{Binding Title}"
                    StyleClass="title1" />
            </DataTemplate>
        </CarouselView.ItemTemplate>
    </CarouselView>
</VerticalStackLayout>
```

## Shared Templates

A `DataTemplate` defined as a resource can be the `ItemTemplate` of any number of views below it.

```
<VerticalStackLayout>
    <VerticalStackLayout.Resources>
        <DataTemplate x:Key="SeriesTemplate">
            <Grid RowDefinitions="Auto,Auto"
                WidthRequest="180"
                RowSpacing="8">
                <Rock:Image Source="{Binding ImageId, StringFormat='{{ 'Global' | Attribute:'PublicApplicationRoot' }}/GetImage.ashx?Guid={0}'}"
                    HeightRequest="160"
                    Aspect="AspectFill" />
                <Label Text="{Binding Title}"
                    Grid.Row="1"
                    StyleClass="body, bold" />
            </Grid>
        </DataTemplate>
    </VerticalStackLayout.Resources>

    <CarouselView ItemsSource="{StaticResource Series}"
        ItemTemplate="{StaticResource SeriesTemplate}"
        HeightRequest="250"
        PeekAreaInsets="20,0,40,0" />
</VerticalStackLayout>
```

## Related

- [From Json](https://community.rockrms.com/developer/mobile-docs/essentials/controls/xaml-extensions/from-json)
- [Lava](https://community.rockrms.com/developer/mobile-docs/essentials/lava)
