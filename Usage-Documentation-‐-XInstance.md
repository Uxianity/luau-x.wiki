**XInstance** is a type of modified instance that brings larger set of functions. 

# Addon Functions

> [!NOTE]
> The following functions are provided after fetching the addon and are seperate from xinstance functions.

## Convert Instance To XInstance

```lua
<void> addon.convert(instance: <Instance>): <XInstance>
```

This allows you to convert your instance to a xinstance.

## Create a new XInstance

```lua
<void> addon.new(class: <string>, parent: <Instance | XInstance>): <XInstance>
```

You can create a xinstance instantly, more preferable method if you want to  create a new instance, and convert to an xinstance instantly! All done in one read-able line.

# XINSTANCE: Their Functions

> [!NOTE]
> The following functions are seperate from the addon and can only be used after `converting` to an xinstance or `creating` the xinstance.
> We will be calling the `XInstance` object as `xinstance`.


## Indexions

Indexions state an indexing method, where you're attempting to get index key for a value in table.

### Properties

```lua
<void> xinstance.Properties: <table>
```

Returns a table containing the instance's properties




