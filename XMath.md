This add-on is made to simply add a few more variables and functions in-case of need.

## XMathAddon.lerp()

```lua
<void> XMathAddon.lerp(a: number, b: number, time: number): number
```

Operates an lerping operation using 2 values and a time identifier, the time identifier must range from 0-1. Using these parameters it returns a lerped number as the result.

> [!TIP]
> **LOGIC**
>
> If the value `A` is 10, the value `B` is 20, and `time` is 0.5, the result of the lerp would be 15

## XMathAddon.nan

```lua
<void> XMathAddon.nan :: nan
```

An number represented by a word "NaN", short for "Not a Number". Caused by an operation that is invalid and cannot be operated.

## XMathAddon.steprounding()

```lua
<void> XMathAddon.steprounding(range: NumberRange, step: number, value: number, returnIndex: boolean): number
```

Operates a rounding operation by using a number range, max-min, the step incremental and the value to round.

Last parameter is optional, it decides if it should return the step index of the value.

> [!TIP]
> **ROUNDING LOGIC**
>
> If the `range` is `NumberRange.new(0,50)`, the `step` is 10, and the `value` is 47, the rounded result would be `50`.
>
> If the `range` is now `NumberRange.new(0,35)` and the `step` incremental is 2.5, and the `value` is 33, the rounded result would be `32.5`
>
> If the `range` is `NumberRange.new(30,30)` the whole function fallbacks to `30` regardless of step and value.
>
>
> **STEP INDEX LOGIC**
>
> If the `range` is `NumberRange.new(0,50)`, and step is for example `10`, value is `16`. The result value is 20, but the `indexstep` is 2. Since there are 5 steps. ***(50/10)***
>
> If the `range` is `NumberRange.new(0,100)`, and `step` is 1, and the `value` is 37.5, the result is `38` in value, and the `indexstep` will fall to `38`. ***(38/1)***


