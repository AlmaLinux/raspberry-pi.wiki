AlmaLinux Raspberry Pi image supports [cloud-init](https://cloudinit.readthedocs.io/en/latest/) to perform automated initialization & customization. This page describes some typical examples to setup AlmaLinux Raspberry Pi image. See [the cloud-init official documentation](https://cloudinit.readthedocs.io/en/latest/index.html) for further information.

Modify `user-data` file in FAT boot volume named `CIDATA` (the same location where config.txt exists) to make your additional initialization. Please note that cloud-init usually only works at very first boot so Modification to `user-data` file must be done before inserting SD card and power on your Raspberry Pi.

## Add SSH public key to default user

The default user is `almalinux`. Add your SSH public key to enable to login to your Raspberry Pi.

```diff
     ssh_authorized_keys:
       # Put here your ssh public keys
       #- ssh-ed25519 AAAAC3Nz...
+      - ssh-rsa AAAAB3NzaC1yc2EAAAADAQ...
```

## Set default user's password & enable SSH password authentication

Specify hashed password like this. Use `mkpasswd -m sha-512` command to generate hashed password.

```diff
   - name: almalinux
     groups: [ adm, systemd-journal ]
     sudo: [ "ALL=(ALL) NOPASSWD:ALL" ]
+    lock_passwd: false
+    passwd: $6$hjdBm161zuYLfb9.$jkJkq5pQDkFvWPeJhnon9xHIX93SgLTNLsyQcddWJLcQGcM8qHkxDztbwt1DzTP6dmlQ3J.AA6h4JeGaVg.pS1
+    expire: false
     ssh_authorized_keys:
       # Put here your ssh public keys
       #- ssh-ed25519 AAAAC3Nz...
```

Change `ssh_pwauth` to `true` to allow SSH password authentication.

```diff
-ssh_pwauth: false
+ssh_pwauth: true
```
