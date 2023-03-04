# What?
In the near future event.register(...) will change how it behaves.

At the moment this code will work fine:
```lua
event.register("OnUpdate", "MyFunction")

function MyFunction()
 --do stuff
end
```

In the near future this will raise an error.

Lua is a "define in load order" language.

When event.register(...) is called above the "MyFunction" code has not been parsed.

event.register(...) will look for MyFunction and find that its value is nil.

Your code will need to be changed to the following:
```lua
function MyFunction()
  --do stuff
end

event.register( "OnUpdate", MyFunction )
```

The call to event.register(...) is made __after__ MyFunction has been loaded and parsed.

Its value will not be nil.

It is also passed directly as a variable instead of a string that names the variable.

It should be possible to still accept a string name for the var which will make code updates slightly easier.

(cut and paste to move the event.register(...) call with no tweaking of the 2nd param quote chars)

# Why?
The event pump code inside Gizmo is hot-path code and at the moment it's dealing with too many strings.
1. Each time we need to run an event a string instance is needed. 
2. We then ask Lua to find the function that belongs to the name contained in the string.
3. Now that we finally have a handle to the function we can run the code defined by the Lua function.

Updating this will let Gizmo call functions directly instead of searching for them by their string-name each time we need them.

1. A handle to the Lua function will be stored at the single call of event.register()
2. When we need to run the Lua function to handle our event we already have a handle to the function.

The new approach is more memory, cache and instruction efficient.