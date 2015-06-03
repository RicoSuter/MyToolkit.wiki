- **Package:** MyToolkit (PCL)
- **Platforms:** All (PCL)
- **Subclasses:**
	- [[RelayCommand]]
	- [[AsyncRelayCommand]]

An [ICommand](http://msdn.microsoft.com/en-us/library/system.windows.input.icommand(v=vs.110).aspx) base implementation to use as base class for own command implementations when using the command pattern. 

Sample implementation: 

```CSharp
public class DeletePersonCommand<Person> : CommandBase<Person>
{
	private DataRepository _dataRepository; 
	
	public DeletePersonCommand(DataRepository dataRepository)
	{
		_dataRepository = dataRepository;
	}
	
	public override bool CanExecute(object person)
	{
		return person # = null && person is Person;
	}
	
	public override void Execute(object person)
	{
		_dataRepository.DeletePerson((Person)person);
	}
}
```