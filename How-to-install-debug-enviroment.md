Install gdb and install dev package of PHP

## Linux

### Ubuntu

```shell
# install GDB
sudo apt-get install gdb
# install PHP7 with debug
sudo apt-get install php-dev
```

### Gentoo

## MacOS

### MacPorts

```shell
# install GDB
sudo port install gdb
# install PHP7 with debug
sudo port install -k -s php70 +debug
# Choose PHP7 with debug as default php
sudo port select php php70+debug
```

### Brew