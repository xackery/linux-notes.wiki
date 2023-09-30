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
echo "exec awesome" > ~/.xinitrc
startx
xrandr -s 1920x1080t
```


--- Add Alacritty, a terminal ---
```
sudo add-apt-repository ppa:aslatter/ppa -y
sudo apt install alacritty
sudo nano /etc/xdg/awesome/rc.lua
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

-- Fix dark theme