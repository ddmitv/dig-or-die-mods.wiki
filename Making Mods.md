# Making Mods

A guide to writing [BepInEx](https://bepinex.dev) plugins for **Dig or Die**. It covers the tools you need, a ready-to-use project template, configuration, logging, the basics of intercepting game code, packaging, and troubleshooting.

## Contents

- [Making Mods](#making-mods)
  - [Contents](#contents)
  - [Preparation](#preparation)
    - [Install Visual Studio Community](#install-visual-studio-community)
    - [Install dnSpy](#install-dnspy)
    - [Install ILSpy](#install-ilspy)
    - [Install AssetRipper (optional)](#install-assetripper-optional)
    - [Install BepInEx for the game](#install-bepinex-for-the-game)
    - [Locate the game's assemblies](#locate-the-games-assemblies)
  - [Template](#template)
    - [Automatic installation on build](#automatic-installation-on-build)
    - [Generating plugin metadata](#generating-plugin-metadata)
    - [Plugin GUID and dependencies](#plugin-guid-and-dependencies)
    - [Sharing build logic between plugins](#sharing-build-logic-between-plugins)
  - [Mod configuration](#mod-configuration)
  - [Logging](#logging)
  - [Intercepting game code](#intercepting-game-code)
    - [Patch parameter injection](#patch-parameter-injection)
    - [Organizing patches](#organizing-patches)
    - [Postfixes](#postfixes)
    - [Transpilers](#transpilers)
    - [Instruction operands](#instruction-operands)
    - [Learning IL](#learning-il)
  - [DODModAPI](#dodmodapi)
    - [Reflection helpers](#reflection-helpers)
    - [AssetPacker](#assetpacker)
  - [Packaging and releasing](#packaging-and-releasing)
    - [Plugins folder layout](#plugins-folder-layout)
  - [Troubleshooting](#troubleshooting)
    - [Common problems](#common-problems)
    - [Analyzer warnings](#analyzer-warnings)
    - [Harmony debug log](#harmony-debug-log)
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
> 
> The console is controlled by `Dig or Die/BepInEx/config/BepInEx.cfg`:
> 
> ```ini
> [Logging.Console]
> Enabled = true
> ```

> [!IMPORTANT]
> Launch the game **through Steam**. Starting `DigOrDie.exe` directly won't work.

> [!NOTE]
> This guide targets **BepInEx 5** (the Mono version), which is what Dig or Die uses. BepInEx 6 is a different major version with its own API changes, so tutorials written for BepInEx 6 may not apply.

Optionally, I recommend installing the following plugins:
| Plugin                                                                                  | Description                                                                              |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| [Configuration Manager](https://github.com/BepInEx/BepInEx.ConfigurationManager#readme) | Easy plugin configuration editing via in-game GUI. No need to edit config files manually |
| [Demystify Exceptions](https://github.com/BepInEx/BepInEx.Debug#readme)                 | Clearer exception messages in logs. Makes troubleshooting mod issues much easier         |
| [Runtime Unity Editor](https://github.com/ManlyMarco/RuntimeUnityEditor#readme)         | In-game inspector and debugging tools. Inspect and modify game objects in real-time      |

### Locate the game's assemblies

The game's managed assemblies live in `Dig or Die/DigOrDie_Data/Managed/`:

| Assembly                                        | Contents                                                          |
| ----------------------------------------------- | ----------------------------------------------------------------- |
| `Assembly-CSharp.dll`                           | The game's own code. This is the assembly you will usually patch. |
| `Assembly-CSharp-firstpass.dll`                 | Third-party libraries used by the game (for example Steamworks).  |
| `UnityEngine.dll`                               | Unity's API.                                                      |
| `mscorlib.dll`, `System.dll`, `System.Core.dll` | The .NET base class libraries.                                    |

Open `Assembly-CSharp.dll` in **dnSpy** or **ILSpy** to browse the game's types and methods.

> [!NOTE]
> The game code and Unity assemblies are the same ones that the `DigOrDie.GameLibs` package provides (publicized) for compilation, so what you see in the decompiler matches what you can call from code.

> [!TIP]
> This project's wiki has more reference material:
> - [Documentation](https://github.com/ddmitv/dig-or-die-mods/wiki/Documentation) - descriptions of the game's internal classes and methods.
> - [Tables](https://github.com/ddmitv/dig-or-die-mods/wiki/Tables) - item IDs, unit descriptors, network message IDs, localization strings, and other lookup tables.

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
> `BepInEx.Core` 5.4.21 is the latest stable version on BepInEx's NuGet feed, while the game may run a newer BepInEx release (e.g. 5.4.23.3). This is expected - don't try to pin the game's runtime version in the `.csproj`, because it is not published as a package.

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

### Plugin GUID and dependencies

The first argument of `[BepInPlugin]` is the plugin's **GUID** - a unique identifier. BepInEx only accepts GUIDs matching `^[a-zA-Z0-9\._\-]+$` (letters, digits, `.`, `_`, `-`). Anything else is skipped with:

```log
Skipping type [...] because its GUID [...] is of an illegal format.
```

If two plugins share the same GUID, BepInEx keeps the one with the higher version and skips the other:

```log
Skipping [...] because a newer version exists (...)
```

So use an author-prefixed GUID such as `com.yourname.mymod` instead of a generic `my-mod`, to avoid collisions with other mods.

To depend on another plugin, add `[BepInDependency]`:

```csharp
[BepInPlugin("com.yourname.mymod", ThisPluginInfo.Name, ThisPluginInfo.Version)]
[BepInDependency("com.yourname.othermod")] // hard dependency: required
[BepInDependency("com.yourname.optionalmod", BepInDependency.DependencyFlags.SoftDependency)] // optional
[BepInIncompatibility("com.othername.conflictingmod")] // do not load together
[BepInProcess("DigOrDie.exe")] // only load in this process
```

| Attribute                                                                                 | Meaning                                                     |
| ----------------------------------------------------------------------------------------- | ----------------------------------------------------------- |
| `[BepInDependency("id")]`                                                                 | Hard dependency. The plugin is not loaded if `id` is missing. |
| `[BepInDependency("id", "1.2.0")]`                                                        | Hard dependency with a minimum version.                     |
| `[BepInDependency("id", BepInDependency.DependencyFlags.SoftDependency)]`                | Optional dependency: load even if `id` is missing.          |
| `[BepInIncompatibility("id")]`                                                            | Refuse to load if `id` is installed.                        |
| `[BepInProcess("DigOrDie.exe")]`                                                          | Load only when the process name matches.                    |

When a hard dependency is missing, BepInEx logs:

```log
Could not load [...] because it has missing dependencies: <guid>
```

For optional dependencies, check at runtime before using them:

```csharp
if (BepInEx.Bootstrap.Chainloader.PluginInfos.TryGetValue("com.yourname.optionalmod", out var info)) {
    // `info.Instance` is the other plugin's BaseUnityPlugin instance
    MyMod.log.LogInfo($"Optional plugin found: {info.Metadata.Name}");
}
```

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

Assigning a new value to `.Value` saves the config file to disk immediately (unless `SaveOnConfigSet` is disabled), so runtime changes persist across restarts.

> [!TIP]
> To access the value of a config entry later in the mod, create a `static` field inside the `MyMod` class and assign the result of `Config.Bind` to it.

BepInEx can also bind a keyboard shortcut:

```csharp
using BepInEx.Configuration;
using UnityEngine;

var configHotkey = Config.Bind<KeyboardShortcut>(
    section: "General", key: "Hotkey",
    defaultValue: new KeyboardShortcut(KeyCode.F9, KeyCode.LeftControl),
    description: "Key used to toggle the feature"
);

private void Update() {
    if (configHotkey.Value.IsDown()) {
        // shortcut was just pressed
    }
}
```
> `KeyboardShortcut` also has `IsPressed()` (held) and `IsUp()` (released).

A common pattern is to apply patches only when a config option is enabled:

```csharp
var harmony = new Harmony(Info.Metadata.GUID);
if (configFeature.Value) {
    harmony.PatchAll(typeof(FeaturePatch));
}
```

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

> [!NOTE]
> `null!` is the null-forgiving operator. It tells the compiler that the field will be assigned before use (in `Awake`), suppressing the nullable warning.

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

### Patch parameter injection

Harmony fills patch parameters by name. Only declare the ones you need:

| Parameter         | Meaning                                                                                          |
| ----------------- | ------------------------------------------------------------------------------------------------ |
| `__instance`      | The instance the method was called on (`null` for static methods).                               |
| `__result`        | The return value. Make it `ref` to change it.                                                    |
| `__state`         | A value passed from a prefix to a postfix. Only works if both patches are in the same class.     |
| `__args`          | All arguments as `object[]`. Changing the array changes the arguments.                           |
| `__originalMethod`| The `MethodBase` being patched (read-only; you cannot call the original through it).             |
| `__runOriginal`   | Whether the original method runs (in a prefix) or ran (in a postfix).                            |

> [!TIP]
> You don't need Harmony's `___fieldName` injection to read or write private fields: the game's assemblies are publicized, so you can access them directly, e.g. `__instance.m_somePrivateField`.

The patch parameter names must match the original method's parameter names. If the original name is not usable (or you prefer another name), map it explicitly or use the index form:

```csharp
[HarmonyPrefix]
[HarmonyPatch(typeof(SomeType), nameof(SomeType.SomeMethod))]
private static void SomeType_SomeMethod([HarmonyArgument("originalName")] ref float someArgument) {
  ...
}

// Or by index: `ref float __0` is the first argument.
```

If the method is overloaded, specify the argument types:

```csharp
[HarmonyPatch(typeof(SomeType), nameof(SomeType.SomeMethod), new[] { typeof(float) })]
```

### Organizing patches

Keep the plugin class (`MyMod`) focused on setup, and put patch methods into separate `internal static` classes - one file per feature for larger mods:

```csharp
// Patches.cs
internal static class Patches {
    [HarmonyPrefix]
    [HarmonyPatch(typeof(CUnit), nameof(CUnit.Damage_Local))]
    private static void CUnit_Damage_Local(ref float damage) {
        damage *= 2f;
    }
}

// Plugin.cs
harmony.PatchAll(typeof(Patches));
```

`PatchAll(Type)` only scans the type you pass it, so pass every patch class, or call `harmony.PatchAll()` (without arguments) to scan the whole assembly.

### Postfixes

A postfix runs after the original method. Use `__result` to read or change the return value:

```csharp
[HarmonyPostfix]
[HarmonyPatch(typeof(CInventory), nameof(CInventory.AddToInventory))]
private static void CInventory_AddToInventory(ref CStack __result) {
    if (__result != null) {
        MyMod.log.LogInfo($"Added {__result.m_nb}x {__result.m_item.Name}");
    }
}
```

### Transpilers

Prefixes and postfixes wrap a method. To change code *inside* a method, use a **transpiler**: it receives the method's IL instructions and returns a modified list.

Raw IL is tedious to work with, so DODModAPI ships `CodeCursor` - a small builder over `IEnumerable<CodeInstruction>` (requires the DODModAPI dependency). This example replaces the hardcoded thread count passed to `SWorldDll.DllInit`:

```csharp
using DODModAPI;
using DODModAPI.Extensions;
using System;
using System.Collections.Generic;
using System.Reflection.Emit;

[HarmonyTranspiler]
[HarmonyPatch(typeof(SWorldDll), nameof(SWorldDll.OnInit))]
private static IEnumerable<CodeInstruction> SWorldDll_OnInit(IEnumerable<CodeInstruction> instructions, ILGenerator generator) {
    return new CodeCursor(instructions, generator)
        .FindNext(
            new(OpCodes.Ldc_I4_4),
            new(OpCodes.Call, typeof(SWorldDll).Method("DllInit")))
        .Replace(Transpilers.EmitDelegate<Func<int>>(() => Environment.ProcessorCount), out _)
        .Finish();
}
```

Common `CodeCursor` methods:

| Method                                          | Purpose                                                      |
| ----------------------------------------------- | ------------------------------------------------------------ |
| `FindNext` / `FindPrevious`                     | Move the cursor to the start of a matching pattern.          |
| `FindNextEnd` / `FindPreviousEnd`               | Move the cursor to the end of a matching pattern.            |
| `Advance(n)`                                    | Move the cursor by `n` instructions.                         |
| `MoveToStart()` / `MoveToEnd()`                 | Jump to the beginning or end of the method.                  |
| `Insert(...)`                                   | Insert instructions at the cursor.                           |
| `Remove(n)`                                     | Remove `n` instructions at the cursor.                       |
| `Replace(...)`                                  | Replace the instruction at the cursor.                       |
| `RepeatNTimes(n, action)`                       | Repeat an edit for the first `n` matches.                    |
| `Finish()`                                      | Return the modified instruction list.                        |

Instructions are described with `new(OpCodes.X, operand)`; see the [list of CIL instructions](https://en.wikipedia.org/wiki/List_of_CIL_instructions) for what each opcode does. `Transpilers.EmitDelegate` turns a C# delegate into a single instruction that calls it.

> [!IMPORTANT]
> Transpilers are fragile: they depend on the exact IL the game's compiler produced. If the game's code changes, the pattern may no longer match, and `CodeCursor` throws `CodeCursor.MatchFailedException` when it cannot find it.

### Instruction operands

This is the most common reason a pattern silently fails to match: **operands must match in both value and type.** An `int` operand does not match an `sbyte` operand, even when the numeric value is the same - matching uses equality that takes the type into account:

```csharp
object.Equals(100, (sbyte)100);   // false
object.Equals((byte)4, (sbyte)4); // false
```

So `new(OpCodes.Ldc_I4_S, 100)` (an `int`) never matches a real `ldc.i4.s`, whose operand is an `sbyte`. You must cast:

```csharp
new(OpCodes.Ldc_I4_S, (sbyte)100); // matches
```

> [!NOTE]
> CIL names these types `int8`, `int16`, `int32`, `int64`, while .NET calls them `sbyte`, `short`, `int`, `long`.
> 
> For example, `ldc.i4.s` takes a CIL `int8`

Operand types produced by the C# compiler, by opcode family:

| Opcode(s)                                                              | Operand type     | Notes                                                          |
| ---------------------------------------------------------------------- | ---------------- | -------------------------------------------------------------- |
| `Ldc_I4`                                                               | `int`            | Used when the value does not fit in `sbyte`.                   |
| `Ldc_I4_S`                                                             | `sbyte`          | Used for values in `-128..127`.                                |
| `Ldc_I4_M1`, `Ldc_I4_0` ... `Ldc_I4_8`                                 | *(none)*         | The value is encoded in the opcode itself.                     |
| `Ldc_I8`                                                               | `long`           |                                                                |
| `Ldc_R4`                                                               | `float`          |                                                                |
| `Ldc_R8`                                                               | `double`         |                                                                |
| `Ldstr`                                                                | `string`         |                                                                |
| `Ldarg_0` ... `Ldarg_3`                                                | *(none)*         | Argument index is encoded in the opcode.                       |
| `Ldarg_S`, `Ldarga_S`, `Starg_S`                                       | `byte`           |                                                                |
| `Ldloc_0` ... `Ldloc_3`, `Stloc_0` ... `Stloc_3`                       | *(none)*         | Local index is encoded in the opcode.                          |
| `Ldloc_S`, `Stloc_S`, `Ldloca_S`, `Ldloc`, `Stloc`, `Ldloca`           | `LocalBuilder`   | **Not** an `int` index (see below).                            |
| `Ldfld`, `Ldflda`, `Stfld`, `Ldsfld`, `Ldsflda`, `Stsfld`              | `FieldInfo`      |                                                                |
| `Call`, `Callvirt`, `Ldftn`, `Ldvirtftn`                               | `MethodInfo`     |                                                                |
| `Newobj`                                                               | `ConstructorInfo`|                                                                |
| `Newarr`, `Box`, `Unbox`, `Unbox_Any`, `Castclass`, `Isinst`           | `Type`           |                                                                |
| `Br`, `Brtrue`, `Brfalse`, `Beq`, `Bge`, `Bgt`, `Ble`, `Blt`, `Bne_Un`, `Leave` | `Label`   |                                                                |

Two more things to keep in mind:

- **A `null` operand in the pattern is a wildcard** - `new(OpCodes.Ldstr)` matches any `ldstr` regardless of the string.
- **Small constants have no operand at all.** `return 5;` compiles to `ldc.i4.5`, not `ldc.i4 5`, so `new(OpCodes.Ldc_I4, 5)` will not match. Match `OpCodes.Ldc_I4_5` instead.

> [!NOTE]
> `CodeCursor` adds one convenience on top of Harmony: for local-variable opcodes you may pass a plain `int` (or `byte`, `sbyte`, `short`, `ushort`, `uint`) and it compares it against `LocalBuilder.LocalIndex`. Harmony's own `CodeMatcher` requires the actual `LocalBuilder` object.

When you are unsure what the compiler emitted, dump the instructions instead of guessing:

```csharp
[HarmonyTranspiler]
[HarmonyPatch(typeof(SomeType), nameof(SomeType.SomeMethod))]
private static IEnumerable<CodeInstruction> SomeType_SomeMethod(IEnumerable<CodeInstruction> instructions) {
    foreach (var instruction in instructions) {
        MyMod.log.LogInfo($"{instruction.opcode} " +
            $"operand={instruction.operand?.GetType().Name ?? "null"} " +
            $"value={instruction.operand}");
    }
    return instructions;
}
```

### Learning IL

CIL (Common Intermediate Language) is the assembly language of .NET, and it is not beginner friendly. These resources help, roughly in the order worth reading them:

| Resource                                                                                                     | Why it helps                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------- |
| [SharpLab](https://sharplab.io/)                                                                             | Paste C# and see the IL the compiler produces. The quickest way to learn which C# construct maps to which instructions. |
| [List of CIL instructions](https://en.wikipedia.org/wiki/List_of_CIL_instructions)                           | Lookup table for every opcode.                                                                                |
| [Common Intermediate Language](https://en.wikipedia.org/wiki/Common_Intermediate_Language)                   | Overview of the CIL/CLR model: stack machine, evaluation stack, metadata.                                     |
| [`OpCodes` class](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.emit.opcodes)               | Microsoft's reference for the `OpCodes` fields you write in code.                                             |
| [Managed execution process](https://learn.microsoft.com/en-us/dotnet/standard/managed-execution-process)     | How C# becomes IL and then machine code.                                                                      |
| [Harmony transpiler documentation](https://harmony.pardeike.net/articles/patching-transpiler.html)           | How transpilers fit into the patching pipeline.                                                               |
| [ECMA-335](https://ecma-international.org/publications-and-standards/standards/ecma-335/)                     | The official CLI specification. Complete, but consult it only when you need exact semantics.                   |

> [!TIP]
> ILSpy can show the IL of any method - switch the language selector in the toolbar to `IL`. dnSpy offers the same (it uses the ILSpy decompiler engine). This is the most practical way to see the exact instructions you need to match in a transpiler.

> [!TIP]
> To set breakpoints and step through the game code, see the [Debugging](https://github.com/ddmitv/dig-or-die-mods/wiki/Debugging) page.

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
> Adds dummy localization text just to check that DODModAPI works at runtime.

> [!IMPORTANT]
> If your mod uses DODModAPI or other dependencies, it will not start unless the user also has the dependencies installed!

### Reflection helpers

The game's assemblies are publicized, so you can usually access private and internal members directly. Reflection is still needed when you only have a type or member name, or when you need an actual `FieldInfo`/`MethodInfo` object (for example for a transpiler pattern). `DODModAPI.Extensions` wraps that boilerplate and throws a clear exception when a member is missing:

```csharp
using DODModAPI.Extensions;

var field = typeof(SScreenMessages).Field("m_guiEnvironment");
var staticField = typeof(SWorld).StaticField("GsLocal");
var method = typeof(SWorldDll).Method("DllInit");
var overload = typeof(SMisc).Method<bool, string>("Assert"); // disambiguate by parameter types
var ctor = typeof(int2).Constructor(new[] { typeof(int), typeof(int) });
var coroutineField = typeof(SDataSave).CoroutineField("<LoadData>c__Iterator0", "<r>__4");
```

| Helper                                          | Purpose                                                              |
| ----------------------------------------------- | -------------------------------------------------------------------- |
| `Field(name)`                                   | Field by name, public or not, instance or static.                    |
| `StaticField(name)`                             | Static field only.                                                   |
| `Method(name)` / `Method<T1, ...>(name)`        | Method by name, optionally disambiguated by parameter types.         |
| `Constructor(types)` / `Constructor<T1, ...>()` | Constructor by parameter types.                                      |
| `CoroutineField(class, field)`                  | Field inside a compiler-generated coroutine state machine.           |

These are also handy for transpiler patterns, where you need the exact `FieldInfo`/`MethodInfo` of a private member.

### AssetPacker

[AssetPacker](https://github.com/ddmitv/dig-or-die-mods/tree/main/plugins/dodmodapi/AssetPacker) is a subproject of DODModAPI.
It is an MSBuild task for generating C# bindings and optimized sprite atlases for mods that use DODModAPI.

Instead of manually packing sprites into atlases and writing boilerplate C# code, you describe your assets in a simple config file, and AssetPacker handles everything at build time:

- Packs tiles, sprites, surfaces, and unit animations into optimized atlases
- Generates a strongly-typed C# class with static fields for each asset
- Embeds the resulting PNG atlases as assembly resources
- Calculates average colors for tiles (with game-specific color compensation)
- Merges overlapping tile definitions to minimize atlas size

Add the package and register your asset config in `my-mod.csproj`:

```xml
<ItemGroup>
  <PackageReference Include="DigOrDie.DODModAPI.AssetPacker" Version="0.1.4" />
</ItemGroup>

<ItemGroup>
  <!-- Generates a class named `MyAssets` from assets/sprites.cfg -->
  <ModAtlas Include="assets/sprites.cfg" AtlasName="MyAssets" />
</ItemGroup>
```

The `AtlasName` attribute defines the name of the generated C# class. It can be namespace-qualified (for example `MyMod.MyAssets`).

Then register the generated textures in `Awake()`:

```csharp
DODModAPI.TextureManager.RegisterTexture(MyAssets.TileSpritesheetResource);
DODModAPI.TextureManager.RegisterTexture(MyAssets.SpritesAtlasResource);
```

Read the [README.md](https://github.com/ddmitv/dig-or-die-mods/tree/main/plugins/dodmodapi/AssetPacker#readme) in the AssetPacker directory for more information.

> [!TIP]
> An example of how to use it can be found in [example-mod](https://github.com/ddmitv/dig-or-die-mods/tree/main/plugins/dodmodapi/example-mod).

## Packaging and releasing

### Plugins folder layout

BepInEx scans `Dig or Die/BepInEx/plugins` recursively for `*.dll` files, so you can group mods into subfolders. Every DLL in the tree is inspected for `[BepInPlugin]` types; DLLs without one are not loaded as plugins.

## Troubleshooting

### Common problems

| Symptom                                                                   | Likely cause                                                                                                                                                   |
| ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Plugin does not appear in the console at all                              | The DLL is not under `BepInEx/plugins`, it targets the wrong framework (must be `net35`), the console is disabled, or the plugin class is abstract / does not derive from `BaseUnityPlugin` / has no `[BepInPlugin]`. |
| `Could not load [...] because it has missing dependencies: <guid>`        | A `[BepInDependency]` is not installed. Install it, or mark it as a `SoftDependency`.                                                                          |
| `Could not load [...] because it is incompatible with: <guid>`            | A plugin listed in `[BepInIncompatibility]` is installed.                                                                                                      |
| `Skipping type [...] because its GUID [...] is of an illegal format.`     | The GUID contains characters other than letters, digits, `.`, `_`, `-`.                                                                                        |
| `Skipping [...] because a newer version exists (...)`                     | Another plugin uses the same GUID with a higher version.                                                                                                       |
| The config file is never created                                          | `Config.Bind` is never called. The file is created on the first `Bind`.                                                                                        |
| The plugin loads but a patch never runs                                   | The patch class is not scanned by `PatchAll`, `PatchAll` was never called, or the patched method was not called in your test.                                  |
| `Parameter "x" not found in method ...`                                   | The patch parameter name does not match the original method's parameter name.                                                                                  |
| `PatchAll` throws or the plugin fails to load                             | Wrong type or method name, or an invalid patch signature. Check the error in the log.                                                                          |

### Analyzer warnings

The template enables `BepInEx.Analyzers`, which catches common plugin mistakes at compile time:

| ID           | Message                                                                        | Fix                                                                |
| ------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| `BepInEx001` | Class inheriting from `BaseUnityPlugin` should have a `BepInPlugin` attribute.  | Add `[BepInPlugin(...)]`, or stop deriving from `BaseUnityPlugin`.  |
| `BepInEx002` | Class has a `BepInPlugin` attribute but does not inherit from `BaseUnityPlugin`. | Add `: BaseUnityPlugin`.                                           |
| `Harmony001` | Harmony patch method must have a `static` modifier (**error**).                | Make the patch method `static`.                                    |
| `Harmony002` | Patching `get_`/`set_` directly is not recommended.                            | Use `MethodType.Getter` / `MethodType.Setter`.                     |
| `Harmony003` | A non-`ref` patch parameter was modified; the assignment has no effect.        | Declare the parameter as `ref`.                                    |

`Harmony003` is the most important one to understand: a patch parameter is a *copy* unless it is declared `ref`.

```csharp
// Does nothing: `damage` is a copy.
private static void Prefix(float damage) { damage = 100f; }

// Correct: writes the new value back to the original argument.
private static void Prefix(ref float damage) { damage = 100f; }
```

For `Harmony002`, patch the property instead of its accessor method:

```csharp
[HarmonyPatch(typeof(CInventory), nameof(CInventory.ItemSelected), MethodType.Getter)]
```

### Harmony debug log

If a patch silently does not apply, enable Harmony's own log **before** calling `PatchAll`:

```csharp
// Write Harmony's log to a file...
HarmonyLib.Tools.HarmonyFileLog.Enabled = true;
// ...and let all channels through (the default filter is `None`, which captures almost nothing).
HarmonyLib.Tools.Logger.ChannelFilter = HarmonyLib.Tools.Logger.LogChannel.All;
```

It writes to `HarmonyFileLog.log` in the game's working directory (usually the game folder). Set the `HARMONY_LOG_FILE` environment variable to change the path.

For detailed IL dumps of a specific patch, also add `[HarmonyDebug]` to the patch class.

> [!NOTE]
> `HarmonyFileLog.Enabled` on its own captures almost nothing, because Harmony only forwards messages that pass `Logger.ChannelFilter` (default `None`). `[HarmonyDebug]` forces some messages through regardless of the filter. `Harmony.DEBUG` is obsolete in HarmonyX - use the two lines above instead.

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
