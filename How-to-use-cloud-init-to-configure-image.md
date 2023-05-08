AlmaLinux Raspberry Pi image supports [cloud-init](https://cloudinit.readthedocs.io/en/latest/) to perform automated initialization & customization.

Modify `user-data` file FAT boot volume named `CIDATA` to make your additional initialization. Please note that cloud-init usually only works at very first boot. Modification to `user-data` file must be done before inserting SD card and power on your Raspberry Pi.


## Add SSH public key to default user

The default user is `almalinux`. Add your SSH public key to enable to login to your Raspberry Pi.

```yaml
users:
  - name: almalinux
    groups: [ adm, systemd-journal ]
    sudo: [ "ALL=(ALL) NOPASSWD:ALL" ]
    ssh_authorized_keys:
      # Put here your ssh public keys
      #- ssh-ed25519 AAAAC3Nz...
      - ssh-rsa 
```

