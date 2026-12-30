---
sidebar_position: 3
---

# Startup script

We have an automatic startup script that the server will run on startup with the appropriate environment variables to ensure everything connects to stardust directly.
This can be used to configure an entire Stardust XR setup. Telescope also uses this internally to start the included clients.

The default startup script is at path `~/.config/stardust/startup` and is an executable (shell script or binary) that is run by the stardust server with the following environment variables.

- `STARDUST_INSTANCE`: Stardust socket name/path to ensure all Stardust clients connect to the server directly. Clients automatically use this to connect to the server.
- `XDG_CURRENT_DESKTOP`: set to `Stardust` or `Stardust:$(XDG_CURRENT_DESKTOP)` in case its already set. so desktop entries that only show in some desktops work properly.
## Template

```bash
#!/usr/bin/env bash

# ensure that 2D applications know to try to connect to wayland first.
export XDG_SESSION_TYPE=wayland

# set keyboard layout for eclipse, can be ignored for US keyboards
# export XKB_DEFAULT_LAYOUT=de

# make sure that all client binaries are in your $PATH, or run them with a full path

# Note that most things end with & to put them in the background so they can all be run at once.

# storing the parent compositors wayland display so we can make manifold show up there
if ! [[ -z $WAYLAND_DISPLAY ]]; then
export FLAT_WAYLAND_DISPLAY=$WAYLAND_DISPLAY
fi

# setup wayland support for 2d apps, using flatland as the default panel shell, which is spawned every time a new 2d window gets created.
export WAYLAND_DISPLAY=$(display-socket-finder wayland)
stardust-xr-wayland-service -p $(which flatland) $WAYLAND_DISPLAY &

# Use xwayland-satellite to let X applications connect to Wayland. 
export DISPLAY=$(display-socket-finder x11)
sleep 0.5 && xwayland-satellite $DISPLAY &

# For debugging purposes
# echo $DISPLAY;
# echo $WAYLAND_DISPLAY;
# echo $STARDUST_INSTANCE;

# spawn quick spawn launcher, can be used to completely init your session.
palm-launcher -s 0.1 "Hand/Left" "hexagon_launcher" "solar_sailer" &
palm-launcher -s 0.1 "Hand/Right" "hexagon_launcher" "solar_sailer" &
palm-launcher -s 0.1 "Controller/Left" "hexagon_launcher" "solar_sailer" &
palm-launcher -s 0.1 "Controller/Right" "hexagon_launcher" "solar_sailer" &

# start app launcher, we recommend spawning it from palm-launcher, but flatscreen mode can't use that
# gravity 0 0 -0.3 hexagon_launcher &

# allow minimizing most things
# black-hole &

# uncomment for a virtual pen you can draw with
# comet &

# Desktop inputs

# Take keyboard/mouse input from a window on desktop and beam it to whatever panel you are looking at.
WAYLAND_DISPLAY=$FLAT_WAYLAND_DISPLAY manifold | simular &
# Take keyboard/mouse input from raw input devices (assuming no desktop is running) and beam it to whatever panel you are looking at.
# eclipse | simular &

# Show the default atmosphere environment (run atmosphere install first).
# atmosphere show &
```
