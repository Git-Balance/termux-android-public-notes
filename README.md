# Termux Notes

## Making a GUI

Termux does not support GUIs by default

### Setup

Add x11 repo to Termux
```
pkg install x11-repo
```

Required packages
- tigervnc
- A desktop environment or window manager like i3

Android apps to download
- A VNC client for Android like RVNC Viewer

### Running a GUI

To gain access to a GUI on Termux, you need to start a desktop environment, then create a server so a client (in this case, an Android app) can view a virtual screen

Commands that are run on startup (like i3) are placed in `/data/data/com.termux/files/home/.vnc/xstartup`

This is my current `xstartup`
```bash
#!/data/data/com.termux/files/usr/bin/sh
## This file is executed during VNC server
## startup.

# Launch terminal emulator Aterm.
# Requires package 'aterm'.
#aterm -geometry 80x24+10+10 -ls &
#kitty &

# Launch Tab Window Manager.
# Requires package 'xorg-twm'.
#twm &

i3 & # Set up window manager

xrandr -s 1280x800 & # Set screen resolution optimized for my Kindle Fire

feh --bg-center ~/Pictures/Wallpapers/plasma-wallpaper.jpg # Set wallpaper
```

On Termux, TigerVNC gives you the command `vncserver`, which can start a NVC server

`nohup` stops applications from closing unexpectedly, and should be installed by default

I start up a local vncserver with this command:
```
nohup vncserver -localhost
```

### Connecting to the GUI on Android

View the file `~/.vnc/localhost:1.log` and search for a line like this:
```
vncext:      Listening for VNC connections on local interface(s), port 5901
```

This means that an application can connect to the VNC server on port 5901

On a client, you can use the ip `127.0.0.1:{port number}` to connect to the client


