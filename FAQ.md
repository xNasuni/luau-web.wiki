# Luau Web FAQ
<img src="https://github.com/user-attachments/assets/03cafe78-9430-4eec-a618-85e828812e0f" align="right" width="160px">

Luau is an embeddable programming language, this fork rewrites the WASM execution API and actually implements interop allowing you to provide a custom environment for the script that is executed, as well as interop allowing JS to call functions from Lua, and Lua to call functions from JS.

---

 A: 🟩 **Q: Can I run this in a website?** Yes.<br>
 A: 🟩 **Q: Can I run this in NodeJS?** Yes.<br>
 A: 🟩 **Q: Can I run this in TypeScript?** Yes.<br>
 A: 🟩 **Q: How does performance compare to native Luau?** WASM statistically is around 10% slower due to overhead compared to running the same benchmark on native Luau. WASM is still getting 40M+ operations a second on an average laptop, so it isn't that bad.<br>
 A: 🟩 **Q: Can I catch Lua errors in JS?** Yes. You can use try catch statements. <br>
 A: 🟩 **Q: Can I catch JS errors in Lua?** Yes. You can use `pcall` and `xpcall`. You can throw a `JSFatalError` from JS, which forcibly can not be handled by the Luau runtime. <br>
 A: 🟩 **Q: Is it safe to run untrusted Lua/Luau code in here?** Yes. Be careful and at least follow the basic security principles outlined in the [security](Security) page to be safe.<br>
 A: 🟩 **Q: How do I load a string as a script?** Read the [API page](API) and follow the instructions.<br>
 A: 🟩 **Q: Can Luau call my other npm packages?** Yes. You should make a wrapper and make sure it's secure.<br>
 A: 🟨 **Q: Can I implement my own wait function?** Yes. Refer to the [Multithreading](Multithreading) page for more information.<br>
 A: 🟥 **Q: Can I run multiple threads?** Not safely. Refer to the [Multithreading](Multithreading) page for more information.<br>