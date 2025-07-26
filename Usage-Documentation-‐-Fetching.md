Luau-x contains a large set of built-in libraries, which help developers keep their code clean and precisely structured. 

I've divided categories into "add-ons" which are available within LuauX.

The following addons are present within the latest update:

# 1. Math
> [!TIP] 
> The ***Math*** add-on has a few formula functions and precise calculations to help you easily calculate operations that take plenty of columns and lines natively.

<details>
<summary> View Math Add-on Functions</summary>

The following functions and constants are present within the math add-on:

# Math.pythagorean()
```lua
<void> Math.pythagorean(a1: number, b1: number): number
```


This function is relative to the pythagorean theorem, primarily for calculating the hypothenuse of a triangle.

The function accepts 2 parameters, the first one being the side "A" and the other being the side "B".

In math, the result is the side "C", where the "C" is the hypothenuse.

# Math.nan

This is a constant variable, it equals to a inexpressible number which we like to call "NaN" which stands for "Not a Number"

# Math.lerp()

```lua
<void> Math.lerp(a: number, b: number, t: number): number
```

Operates an lerp interpolation from provided parameters.

"A" and "B" represent values that will be interpolated. "T" Represents a number range from 0-1 as to how far to interpolate the values between each.

***

</details>

# 2. XTable
> [!TIP]
> This add-on offers creating new tables in a format that i like to call as ***"XTable"*** where the table contains functions and iterateable properties, and much more.

<details>
<summary>View XTable Add-on functions</summary>

The following functions are present within the xtable add-on:

# 1. XTableAddon.new()

```lua
<void> XTableAddon.new(contents: ...any): XTable
```

Creates a new XTable and accepts infinite amount of parameters, these parameters will be packed in the new XTable which can be accessed easily.

***

Thats basically it from the XTableAddon....

</details>

<details>
<summary>View XTable functions</summary>

# 1. XTable.copy()

```lua
<void> XTable.copy(): XTable
```

Simply copies the xtable, useful for reserves.

# 2. XTable.insert()

```lua
<void> XTable.insert(content: any, index: number) <void>
```

Inserts content to the XTable using 2 parameters, first for the content and 2nd for the index at where the content will be placed and merged.

If 2nd parameter was not provided, it will default to the length of the xtable.

# 3. XTable.remove()

```lua
<void> XTable.remove(content: any, startIndex: number) <void>
```

Removes content from the XTable using 2 parameters, first for the content to find and remove, and second is for at what index we will start searching for the content to remove.

# 4. XTable:getcontentindex()

```lua
<void> XTable:getcontentindex(content: any): number
</details>
```

Searches for the provided content and returns the index of it within the table, returns nil if the content does not exist.

# 5. XTable:


