- **Package:** MyToolkit.Extended
- **Platforms:** WP7SL, WP8SL, WinRT, UWP

With this control you can display **HTML** without using the WebBrowser control. 
The control uses an extendable parser which generates native controls. 

The following UI control generators are implemented: 

- Italic and bold font (`em` and `strong` tag)
- Image (`img` tag)
- Link (`a` tag)
- Paragraph (`p` tag)
- Unordered lists (`ul` and `li` tags)

If you need scrollbars, use the [[ScrollableHtmlView]] control for much 
better performance (instead of putting the **HtmlView** into a **ScrollViewer**). 

## Change tag rendering styles

The generated HTML elements can be enhanced or changed by registering to the `Loaded` 
event of the control and changing the dictionary in the `Generators` property:  

```CSharp
private void OnHtmlTextBlockLoaded(object sender, RoutedEventArgs e)
{
    var block = (HtmlView)sender;
    block.Generators["h1"] = new ParagraphGenerator
    {
        FontSize = (double)Resources["TextStyleLargeFontSize"] + 6, 
        FontWeight = FontWeights.Bold
    };
    block.Generators["h2"] = new ParagraphGenerator
    {
        FontSize = (double)Resources["TextStyleLargeFontSize"] + 4, 
        FontWeight = FontWeights.Bold
    };
    block.Generators["h3"] = new ParagraphGenerator
    {
        FontSize = (double)Resources["TextStyleLargeFontSize"] + 2,
        FontWeight = FontWeights.Bold
    };
}
```

It is also possible to implement new generators for new HTML tags. 

## Set maximum content width

To set the maximum allowed width of the content set the `InnerMaxWidth` property. The content well be centered in the control. 

## Notes

- Some generators are missing in the WinRT version.