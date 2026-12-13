---
description: "Use when implementing audio or video playback, configuring media players, handling streaming formats, or integrating Rock's Media Accounts with playback analytics"
source: "https://community.rockrms.com/developer/mobile-docs"
sourceLabel: Mobile Docs
---
> **Path:** 

Mobile6.0  Core12.4

*Inherits from [Maui.CommunityToolkit.MediaElement](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/maui/views/mediaelement?tabs=android)*

This versatile control lets you play audio and video files natively within your app. It offers a wide range of properties to customize the playback experience and includes expected OS-level features like fullscreen, picture-in-picture, TV casting, captions (when available), and more.

Elevate your content experience by integrating with Rock’s [Media Accounts](https://community.rockrms.com/Rock/BookContent/9#digitalmedia). When powered by a Media Element, the associated watch map unlocks features like analytics and cross-platform watch history—so users can start playback on one device and pick up right where they left off on another, as long as they're signed in.

Tip

When playing videos, it's recommended to provide the HLS format over a fixed resolution. This allows the player to determine the appropriate resolution based on network speed, so people with a slower connection aren't forced to buffer a high resolution video.

### YouTube

You might assume you can use the native Media Player to play videos uploaded to YouTube, but that’s not possible due to platform restrictions. YouTube doesn’t provide the direct video source required by our player, as they maintain full control over playback through their own interface.

Uploading media content to YouTube is a great strategy for the audience there, however it's recommended to host videos elsewhere for the best integration with your digital platforms. If you sync these into Rock as Media Elements, you'll gain access to the analytics that Rock provides.

##### ⚠️ YouTube Embeds and HTTP Referrer Requirement

As of October 2025, YouTube now requires an HTTP referrer for all embedded video playback.

Apps that embed YouTube videos directly in a WebView without a hosting context will experience blocked playback. This includes using `<WebView Source="{{ videoUrl }}" />` with direct YouTube links. When the referrer is missing, YouTube will block playback and show **Error 153**.

This change is required by YouTube and cannot be bypassed with client-side logic. Any future YouTube embeds in Rock Mobile should use the pattern below to ensure consistent playback.

**Solution**

1. Create a hosted HTML page that embeds the YouTube video using an <iframe\>
2. Point the WebView to that hosted page instead of the direct YouTube embed URL.
3. Ensure the page is served over HTTPS and includes proper headers so the HTTP referrer is passed to YouTube.

**Hosted Page Example**

```
<!DOCTYPE html>
  <html>
  <body style="margin:0; padding:0;">
    <iframe width="100%" height="100%" src="https://www.youtube.com/embed/{{ videoId }}" frameborder="0" allowfullscreen>
    </iframe>
  </body>
</html>
```

Now, link to your hosted page instead of the video embed URL:  
`<WebView Source="https://yourdomain.com/embed.html" />`

### Properties

| Property Name | Type | Description |
| --- | --- | --- |
| Title | string | The title of the media being played. |
| Subtitle | string | The subtitle of the media being played. |
| IsCastEnabled | bool | Indicates if casting to external devices is enabled. |
| ThumbnailSource | string | The source of the thumbnail image. |
| WatchMap | WatchMapParameters | Parameters for watching the media with mapped data. |
| PlaybackCompletedCommand | ICommand | Command executed when media playback is completed. |
| PlaybackCompletedCommandParameter | object | Parameter for the playback completed command. |
| ThumbnailPosition | double? | The position of the thumbnail in the media timeline. |
| PlayButtonSource | string | The source of the play button image. |
| InitialAspectRatio | string | The initial aspect ratio of the media player. |
| ShowThumbnail | bool | Indicates whether the thumbnail should be shown. |
| AllowsPictureInPicturePlayback | bool | iOS only. Indicates whether Picture in Picture is enabled. Defaults to true. |

Note

The Media Player received major updates in v6. While all existing properties from earlier versions should still function, they’re now considered deprecated.

#### Watch Map Properties

Mobile2.0  Core12.4

The easiest way to get data needed for a Watch Map is to use the [AppendWatches filter](https://community.rockrms.com/lava/filters/other-filters#appendwatches).

| Property | Type | Description |
| --- | --- | --- |
| SaveChanges | bool | If true then changes to the watch map will be saved to the server. Defaults to true. |
| WatchMap | string | Encoded representation of the previously saved watch map. Defaults to null. |
| InteractionGuid | Guid? | Identifier of the existing Interaction. Defaults to null. |
| MediaElementGuid | Guid? | Identifier of the MediaElement. Required to save changes. Defaults to null. |
| RelatedEntityTypeId | int? | Optional value for RelatedEntityTypeId. Defaults to null. |
| RelatedEntityId | int? | Optional value for RelatedEntityId. Defaults to null. |

### Inherited Properties

These properties are inherited from the control we built on top of. You can view a full list of the supported properties [here](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/maui/views/mediaelement?tabs=android#properties), although we've trimmed down this documentation to only have the ones of interest.  

| Property | Type | Description | Default Value |
| --- | --- | --- | --- |
| Aspect | Aspect | Determines the scaling mode for the media. | Aspect.AspectFit |
| ShouldAutoPlay | bool | Automatically start playback when the Source is set. Bindable. | false |
| ShouldLoopPlayback | bool | Resume playback after reaching the end. Bindable. | false |
| ShouldKeepScreenOn | bool | Keep screen active during playback. Bindable. | false |
| ShouldMute | bool | Whether the audio is muted. Bindable. | false |
| ShouldShowPlaybackControls | bool | Show platform playback controls. Shown briefly on iOS/Windows. Bindable. | true |
| Source | string | Media source URL. |  |
| Speed | double | Playback speed. Bindable. | 1 |

### Examples

A simple player with Source defined:

```
<Rock:MediaPlayer Source="https://example.com/video_file.mp4" />
```

Inclusion of the WatchMap object and some properties:

```
<Rock:MediaPlayer Source="https://example.com/video_file.mp4">
  <Rock:MediaPlayer.WatchMap>
      <Rock:WatchMapParameters MediaElementGuid="{{ mediaElement.Guid }}"
          InteractionGuid="{{ interactionGuid }}"
          WatchMap="{{ watchMap }}" />
  </Rock:MediaPlayer.WatchMap>
</Rock:MediaPlayer>
```

This example shows how to pull the Watch Map data directly via SQL, if the [AppendWatches filter](https://community.rockrms.com/lava/filters/other-filters#appendwatches) in Lava isn't a good fit (uncommon).

```
<Grid>
    {% mediaelement id:'1' %}
        {% assign interactionGuid = null %}
        {% assign watchMap = null %}
        {% if CurrentPerson and CurrentPerson != null %}
            {% sql personId:'{{ CurrentPerson.Id }}' mediaId:'{{ mediaelement.Id }}' %}
SELECT TOP 1
[I].[Guid],
[I].[InteractionData]
FROM [Interaction] AS [I]
INNER JOIN [InteractionComponent] AS [IComp] ON [IComp].[Id] = [I].[InteractionComponentId]
INNER JOIN [InteractionChannel] AS [IChan] ON [IChan].[Id] = [IComp].[InteractionChannelId]
INNER JOIN [PersonAlias] AS [PA] ON [PA].[Id] = [I].[PersonAliasId]
WHERE [IChan].[Guid] = 'D5B9BDAF-6E52-40D5-8E74-4E23973DF159'
  AND [PA].[PersonId] = @personId
  AND [IComp].[EntityId] = @mediaId
  AND [I].[InteractionDateTime] >= DATEADD(DAY, -7, GETDATE())
ORDER BY [I].[InteractionDateTime] DESC
            {% endsql %}
            {% assign result = results | First %}
            {% if result != null %}
                {% assign interactionGuid = result.Guid %}
                {% assign watchMap = result.InteractionData | FromJSON | Property:'WatchMap' %}
            {% endif %}
        {% endif %}
        <Rock:MediaPlayer Source="{{ mediaelement.DefaultFileUrl | Escape }}"
            ThumbnailSource="{{ mediaelement.DefaultThumbnailUrl | Escape }}">
            <Rock:MediaPlayer.WatchMap>
                <Rock:WatchMapParameters MediaElementGuid="{{ mediaelement.Guid }}"
                    {% if interactionGuid != null %}
                        InteractionGuid="{{ interactionGuid }}"
                        WatchMap="{{ watchMap }}"
                    {% endif %}
                    />
            </Rock:MediaPlayer.WatchMap>
        </Rock:MediaPlayer>
    {% endmediaelement %}
</Grid>
```

---

## Notification Box {#notification-box}

Mobile1.0

*Inherits from [Xamarin.Forms.Frame](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.frame)*

It happens. Something goes wrong and you need to display an error message to the user. Or perhaps something goes right and you want to be sure the user has feedback that everything is taken care of. Either way, you need a nice way to display a message on the page that has some nice colorful visual indicators.

The NotificationBox allows you to display a color-coded notification on the page. The notification will be colored to match the type of notification and contain the text you specify. You can also include an optional header text to stand out even more.

### Properties

| Property | Type | Description |
| --- | --- | --- |
| Text | string | The text to be displayed as the message of the notification. |
| HeaderText | string | An optional bit of text that can be used to give the user context about the message. |
| NotificationType | [NotificationType](https://community.rockrms.com/developer/mobile-docs/essentials/controls/content-controls/notification-box#notification-type) | The type of notification to display. Defaults to Information. |

#### Notification Type

- Information
- Success
- Validation
- Warning
- Error
- Primary
- Secondary
- Dark
- Light

### Example

```
<Rock:NotificationBox NotificationType="Information"
                      HeaderText="Information Needed"
                      Text="Please update your information below to keep our records current." />
```

![](https://community.rockrms.com/GetImage.ashx?Id=67158)

---

## Paragraph Text {#paragraph-text}

Mobile1.0

*Inherits from [Xamarin.Forms.StackLayout](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/layouts/stack-layout)*

Using a normal Label for text works great, but if you have several paragraphs worth of text it won't have the best typography. Correctly styled text should have a good amount of spacing between paragraphs. This helps individuals to read the content quicker. Using a single Label will give you the proper line returns, but it won't have the best spacing.

The ParagraphText control allows you provide a text string that contains several paragraphs worth of content. It will parse this and ensure each paragraph gets its own Label. These labels will have a CSS style class of `body` applied to them. It's this class that applies the correct amount of margin below the Label. You can also override this class to provide a different-sized text/margin.

### Properties

| Property | Type | Description |
| --- | --- | --- |
| Text | string | The text to show. This can also be provided via the content of the tag. |
| LabelCssClass | string | A string of the CSS classes to apply to each Label that represents a paragraph. If no value is applied each paragraph will have a body class added to it. |

### Example

```
<Rock:ParagraphText>
    Leverage agile frameworks to provide a robust synopsis for high level
    overviews. Iterative approaches to corporate strategy foster collaborative
    thinking to further the overall value proposition. Organically grow the
    holistic world view of disruptive innovation via workplace diversity
    and empowerment.
    Bring to the table win-win survival strategies to ensure proactive
    domination. At the end of the day, going forward, a new normal that has
    evolved from generation X is on the runway heading towards a streamlined
    cloud solution. User generated content in real-time will have multiple
    touchpoints for offshoring.
    Capitalize on low hanging fruit to identify a ballpark value added
    activity to beta test. Override the digital divide with additional
    clickthroughs from DevOps. Nanotechnology immersion along the information
    highway will close the loop on focusing solely on the bottom line.
</Rock:ParagraphText>
```

Note

Don't worry if your paragraphs have more than one line-break between them. All extra line breaks will be ignored.

---

## QR Code {#qr-code}

Mobile1.0

Ever wish you could display a QR Code in your application based on something generated on the server? Okay maybe this isn't a common thing just yet, but we think QR Codes will become a great way to pass information without having to make direct contact.

QR Codes allow you to store lots of information. But the more information you store, the more complex they become. The more complex they become the more difficult they are to scan. That isn't to say you can't scan them, but think of it like the old Where's Waldo books. Imagine you had two Waldo pages. One page had Waldo standing all by himself in an open field. It only takes a quick glance to know where he is. Now imagine your standard "complex" Waldo page. It's not hard to find him because he is obscured and barely visible, it's just because there is a lot of clutter that looks similar around him.

The same is true of QR Code complexity. A simple code can be scanned without trouble. A complex code might take a bit more finesse on the scanner to get things lined up properly. So the moral of the Waldo story is test your codes. It isn't just the complexity, but the size and color choices also play a role. So test your code at the "most complex" it could be and verify it will scan easily. Otherwise you might need to adjust size and color (assuming you can't make it less complex) so it's easier to scan.

### Properties

| Property | Type | Description |
| --- | --- | --- |
| BackgroundColor | Color | The background color behind the QR Code. Transparent by default. |
| Color | Color | The color of the foreground blocks. Defaults to Black. |
| Level | [ECCLevel](https://community.rockrms.com/developer/mobile-docs/essentials/controls/content-controls/qr-code#ecclevel) | Error correction level. Defaults to M. |
| Content | string | The content to encode into the QR Code. |

#### ECCLevel

ECC Level or Error Correcting Code Level, defines how much of the QR Code can be damaged before it can no longer be scanned. A higher ECC Level means a more complex image, so you shouldn't plan on just using the highest ECC Level and calling it a day. Since we are displaying on a screen, the chance of damage is near zero (unless your finger is in the way).

| Value | Description |
| --- | --- |
| L | Allows for up to 7% damage. |
| M | Allows for up to 15% damage. |
| Q | Allows for up to 25% damage. |
| H | Allows for up to 30% damage. |

### Example

```
<Rock:QRCode Content="{{ CurrentPerson.Guid }}" />
```

In this example, we are assuming the user is logged in and that we are processing Lava on the server. This would generate a QR Code on screen whose scanned content would contain the person's unique identifier. Later, you could use this with another application to scan the QR Code and know who the person is. Another option would be to encode something like the Guid value of an Event Registration Registrant. Then when scanned you could display the details of their registration.

---

## Ratio View {#ratio-view}

*Constrain a view to a certain ratio.*

Mobile4.0

*Inherits from [Xamarin.Forms.ContentView](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.contentview)*

This is a simple view that allows you to constrain the size to a certain ratio.

### Properties

| Property | Type | Description |
| --- | --- | --- |
| Ratio | string | The ratio to constrain the view to (ex: "16:9"). |

### Example

```
<Rock:RatioView Ratio="16:9">
    <Rock:Image Source="example.com/image.png" />
</Rock:RatioView>
```

---

## Redirect {#redirect}

Mobile1.0

*Inherits from [Xamarin.Forms.View](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.view)*

While technically a View, this control does not actually render any content. Instead, it is used as a way for you to redirect the user to another page. This works similarly to the `ReplacePage` command. The primary difference is that the `Redirect` view does not require user interaction. This allows you to simply put the `Redirect` view in your XAML and the user is automatically redirected to the target page before the current page content is ever displayed.

If the `Redirect` view is encountered before the page is fully rendered then the redirect happens after the page has finished initializing but before the page is displayed. On the other hand, if it is encountered after the page is fully rendered then the redirect happens immediately.

### Properties

| Property | Type | Description |
| --- | --- | --- |
| PageGuid | Guid | The page identifier that the user will be redirected to. |
| QueryString | string | An optional set of query string parameters that will be passed to the page. Note: This value must be XML escaped for the XAML to be parsed properly. |

### Example

```
<Rock:Redirect PageGuid="8beefd7c-9939-4892-9cb2-243e58fca457"
    QueryString="ItemType=Person&amp;ItemId=4823" />
```

---

## Responsive Column {#responsive-column}

Mobile1.0

*Inherits from* [*Xamarin.Forms.StackLayout*](https://docs.microsoft.com/en-us/dotnet/api/xamarin.forms.stacklayout)

Let's just get the obvious out of the way - you are probably reading the wrong page. We imagine you meant to be reading the [ResponsiveLayout](https://community.rockrms.com/developer/mobile-docs/essentials/controls/content-controls/responsive-layout) page instead. Unless you are just looking for the API reference all the juicy details are over there.

## Properties

| Property | Type | Description |
| --- | --- | --- |
| ExtraSmall | int? | The number of column segments that this column occupies on extra small devices. Defaults to null. |
| Small | int? | The number of column segments that this column occupies on small devices. Defaults to null. |
| Medium | int? | The number of column segments that this column occupies on medium devices. Defaults to null. |
| Large | int? | The number of column segments that this column occupies on large devices. Defaults to null. |
| ExtraLarge | int? | The number of column segments that this column occupies on extra large devices. Defaults to null. |
| ExtraSmallOrder | int? | Overrides the default ordering of columns on extra small devices. Defaults to null. |
| SmallOrder | int? | Overrides the default ordering of columns on small devices. Defaults to null. |
| MediumOrder | int? | Overrides the default ordering of columns on medium devices. Defaults to null. |
| LargeOrder | int? | Overrides the default ordering of columns on large devices. Defaults to null. |
| ExtraLargeOrder | int? | Overrides the default ordering of columns on extra large devices. Defaults to null. |
| Spacing | double | Specifies the amount of spacing between child views (inherited from StackLayout). Defaults to 10. |
