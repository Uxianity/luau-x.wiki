Luau-x contains a large set of built-in libraries, which help developers keep their code clean and precisely structured. 

# Fetching Addons
```lua
<void> luauX.fetch(name: <string>): <table>
```

Fetches the pre-defined addon module and returns it for usage.

There are a few addons, such as: **Data, Players, Math, Instance, Table, Game** and they clearly state their purpose.





## Using/Fetching Instance Addon
```lua
local Instance = luauX.fetch("Instance"): <table>
```

**Instances** are class objects that exist within the runtime. They're special objects which can show or behave accordingly by modifying their properties.

The instance addon serves for the purpose of instance creation and instance manipulation.

### Instance.create()

```lua
<void> Instance.create(class: <string>): <userdata>
```

Creates and returns a new class object in the form of a ***"xinstance"***.

Instances have wide amount of functions, refer to the [xinstance documentation]()