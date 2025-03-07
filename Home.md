# Troubleshooting

## Error in browser console about "env"

```
Uncaught TypeError: The specifier “env” was a bare specifier, but was not remapped to anything. Relative module specifiers must start with “./”, “../” or “/”.
```

This is `wasm-bindgen`'s way of saying "You called a function that didn't exist" or such. We ran in to this when Roc went from camelCase to snake_case and we had renamed the functions in Roc, but forgot to rename them in Rust (e.g. `roc__initForHost_1_exposed` had to become `roc__init_for_host_1_exposed`).

It could also be caused by a crate trying to call something which isn't available in a WASM context.

You can troubleshoot this error by running `wasm2wat www/pkg/web_bg.wasm > wasm_txt` and search the file for "env" and you'll probably find something like this:

```
(import "env" "roc__initForHost_1_exposed_size" (func $roc__initForHost_1_exposed_size (type 2)))
```

If it's in a crate you'll have to dig further, but there's a tool for that. Check this link:
https://github.com/rustwasm/wasm-bindgen/discussions/3500

Additional context:
https://github.com/rustwasm/wasm-bindgen/issues/2160#issuecomment-1012671768