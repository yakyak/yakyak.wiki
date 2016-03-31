Welcome to the YakYak wiki!

# Installation #
Please see the read me.

# Linux #
## Auto Start ##
To have the program auto start add something like the following to your `~/.config/autostart` directory in a .desktop file.

```
#!/usr/bin/env xdg-open
[Desktop Entry]
Name=YakYak Electron
GenericName=YakYak
Comment=YakYak Electron App from git
Path=/home/my-username/git/third-party/yakyak/
Exec=electron app
Terminal=false
Type=Application
X-GNOME-Autostart-enabled=true
```