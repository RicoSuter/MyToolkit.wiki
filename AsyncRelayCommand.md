- **Package:** MyToolkit (PCL)
- **Platforms:** All (PCL)
- **Inherits** from [[CommandBase]]. 

An [ICommand](http://msdn.microsoft.com/en-us/library/system.windows.input.icommand(v=vs.110).aspx) implementation to create a command with a given task-based async method. The command cannot be executed again until the running task has been finished (the command's `CanExecute` property is false until the task has finished, then `CanExecute` is calculated using the given predicate). 

```CSharp
public MyViewModel() // ctor
{
    DeletePersonCommand = new AsyncRelayCommand<Person>(
        DeletePersonAsync, person => person != null);
    
    ...
}

private async Task DeletePersonAsync(Person person)
{
    // TODO: Add your code
}

// or with an async lambda:

DeletePersonCommand = new AsyncRelayCommand<Person>(async person => 
{
    // TODO: Add your code
});

```