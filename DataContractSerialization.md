- **Package:** MyToolkit.Extended
- **Platforms:** WP7SL, WP8SL, WinRT(Universal)

Provides methods to serialize and deserialize an object using the `DataContract` serializer. 

```CSharp
var person = new Person();

...

var xml = DataContractSerialization.Serialize(person);
var personCopy = DataContractSerialization.Deserialize<Person>(xml);
```

**Note:** Use the `DataContract` and `DataMember` attributes from the .NET BCL to control the serialization process. 

Additional methods: 

- SerializeAsync()
- DeserializeAsync()

See also [[XmlSerialization]]