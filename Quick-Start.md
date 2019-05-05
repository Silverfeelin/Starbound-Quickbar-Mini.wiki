> **Deprecated (but still functional). This documentation needs to be updated for v0.36.**

This page will help you set up the Quickbar and expose a custom ScriptPane interface in just a couple of minutes.

If you don't have your own mod already, you can still follow the guide while using the code found in [Silverfeelin/CompactInterfaces](https://github.com/Silverfeelin/Starbound-CompactInterfaces).

* Download: [Starbound-CompactInterfaces-master.zip](https://github.com/Silverfeelin/Starbound-CompactInterfaces/archive/master.zip)  
* After downloading the mod, simply unpack the archive to your mods folder.

### Installing Quickbar Mini

To expose your interface, of course we'll first need the Quickbar.

* Download the mod from the [Releases](https://github.com/Silverfeelin/Starbound-Quickbar-Mini/releases) page. You'll want the `QuickbarMini.pak` file, not the source code!
* Place the mod in your mods folder.
  * I.e. `C:\Program Files (x86)\Steam\steamapps\common\Starbound\mods`.

Keep in mind this mod may conflict with other mods that change the matter manipulator upgrade panel (such as Manipulated UI).

### Adding Metadata Dependency

To tell the game that the Quickbar should be loaded before your mod (this allows the patch we'll make in a moment to work), the Quickbar should be added as a dependency to your mod.

* Open your `_metadata` or `.metadata` file in a text editor.
* If the key `includes` does not exist, add it.

```json
{
  ...
  "includes" : []
  ...
}
```

* Add both `QuickbarMini` and `StardustLib`. This ensures compatibility for people that use Quickbar Mini, StardustLib or both.

```json
{
  ...
  "includes" : [
    "QuickbarMini",
    "StardustLib"
  ]
  ...
}
```

### Icon

In the Quickbar, an icon will be displayed next to your interface name. The icon does not have a size requirement, though typically 16x16 sprites should be used.

You can use this tech card icon as a template:
![](https://i.imgur.com/21Qex9m.png)

* Create an icon for your interface, or just take the template for now.
* Place the asset somewhere in your mod, and note down the asset path.
  * I.e. `/interface/colorPicker/icon.png`.

### Create a Quickbar Patch

Assuming you already have a ScriptPane interface in your mod, you can now add it to the Quickbar with a simple patch.

* Note down the asset path for the interface configuration (generally `something.config`, always JSON).  
  I.e. `/interface/colorPicker/colorPicker.config`.
* In your mod folder, create a folder `quickbar` containing a new text file `icons.json.patch`.  
  I.e. `/Starbound-CompactInterfaces-master/quickbar/icons.json.patch`.
* Put the following code in the text file.

```json
[
  {
    "op": "add",
    "path": "/normal/-",
    "value": {
      "label": "INTERFACE_LABEL",
      "pane": "INTERFACE_PATH",
      "icon": "ICON_PATH"
    }
  }
]
```

* Replace `INTERFACE_LABEL` with the name of your interface. This will be displayed to users.
* Replace `INTERFACE_PATH` with the asset path to the interface configuration.
* Replace `ICON_PATH` with the asset path to your interface icon.

For the CompactInterfaces mod, you should end up with something similar to the following code:

```
[
  {
    "op": "add",
    "path": "/normal/-",
    "value": {
      "label": "Color Picker",
      "pane": "/interface/colorPicker/colorPicker.config",
      "icon": "/interface/colorPicker/icon.png"
    }
  }
]
```

### Done

You now have everything set up to open your interface from the Quickbar. Simply boot up the game and give it a go!

![](https://i.imgur.com/1XZaOwr.png)