> **Deprecated (but still functional). This documentation needs to be updated for v0.36.**

To add an interface to the Quickbar so that users can access it, the Quickbar icons configuration has to be patched.

If you haven't already done so, make sure the Quickbar is added as a dependency in your own mod! See [[Quick Start]].

#### Help with Patching

If you're not familiar with writing patches, feel free to check out [Kawa's JSON Lab](http://helmet.kafuka.org/sbmods/json/). In particular, the patcher can be extremely useful as it can generate patches for you and show you what the resulting JSON will be after a patch is applied.

![](https://i.imgur.com/P7j4yrT.png)

# Quickbar Icons Configuration

* [`/quickbar/icons.json`](https://github.com/Silverfeelin/Starbound-Quickbar-Mini/blob/master/quickbar/icons.json)

When the Quickbar opens, all interfaces present in this file are added to the Quickbar.

## Patching

To add your interface, simply patch the file to add your own JSON object. You can repeat this addition if you want to add multiple interfaces.

* Create a file `/quickbar/icons.json.patch` in your mod folder.
  * Make sure the file extension is `.patch` and not `.txt`!

You can use the below template and fill in the details by reading the rest of this page.

```json
[
  {
    "op": "add",
    "path": "/items/IDENTIFIER",
    "value": {
      "label": "LABEL",
      "icon": "ICON",
      "weight": 0,
      "action": [ "ACTION" ],
    }
  }
]
```

### Identifier

Each interface needs a unique identifier. This can be any string, but using a simple name may lead to conflicts with other mods.

| Example |
|---|
| `"/items/silverfeelin:wardrobe"` |

### Label

The `label` parameter is used to display your interface name to users. It will be displayed in the Quickbar next to your interface icon.

> You can use color codes to the label to make your interface stick out!

Example: `"^cyan;My Cool Interface"`.


### Icon

The icon parameter is used to display a small icon next to your interface name (label).
You'll generally want to create or use a 16x16 sprite. Expected value is the asset path to an icon.

Example: `"/items/generic/other/techcard.png"`.

### Weight

The weight parameter can be used to set the priority of your interface. A lower value will be listed above a higher value. Entries with the same weight are sorted alphabetically based on their label.

The main interfaces available in the Quickbar range from `-1150` to `-1000`.

### Action

The action defines what the Quickbar does when someone opens your interface.

---

#### pane

This action will trigger a `player.interact`  call. Although this is generally used to open a ScriptPane interface, it can be used for any interaction.

| Examples |
|---|
| `[ "pane", "/interface/colorPicker/colorPicker.config" ]` |
| `[ "pane", { "type": "OpenTeleportDialog", "config": ... } ]`

---

 **exec**

You can also run code directly through the Quickbar. When the user clicks on the menu entry, the provided script will be executed in the context of a ScriptPane interface. This means you can access tables like `player` and `world`.

A simple use case for `exec` is to dynamically build an interface from a configuration, which can then be opened using `player.interact`.

| Example |
|---|
| `[ "exec", "/scripts/myScript.lua" ]`

`/scripts/myScript.lua`
```lua
local cfg = root.assetJson("/interface/scripted/mmupgrade/mmupgradegui.original.config")
cfg.gui.windowtitle.title = "  ^#3e7fec;M^#437beb;a^#4777ea;t^#4b72e9;t^#4f6ee8;e^#546ae7;r ^#5c61e4;M^#605de3;a^#6558e2;n^#6954e1;i^#6d50e0;p^#714bdf;u^#7547dd;l^#7a43dc;a^#7e3edb;t^#823ada;o^#8636d9;r ^#8f2dd7;u^#9329d5;p^#9724d4;g^#9c20d3;r^#a01cd2;a^#a417d1;d^#a813d0;e^#ac0fce;s^reset;"
player.interact("ScriptPane", cfg)
```
