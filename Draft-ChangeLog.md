# ChangeLog

## 2023-05-??
- Updated to AlmaLinux 9.2 and 8.8
- Wi-Fi now works with out of box with Raspberry Pi 400 (#23)
- Reworked image with cloud-init (#13)
- Fixed missing GPG key issue (#19)

## 2021-11-12
- Updated to AlmaLinux 8.5
- Updated Kernel to version 5.10.78

## 2021-10-05
- Relocated images, added kernels and release packages to RPi-specific repository
- Updated Kernel to version 5.10.60
- Fixed Wi-Fi via an updated `linux-firmware` package to include Matthias Brugger's <mbrugger@suse.com> fix for Raspberry Pi
- Include Fabian Arrotin's <arrfab@centos.org> `rootfs-expand`
- Reduced swap size to 100MB to match Raspberry Pi OS