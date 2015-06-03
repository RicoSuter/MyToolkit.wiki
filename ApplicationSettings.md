- **Package:** MyToolkit
- **Platform:** Implemented in PCL (available only on WP7SL, WP8SL, WinRT(Universal), WPF)

Helps using the settings classes of Windows Phone and WinRT (also supports roaming settings) in a PCL library.  

Methods: 

- GetSetting
- SetSetting
- HasSetting
- RemoveSetting

**Remark:** This is a PCL class which only works for WinRT(Universal), WPF, WP7SL and WP8SL. This is useful to also access settings in PCL libraries (e.g. a library with view models for multiple targets). 