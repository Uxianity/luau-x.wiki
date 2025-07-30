The XTable is a modified table environment that allows functions and indexing all together.

# XTableAddon Functions

## XTableAddon.new()

```lua
<void> XTableAddon.new(...: any?): XTable
```

Creates a new XTable environment format, allows for content to be put inside by infinite amount of parameters. They will all be transported to the table in an index pairs order.


# XTable Functions & Indexes

## XTable:findkey()

```lua
<void> XTable:findkey(key: any): number
```

Attempts to find a key that holds a content altogether, in pairs order, provided key if found and matches, it will return the index position of the key that was found.

## XTable:getcontentindex()

```lua
<void> XTable:getcontentindex(content: any): number
```

Attempts to find the provided content within the xtable, it returns the index position of the content in the xtable.

## XTable:merge()

```lua
<void> XTable:merge(...: {any}): XTable
```

Creates a new merged XTable, based off, and merged with provided tables/xtables.

## XTable:clearcontent()

```lua
<void> XTable:clearcontent(...: any) <void>
```

Removes provided contents from the xtable, starting from 1st index. All the way to the amount of content inside the xtable.

## XTable:clearkeys()

```lua
<void> XTable:clearkeys(...: any) <void>
```

Clears all keys with the matching names, they will be converted to the index pairs iteration cause of no keys.

## XTable:clear()

```lua
<void> XTable:clear() <void>
```

Empties the whole xtable.



