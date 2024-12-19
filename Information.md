
# Adding new items

The game stores built-in items in the `GItems` `class`, each one in their `static` field.
You can find there a list of all items in the game, their parameters, and other stuff.

In the `SItems` `class`, there is `OnInit` (class `SItems`, line `163`) method that uses C# reflection to iterate (in order) on the defined items and add item to `GItems.Items` (type of `List<CItem>`).

`OnInit` method does:
- Iterates over defined `static` field in the `GItems`.
- Adds item to `GItems.Items` and initializes items with fields:
    - `m_codeName`: string ID of the item, e.g., used in referencing recipes. The   value is the same as in the `GItems` `static` field one (case sensitive).
    - `m_locTextId`: ID of the item in localization, always prefixed with `I_`.
    - `m_id`: numerical ID of the item. The value `GItems.Items[<citem>.m_id]` must be pointing to the entry of this item.
- Calls `.Init()` on every item.
- Adds `CItem_PluginData` to `SItems.m_itemsPluginData` for every defined item, that is `CItemCell`.
- Calls `SLoc.ReprocessTexts()` to gather localization strings.

## Example

You can see this full example in the `examples/adding-custom-item/` repository directory.

```c#
using BepInEx;
using BepInEx.Logging;
using HarmonyLib;

namespace adding_custom_item;

[BepInPlugin("adding-custom-item", "Adding custom item", "1.0.0")]
public class Plugin : BaseUnityPlugin
{
    private void Awake()
    {
        Harmony.CreateAndPatchAll(typeof(Plugin));

        System.Console.WriteLine("Plugin 'adding-custom-item' is loaded!");
    }
    [HarmonyPatch(typeof(SItems), "OnInit")]
    [HarmonyPostfix]
    private static void SItems_OnInit() {
        CItem item = new CItem(new CTile(0, 0), null);
        item.m_codeName = "myItem";
        item.m_locTextId = "I_myItem";
        item.m_tileTextureName = "items_walls";
        item.m_id = (ushort)GItems.Items.Count;

        GItems.Items.Add(item);
        item.Init();
        SLoc.ReprocessTexts();
    }
}
```
Next, you need to add localization entry to `DigOrDie_Data\StreamingAssets\localization\<your localization>.txt`.

Open this file and add an entry for your item, it this case, the ID is `I_myItem`.

> [!NOTE]
> Read General Help at the top of the localization file.

My recommendation is to use Notepad++ text editor and enable `View > View Spaces and Tabs`.
Copy any line that starts with `I_` and use it as a template: change the ID to the corresponding one, rename it, change it's description.

If you want to access the item in-game, you also need to add it's recipe to the `DigOrDie_Data\StreamingAssets\Mods\Solo\recipes.lua` with the ID you specified in `m_codeName` field.

This will add recipe to all maps that have the default recipes defined.

After doing all this steps, the item should look like this in game:
![In game screenshot](./custom-item-in-game.png)
