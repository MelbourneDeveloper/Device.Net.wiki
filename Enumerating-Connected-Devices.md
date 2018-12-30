To enumerate connected devices, you must register the factories for the device types. If you're not sure which device type you want to connect to, you should try both USB, and Hid. In this case, you will need to add both [NuGet](https://github.com/MelbourneDeveloper/Device.Net/wiki/NuGet) packages.

Here is an example for registering both factories on Windows:

```cs
    WindowsUsbDeviceFactory.Register();
    WindowsHidDeviceFactory.Register();
```

