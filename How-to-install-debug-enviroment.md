Install gdb and install dev package of PHP

## Linux

### Ubuntu

```sh
# install GDB
sudo apt-get install gdb
# install PHP7 with debug
sudo apt-get install php-dev
```

### Gentoo

## MacOS

### MacPorts

```sh
# install GDB
sudo port install gdb
# install PHP7 with debug
sudo port install -k -s php70 +debug
# reinstall PHP7 extensions with debug
sudo port install php70-posix +debug
sudo port install php70-pcntl +debug
# Choose PHP7 with debug as default php
sudo port select php php70+debug
```

### Brew