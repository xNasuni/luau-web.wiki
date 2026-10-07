# Luau Web Tools
<img src="https://github.com/user-attachments/assets/03cafe78-9430-4eec-a618-85e828812e0f" align="right" width="160px">

Luau is an embeddable programming language, this fork rewrites the WASM execution API and actually implements interop allowing you to provide a custom environment for the script that is executed, as well as interop allowing JS to call functions from Lua, and Lua to call functions from JS.

## Fields
> ### `global` field is the runtime proxy _ENV that contains the globals defined by the Luau runtime and nothing else
> ```typescript
> state.env.global => LuauTable 
> ```

## Tools
> ### `istable` returns true if "t" is a Lua table
> ```typescript
> state.env.istable(t: any) => boolean
> // equivalent: t[InternalLuauWasmModule.LUA_VALUE].type == 'ltable'
> ```

> ### `isfunction` returns true if "t" is a Lua function
> ```typescript
> state.env.isfunction(t: any) => boolean
> // equivalent: t[InternalLuauWasmModule.LUA_VALUE].type == 'lfunction'
> ```

> ### `isreadonly` returns true if "t" is readonly
> ```typescript
> state.env.isreadonly(t: LuauTable) => boolean
> // equivalent: InternalLuauWasmModule._isreadonly(state, t[InternalLuauWasmModule.LUA_VALUE].ref)
> ```

> ### `setreadonly` sets the readonly property of "t" to "readonly"
> ```typescript
> state.env.setreadonly(t: LuauMetatabled, readonly: boolean) => void
> // equivalent: InternalLuauWasmModule._setreadonly(state, t[InternalLuauWasmModule.LUA_VALUE].ref, readonly)
> ```

> ### `getrawmetatable` gets the raw metatable of "t" bypassing `__metatable`, if it exists
> ```typescript
> state.env.getrawmetatable(t: LuauMetatabled) => LuauTable | null
> // equivalent: InternalLuauWasmModule._getrawmetatable(state, t[InternalLuauWasmModule.LUA_VALUE].ref)
> ```

> ### `setrawmetatable` sets the raw metatable of "t" to "mt" bypassing original `__metatable` protections if any, returning the new created metatable reference
> ```typescript
> state.env.setrawmetatable(t: LuauMetatabled, mt: object) => LuauTable 
> // equivalent: InternalLuauWasmModule._setrawmetatable(state, t[InternalLuauWasmModule.LUA_VALUE].ref, InternalLuauWasmModule._createLuaTable(state))
> ```

> ### `newuserdata` creates a new host userdata meant to be given a javascript metatable and given to the Luau runtime
> ```typescript
> state.env.newuserdata() => LuauUserdata
> // equivalent: InternalLuauWasmModule._newuserdata(state)
> ```