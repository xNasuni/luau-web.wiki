# Luau Web Limitations
<img src="https://github.com/user-attachments/assets/03cafe78-9430-4eec-a618-85e828812e0f" align="right" width="160px">

Luau is an embeddable programming language, this fork rewrites the WASM execution API and actually implements interop allowing you to provide a custom environment for the script that is executed, as well as interop allowing JS to call functions from Lua, and Lua to call functions from JS.

---

Like normal Lua, you have *around* **20,000** stack frames (Calling from Lua to Lua, i.e. recursively).<br>
Like normal Lua, you have *around* **200** cross boundary stack frames (Calling from Lua to C/JS, i.e. recursively).<br>

Lua and Luau execution is single threaded which means you can not trivially create a `wait` solution without changing the runtime significantly to support multi context execution as well as swaps, coroutines, atomic values, and more for it to work normally and safe.

It should be unlocked to these amounts out of the box, but if you are not able to do recursive functions that go deep, it might be your runtime stack size. You can try to run your code with this optional parameter to see if it helps:
```ini
node --stack-size=4096 index.js
```

You can interact with Lua `Functions` like a regular JavaScript function, and Lua `Tables` should use `.get` and `.set` as explained in [/API](https://github.com/xNasuni/luau-web/wiki/API).<br>
You can interact with other primitives like `buffers` by using the buffer methods from the Luau environment while in JavaScript as explained in the [/API](https://github.com/xNasuni/luau-web/wiki/API).