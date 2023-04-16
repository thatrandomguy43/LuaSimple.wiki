The LuaInstance class has 2 methods for global variables. "Global variable" in this context means a variable that is accessible anywhere within the contained Lua instance from either Lua or C++, and does not imply that their contents are shared between instances.

## SetGlobal
### `void LuaInstance::SetGlobal(lua_Value value, const string& name)`
Sets the global variable name to value. The global does not need to have been previously created to be assigned to.

## GetGlobal
### `lua_Value LuaInstance::GetGlobal(const string& name)`
Returns the value of the global name. If the global does not exist, returns nil (represented as nullptr).