AlmaLinux Raspberry Pi image supports [cloud-init](https://cloudinit.readthedocs.io/en/latest/) to perform automated initialization & customization. This page describes some typical examples to setup AlmaLinux Raspberry Pi image. See [the cloud-init official documentation](https://cloudinit.readthedocs.io/en/latest/index.html) for further information.

Modify `user-data` file FAT boot volume named `CIDATA` to make your additional initialization. Please note that cloud-init usually only works at very first boot so Modification to `user-data` file must be done before inserting SD card and power on your Raspberry Pi.

## Add SSH public key to default user

The default user is `almalinux`. Add your SSH public key to enable to login to your Raspberry Pi.

```diff
--- user-data.orig      2023-05-08 06:09:42.000000000 +0000
+++ user-data   2023-05-08 06:09:34.000000000 +0000
@@ -18,4 +18,5 @@
     ssh_authorized_keys:
       # Put here your ssh public keys
       #- ssh-ed25519 AAAAC3Nz...
+      - ssh-rsa AAAAB3NzaC1yc2EAAAADAQ...
```

## Set default user password & enab
