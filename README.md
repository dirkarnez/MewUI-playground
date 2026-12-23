[MewUI-playground](https://dirkarnez.github.io/MewUI-playground)
================================================================
```
dotnet workload install wasm-tools
dotnet workload install wasm-tools-net10
dotnet new install Aprillz.MewUI.Templates
dotnet add package Aprillz.MewUI
dotnet add package Aprillz.MewUI.Platform.Browser
dotnet add package Aprillz.MewUI.Backend.MewVG.Browser
(Optional) dotnet add package Aprillz.MewUI.MewCharts
dotnet new mewui-browser
# <WasmBuildNative>true</WasmBuildNative> in .csproj
dotnet run
dotnet clean && dotnet build && dotnet publish -c Release
dotnet tool install -g dotnet-serve
dotnet serve -d bin/Release/net10.0/publish/wwwroot -p 5123
```

### Related tutorials
- [Running .NET in the browser without Blazor](https://andrewlock.net/running-dotnet-in-the-browser-without-blazor/)
- [.NET on Web Workers | Microsoft Learn](https://learn.microsoft.com/en-us/aspnet/core/client-side/dotnet-on-webworkers?view=aspnetcore-11.0#create-the-net-webassembly-project)
