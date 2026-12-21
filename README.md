
# voidlinux-minimalrice

a minimal Voidlinux WM rice with Foot river-classic and yambar and Fastfetch
the 3 flatpak run lines in the river init file are optional so you can change it to other apps or the native version

this is based on my dotfiles repo (https://github.com/lukkekz/dotfiles)

<img width="470" height="320" alt="image" src="https://github.com/user-attachments/assets/eda1864a-7eb3-4bc1-8246-ab4ede8a70b8" />

There is no install script just copy the folders into '~/.config' and chmod +x the river 'init'

Packages: river foot fuzzel yambar mako swaybg wlr-randr fastfetch pipewire wireplumber flatpak xfe firefox opendoas dbus elogind

Turn on the dbus and elogind services

you don't want you audio dead right so run this

doas mkdir -p /etc/pipewire/pipewire.conf.d
doas ln -s /usr/share/examples/wireplumber/10-wireplumber.conf /etc/pipewire/pipewire.conf.d/
doas ln -s /usr/share/examples/pipewire/20-pipewire-pulse.conf /etc/pipewire/pipewire.conf.d/

FUCK a dm run it raw with "dbus-run-session river"

change the bullshit to what your screen is for example HDMI-1 1920x1080