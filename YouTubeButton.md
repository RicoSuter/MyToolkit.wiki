- **Package:** MyToolkit.Extended
- **Platforms:** WP7SL, WP8SL

Button with an image preview of a YouTube video. Use the `YouTubeButton` together with the [[YouTube]] class: 

```XAML
<YouTubeButton YouTubeID="[YouTube_Movie_Id]" Click="OnButtonClick" />
```

```CSharp
private void OnButtonClick(object sender, RoutedEventArg args)
{
	var ctrl = (YouTubeButton) sender;
	YouTube.Play(ctrl.YouTubeID, ...);
}
```