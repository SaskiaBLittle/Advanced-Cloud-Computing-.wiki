## Installed Xen and any supporting tools:

sudo apt update && sudo apt upgrade -y
sudo apt install -y xen-hypervisor-4.11-amd64 xen-tools xen-utils-4.11 bridge-utils

This installed the Xen Hypervisor Binary, the Xen-tools and Dom0 kernel modules scripts. Ubuntu with Xen hypervisor is the default boot entry when next rebooted due to the package GRUB integration sets.


## Verify the inversion

Rebooting and confirming Dom0 was now running as guest #0 under Xen by using:

sudo xl list
sudo xl info | head -n 25

![xl list and xl info output](https://github.com/user-attachments/assets/b3ca208c-5a0c-45d6-9ea0-552ec1fd7f8a)

Checking the Xen version by using:

sudo xl dmesg | grep -i "Xen version"

![Xen version check](https://github.com/user-attachments/assets/1f3ee1ac-0f63-4a6f-a58b-ac675f392e46)

## Creating xenbr0

Identified the NIC name that is `enp0s31f6` using:

ip a

Replaced the Netplan config with:

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s31f6:
      dhcp4: no        # NIC must NOT hold an IP — see annotation below
  bridges:
    xenbr0:
      interfaces: [enp0s31f6]
      dhcp4: true      # Bridge IS the network endpoint — see annotation below
```

## Summary:

DHCP has been disabled on the NIC because of it now being only a bridge port, in other words only layer 2. It is enabled on 'xenbr0' because the bridge is the new layer 3 endpoint, it must hold the host IP.

Config applied with:

sudo netplan apply

![netplan apply output](<img alt="image" src="https://github.com/user-attachments/assets/7191c3e5-8751-417e-8ea0-2a5c4d5a77da" />)

