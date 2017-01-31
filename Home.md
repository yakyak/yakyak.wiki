# Welcome to the YakYak wiki! #

## Table of Contents ##

[Installation](#installation)
  * [Mac OS X](#mac-os-x)
  * [Windows](#windows)
  * [Linux](#linux)

[Colored Emoji](#colored-emoji)
  * [Mac OS X](#mac-os-x--)
  * [Windows](#windows-checkered-flag)
  * [Linux](#linux-penguin)

[Developers](#developers)
  * [Contributing](Contributing)
  * [Debugging](#debugging-bug)
    * [UI / Frontend](#ui--frontend)
    * [Server Side](#server-side)

## Installation ##
Please see the [read me](https://github.com/yakyak/yakyak/blob/master/README.md).

## Mac OS X ##

Install with [Homebrew](http://brew.sh/):

```
brew tap caskroom/cask
brew cask install yakyak
```

## Windows ##

Unpack the latest release downloaded from the [release page](https://github.com/yakyak/yakyak/release) and run `YakYak.exe`

## Linux ##

Unpack the latest release downloaded from the [release page](https://github.com/yakyak/yakyak/release) and run `yakyak`

### Add to Application Menu ###

To have the program auto start add a ".desktop" file like the to your `~/.config/autostart` directory. You can make one like the following and place it in /usr/share/applications to have it show up in your "desktop environment" menus (Gnome, Unity, KDE).

/usr/share/applications/YakYak.desktop
```
#!/usr/bin/env xdg-open

[Desktop Entry]
Name=YakYak

Add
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

### Auto Start ###
To have it auto start when you log in run 

```
cd ~/.config/autostart/
ln -s /usr/share/applications/YakYak.desktop
```
## Colored Emoji 👒 🎩 🙉 💟 🥇👍 ##

### Mac OS X 🍎 ### 

Install [NotoColorEmoji](https://www.google.com/get/noto/help/install/) to support color emojis

### Windows :checkered_flag: ###

Colored emoji are only supported in Windows 8.1 and above, try installing [NotoColorEmoji](https://www.google.com/get/noto/help/install/)

### Linux :penguin: ###

It should have out of the box support, if there is any problem install `NotoColorEmoji` using guidelines in [googlei18n/noto-emoji#36](https://github.com/googlei18n/noto-emoji/issues/36)

Specific distribution instructions can be found below.

#### Archlinux ####

Install and get more emoji
```
yaourt -S yakyak-git emojione-color-font
```

## Developers ##

### Contributing ###

See the [Contributing](Contributing) page for more information.

### Debugging :bug: ###

#### UI / Frontend ####

- Open the main window
- Click on YakYak menu item
- Click on Inspector

Debug as a web page in chrome by: introducing breakpoints in the code, ``console.log`` and ``alert("some relevant message")``

#### Server Side ####

- Start by running YakYak via command line (see below)
- Add verbose messages and log it to the console with ``console.log``

**Windows** press Windows+R and then type cmd then press enter. Then navigate using the cd command (ex. ``cd C:/Users/yourname/Downloads/YakYak``), and start yakyak with ``yakyak.exe``.

**Linux** open the terminal, depending on your operating system, usually ctr+alt+t and then using the cd command (ex. ``cd /home/yourname/Downloads/YakYak``), and start YakYak with the ``./yakyak`` command.

If you are running a developer version, run ``npm run electron app``