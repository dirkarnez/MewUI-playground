```
dotnet workload install wasm-tools
dotnet workload install wasm-tools-net10
dotnet new install Aprillz.MewUI.Templates
dotnet add package Aprillz.MewUI
dotnet add package Aprillz.MewUI.Platform.Browser
dotnet add package Aprillz.MewUI.Backend.MewVG.Browser
dotnet new mewui-browser
<WasmBuildNative>true</WasmBuildNative> in .csproj
dotnet run
```
- https://andrewlock.net/running-dotnet-in-the-browser-without-blazor/