# Luau Web Multihreading
<img src="https://github.com/user-attachments/assets/03cafe78-9430-4eec-a618-85e828812e0f" align="right" width="160px">

Luau is an embeddable programming language, this fork rewrites the WASM execution API and actually implements interop allowing you to provide a custom environment for the script that is executed, as well as interop allowing JS to call functions from Lua, and Lua to call functions from JS.

---

> [!NOTE]
> As of Luau Web v1.4, the runtime supports a subset of multithreading to run multiple states concurrently parallel.

> [!CAUTION]
> This does not mean you should run multiple Luau functions from the same state at once, even if it looks like it works. It is not supported and may blow up in your face later on, but you are free to experiment.

> [!WARNING]
> Multithreading requires `JSPI`, so you need to use a runtime that supports it; i.e. Node.JS 24.21+, Bun, or a recent browser. In unsupported environments like Node.JS 24.18, Safari, etc, execution is automatically serialized with a warning. Serialized means that two tasks that each wait 1 second will still take 2 seconds total instead of 1 because they can't run concurrently

Also remember that every time Luau calls a asynchronous JS function, it will automatically await it.

Taking this into account and awaiting every Luau call, this is safe to use:
```ts
state.env.set('wait', async function(s: number) {
  return new Promise(r => setTimeout(r, s * 1000))
}, true)
```