# Turris LXC setup

This page describes the setup of my Turris containers. It just describes the necessary steps to get the container with the desired services (Samba, DLNA server, git backup engine) up and running.

## New container creation

## Initial setup

### Set root password

```bash
passwd
```

### Hostname

```bash
hostname CONTAINER-NAME
```

where CONTAINER-NAME is the name of the container.

### Timezone

```bash
dpkg-reconfigure tzdata
```

Select Europe -> Prague. The current timezone is set by the `/etc/localtime` symlink.

```bash
cat $(readlink -f /etc/localtime)
```

### Install packages

```bash
apt-get install man mc screen openssh-server
```

### SSH authentication

Scp your public key to the container's `/root` and add it to authorized_keys. The `.ssh` directory doesn't exist yet, the simplest way to create it (with the right permissions) is to create keys for root:

```bash
ssh-keygen -C "root@CONTAINER-NAME (on Turris)"
cat id_rsa.pub >> .ssh/authorized_keys
```

Disable container's root authentication by password. Edit `/etc/ssh/sshd_config` and change the `PermitRootLogin` option to `without-password` and restart the service.

```bash
/etc/init.d/sshd restart
```

## Services

### Samba

Samba will be set up so that it requires authentication, but the main share is storing files as `nobody:nogroup`.

```bash
apt-get install samba
```

#### Config file - smb.conf

The config file contains only items that are not default per `smb.conf` man page.

```bash
man smb.conf
```

The main config is at `/etc/samba/smb.conf`.

Backup this config first:

```bash
cp /etc/samba/smb.conf /etc/samba/smb.conf.orig
```

Then replace the config with the content below. Only options with non-default values are set.

```txt
[global]
    netbios name = servicebox
    workgroup = WORKGROUP
    server string = Turris Omnia
    log file = /var/log/samba/%m.log
    log level = 3

[share]
    path = /srv/samba/share
    read only = no
    create mask = 644
    directory mask = 755
    force user = nobody
    force group = nogroup
```

#### Share on the filesystem

Create the share corresponding to the `path` option in the `[share]` section above and set its ownership to `nobody:nogroup`. In case an attempt to write a file from the mounted Samba share on Windows fails, the problem is usually with the share permissions on the filesystem.

```bash
mkdir -p /srv/samba/share
chown nobody:nogroup /srv/samba/share
```




### DLNA server

The setup of minidlna is pretty simple. Just install it and configure the location of the data. Unfortunately, it's not possible (as of Feb 2019) to update the icon of the DLNA server without recompiling it from sources.

```bash
apt-get install minidlna
```

### Git backup
