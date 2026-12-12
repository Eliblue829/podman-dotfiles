# Change `dani` to your username.

```
mkdir -p ~/.cache-ubuntu
mkdir -p ~/.local/bin
chmod +x ~/.local/bin/con
```

install python
```
sudo apt install podman python3 python3-argcomplete
sudo dnf install podman python3 python3-argcomplete
```

~/.bashrc
```
alias up='sudo dnf upgrade; podman start ubuntu; podman exec -it ubuntu bash -c "sudo apt update && sudo apt upgrade -y"'
alias po='podman stop --all; poweroff'
alias re='podman stop --all; reboot'
alias con="python3 ~/.local/bin/con"
alias pbu="podman build -t my-ubuntu -f /home/dani/.local/bin/Containerfile.ubuntu /home/dani/.local/bin"
alias=pba"podman build -t my-arch -f /home/dani/.local/bin/Containerfile.arch /home/dani/.local/bin"
alias=pbf="podman build -t my-fedora -f /home/dani/.local/bin/Containerfile /home/dani/.local/bin"
eval "$(register-python-argcomplete con)"
```
`/home/dani/.local/share/applications/spotify.desktop`(Example)
```
[Desktop Entry]
Comment=
Exec=podman container cleanup -a; podman start ubuntu && podman exec ubuntu spotify
Name=spotify
NoDisplay=false
Path=
PrefersNonDefaultGPU=false
StartupNotify=true
Terminal=false
TerminalOptions=
Type=Application
X-KDE-SubstituteUID=false
X-KDE-Username=
```
