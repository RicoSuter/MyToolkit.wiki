- **Package:** MyToolkit
- **Platforms:** All (PCL)

Implementation of an observable dictionary. 

```CSharp
var data = new ObservableDictionary<string, object>();
data[["MyKey"|"MyKey"]] = "MyValue"; 
Data = data;
```

Binding to a value of the dictionary in XAML: 

```XAML
<TextBlock Text="{Binding Data[[MyKey|MyKey]]} />
```