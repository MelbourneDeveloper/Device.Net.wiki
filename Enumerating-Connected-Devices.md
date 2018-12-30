To enumerate connected devices, you must register the factories for the device types. If you're not sure which device type you want to connect to, you should try both USB, and Hid. In this case, you will need to add both [NuGet](https://github.com/MelbourneDeveloper/Device.Net/wiki/NuGet) packages.

Here is an example for registering both factories on Windows:

```cs
    WindowsUsbDeviceFactory.Register();
    WindowsHidDeviceFactory.Register();
```

[From](https://github.com/MelbourneDeveloper/Device.Net/blob/c91415192e516f4fd5e092dfdb76cc467169a300/src/Usb.Net.WindowsSample/Program.cs#L24)

Then, you can use the Device manager to get a list of connected devices.

```cs
    var devices = await DeviceManager.Current.GetConnectedDeviceDefinitions(0x1209, 0x53C1);
    foreach(var device in devices)`
    {
        Debug.WriteLine(device.DeviceId);
    }
```
**Output:**
> \\?\usb#vid_1209&pid_53c1&mi_00#6&3344a6c7&1&0000#{dee824ef-729b-4a0e-9c14-b7117d33a817}

> \\?\hid#vid_1209&pid_53c1&mi_01#7&317d5c08&0&0000#{4d1e55b2-f16f-11cf-88cb-001111000030}


