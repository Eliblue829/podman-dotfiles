# Change `dani` to your username.

`/home/dani/.local/bin/Containerfile`

```
mkdir -p ~/.cache-ubuntu
mkdir -p ~/.local/bin
mkdir -p ~/podman
chmod +x ~/.local/bin/con
source ~/.bashrc
```

install python
```
sudo apt install podman python3 python3-argcomplete
sudo dnf install podman python3 python3-argcomplete
```

~/.bashrc
```
alias up='sudo dnf upgrade; podman stop -t 0 ubuntu; podman start ubuntu; podman exec -it ubuntu bash -c "sudo apt update && sudo apt upgrade -y"'
alias con="python3 ~/.local/bin/con"
alias pbu="podman build -t my-ubuntu -f ~/.local/bin/Containerfile.ubuntu ~/.local/bin"
alias=pba"podman build -t my-arch -f ~/.local/bin/Containerfile.arch ~/.local/bin"
alias=pbf="podman build -t my-fedora -f ~/.local/bin/Containerfile ~/.local/bin"
eval "$(register-python-argcomplete con)"
```
`~/.local/share/applications/spotify.desktop`(Example)
```
[Desktop Entry]
Comment=
Exec=con ex ubuntu spotify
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
