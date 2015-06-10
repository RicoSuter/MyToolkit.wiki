- **Package:** MyToolkit.Extended
- **Platforms:** WPF

This extension methods can be used to authenticate an ASP.NET authenticated WCF service. You need to create an [AuthenticationService](http://msdn.microsoft.com/en-us/library/system.web.applicationservices.authenticationservice.aspx) which has to be called first to authenticate and read the session cookie:

```CSharp
String cookies = null; 
var auth = new AuthenticationServiceClient();
using (new OperationContextScope(auth.InnerChannel))
{
    auth.Login("user", "password", null, true);
    cookies = auth.GetIncomingCookies();
}
```

Then inject the cookie into your service or your HTTP call:

**In a WCF service client:**

```CSharp
var svc = new DataServiceClient();
using (new OperationContextScope(svc.InnerChannel))
{
	svc.SetOutgoingCookies(cookies);
	svc.GetData(...);
}
```

**In a DataServiceContext:**

```CSharp
var client = new DataServiceClient();
client.SendingRequest += ClientBaseExtensions.SendingRequest(cookies);
var person = client.Persons.Single(p => p.Firstname == "Test");
```

## Code
- [ClientBaseExtensions.cs](https://github.com/MyToolkit/Core/blob/master/src/Shared/Networking/ClientBaseExtensions.cs)