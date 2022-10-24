# Download ckan.exe

Download the lastest version of `ckan.exe` and place it inside `/home/deck/.local/share/steam/steamapps/Kerbal Space Program`

# Instal Distrobox

You need to download an emulator because the package 'mono' is not working correctly on SteamOS.

To download distrobox to emulate archlinux:

`curl -s https://raw.githubusercontent.com/89luca89/distrobox/main/install | sh -s -- --prefix ~/.local`
`curl -s https://raw.githubusercontent.com/89luca89/distrobox/main/extras/install-podman | sh -s -- --prefix ~/.local`

To create an archlinux session:

`distrobox create -i archlinux`

# Create bash script

In order to run CKAN, you need to setup an environment creating the following script at `/home/deck/.local/share/steam/steamapps/Kerbal Space Program/ckan.sh`

`#!/usr/bin/env sh`
`export PATH=/home/deck/.local/bin:$PATH`
`export PATH=/home/deck/.local/podman/bin:$PATH`
`xhost +si:localuser:$USER`
`# rm -rf "/home/deck/.local/share/steam/steamapps/Kerbal Space Program/CKAN/registry.locked"  # Uncomment to run from gaming mod (Carreful to not run it twice!)`
`cd "/home/deck/.local/share/steam/steamapps/Kerbal Space Program"`
`distrobox enter archlinux -- mono ckan.exe`

# Add it to steam librairy

Right click on ckan.sh and select `Add to Steam`.
Then go in property of CKAN and check that target is `"/home/deck/.local/share/steam/steamapps/Kerbal Space Program/ckan.sh"`.

# Conclusion

There are some graphical issues from gaming mode so run CKAN from desktop mod insteed.