- **Package:** MyToolkit.Extended
- **Platforms:** WP7SL, WP8SL, WinRT(Universal)

Used to serialize and deserialize an object using the DataContract serializer. 

```CSharp
var person = new Person();
...
var xml = DataContractSerialization.Serialize(person);
var person2 = DataContractSerialization.Deserialize<Person>(xml);
```

**Note:** Use the BCL .NET **DataContract** and **DataMember** attributes to control the serialization process. 

Additional methods: 

- SerializeAsync
- DeserializeAsync

See also [[XmlSerialization]]