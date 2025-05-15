Luau-x contains a large set of built-in libraries, which help developers keep their code clean and precisely structured. 

# Fetching Addons
```lua
<void> luauX.fetch(name: <string>): <table>
```

Fetches the pre-defined addon module and returns it for usage.

There are a few addons, such as: **Data, Players, Math, XInstance, Table, Game** and they clearly state their purpose.





## Using/Fetching XInstance Addon
```lua
local Instance = luauX.fetch("XInstance"): <table>
```

**XInstances** are modified instance class objects that exist within the runtime. They're special objects which can show or behave accordingly by modifying their properties.

The XInstance addon serves for the purpose of instance creation and instance manipulation.

XInstances have wide amount of functions, refer to the [xinstance documentation](https://github.com/Uxianity/luau-x/wiki/Usage-Documentation-%E2%80%90-XInstance) for more information about xinstances.