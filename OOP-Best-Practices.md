# Naive approach:


```lua
function new_relay()
  local new_instance = {}
  new_instance.foo = 1
  
  function new_instance.do_stuff( px, py )
    -- code functionality that can be shared between all relay instances
  end

  return new_instance

end

r1 = new_relay()
r2 = new_relay()
```

Using this approach a unique function variable is created for do_stuff()

The code inside do_stuff() does not need to be unique to each relay instance as the functionality can be shared.

The LuaJIT engine will find it harder to optimise. The do_stuff() functions will likely never be seen as "hot".

This approach is bad for making efficient use of system cache memory.




# Recommended approach:
```lua

-- create a table for relay class
local Relay = {}

-- define properties
Relay.coil = false -- initial state of coil
Relay.contacts = false -- initial state of contacts

-- define methods

-- method to update contacts based on coil
function Relay:update_contacts()
  if self.coil then -- if coil is on
    self.contacts = true -- close contacts
  else -- if coil is off
    self.contacts = false -- open contacts
  end
end

-- method to toggle coil state
function Relay:toggle_coil()
  if self.coil then -- if coil is on
    self.coil = false -- turn it off
  else -- if coil is off
    self.coil = true -- turn it on
  end
end

-- create a metatable for relay class
local Relay_mt = {}

-- define __call metamethod to create new instances of relay class
function Relay_mt.__call( table, p1, p2 )
  local obj = {} -- create an empty table for new object instance 
  setmetatable(obj, {__index = Relay}) -- set its metatable to have Relay as its index table (for inheritance)

  print( string.format( "Relay constructor: self:%s table:%s p1:%s p2:%s",
                tostring( self ),
                tostring( table ),
                tostring( p1 ),
                tostring( p2 )
                )
        )


  obj.property_1 = p1
  obj.property_2 = p2

  return obj -- return new object instance 
end

-- set metatable for relay class 
setmetatable(Relay, Relay_mt)

-- test code: create two instances of relay class and toggle them every second 

local r1 = Relay( "a1", "a2" ) -- create first instance using __call metamethod 
local r2 = Relay( "b1", "b2" ) -- create second instance using __call metamethod 

function OnUpdate()
--while true do -- loop forever 
  r1:toggle_coil() -- toggle first instance's coil state using method syntax 
  r1:update_contacts() -- update first instance's contact state based on coil state using method syntax 
  print("r1 Coil: "..tostring(r1.coil)) -- print first instance's current coil state (true or false)
  print("r1 Contacts: "..tostring(r1.contacts)) -- print first instance's current contact state (true or false)
  
  r2:toggle_coil() -- toggle second instance's coil state using method syntax 
  r2:update_contacts() -- update second instance's contact state based on coil state using method syntax 
  print("r2 Coil: "..tostring(r2.coil)) -- print second instance's current coil state (true or false)
  print("r2 Contacts: "..tostring(r2.contacts)) -- print second instance's current contact state (true or false)
  
  --os.execute("sleep "..1) -- wait for one second before next iteration (this may vary depending on your system)
end

```

The update_contacts() and toggle_coil() functions are shared between all relay instances.

The LuaJIT engine has a chance to see this functions go "hot" as they will be called more often.

They take up less overhead in memory and cache lookups.

# __call Meta-method details
https://www.oreilly.com/library/view/lua-quick-start/9781789343229/532509e7-fdde-4fb7-82a9-5916fbbc1c8d.xhtml