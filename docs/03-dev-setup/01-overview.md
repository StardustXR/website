---
sidebar_position: 1
---
# Overview

This guide will teach you how to set up a complete Stardust XR setup from scratch. This guide will assume that you already have a working OpenXR setup.

## Projects & Components

### Server

The [Stardust XR reference server](https://github.com/StardustXR/server) is the root space that all clients connect to and show up in. It must be run before any clients, but can autostart clients itself for full setups.

### Clients

- [**armillary**](https://github.com/StardustXR/Armillary): A 3D model viewer for Stardust XR; rotate, move, and display models in your XR space 
- [**atmosphere**](https://github.com/StardustXR/atmosphere): A 3D environment viewer
- [**black-hole**](https://github.com/StardustXR/black-hole): Universal minimization of objects
- [**comet**](https://github.com/StardustXR/comet): Annotate in 3D wherever you want amongst your other apps!
- [**flatland**](https://github.com/StardustXR/flatland): Lets your 2D apps take form as Panels in 3D space
- [**gravity**](https://github.com/StardustXR/gravity): Launch programs with a certain offset in 3D space
- [**non-spatial-input**](https://github.com/StardustXR/non-spatial-input): Provides utilities to plug raw keyboard and mouse input from various sources into Stardust XR
- [**protostar**](https://github.com/StardustXR/protostar): App launcher library and examples including `hexagon_launcher`
- [**palm-launcher**](https://github.com/StardustXR/palm-launcher): Hand/controller attached launcher and derezzer, portable rezzing/derezzing on the go :3

### Services
- [**wayland-service**](https://github.com/StardustXR/wayland-service): Stardust's wayland implementation, for 2d apps.

### Rust crates

- [**core lib**](https://github.com/StardustXR/core): Rust crates and schemas for connecting stardust server and client
- [**molecules**](https://github.com/StardustXR/molecules): Higher level interaction toolkit crate for Stardust
- [**asteroids**](https://github.com/StardustXR/asteroids): Declarative framework in Rust
- [**protostar**](https://github.com/StardustXR/protostar): App launcher library and examples

### Other

- [**bootstrap**](https://github.com/StardustXR/bootstrap): Builders for stardust setups, including telescope (the bundled overlay)
- [**website**](https://github.com/StardustXR/website): The location where documentation is done and the website is generated from (you are here)

### Currently unmaintained

- [**magnetar**](https://github.com/StardustXR/magnetar): Example workspaces client
