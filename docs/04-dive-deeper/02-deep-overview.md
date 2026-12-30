---
sidebar_position: 2
---

# Technical Overview

## Server

The server is what renders all the meshes of each client, takes in input from input methods, and spits out input to input handlers according to the SUIS (Spatial Universal Interaction System). It is the glue of Stardust, allowing any number of clients and apps to work in harmony while allowing the user full control in an intuitive way.

As new technologies come out, keeping the same server and trying to progressively upgrade it may lead to bloat and issues, so the protocols are designed to make creating new servers possible without too much hassle or to make servers modular. The design is highly inspired by game engines and display servers.

### Reference Server

Stardust has a reference server, but unlike other display servers this reference server is just as functional as any other Stardust server would be, because all the functionality is implemented in the clients. The server is just the glue.

The reference server uses Bevy as it is entirely written in rust for stability.

## IPC

The Stardust XR IPC uses a fancy custom Unix socket pair based P2P Capability based ipc system.

## Protocols

The Stardust XR protocols are Node based, The Node owner receives all messages and hands Refs to other clients, which are used to send messages to their Nodes. This allows easier implementation of the protocol while still remaining fast and reliable.

(TODO: Document the IPC system and protocols better, and how they all fit together)

## Clients

The clients tell the server what models to draw, where they would like to accept input in, etc. Stardust clients are much more suited to widgets or user interfaces for 2D apps.
