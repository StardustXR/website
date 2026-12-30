---
sidebar_position: 4
---

# 2D app support

2d app support is handled by the `stardust-xr-wayland-service` and panel shells like `flatland`.

you are able to set a default panel shell that is launched whenever a new window/toplevel gets created. by default the wayland service tries to run an executable at `~/.config/stardust-wayland-service/default_panel_shell` (be that a script or a binary). this path can be overridden by launching it with `--default-panel-shell-path`/`-p` followed by the path, importantly it has to be an actual path, it does not resolve named commands.

the default panel shell is launched with the following env vars to allow for some scripting:
- `SDXR_WL_DEFAULT_PANEL_SHELL` set to `1`, indicates that it has been launched as a default panel shell
- `SDXR_WL_APP_ID` set to the appid of the toplevel if provided, [forwarded directly from wayland](https://wayland.app/protocols/xdg-shell#xdg_toplevel:request:set_app_id)
- `SDXR_WL_TITLE` set to the title of the toplevel if provided, [forwarded directly from wayland](https://wayland.app/protocols/xdg-shell#xdg_toplevel:request:set_title)
- `SDXR_PROTECTED_PANEL` (technical) provides information for the actual panel shell to grab the actual panel non-spatially 
- `STARDUST_STARTUP_TOKEN` (technical) used to spawn the panel shell at a specific location in space, only set if the process creating the toplevel also has this set, and we can read it (we can't for x11 apps, since we read from the xwayland-satellite process).
