# MVVM (Model-View-ViewModel) Overview

The MyToolkit library contains all necessary classes for implementing [MVVM](http://msdn.microsoft.com/en-us/magazine/dd419663.aspx) in your UI layer. 

The following components are mostly needed for MVVM: 

- INotifyPropertyChanged implementations: 
    - [[ObservableObject|ObservableObject]]
    - [[ViewModelBase|ViewModelBase]]
- ICommand implementations
    - [[CommandBase|CommandBase]]
    - [[RelayCommand|RelayCommand]]
    - [[AsyncRelayCommand|AsyncRelayCommand]]
- A way for the view models to communicate with the views: 
    - [[Messenger|Messenger]]

The article [Recommendations and best practices for implementing MVVM and XAML/.NET applications](http://blog.rsuter.com/recommendations-best-practices-implementing-mvvm-xaml-net-applications) explains how to use the MVVM classes. 