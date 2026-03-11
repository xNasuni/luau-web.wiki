# Luau Web
<img src="https://github.com/user-attachments/assets/03cafe78-9430-4eec-a618-85e828812e0f" align="right" width="160px">

Luau is an embeddable programming language, this fork rewrites the WASM execution API and actually implements interop allowing you to provide a custom environment for the script that is executed, as well as interop allowing JS to call functions from Lua, and Lua to call functions from JS.

>[!CAUTION]
> The base Luau VM is safe and the security is on your hands. The values and functions you expose to the runtime aren't going to be automatically safe. It is your job to ensure that your code will run safe alongside the running luau script you create.
> 
> Follow the basic security principles laid out in the security page for tips.

### Pages
[Luau Web API](API)<br>
[Luau Web Limitations](Limitations)<br>
[Luau Web Options](Options)<br>
[Luau Web Tools](Tools)<br>
[Luau Web Multithreading](Multithreading)<br>
[Runtime Security](Security)<br>
[Frequently Asked Questions](FAQ)

If you need help, please feel free to open a discussion in the [Discussions](https://github.com/xNasuni/luau-web/discussions) and ask for help or DM me on Discord or join my Discord server to make a ticket.<br>
If you have issues with Luau Web, please open an issue in [Issues](https://github.com/xNasuni/luau-web/issues) and explain what's wrong.