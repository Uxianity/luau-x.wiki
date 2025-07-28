This add-on is made to simply add a few more variables and functions in-case of need.

# XMath Add-on Functions

## XMathAddon.lerp()

```lua
<void> XMathAddon.lerp(a1: number, b2: number, time: number): number
```

Operates an lerping operation using 2 values and a time identifier, the time identifier must range from 0-1. Using these parameters it returns a lerped number as the result.

## XMathAddon.nan

```lua
<void> XMathAddon.nan :: nan
```

An number represented by a word "NaN", short for "Not a Number". Caused by an operation that is invalid and cannot be operated.

## XMathAddon.steprounding()

```lua
<void> XMathAddon.steprounding(range: NumberRange, step: number, value: number): number
```

Operates a rounding operation by using a number range, max-min, the step incremental and the value to round.

