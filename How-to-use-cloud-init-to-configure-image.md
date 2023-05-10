AlmaLinux Raspberry Pi image supports [cloud-init](https://cloudinit.readthedocs.io/en/latest/) to perform automated initialization & customization. This page describes some typical examples to setup AlmaLinux Raspberry Pi image. See [the cloud-init official documentation](https://cloudinit.readthedocs.io/en/latest/index.html) for further information.

Modify `user-data` file in FAT boot volume named `CIDATA` (the same location where config.txt exists) to make your additional initialization. Please note that cloud-init usually only works at very first boot so modification to `user-data` file must be done before inserting SD card and power on your Raspberry Pi. 

## Add SSH public key to default user

The default user is `almalinux`. Add your SSH public key to enable to login to your Raspberry Pi.

```diff
     ssh_authorized_keys:
       # Put here your ssh public keys
       #- ssh-ed25519 AAAAC3Nz...
+      - ssh-rsa AAAAB3NzaC1yc2EAAAADAQ...
```

## Change default user's password

Specify hashed password like this. Use `mkpasswd -m sha-512` command to generate hashed password.

```diff
   - name: almalinux
     groups: [ adm, systemd-journal ]
     sudo: [ "ALL=(ALL) NOPASSWD:ALL" ]
     lock_passwd: false
+    passwd: "$6$hjdBm161zuYLfb9.$jkJkq5pQDkFvWPeJhnon9xHIX93SgLTNLsyQcddWJLcQGcM8qHkxDztbwt1DzTP6dmlQ3J.AA6h4JeGaVg.pS1"
     ssh_authorized_keys:
       # Put here your ssh public keys
       #- ssh-ed25519 AAAAC3Nz...
```
##  Enable SSH password authentication

Change `ssh_pwauth` to `true` to allow SSH password authentication.

```diff
-ssh_pwauth: false
+ssh_pwauth: true
```

## Network configuration: wired network with a static IPv4 address

Put `network-config` file in the same location as `user-data`. The following example assigns a static IPv4 address to `eth0` interface.

```yaml
version: 2

ethernets:
  eth0:
    dhcp4: false
    optional: true
    addresses:
      - 192.168.1.99/24
    gateway4: 192.168.1.1
    nameservers:
      addresses:
        - 8.8.8.8
        - 8.8.4.4
```

## Network configuration: Wi-Fi with a dynamic IP address

Generally, the following `network-config` configuration enables to connect to Wi-Fi however this is not supported in AlmaLinux.

```yaml
version: 2

wifis:
  wlan0:
    dhcp4: true
    optional: true
    access-points:
      "Wi-Fi_SSID":
        password: "Wi-Fi_PreSharedKey"
```

Add the following two lines at the bottom of `user-data` instead (example is diff style).

```diff
+runcmd:
+  - nmcli dev connect wifi "Wi-Fi_SSID" password "Wi-Fi_PreSharedKey"
```