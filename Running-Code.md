> **Deprecated (but still functional). This documentation needs to be updated for v0.36.**

A neat feature of the Quickbar is the ability to directly run your code without having to open an interface.  
The code can access any of the Starbound Lua tables available to ScriptPanes (player, world, etc.).

### Uses

You could probably think of your own ways to use this, but one example is the ability to dynamically create an interface from code, rather than being forced to use a predefined (albeit patchable) configuration file.  
The Spawnable Item Pack mod uses this feature to load custom categories from a separate patch file, making patching in new content more straightforward.  

### Scripting

Create a new script in the `/quickbar` folder. For example, `/quickbar/myScript.lua`.

In your Lua script, you can write any code you want. Basically, you can see the script itself as a big `init` function.  
When your script is first selected from the Quickbar, the full script will be loaded. After the script is loaded (and every consecutive time the script is selected from the Quickbar), the script action will fire.

In your script, create a new function in the `module` table.  
This will be your script action. Remember the function name, as you'll need it when writing the Quickbar patch (see [Script Action](#script-action)).

```lua
function module.myAction()
  player.giveItem({ name = "money", count = 25 })
end
```

### Patching

To run your code from the Quickbar, the icons configuration has to be patched.
More information about creating the patch file can be found in [Quickbar Icons Configuration](https://github.com/Silverfeelin/Starbound-Quickbar-Mini/wiki/Exposing-an-Interface#quickbar-icons-configuration).

Instead of defining a `pane`, you'll now need define a `scriptAction` to run when your option is selected in the Quickbar.

```json5
[
  {
    "op": "add",
    "path": "/normal/-",
    "value": {
      "label": "Just Code",
      "scriptAction": "SCRIPT_NAME:SCRIPT_ACTION",
      "icon": "/items/generic/other/techcard.png"
    }
  }
]
```

#### Script Name

The name of your script. Your script must be located in the `quickbar` folder to be found.  

For example, for the script `/quickbar/myScript.lua`, replace `SCRIPT_NAME` with `myScript`.  

#### Script Action

The function to execute when the option is selected from the Quickbar. Scripts are lazy loaded (loaded the first time the option is selected), but this function is executed each time the option is selected from the interface.

Your script action must be defined in the global `module` table (see [Scripting](#scripting)).

For example, to run the function `module.myAction`, replace `SCRIPT_ACTION` with `myAction`.

For the script `myScript.lua` and action `myAction`, the patch should look like this:

```json5
[
  {
    "op": "add",
    "path": "/normal/-",
    "value": {
      "label": "Just Code",
      "scriptAction": "myScript:myAction",
      "icon": "/items/generic/other/techcard.png"
    }
  }
]
```