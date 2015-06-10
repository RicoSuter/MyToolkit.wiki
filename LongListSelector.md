- **Package:** MyToolkit.Extended
- **Platforms:** WinRT(Universal) Windows Phone

Native looking LongListSelector for Windows Phone 8.1 WinRT apps. 

XAML of the `LongListSelector` in a [[MtPage]]: 

```CSharp
<paging:MtPage ...> 
    <controls:LongListSelector x:Name="LongListSelector" Margin="20,20,0,0" />
</paging:MtPage>
```

The code to create the groups and add some elements: 

```CSharp
var groups = new AlphaGroupCollection<string>
{
    "Rico Suter", 
    "Hans Muster", 
    "Jane Doe", 
    "Jon Doe", 
    "Johnny Cash", 
    "Bill Gates", 
};

LongListSelector.ItemsSource = groups;
```

List view: 

![](http://download-codeplex.sec.s-msft.com/Download?ProjectName=mytoolkit&DownloadId=967661)

Zoomed out view: 

![](http://download-codeplex.sec.s-msft.com/Download?ProjectName=mytoolkit&DownloadId=967662)

Sample code from sample app:

- [LongListSelectorPage.xaml](https://github.com/MyToolkit/Core/blob/master/src/SampleUniversalPhoneApp/Views/LongListSelectorPage.xaml)
- [LongListSelectorPage.xaml.cs](https://github.com/MyToolkit/Core/blob/master/src/SampleUniversalPhoneApp/Views/LongListSelectorPage.xaml.cs)