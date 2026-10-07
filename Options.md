# Luau Web Options
<img src="https://github.com/user-attachments/assets/03cafe78-9430-4eec-a618-85e828812e0f" align="right" width="160px">

Luau is an embeddable programming language, this fork rewrites the WASM execution API and actually implements interop allowing you to provide a custom environment for the script that is executed, as well as interop allowing JS to call functions from Lua, and Lua to call functions from JS.

## Options
> ### `LUA_IMPLICIT_ARRAYS_TO_JS_ARRAYS`
> When this setting is on, Lua tables that are only numerical keys starting from 1 will be converted to the JavaScript array equivalent.
> ```js
> InternalLuauWasmModule.options.set("LUA_IMPLICIT_ARRAYS_TO_JS_ARRAYS", true)
> // required for Uint8Array and etc
> ```

> ### `LUA_NONSTRICT_READONLY`
> When this setting is on, the return value of `set` to a readonly table will return a boolean of whether it was written or not, otherwise it will throw an exception that can be caught.
> ```js
> InternalLuauWasmModule.options.set("LUA_NONSTRICT_READONLY", false)
> // if you want `if (!set()) { fail_condition }`, or if you want to `try{ set() } catch{ fail_condition }`
> ```

> ### `LUA_INTEROP_CORE_SILENCE_WARNINGS`
> When this setting is on, any warning made by the luau-interop core will be silenced.
> ```js
> InternalLuauWasmModule.options.set("LUA_INTEROP_CORE_SILENCE_WARNINGS", true)
> ```
