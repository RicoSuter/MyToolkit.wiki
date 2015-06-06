- **Package:** MyToolkit
- **Platform:** Implemented in PCL but supports only WP7SL, WP8SL, WinRT(Universal) and WPF

Provides methods to load and save application settings. The class internally uses the appropriate mechanism of the current platform, for example the settings classes of Windows Phone and WinRT (also supports roaming settings). It is useful to access settings in PCL libraries (e.g. a library with view models for multiple targets). 

This is a PCL class which only works for WinRT(Universal), WPF, WP7SL and WP8SL. 

Methods: 

- GetSetting()
- SetSetting()
- HasSetting()
- RemoveSetting()