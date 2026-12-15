# leptos-tutorial

Code from working through the [Leptos book](https://book.leptos.dev/). Leptos is a Rust web framework. This project uses client-side rendering (CSR), so it compiles to WebAssembly and runs in the browser.

## What it covers

`src/main.rs` is one page that demonstrates, in order:

- Signals and derived signals
- Components with props (`ProgressBar`, with a default `max`)
- Reactive classes (`class:red`)
- Iteration over lists
- Controlled inputs, with and without `bind`
- Uncontrolled inputs
- Control flow in views
- Stores (`reactive_stores`)

## Requirements

- Rust with the `wasm32-unknown-unknown` target
- [Trunk](https://trunkrs.dev/)

```sh
rustup target add wasm32-unknown-unknown
cargo install trunk
```

## Run

```sh
trunk serve --open
```

Trunk builds the project and serves it at http://127.0.0.1:8080 with live reload.
