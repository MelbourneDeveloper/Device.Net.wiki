[IDevice](https://github.com/MelbourneDeveloper/Device.Net/blob/master/src/Device.Net/IDevice.cs) is the common interface across platforms and connected device types that allows you to communicate with connected devices. This slim interface uses [Task based Async](https://docs.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap) programming pattern. This means that the user of the device should not lock up your UI. This interface can be used to achieve dependency injection. If your app or library needs to communicate with a device, you can pass a parameter in to your startup as IDevice. This means that your app is free to write and read to/from the device without having to worry about any platform specific code.

This is the interface:

```cs
public interface IDevice : IDisposable
{
    /// <summary>
    /// Whether or not the device has been successfully initialized
    /// </summary>
    bool IsInitialized { get; }

    /// <summary>
    /// Read a page of data. Warning: this is not thread safe. WriteAndReadAsync() should be preferred.
    /// </summary>
    Task<ReadResult> ReadAsync();

    /// <summary>
    /// Write a page of data. Warning: this is not thread safe. WriteAndReadAsync() should be preferred.
    /// </summary>
    Task WriteAsync(byte[] data);

    /// <summary>
    /// Dispose of any existing connections and reinitialize the device. 
    /// </summary>
    Task InitializeAsync();

    /// <summary>
    /// Write a page of data and then wait for the device to return a page. If the implementation derives from DeviceBase, this method is thread safe.
    /// </summary>
    Task<ReadResult> WriteAndReadAsync(byte[] writeBuffer);

    /// <summary>
    /// Device unique OS level Id for the type of device. The device should have been constructed with this Id. It is used to initialize the device.
    /// </summary>
    string DeviceId { get; }

    /// <summary>
    /// Information about the device. This information should be collected from initialization and will be null when before initialization or after disposal
    /// </summary>
    ConnectedDeviceDefinitionBase ConnectedDeviceDefinition { get;  }

    /// <summary>
    /// Closes the device, but allows for it to be reopened at a later point in time (as opposed to disposing)
    /// </summary>
    void Close();
}
```

The general pattern for usage is:

* Find your device with one of the factory classes (Example: [WindowsDeviceFactoryBase](https://github.com/MelbourneDeveloper/Device.Net/blob/master/src/Device.Net/Windows/WindowsDeviceFactoryBase.cs))
* Call InitializeAsync()
* Exchange input and output with the device with the WriteAndReadAsync() method