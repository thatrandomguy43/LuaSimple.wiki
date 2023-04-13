# Overview

## LuaInstance class
The wrapper consists primarily of a class known as LuaInstance, that contains an instance of the Lua interpreter and can be used to execute Lua code. Each instance is independent of every other instance, and has its own global environment. This class is made available by including the LuaInstance.hpp file, but the class methods are defined in LuaInstance.cpp. A list of methods is below:

* dwa
dwa

## Lua type classes
Another header file is also included called LuaTypeClasses.hpp. This defines a few simple classes that represent Lua data types that lack an obvious counterpart in C++. It also includes a typedef for the std::variant used to represent a Lua value of unspecified type, which various functions in the wrapper both take as argument and return.