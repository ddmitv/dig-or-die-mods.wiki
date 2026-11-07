# Making Mods

A guide to writing [BepInEx](https://bepinex.dev) plugins for **Dig or Die**. It covers the tools you need, a ready-to-use project template, configuration, logging, and the basics of intercepting game code.

## Contents

- [Making Mods](#making-mods)
  - [Contents](#contents)
  - [Preparation](#preparation)
    - [Install Visual Studio Community](#install-visual-studio-community)
    - [Install dnSpy](#install-dnspy)
    - [Install ILSpy](#install-ilspy)
    - [Install AssetRipper (optional)](#install-assetripper-optional)
    - [Install BepInEx for the game](#install-bepinex-for-the-game)
  - [Template](#template)
    - [Automatic installation on build](#automatic-installation-on-build)
    - [Generating plugin metadata](#generating-plugin-metadata)
    - [Sharing build logic between plugins](#sharing-build-logic-between-plugins)
  - [Mod configuration](#mod-configuration)
  - [Logging](#logging)
  - [Intercepting game code](#intercepting-game-code)
  - [DODModAPI](#dodmodapi)
    - [AssetPacker](#assetpacker)
  - [Naming convention](#naming-convention)
    - [Types](#types)
    - [Method suffixes](#method-suffixes)

## Preparation

### Install Visual Studio Community

You can download the latest version from [https://visualstudio.microsoft.com/vs/community/](https://visualstudio.microsoft.com/vs/community/)

or with [WinGet](https://learn.microsoft.com/windows/package-manager/winget/):

To install the latest Visual Studio Community:

```shell
winget install -e --id Microsoft.VisualStudio.Community
```

To install Visual Studio 2022 Community specifically:

```shell
winget install -e --id Microsoft.VisualStudio.2022.Community
```

> [!NOTE]
> The winget package installs Visual Studio itself, not necessarily the workloads you need. Make sure the **.NET desktop development** workload is selected in the Visual Studio Installer (or pass the appropriate `--override` arguments to the install command) so that C# project support and MSBuild are available.

### Install dnSpy

**dnSpy** is a .NET decompiler that lets you view a rough representation of the code that was originally compiled into a .NET assembly.

You can use **dnSpy**, more specifically the maintained fork [dnSpyEx](https://github.com/dnSpyEx/dnSpy), to reverse engineer the game's `Assembly-CSharp.dll` code.  
It lets you search for usages of types, methods, and fields.

> [!NOTE]
> You can download **dnSpy** from [https://github.com/dnSpyEx/dnSpy/releases](https://github.com/dnSpyEx/dnSpy/releases)

> [!TIP]
> Useful features of **dnSpy**:
> - **Assembly Explorer** (`Ctrl+Alt+L`) - browse all types defined in the loaded assemblies. Open via `View > Assembly Explorer`.
> - **Search Assemblies** (`Ctrl+Shift+K`) - search for types, methods, and fields by name across all assemblies. Open via `Edit > Search Assemblies`.
> - **Analyze** (`Ctrl+Shift+R`) - right-click any identifier and select `Analyze` to inspect where it is used and what it references.

### Install ILSpy

**ILSpy** is basically the same as **dnSpy**, but more modern.

In certain scenarios it produces more readable code than **dnSpy** and offers comparable decompilation features (though it lacks dnSpy's debugger and assembly editor).  
Personally, I still prefer **dnSpy** for its intuitive interface, but that is subjective.  
Try both and choose the one that fits you best.

> [!NOTE]
> You can download **ILSpy** from [https://github.com/icsharpcode/ILSpy/releases](https://github.com/icsharpcode/ILSpy/releases)

### Install AssetRipper (optional)

To extract the game's assets (sprites, music, audio clips, etc.) you can use [AssetRipper](https://github.com/AssetRipper/AssetRipper).  
Later in the development process, when it comes to modifying original game textures to make something new for your mods, it's a perfect tool for getting the original game assets.

> [!NOTE]
> You can download **AssetRipper** from [https://github.com/AssetRipper/AssetRipper/releases](https://github.com/AssetRipper/AssetRipper/releases)

### Install BepInEx for the game

If you haven't already, install the BepInEx framework into the game's directory. Instructions on how to do it: [Automatic BepInEx Installation](https://github.com/ddmitv/dig-or-die-mods#automatic-bepinex-installation), [Manual BepInEx Installation](https://github.com/ddmitv/dig-or-die-mods#manual-bepinex-installation).

> [!IMPORTANT]
> Make sure to enable the logging console. Otherwise you won't even be able to see whether your mods are working.

Optionally, I recommend installing the following plugins:
| Plugin                                                                                  | Description                                                                              |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| [Configuration Manager](https://github.com/BepInEx/BepInEx.ConfigurationManager#readme) | Easy plugin configuration editing via in-game GUI. No need to edit config files manually |
| [Demystify Exceptions](https://github.com/BepInEx/BepInEx.Debug#readme)                 | Clearer exception messages in logs. Makes troubleshooting mod issues much easier         |
| [Runtime Unity Editor](https://github.com/ManlyMarco/RuntimeUnityEditor#readme)         | In-game inspector and debugging tools. Inspect and modify game objects in real-time      |

## Template

Make a `my-mod.csproj` file with the following content:

> [!TIP]
> Since `.csproj` uses text format, on Windows, you can make an empty `.txt` file first and then change its extension to `.csproj` to make a `.csproj` file.

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <!-- Dig or Die uses Unity .NET 3.5 Equivalent Mono runtime, so plugins must target net35 -->
    <TargetFramework>net35</TargetFramework>
    <!-- Use modern C# features since we're using PolySharp -->
    <LangVersion>12.0</LangVersion>
    <!-- Enable analyzers and code style enforcement during build. -->
    <EnableNETAnalyzers>true</EnableNETAnalyzers>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <!-- Debug info -->
    <DebugType>portable</DebugType>
    <DebugSymbols>true</DebugSymbols>
    <!-- Enable unsafe blocks -->
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
    <!-- Enable nullable reference type annotations. -->
    <Nullable>enable</Nullable>
    <!-- Produce deterministic builds (same inputs and build paths produce the same output) -->
    <Deterministic>true</Deterministic>

    <!-- On net35 PolySharp won't generate System.Range without System.ValueTuple (which we don't have); exclude System.Index too since it is used by Range -->
    <PolySharpExcludeGeneratedTypes>System.Range;System.Index</PolySharpExcludeGeneratedTypes>
  </PropertyGroup>

  <!-- Remove debug info for release builds -->
  <PropertyGroup Condition="'$(Configuration)' == 'Release'">
    <DebugType>None</DebugType>
    <DebugSymbols>False</DebugSymbols>
  </PropertyGroup>

  <ItemGroup>
    <!-- Dig or Die's publicized reference-only assemblies -->
    <PackageReference Include="DigOrDie.GameLibs" Version="[1.11.864]" />
    <!-- BepInEx Core library -->
    <PackageReference Include="BepInEx.Core" Version="5.4.21" />

    <PackageReference Include="BepInEx.Analyzers" Version="1.*" PrivateAssets="all" />
    <!-- Allows using modern C# features on old .NET Framework 3.5 -->
    <PackageReference Include="PolySharp" Version="1.15.0" PrivateAssets="all" IncludeAssets="runtime; build; native; contentfiles; analyzers" />
    <!-- Reference-only assemblies for .NET Framework 3.5, allows building on Linux systems -->
    <PackageReference Include="Microsoft.NETFramework.ReferenceAssemblies.net35" Version="1.0.3" PrivateAssets="all" />
  </ItemGroup>

  <PropertyGroup>
    <AssemblyName>my_mod</AssemblyName>
    <Product>My Mod</Product>
    <Version>0.0.0</Version>
  </PropertyGroup>
</Project>
```

C# 7.3 is the last language version fully supported on .NET Framework, but the .NET SDK compiler is happy to use C# 12.0 for `net35`; `PolySharp` supplies the missing runtime types and attributes that newer language features require.
You can of course remove the dependency on `PolySharp` and use an older C# version, but I would not recommend that.

Alongside C# 12.0, the `.csproj` enables nullable reference type annotations. I also recommend keeping it since maintaining the code without them is harder over time.

We're also using `DigOrDie.GameLibs` package to avoid manually including Dig or Die's and Unity's assemblies by downloading the publicized reference-only ones from NuGet. 
"Publicized" means every member is made public, so you can call the game's private and internal members directly from your code.

> [!NOTE]
> `BepInEx.Core` 5.4.21 is the latest stable version on BepInEx's NuGet feed, while the game may run a newer BepInEx release (e.g. 5.4.23.3).

Create `Plugin.cs` next to `my-mod.csproj`:
```csharp
using BepInEx;

[BepInPlugin("my-mod", "My Mod", "0.0.0")]
public class MyMod : BaseUnityPlugin {
    private void Awake() {
        base.Logger.LogInfo("Hello World!");
    }
}
```

> [!NOTE]
> Since `EnableDefaultCompileItems` property is true by default, `Plugin.cs` is automatically included in your project's compilation.

> [!IMPORTANT]
> The `BepInEx.Core` and `BepInEx.Analyzers` packages are **not** published on nuget.org - they live on BepInEx's own NuGet feed at `https://nuget.bepinex.dev/v3/index.json`. You must register this feed before building, otherwise restoring packages will fail with an error like `NU1101: Unable to find package BepInEx.Core`.

Add the feed either with the .NET CLI:

```shell
dotnet nuget add source https://nuget.bepinex.dev/v3/index.json -n BepInEx
```

or by placing a `nuget.config` file next to your `my-mod.csproj` (or in any of its parent directories):

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration>
  <packageSources>
    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />
    <add key="BepInEx" value="https://nuget.bepinex.dev/v3/index.json" />
  </packageSources>
</configuration>
```

Try to compile it with Visual Studio GUI ***Build > Build my-mod*** (Ctrl+B) or right-click the project in **Solution Explorer** view (Ctrl+Alt+L to open it) and choose **Build**. Alternatively, you can use `dotnet` CLI tool (you need to install .NET SDK for this) to build it - run the command `dotnet build` from your project's directory to build the mod.

The compilation result will live inside `bin/Debug/net35/my_mod.dll`.
You need to manually move or copy it to `Dig or Die/BepInEx/plugins` directory to activate it (or see [Automatic installation on build](#automatic-installation-on-build) below to automate this).

After you launch the game, you should see the following message pop-up in the console:
```
[Info   : My Mod] Hello World!
```
(if you do not even see the console, please enable it!)

### Automatic installation on build

To avoid manually copying the plugin's dll on every recompile, you can append the following snippet to the **end** (but before `</Project>`) of `my-mod.csproj`:

```xml
  <!-- Target to automatically copy the plugin's dll into the BepInEx plugin directory on every build -->
  <!-- You need to set the DIG_OR_DIE_PATH environment variable or MSBuild property to Dig or Die's directory to enable this target -->
  <!-- Example: DIG_OR_DIE_PATH=C:/Program Files (x86)/Steam/steamapps/common/Dig or Die/ -->
  <Target Name="InstallPlugin" AfterTargets="Build" Condition="'$(DIG_OR_DIE_PATH)' != ''">
    <PropertyGroup>
      <_DigOrDiePath>$([MSBuild]::EnsureTrailingSlash('$(DIG_OR_DIE_PATH)'))</_DigOrDiePath>
    </PropertyGroup>
    <Copy
      SourceFiles="$(TargetDir)$(AssemblyName).dll"
      DestinationFolder="$(_DigOrDiePath)BepInEx\plugins" />

    <Message Text="Copying plugin assembly &quot;$(TargetDir)$(AssemblyName).dll&quot; to &quot;$(_DigOrDiePath)BepInEx\plugins\$(AssemblyName).dll&quot;" Importance="high" />
  </Target>
```

> [!IMPORTANT]
> You need to set the environment variable `DIG_OR_DIE_PATH`, or the corresponding MSBuild property, to Dig or Die's directory - otherwise this target won't run.

> [!NOTE]
> This target copies only the main plugin assembly (`$(AssemblyName).dll`). If your mod has additional runtime dependencies in the build output, install or copy them separately.

### Generating plugin metadata

If you want to avoid duplicating your mod's name and version between `my-mod.csproj` and the source code, you can append the following snippet to the **end** (but before `</Project>`) of `my-mod.csproj`:

```xml
  <!-- Generates a small C# class containing plugin metadata taken from MSBuild properties -->
  <Target Name="GenerateThisPluginInfoClass" BeforeTargets="CoreCompile">
    <WriteLinesToFile
      File="$(BaseIntermediateOutputPath)ThisPluginInfo.g.cs"
      Lines="internal static class ThisPluginInfo {
    public const string Version = &quot;$(Version)&quot;%3B
    public const string Name = &quot;$(Product)&quot;%3B
}"
      Overwrite="true" />
    <ItemGroup>
      <Compile Include="$(BaseIntermediateOutputPath)ThisPluginInfo.g.cs" />
    </ItemGroup>
  </Target>
```
> `%3B` is MSBuild escape for `;`, do not remove it.

Now replace:

```csharp
[BepInPlugin("my-mod", "My Mod", "0.0.0")]
```

with

```csharp
[BepInPlugin("my-mod", ThisPluginInfo.Name, ThisPluginInfo.Version)]
```

`ThisPluginInfo.Name` and `ThisPluginInfo.Version` will be derived from the `Product` and `Version` properties correspondingly, as you set them up in `my-mod.csproj`. From now on you only need to bump the version in one place.

### Sharing build logic between plugins

If you have multiple mod projects, you don't need to copy the [Automatic installation on build](#automatic-installation-on-build) and [Generating plugin metadata](#generating-plugin-metadata) snippets into every `.csproj`. Instead, move them into shared MSBuild files that all of your mods import (don't forget to add `<Project>` tag around them).

Then include them from `my-mod.csproj`:
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <!-- Shared properties, at the very top -->
  <Import Project="../Plugin.Common.props" />

  <!-- ... -->

  <!-- Shared targets, at the very end -->
  <Import Project="../Plugin.Common.targets" />
</Project>
```
> The names `Plugin.Common.props` and `Plugin.Common.targets` are arbitrary.

> [!TIP]
> MSBuild also supports `Directory.Build.props` and `Directory.Build.targets` files, which are picked up **automatically** from any parent folder, but I am not recommending using them since it obfuscates and makes the code hard to follow.

## Mod configuration

Usually your mod will need some configuration options so users can adapt it to their needs. BepInEx stores your mod's configuration in a file named `<GUID>.cfg` inside the `Dig or Die/BepInEx/config` directory (for example, `Dig or Die/BepInEx/config/more-items.cfg`).  
However, the configuration file is only created when you actually interact with the configuration system - i.e., on the first launch of the game with the mod enabled.

To do this, call `Config.Bind` within the `Awake()` method:
```csharp
using BepInEx;

[BepInPlugin("my-mod", ThisPluginInfo.Name, ThisPluginInfo.Version)]
public class MyMod : BaseUnityPlugin {
    private void Awake() {
        var configEnabled = Config.Bind<bool>("General", "Enabled", true, "Enables the plugin");
        if (!configEnabled.Value) { return; }

        base.Logger.LogInfo("Hello World!");
    }
}
```
> Creates a config entry inside the mod's configuration file `my-mod.cfg` with section "General" and key "Enabled" that controls whether the message "Hello World!" is logged.

`Config.Bind` returns a `ConfigEntry<T>` - use its `.Value` property to read (or write) the current setting, and subscribe to its `.SettingChanged` event if you need to react to changes at runtime.

> [!TIP]
> To access the value of a config entry later in the mod, create a `static` field inside the `MyMod` class and assign the result of `Config.Bind` to it.

Further reading: [BepInEx configuration tutorial](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/4_configuration.html).

## Logging

The BepInEx framework offers logging capabilities via the `base.Logger` instance API. 
Store it in a `static` field (e.g. `internal static`) to make it accessible from `static` methods or from other classes.
BepInEx log messages go to `Dig or Die/BepInEx/LogOutput.log` and are also written to Unity's `Dig or Die/DigOrDie_Data/output_log.txt`. Unity engine logs (e.g., `UnityEngine.Debug.Log`) are shown in the BepInEx console and appear in `output_log.txt`; they are added to `LogOutput.log` only when `[Logging.Disk] WriteUnityLog` is enabled in `BepInEx.cfg` (disabled by default). Unity log capture itself is controlled by `[Logging] UnityLogListening` (enabled by default).

```csharp
using BepInEx;
using BepInEx.Logging;

[BepInPlugin("my-mod", ThisPluginInfo.Name, ThisPluginInfo.Version)]
public class MyMod : BaseUnityPlugin {
    internal static ManualLogSource log = null!;

    private void Awake() {
        log = base.Logger;
    }
    private static void HelloWorld() {
        log.LogInfo("Hi from HelloWorld()!");
    }
}
```

Further reading: [BepInEx logging tutorial](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/3_logging.html).

## Intercepting game code

To change the behavior of existing game methods, use **HarmonyX** - a patching framework maintained by the BepInEx team (a fork of Harmony).

This guide won't go into details on how to use HarmonyX. See the following links for documentation:
- [HarmonyX wiki](https://github.com/BepInEx/HarmonyX/wiki)
- [Harmony documentation](https://harmony.pardeike.net/articles/intro.html)

Here is a minimal example to give you an idea. Find the type and method you want to patch in **dnSpy** first, then:

```csharp
using BepInEx;
using BepInEx.Logging;
using HarmonyLib;

[BepInPlugin("my-mod", ThisPluginInfo.Name, ThisPluginInfo.Version)]
public class MyMod : BaseUnityPlugin {
    internal static ManualLogSource log = null!;

    private void Awake() {
        log = base.Logger;
        var harmony = new Harmony(Info.Metadata.GUID);
        harmony.PatchAll(typeof(MyMod));
    }
    // If you move your patch methods to a separate class (e.g. `MyPatches`),
    // call `harmony.PatchAll(typeof(MyPatches))` or `harmony.PatchAll()` instead.

    // Runs before the original method.
    // Prefix bool return value: false = skip the original, true = run it (for void it always runs the original).
    // Patch parameter names must match the original method's parameter names; otherwise use
    // [HarmonyArgument("originalName")] or the index form (e.g. `ref float __0`).
    // If SomeMethod is overloaded, specify the argument types:
    // [HarmonyPatch(typeof(SomeType), nameof(SomeType.SomeMethod), new[] { typeof(float) })]
    [HarmonyPrefix]
    [HarmonyPatch(typeof(SomeType), nameof(SomeType.SomeMethod))]
    private static void SomeType_SomeMethod(ref float someArgument) {
        MyMod.log.LogInfo("SomeMethod was called!");
        // modify arguments via `ref`, or read the instance via a `__instance` parameter
    }
}
```

## DODModAPI

[DODModAPI](https://github.com/ddmitv/dig-or-die-mods/tree/main/plugins/dodmodapi) is an optional library mod that can be used by other mods. It provides a standardized modding layer built on top of Dig or Die code, allowing other plugins to add custom content in Dig or Die without manually patching every game system. It solves the hard problems of Dig or Die modding, making the game much easier to modify (and allowing for better mod-to-mod compatibility).

For more information read the [README.md](https://github.com/ddmitv/dig-or-die-mods/tree/main/plugins/dodmodapi#readme) in the DODModAPI directory.

Also don't forget to look into the [example-mod](https://github.com/ddmitv/dig-or-die-mods/tree/main/plugins/dodmodapi/example-mod) - an example mod demonstrating how to use DODModAPI.

To use it, firstly install the `dodmodapi.dll` as a regular mod inside `Dig or Die/BepInEx/plugins`.
Next, add the following to your `my-mod.csproj` file inside `<ItemGroup>`:
```xml
<PackageReference Include="DigOrDie.DODModAPI" Version="1.0.3" />
```
> Check for the latest available version at [DigOrDie.DODModAPI](https://www.nuget.org/packages/DigOrDie.DODModAPI) NuGet page!

This allows you to reference the DODModAPI's code.
Then update your `Plugin.cs`:
```csharp
using BepInEx;

[BepInPlugin("my-mod", ThisPluginInfo.Name, ThisPluginInfo.Version)]
[BepInDependency(DODModAPI.DODModAPIPlugin.GUID)] // NEW
public class MyMod : BaseUnityPlugin {
    private void Awake() {
        DODModAPI.Misc.AddLocalizationText("EXAMPLE_HELLO_WORLD", "Hello world from My Mod"); // NEW

        base.Logger.LogInfo("Hello World!");
    }
}
```
> Adds dummy localization text just to check if the DODModAPI will work at runtime.

> [!IMPORTANT]
> If your mod uses DODModAPI or other dependencies it will not start unless the user also has the dependencies installed!

### AssetPacker

[AssetPacker](https://github.com/ddmitv/dig-or-die-mods/tree/main/plugins/dodmodapi/AssetPacker) is a subproject of DODModAPI.
It is an MSBuild task for generating C# bindings and optimized sprite atlases for mods that use DODModAPI.

Instead of manually packing sprites into atlases and writing boilerplate C# code, you describe your assets in a simple config file, and AssetPacker handles everything at build time:

- Packs tiles, sprites, surfaces, and unit animations into optimized atlases
- Generates a strongly-typed C# class with static fields for each asset
- Embeds the resulting PNG atlases as assembly resources
- Calculates average colors for tiles (with game-specific color compensation)
- Merges overlapping tile definitions to minimize atlas size

Read the [README.md](https://github.com/ddmitv/dig-or-die-mods/tree/main/plugins/dodmodapi/AssetPacker#readme) in the AssetPacker directory for more information.

> [!TIP]
> An example of how to use it can be found in [example-mod](https://github.com/ddmitv/dig-or-die-mods/tree/main/plugins/dodmodapi/example-mod).

## Naming convention

Dig or Die codebase uses naming convention rules (that are often violated).
Here's a quick summary of the most important ones:

### Types

| Prefix | Meaning                  | Examples                                    |
| ------ | ------------------------ | ------------------------------------------- |
| `C`    | class                    | `CUnit`, `CItem`, `CCell`, `CMode`, `CGui`  |
| `S`    | singleton                | `SWorld`, `SItems`, `SNetwork`, `SMain`     |
| `G`    | global (static registry) | `GItems`, `GUnits`, `GSurfaces`, `GBullets` |
| `E`    | enum                     | `EAnchor`                                   |
| `I`    | interface                | `IItem_MineralMaterial`                     |

### Method suffixes

| Suffix                        | Meaning                                             | Examples                                               |
| ----------------------------- | --------------------------------------------------- | ------------------------------------------------------ |
| `_Local` / `_local`           | runs locally                                        | `Use_Local`, `Activate_Local`, `Damage_Local`          |
| `_Networked` / `_FromNetwork` | network-aware variant                               | `AddChatMessage_Networked`, `SetInventory_FromNetwork` |
| `IFN` / `IFP`                 | "if needed" / "if possible"                         | `ResizeVerticesIFN`, `AddItemToBarIFP`                 |
| trailing `_`                  | private implementation called by the public wrapper | `AddToInventory` → `AddToInventory_`                   |
| `_Base` / `Base`              | base-class callback                                 | `OnInit_Base`, `OnUpdate_Base`, `OnUpdateBase`         |

> [!NOTE]
> The primitive structs `int2`, `byte2`, `sbyte2`, `ushort2`, `short2` use lowercase type names and lowercase public fields (`x`, `y`).

> [!NOTE]
> The public interface is usually PascalCase properties with getter/setters (`Sprite`, `PosCenter`, `ItemSelected`, `UDesc`) and PascalCase methods; in such cases, the data behind them is `m_` private/protected fields (`m_asset`, `m_pos`, `m_itemSelected`, `m_uDesc`).