---
sidebar_position: 3
---

# Making Clients

A Stardust client is at its core an executable that connects to a stardust server instance and sends and receives messages according to the Stardust protocols.

## Rust

Stardust uses Rust due to its speed and reliability at build and runtime, so you will need to install cargo (preferably through [rustup](https://rustup.rs/)). If you're unsure how to use Rust then a great guide is at https://doc.rust-lang.org/book/.

### stardust-xr-protocol

`stardust-xr-protocol` is the crate containing the core protocol between clients and servers, including the connection code and some nice helper functions. As a client developer you most likely won't need it, but it's good to know about it.

### Fusion

`stardust-xr-fusion` is the slightly higher level library you'll probably be including in your client. It features some helper functions to make working with all the objects more intuitive. you should probably either use asteroids or this with molecules.

### Molecules

`stardust-xr-molecules` is a high level widget library built on Fusion similar to [MRTK](https://github.com/microsoft/MixedRealityToolkit-Unity) to get your clients up and running faster. Documentation will be available at https://docs.rs/crate/stardust-xr-molecules/latest.

### Asteroids

`stardust-xr-asteroids` is a declarative UI library kinda similar to [Iced](https://iced.rs/) (efficient functional design) and [SwiftUI](https://developer.apple.com/swiftui/) (direct state manipulation/saving/restoring).

This is probably what you should use to make most normal "app-like" clients because complexity is easy to manage in your state struct.

### Getting Started

To get started, create a new Rust project using
```bash
cargo new
```
and include the crates you want to use in your `Cargo.toml`. Documentation will be available at [docs.rs](https://docs.rs), just search for the crates you're using.

