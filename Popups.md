- **Package:** MyToolkit.Extended
- **Platforms:** WP7SL, WP8SL, WinRT(Universal)

MyToolkit provides helper classes and base classes to implement custom popups which behave like native popups (same look and feel). 

## Available popups

- **ListPickerBox** (WP, WinRT): Shows a popup to select multiple elements from a set of elements. 

	```CSharp
	var list = new string[] { "a", "b", "c", "d" };
	var selected = new string[] { "a", "b" };
	await ListPickerBox.ShowAsync("header", list, selected, true, true);
	```

- **InputBox** (WP): Shows an input prompt. 

	```CSharp
	var text = await InputBox.ShowAsync(
		"Please enter a text: ", "Enter text", "Initial text", true);
		
	if (text != null)
	{
		// text is null if cancelled
		// TODO use text
	}
	```

	![](http://download-codeplex.sec.s-msft.com/Download?ProjectName=mytoolkit&DownloadId=755799)

- **MultiButtonPopup** (WP): Shows a popup with multiple buttons. 
- **ShareBox** (WP): A popup with buttons to share something to multiple targets. 

## Implementing own popups

### Windows Phone

TODO

### WinRT

TODO