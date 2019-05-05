> **Deprecated (but still functional). This documentation needs to be updated for v0.36.**

To add an interface to the Quickbar so that users can access it, the Quickbar icons configuration has to be patched.

If you haven't already done so, make sure the Quickbar is added as a dependency in your own mod! See [[Quick Start]].

### Help with Patching

If you're not familiar with writing patches, feel free to check out [Kawa's JSON Lab](http://helmet.kafuka.org/sbmods/json/). In particular, the patcher can be extremely useful as it can generate patches for you, and show you what the resulting JSON will be after a patch is applied.

| ![](https://i.imgur.com/1j3a7eP.png) |
|---|

## Quickbar Icons Configuration

* [`/quickbar/icons.json`](https://github.com/Silverfeelin/Starbound-Quickbar-Mini/blob/master/quickbar/icons.json)

When the Quickbar opens, all interfaces present in this file are added to the Quickbar.

### Patching

To add your interface, simply patch the file to add your own JSON object. For multiple interfaces, you'll need to chain multiple add operations.

* Create a file `/quickbar/icons.json.patch` in your mod folder.
  * Make sure the file extension is `.patch` and not `.txt`!

You can use the below template and fill in the details by reading the rest of this page.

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

### Group

Interfaces can be added to various groups, which will determine when and where the interfaces are shown in the list.

You can assign your interface to a specific group by using the right path in your patch.  Keep in mind that the group names are case-sensitive!  
For example, you can add your interface to the `admin` group with `"path": "/admin/-"`.

The below table shows all available groups. These groups are listed in the same order they're used by the Quickbar. Interfaces in the first group will be listed before interfaces in the second group, et cetera.

| Name | Color | Description |
|---|:---:|---|
| `priority` | ![Green](https://i.imgur.com/hyM1QWU.png "Green") | Interfaces will be displayed at the top of the list. |
| `admin` | ![Purple](https://i.imgur.com/Kn0LvWV.png "Purple") | Interfaces will only be displayed while in `/admin` mode. |
| `normal` | | Interfaces will always be displayed. |

### Label

The `label` parameter is used to display your interface name to users. It will be displayed in the Quickbar next to your interface icon.

For example, `"label": "My Cool Interface"`.

### Pane

The `pane` parameter should point to your ScriptPane configuration file.

For example, `"pane": "/interface/myInterface/myInterface.config"`.

It can also be a table with parameters passed to `player.interact(interactionType, config, [sourceEntityId])` (see official Starbound Lua documentation).

```json5
"pane": {
  "interactionType": "OpenTeleportDialog",
  "config": {
    // Whatever parameters OpenTeleportDialog uses...
  }
  // sourceEntityId not (currently) supported!
}
```

### Icon

The icon parameter should point to a small icon displayed in the Quickbar next to your interface name (label).
You'll generally want to create or use a 16x16 sprite (with a transparent background).

For example, `"icon": "/items/generic/other/techcard.png"`.

### Complete Example

The below example will work for the [Starbound-CompactInterfaces](https://github.com/Silverfeelin/Starbound-CompactInterfaces) mod, minus the icon. Users will only see the option while they have admin mode enabled.

```json
[
  {
    "op": "add",
    "path": "/admin/-",
    "value": {
      "label": "Color Picker",
      "pane": "/interface/colorPicker/colorPicker.config",
      "icon": "/interface/colorPicker/icon.png"
    }
  }
]
```
