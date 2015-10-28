- **Package:** MyToolkit
- **Platforms:** All (PCL)

Provides almost transparent undo/redo functionality for an object graph which is composed of [[GraphObservableObject]] objects, [ObservableCollection](http://msdn.microsoft.com/en-us/library/ms668604(v=vs.110).aspx)s for collections and [[ObservableDictionary]]s. 

The `UndoRedoManager` implements the command pattern and uses the [[GraphPropertyChangedEventArgs]] arguments from the [[GraphObservableObject]] to create commands based on the old and new property or collection value. 

Only properties which call the [[GraphObservableObject]]'s `Set()` method are tracked for undo/redo. Multiple property changes in the same dispatcher action are grouped into one undo/redo command. 

**For more information, you should also read the article "[A transparent undo/redo mechanism for XAML applications](https://blog.rsuter.com/a-transparent-undoredo-mechanism-for-xaml-applications/)".**

## Usage

First we implement our object model based on [[GraphObservableObject]] objects and [ObservableCollection](http://msdn.microsoft.com/en-us/library/ms668604(v=vs.110).aspx)s: 

```CSharp
public class Person : GraphObservableObject
{
    private string _firstName; 
    private string _lastName; 
    
    public string FirstName
    {
        get { return _firstName; }
        set { Set(ref _firstName, value); }
    }
    
    public string LastName
    {
        get { return _lastName; }
        set { Set(ref _lastName, value); }
    }
}
```

Now we create a new person and register it in a `UndoRedoManager`:

```CSharp
var person = new Person 
{
    FirstName = "Rico", 
    LastName = "Suter"
};

var undoRedoManager = new UndoRedoManager(person);
```

Now, if we change properties on the registered object graph, we can undo and redo the changes using the `UndoRedoManager`: 

```CSharp
person.FirstName = "Hello"; 

undoRedoManager.Undo();
// FirstName has been reverted to "Rico"

undoRedoManager.Redo();
// FirstName is "Hello" again
```

Of course, the UndoRedoManager also tracks child elements (references) and elements in ObservableCollections or [[ObservableDictionary]]s (e.g. a property of type ObservableCollection with elements which inherit from [[GraphObservableObject]]). 