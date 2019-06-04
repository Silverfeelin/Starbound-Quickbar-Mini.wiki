This page will help you set up the Quickbar and expose a custom interface in just a couple of minutes.

If you don't have your own mod, you can follow the guide using the code found in the [Silverfeelin/CompactInterfaces](https://github.com/Silverfeelin/Starbound-CompactInterfaces) repository _[(direct download)](https://github.com/Silverfeelin/Starbound-CompactInterfaces/archive/master.zip)_.

### Quickbar

> Note that the Quickbar will also be a dependency for the users of your mod.  
> Please see [[Distributing]] for more information.

* Download the mod from the [Releases](https://github.com/Silverfeelin/Starbound-Quickbar-Mini/releases) page.
* Place the mod in your mods folder.

### Metadata

> To make sure the Quickbar lists your interface we need to ensure the Quickbar loads before your mod.

* Open your `_metadata` or `.metadata` file in a text editor.
* Add both `QuickbarMini` and `StardustLib` to the `includes` array.

```json5
{
  // ...
  "includes" : [
    "QuickbarMini",
    "StardustLib"
  ]
  // ...
}
```

### Icon

> The icon does not have a size requirement, though using a 16x16 icon is recommended.  
> You can use this icon as a template: ![](https://i.imgur.com/21Qex9m.png)

* Create an icon for your interface, or just use the template for now.
* Place the asset somewhere in your mod. Note down the asset path for later.

### Patch

> To list your interface in the Quickbar we'll need to patch a configuartion.

* In your mod folder, create a folder `quickbar` with a text file `icons.json.patch`.  
  * I.e. `/Starbound-CompactInterfaces-master/quickbar/icons.json.patch`.
* Put the following code in the file and fill in the details.

```json5
[
  {
    "op": "add",
    "path": "/items/UNIQUE_IDENTIFIER",
    "value": {
      "label": "INTERFACE_LABEL",
      "icon": "ICON_PATH",
      "action": [ "pane", "INTERFACE_PATH" ]
    }
  }
]
```

You should end up with something similar to the following code:

```json5
[
  {
    "op": "add",
    "path": "/items/silverfeelin:colorPicker",
    "value": {
      "label": "Color Picker",
      "icon": "/interface/colorPicker/icon.png",
      "action": [ "pane", "/interface/colorPicker/colorPicker.config" ]
    }
  }
]
```

### Done

You now have everything set up to open your interface from the Quickbar. Simply boot up the game and give it a go!

![](https://i.imgur.com/1XZaOwr.png)
