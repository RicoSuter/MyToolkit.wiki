- **Package:** MyToolkit.Extended
- **Platforms:** WP7SL, WP8SL

Button with an image preview of the **YouTube** video. Use the **YouTubeButton** together with the [[YouTube]] class: 

```XAML
<YouTubeButton YouTubeID="youtube movie id" Click="OnButtonClick" />
```

```CSharp
private void OnButtonClick(object o, RoutedEventArg e)
{
 var ctrl = (YouTubeButton) o;
 YouTube.Play(ctrl.YouTubeID, ...);
}
```