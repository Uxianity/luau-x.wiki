**XInstance** is a type of modified instance that brings larger amount of functions. 

# ◽ ADDON FUNCTIONS

> [!IMPORTANT]
> The following functions are gathered after fetching the addon and are seperate from xinstance functions

## ◽ Instance To XInstance

```lua
<void> addon.convert(instance: <Instance>): <XInstance>
```

This allows you to convert your instance  to a xinstance.

## ◽ Creating XInstances

```lua
<void> addon.new(class: <string>, parent: <Instance | XInstance>): <XInstance>
```

You can create a xinstance instantly, more preferable method if you want to  create a new instance, and convert to an xinstance instantly! All done in one read-able line.

# ◽ XINSTANCE: Their Functions

> [!IMPORTANT]
> The following functions are seperate from the addon and can only be used after `converting` to an xinstance or `creating` the xinstance.

We will be calling the shortcut caller as: `xinstance`

## ◽ Indexions

Indexions state an indexing method, where you're attempting to get index key for a value in table.

### ◽ Properties

```lua
<void> xinstance.Properties: <table>
```

Returns a table containing the instance's properties




