- **Package:** MyToolkit.Extended
- **Platform:** WinRT, UWP

Provides method to save and retrieve complex setting objects. 
The setting objects are serialized and deserialized using the [[DataContractSerialization]] or [[XmlSerialization]] class.  

Methods which use the `DataContractSerializer` (the `DataContract`, `DataMember`, ... attributes): 

- SetSettingToFileAsync()
- GetSettingFromFileAsync()

Methods which use the `XmlSerializer` (the `XmlIgnore`, `XmlAttribute`, ... attributes): 

- SetSettingToXmlFileAsync()
- GetSettingFromXmlFileAsync()