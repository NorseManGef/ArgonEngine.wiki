Argon Engine is a multi-platform C++ source based engine. 

It currently supports Linux and Windows (with experimental support for mac).

# Build Instructions

Being source based, Argon must be built from source.
Luckily, building from source is fairly simple.

Clone the repo, and cd into it

Create a build folder:
`mkdir build`

And build with cmake:
`cmake -S . -B build && cmake --build build`

## Dependencies!

### For Linux

   A nix flake is provided for anyone who wishes to use it.

   For debian 13:
   `sudo apt install cmake pkg-config dbus libudev-dev libevdev-dev libvulkan-dev libgl-dev libx11-dev libxcursor-dev libxext-dev libxinerama-dev libxrandr-dev libxi-dev libxss-dev libxtst-dev libxcb1-dev libxkbcommon-dev wayland-protocols libwayland-dev libffi-dev libegl1-mesa-dev libgl1-mesa-dev libpipewire-0.3-dev`

   For arch: 
   `sudo pacman -S cmake pkgconf dbus systemd libevdev vulkan-headers vulkan-icd-loader mesa libx11 libxcursor libxext libxinerama libxrandr libxi libxss libxtst libxcb libxkbcommon wayland-protocols wayland libffi pipewire xcb-util xcb-util-keysyms xcb-util-wm xcb-util-cursor`

   For fedora:
   `sudo dnf install cmake pkgconf-pkg-config dbus-devel systemd-devel libevdev-devel vulkan-headers vulkan-loader-devel mesa-libGL-devel libX11-devel libXcursor-devel libXext-devel libXinerama-devel libXrandr-devel libXi-devel libXScrnSaver-devel libXtst-devel libxcb-devel libxkbcommon-devel wayland-protocols-devel wayland-devel libffi-devel mesa-libEGL-devel pipewire-devel xcb-util-devel xcb-util-keysyms-devel xcb-util-wm-devel xcb-util-cursor-devel`

Optionally, you can replace dbus with ibus (TESTING NEEDED)

### For Windows

### For Macos

   A nix flake is provided for anyone who wishes to use it. (TESTING NEEDED)

   With Homebrew:
   `brew install cmake openssl libpsl`