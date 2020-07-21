Welcome to the scripts wiki!

Here will be some runbooks, guides and other personal stuff.

## Tmux
### Turn on XTerm shortcuts
Edit your ~/.tmux.conf and add lines:
```
set-window-option -g xterm-keys on
```
In case if you are using PuTTY add one more line
```
set -g terminal-overrides "xterm*:kLFT5=\eOD:kRIT5=\eOC:kUP5=\eOA:kDN5=\eOB:smkx@:rmkx@"
```

## Grep
### Grep by config file without comments and empty lines
```
cat <config_path> | grep -v '^$\|^#'
```

**-v** - select non-matching lines<br />
**^$** - remove empty lines<br />
**\\|** - logical and<br />
**^#** - remove anything which starts with #<br />


## Apt
### Adding repo gracefully 
```
wget -qO - <key_url> | sudo apt-key add -
echo "deb <repo_url> bionic main" > /etc/apt/sources.list.d/<repo_name>.list
{
        echo 'Package: *'
        echo 'Pin: release o=<release_name>'
        echo 'Pin-Priority: 999'
} > /etc/apt/preferences.d/<repo_name>
```
In case of Dockerfile you can use **ADD** to download repo key inside container and avoid installing extra packages for downloading repo key.

## Golang
### Debuging in Docker
Run golang container with security options
```
docker run -it --rm --security-opt=seccomp:unconfined golang bash
```
Get delve
```
go get github.com/derekparker/delve/cmd/dlv
```
Get application for debugging, and start debugging with following command
```
dlv debug <path to main (optional if you are in folder with it)> -- <parameters, flags etc.>
```

## Virtualiztion
### Running aarch64 VM on x86 processor
DRFAT

Req pkgs:
qemu-efi
qemu-system-aarch64
libvirt-bin

```
virt-install --machine=virt --arch=aarch64 --boot loader=/usr/share/qemu-efi/QEMU_EFI.fd --name=bionic-vm2 --boot cdrom,hd --network=defa
ult,model=virtio --disk path=/var/lib/libvirt/images/test,format=raw,device=disk,bus=virtio,cache=none --memory=2048 --vcpu=2 --cdrom=/var/lib/libvirt/images/test-cid
ata
```