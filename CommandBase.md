- **Package:** MyToolkit (PCL)
- **Platforms:** All (PCL)
- **Subclasses:**
	- [[RelayCommand]]
	- [[AsyncRelayCommand]]

An [ICommand](http://msdn.microsoft.com/en-us/library/system.windows.input.icommand(v=vs.110).aspx) base implementation to use as base class for own command implementations. 

Sample implementation: 

```CSharp
public class DeletePersonCommand<Person> : CommandBase<Person>
{
	private IPersonRepository _personRepository; 
	
	public DeletePersonCommand(IPersonRepository personRepository)
	{
		_personRepository = personRepository;
	}
	
	public override bool CanExecute(object person)
	{
		return person != null && person is Person;
	}
	
	public override void Execute(object person)
	{
		_personRepository.DeletePerson((Person)person);
	}
}
```