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
### Grep by config file with comments and empty lines removing
```
cat <config_path> | grep -v '^$\|^#'
```

**-v** - select non-matching lines<br />
**^$** - remove empty lines<br />
**\\|** - logical and<br />
**^#** - remove anything which starts with #<br />


## Apt
### Gracefully add repo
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