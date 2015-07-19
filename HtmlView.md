- **Package:** MyToolkit.Extended
- **Platforms:** WP7SL, WP8SL, WinRT, UWP

With this control you can display **HTML** without using the WebBrowser control. 
The control uses an extendable parser which generates native controls. 

The following UI control generators are implemented: 

- Paragraph (`p` and `h1/h2/h3` tags): [[ParagraphGenerator]]
- Italic and bold font (`em` and `strong` tag)
- Link (`a` tag)
- Image (`img` tag)
- Unordered lists (`ul` and `li` tags)

If you need scrollbars, use the [[ScrollableHtmlView]] control for much 
better performance (instead of putting the **HtmlView** into a **ScrollViewer**). 

## Change tag rendering styles

The generated HTML elements can be enhanced or changed by registering to the `Loaded` 
event of the control and changing the dictionary in the `Generators` property:  

```CSharp
private void OnHtmlViewLoaded(object sender, RoutedEventArgs e)
{
    var view = (HtmlView)sender;	
	view.GetGenerator<ParagraphGenerator>("h1").FontWeight = FontWeights.Bold;
	view.GetGenerator<ParagraphGenerator>("h2").FontWeight = FontWeights.Bold;
	view.GetGenerator<ParagraphGenerator>("h3").FontWeight = FontWeights.Bold;
}
```

It is also possible to implement new generators for other HTML tags. 

### Use default text foreground brush for links

    HtmlView.GetGenerator<LinkGenerator>("a").Foreground = 
        (Brush) Resources["ApplicationForegroundThemeBrush"];

## Set maximum content width

To set the maximum allowed width of the content set the `InnerMaxWidth` property. The content well be centered in the control. 

## Notes

- Some generators are missing in the WinRT version.