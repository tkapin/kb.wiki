# Turris LXC setup

This page describes the setup of my Turris containers. It just describes the necessary steps to get the container with the desired services (Samba, DLNA server, git backup engine) up and running.

## New container creation

## Initial setup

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

* packages (to the top (sshd))
* locales
* various other configs (prompt, vim, screen, ...)

## Services

### Samba

### DLNA server

### Git backup
