The LuaSimple class uses the named metatables of the Lua auxilliary library to add metatables to objects from C++. 

In the lua_Table and lua_Userdata classes, metatables are just stored as the metatable name that was registered in C++. This means that metatables added directy by Lua with setmetatable() cannot be read, as they are not stored by a name in the Lua registry.

## SetMetatable
### `void LuaInstance::SetMetatable(std::shared_ptr<lua_Table> table_to_set, const std::string& name)`
Sets the metatable called name to the value of table_to_set. The metatable_name field of lua_Tables and lua_Userdatas can now be set to name, and its metatable will become table_to_set when passed to Lua.

## GetMetatable
### `shared_ptr<lua_Table> LuaInstance::GetMetatable(const std::string& name)`
Gets the metatable with the specified name. When recieving an object from Lua, this can be used to retrieve its metatable by passing in its metatable_name field.