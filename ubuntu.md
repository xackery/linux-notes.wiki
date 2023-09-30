```
Ubuntu server (Minimized)
Search for third party programs
entire disk, LVM
Install OpenSSH
Don't install any packages listed
reboot
$ ip address
$ sudo apt update && sudo apt upgrade
$ sudo apt install nano
```

--- DHCP when nothing else --
```
ip l - list ip devices and their connections
sudo dhclient <dev> - set device to dhcp
ip a - get address list
```

--- Remove Telemetry ---

Add to /etc/hosts via `sudo nano /etc/hosts`
```
127.0.0.1 www.metrics.ubuntu.com
127.0.0.1 metrics.ubuntu.com
127.0.0.1 www.popcon.ubuntu.com
127.0.0.1 popcon.ubuntu.com
```
```sh
sudo apt purge -y ubuntu-report popularity-contest apport whoopsie apport-symptoms
sudo apt-mark hold ubuntu-report popularity-contest apport whoopsie apport-symptoms
```
--- Add zsh ---
```
sudo apt install zsh git fonts-powerline
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
- Y change shell
git clone --depth=1 https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}/themes/powerlevel10k
nano ~/.zshrc
- ZSH_THEME="powerlevel10k/powerlevel10k"
zsh
- choose your options
```

--- Add awesome WM ---
```
sudo apt install awesome xorg awesome-extra
mkdir -p ~/.config/awesome/
cp /etc/xdg/awesome/rc.lua ~/.config/awesome/

echo "exec awesome" > ~/.xinitrc
startx
```

--- Macbook Pro resolution settings ---

[Visit this dpi calculator](https://dpi.lv/#2880%C3%971800@15.4%E2%80%B3), in my case, I'm using a macbook pro retina 15.4", with resolution 2880x1800, pixels per inch is 221
```
xrandr -s 2880x1880t
nano ~/.Xresources 
- Xft.dpi: 221
restart startx
```


--- Add Alacritty, a terminal ---
```
sudo add-apt-repository ppa:aslatter/ppa -y
sudo apt install alacritty
nano ~/config/awesome/rc.lua
- CTRL+W, terminal
- replace x-terminal-emulator with alacritty
```

--- Add [vscode](https://linuxize.com/post/how-to-install-visual-studio-code-on-ubuntu-20-04/) ---
```
sudo apt install software-properties-common apt-transport-https wget
wget -q https://packages.microsoft.com/keys/microsoft.asc -O- | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://packages.microsoft.com/repos/vscode stable main"
sudo apt install code
code
- File, Preferences, Settings
- - search for "titlebar", change native to custom
```

-- Fix [dark theme](https://unix.stackexchange.com/questions/683823/dark-theme-for-applications-launched-within-awesome-window-manager) -- 
```
sudo apt install qt5ct
```

```
sudo nano /etc/gtk-3.0/settings.ini
```
```
[Settings]
gtk-theme-name = breeze-gtk-theme
gtk-icon-theme-name = Numix
#gtk-fallback-icon-theme-name = Numix Circle
gtk-font-name = Roboto Regular 11
#gtk-font-name = Nimbus sans 16
#gtk-font-name = Hack Nerd Font Mono 13
gtk-xft-antialias = 1
gtk-xft-hinting = 0
#gtk-xft-hintstyle = hintfull
gtk-xft-hintstyle = hintmedium
#gtk-xft-hintstyle = hintslight
#gtk-xft-hintstyle = hintnone
gtk-recent-files-enabled = false
#gtk-application-prefer-dark-theme = true
#gtk-button-images = true
gtk-enable-animations = false
#gtk-enable-event-sounds = 1
#gtk-enable-input-feedback-sounds = 1
#gtk-menu-images = true
#gtk-modules = colorreload-gtk-module
#gtk-primary-button-warps-slider = false
#gtk-toolbar-icon-size = GTK_ICON_SIZE_SMALL_TOOLBAR
#gtk-toolbar-style = 3
gtk-cursor-theme-name = Amiga
#gtk-cursor-theme-size = 10
gtk-decoration-layout = close,menu
#gtk-decoration-layout = icon:minimize,maximize,close
```

`sudo mkdir -p /etc/gtk-2.0`
`sudo touch /etc/gtk-2.0/gtkrc`
`sudo nano /etc/gtk-2.0/gtkrc`
```
gtk-theme-name = "Xfce-smooth"
gtk-icon-theme-name = "Numix"
#gtk-fallback-icon-theme-name = Numix Circle
gtk-font-name = "Roboto Regular 11"
#gtk-font-name = "Nimbus sans 16"
gtk-xft-antialias = 1
#gtk-xft-hinting = 1
#gtk-xft-hintstyle = "hintfull"
gtk-enable-animations = 0
#gtk-primary-button-warps-slider=0
#gtk-cursor-theme-name="Layan-white-cursors"
#gtk-cursor-theme-size=0
#gtk-toolbar-style=3
#gtk-toolbar-icon-size=GTK_ICON_SIZE_SMALL_TOOLBAR
#gtk-button-images=1
#gtk-menu-images=1
gtk-enable-event-sounds = 0
gtk-enable-input-feedback-sounds = 0
```

