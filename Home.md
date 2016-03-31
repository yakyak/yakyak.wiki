Welcome to the YakYak wiki!

# Installation #
Please see the read me.

# Linux #
## Add to Application Menu ##
To have the program auto start add a ".desktop" file like the to your `~/.config/autostart` directory. You can make one like the following and place it in /usr/share/applications to have it show up in your "desktop environment" menus (Gnome, Unity, KDE).

/usr/share/applications/YakYak.desktop
```
#!/usr/bin/env xdg-open

[Desktop Entry]
Name=YakYak
GenericName=YakYak
Comment=Electron App from git
Path=/home/my-username/git/third-party/yakyak/
Exec=electron app
Terminal=false
Type=Application
X-GNOME-Autostart-enabled=true
Icon=/home/my-username/git/third-party/yakyak/src/icons/atom.icns
Name[en_US]=YakYak
```

## Auto Start ##
To have it auto start when you log in run 

```
cd ~/.config/autostart/
ln -s /usr/share/applications/YakYak.desktop
```