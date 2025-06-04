
# BepInEx Installation

BepInEx installation guide: https://docs.bepinex.dev/articles/user_guide/installation/index.html

1. Download the **32-bit** BepInEx 5.4.23+ from [BepInEx Github](https://github.com/BepInEx/BepInEx/releases).
    - Make sure you **don't** download the latest version (which is BepInEx 6.x.y).
    - Make sure you download the correct version for **your** operating system (for Windows, it is `BepInEx_win_x32_VERSION.zip`).
2. After you have downloaded the correct game version, extract the contents of the archive into the game folder (where is located `DigOrDie.exe`).
    - In the Steam: click on the `Library` tab located at the top. Right-click on the game, select `Manage >`, and left-click `Browse local files >`.
    - Or if you have the game installed in the default folder when it is available here: `C:\Program Files (x86)\Steam\steamapps\common\Dig or Die`.
    - **Note:** after you extracted the archive, the game folder should contain files like `winhttp.dll`, etc. and new folder `BepInEx`.
3. Run the game **through Steam**. Click the `> PLAY` button (directly running `DigOrDie.exe` won't work).
    - This should generate `BepInEx\plugins` and other directories/files inside `BepInEx` folder in the game's directory.
    - After this generated the above listed directories/files, you can now close the game.
    - If you have any problems, you can visit [BepInEx Troubleshooting](https://docs.bepinex.dev/articles/user_guide/troubleshooting.html) page.
4. Place the mod's `.dll` files into the `BepInEx\plugins` to apply them.
    - **Note:** if mod does not work, you can check the `DigOrDie_Data/output_log.txt` file for errors.

# Creating new plugin

You can follow the [BepInEx plugin development guide](https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/index.html)
except:
- When you initializing a plugin project from template.
- When you referencing game libraries.
  
You should use the information described below. 

## Initializing a plugin project [information]

- `<TFM>`:  `net35`
- `<Unity>`: `5.4.1`

So the final command should look like this:
```shell
dotnet new bepinex5plugin -n <plugin name> -T net35 -U 5.4.1
```

## Referencing game libraries [information]

`NuGet feed` doesn't have Dig Or Die's game-specific packages so you must
manually add game's libraries.

Go to `DigOrDie_Data/Managed` and copy these files (or just the ones you want to use) into folder inside your project:
- `Assembly-CSharp.dll`
- `Assembly-CSharp-firstpass.dll`
- `Mono.Security.dll`
- `MoonSharp.Interpreter.dll`
- `UnityEngine.Analytics.dll`
- `UnityEngine.dll`
- `UnityEngine.Networking.dll`
- `UnityEngine.UI.dll`

You can add references to these files via your IDE or by manually adding to your project's `.csproj` file.

Also, you can set property `Copy Local` to `No` (in Visual Studio) to disable copying them to the output directory.








