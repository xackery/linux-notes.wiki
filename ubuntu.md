```
Ubuntu server (Minimized)
Search for third party programs
entire disk, LVM
Install OpenSSH
Don't install any packages listed
```

--- Remove Telemetry ---

```sh
echo 127.0.0.1 www.metrics.ubuntu.com >>/etc/hosts
echo 127.0.0.1 metrics.ubuntu.com >>/etc/hosts
echo 127.0.0.1 www.popcon.ubuntu.com >>/etc/hosts
echo 127.0.0.1 popcon.ubuntu.com >>/etc/hosts
apt purge -y ubuntu-report popularity-contest apport whoopsie apport-symptoms >/dev/null 2>&1 && apt-mark hold ubuntu-report popularity-contest apport whoopsie apport-symptoms
ubuntu-report -f send no
```

--- Add awesome WM ---
```
sudo apt install awesome
```