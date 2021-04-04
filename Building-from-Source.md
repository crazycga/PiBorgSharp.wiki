# To Build From Source
Building from source requires Visual Studio to be configured in a specific way.  Follow the instructions here:

https://devblogs.microsoft.com/cppblog/linux-development-with-c-in-visual-studio/

The current configuration in the code repository is set up for my own development environment.  You will need to change the connected Raspberry Pi address and the security certificate location for the key.

- Set up Raspberry Pi headless with SSH
- Install .NET on Pi
- Add connection to connection manager in Visual Studio
- Build
- Copy files
- Execute with `dotnet library_name.dll`

