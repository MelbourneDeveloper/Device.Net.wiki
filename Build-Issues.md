If you have any problems getting the apps to build or run, here are some general tips.

This is what I recommend trying first:

- Update Visual Studio 2017 to the latest version
- Ensure that all of the Xamarin components for Visual Studio are installed.
1. Pull latest on master (outside of Visual Studio - Leave it closed until the last step)
2. [Clear NuGet cache](https://stackoverflow.com/a/34935038/1878141)
3. Make sure you have no uncommitted changes.
4. Do a Git clean on the repo
5. Open Visual Studio and try building in Debug again
6. Repeat from step 1 with develop branch

- If you do still get an error, please document it up with as much detail, and put a question on Stack Overflow. Tag it with "usb, hid", mention "Device.Net" and any tags for your OS etc.