# AdMaiora.RealXaml.Client
This Nuget package is a fundamental piece of the RealXaml tool used along with the Visual Studio Extension. It contains a simple API used to describe the behavior of your app. It has also several attributes used to notify which pages must be refreshed when changing the xaml, or what methods should be executed just after a refresh.


## AppManager (Helper Class)
The **AppManager** class is the main actor on the app side in the RealXaml world. 
This class let you specify which pages will be handled by the xaml live reloader.

```c#
public static void Init(Application application)`
```

This method is used to register your app class. Using this method allows RealXaml to handle the app life cycle. You must call this method only once and before any other RealXaml methods. The following example will show you the right usage of it.

```c#
public App()
{
	AdMaiora.RealXaml.Client.AppManager.Init(this);
	InitializeComponent();

	MainPage = new MainPage();
}
```

```c#
public static void Init(Page page)
```

```c#
public static void Debug(string message)
```