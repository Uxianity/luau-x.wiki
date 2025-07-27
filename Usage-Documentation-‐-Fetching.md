Luau-x module contains add-ons, which can be fetched, to fetch it you're required to require the module first.

> [!IMPORTANT]
> Install the latest version of the module and insert it in your baseplate. Right after that look within the packed folder model named `LuauXPackage` and find the module `LuauX` within it, thats what you need to `require()` within a `Script`, `LocalScript` or a `ModuleScript`.

To require simply gather the location hierarchy of the module.

We will call the luauX pack as
```lua
local LuauX = require(module.path)
```

> [!NOTE]
> `module.path` does not exist and is not valid in this example. Keep in mind to replace that with the actual location of the `LuauX` module.

# Add-ons

These add-ons come in handy as divided module packs that do their according jobs and intentions.

## Add-ons List
1. 

> [!TIP]
> To use them, after requiring the prior LuauX module, you need to get the addons, and specify the one you want to fetch. `LuauX.addons` and to fetch, as an example `LuauX.addons:XMath()`.








