# Luau Web Security
<img src="https://github.com/user-attachments/assets/03cafe78-9430-4eec-a618-85e828812e0f" align="right" width="160px">

Luau is an embeddable programming language, this fork rewrites the WASM execution API and actually implements interop allowing you to provide a custom environment for the script that is executed, as well as interop allowing JS to call functions from Lua, and Lua to call functions from JS.

---

Out of the box, the runtime is already based on Luau with minimal changes, it's extremely secure and you have that guarantee. I spent a lot of time thinking and looking over the code of the fork to make this project possible and it has been meticulously dissected and tested to be stable and secure.

>[!CAUTION]
> The base Luau VM is safe and the security is on your hands. The values and functions you expose to the runtime aren't going to be automatically safe. It is your job to ensure that your code will run safe alongside the running luau script you create.
> 
> Follow the basic security principles laid out below for a stable experience.

## Security Checklist
- [x] Untrusted user input should never go directly into an `eval` or `loadstring` operation.
- [x] Untrusted user input should always be sanitized before being used in risk sensitive operations.
- [x] Untrusted user input should be type checked to minimize the risk of type confusion.
- [x] Limit the functions and objects you expose from JS to the Luau runtime, don't expose unnecessary methods that create attack vectors and entry points for malicious code. **This includes objects like `process` or methods like `require`.**
- [x] Keep Luau Web up to date to benefit from security fixes if something in the Base API is found to be vulnerable.