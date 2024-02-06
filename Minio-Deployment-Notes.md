
# Install Linux
1) Ubuntu-22.04.2 or anything with linux kernel 5.x or higher version.
2) Select ZFS on boot disk root partition. Ubuntu-22.04.2 Desktop version comes with ZFS option for boot disk.

# Post Install OS

0) Security tip: Prohibit root login by editing ***/etc/ssh/sshd_config*** with entry ***PermitRootLogin prohibit-password***. Admin user can add entry in root user's ***/root/.ssh/authorized_keys*** with trusted client public key.

1) Setup ZFS mirroring for the root disk for disk fault tolerance. Destroy/clear partition table if any with ***sgdisk -Zog /dev/disk***. Replicate boot disk partition table to mirror disk and randomize uuid: ***sgdisk /dev/origdisk -R /dev/mirrordisk; sgdisk -G /dev/mirrordisk;*** Two useful commands in this process ***lsblk and blkid***.

```
Zap (destroy) the GPT and MBR data structures, Clear out all partition data and Convert an MBR or BSD disklabel disk to a GPT disk:

root@raj:~# 
root@raj:~# sgdisk -Zog /dev/sdb
root@raj:~# 


Replicate the main device's partition table on the specified second device:

root@raj:~# 
root@raj:~# sgdisk /dev/sda -R /dev/sdb
root@raj:~# 


Randomize  the disk's GUID and all partitions' unique GUIDs (but not their partition type code GUIDs). This function may be used after cloning a disk in order to render all GUIDs once again unique:

root@raj:~# 
root@raj:~# sgdisk -G /dev/sdb
root@raj:~# 

```

2) attach mirror disk to root pool and boot pool:
  ***zpool attach <pool> /dev/<disk> /dev/<mirrordisk>;
  zpool status -P***

3) Disable screen timeout;

4) install openssh, ifenslave, chrony (or pkgs as needed):
  ***apt install openssh-server vim ifenslave chrony -y***

5) setup net bonding:
  ***modprobe bonding, lsmod | grep bonding***. update /etc/modules with bonding so that bonding modules loaded on reboot.
  edit/add ***/etc/netplan/00-installer-config.yaml;***
   ```
    network:
      version: 2
      ethernets:
        eno1:
          dhcp4: no
        eno2:
          dhcp4: no
        enp179s0:
          dhcp4: no
        enp179s0d1:
          dhcp4: no
      bonds:
        bond0:
          interfaces: [enp179s0, enp179s0d1]
          addresses: [IPA/24]
          parameters:
            mode: active-backup
            transmit-hash-policy: layer3+4
            mii-monitor-interval: 1

        bond1:
          interfaces: [eno1, eno2]
          addresses: [IPA/24]
          nameservers:
            search: [enter search path something like company.lab]
            addresses: [nameserver IPA]
          routes: 
            - to: default
              via: route IPA
          parameters:
            mode: active-backup
            transmit-hash-policy: layer3+4
            mii-monitor-interval: 1
   ```
   ***netplan try (dry run); netplay apply;***

6) run firewall daemon. Allow minio ports.

7) Allow security updates.

8) Learn and devise snapshot plan for root fs.

9) set quota on /var/log or anything deemed useful - ***zfs set quota=<> rpool/ROOT/ubuntu_nr0dve/var/log***


# Deploy minio

1) Format minio data disks with XFS. Example: ***for i in {c..n}; do mkfs.xfs /dev/sd$i; done***

2) Get the UUID of the formatted disk with something like ***blkid | grep UUID | sort***.

3) Boot mount all formatted disks by adding entries in ***/etc/fstab***. Example of entry:***UUID=d5802645-ccc7-4e1e-bd23-bd347e14bb65    /minio/data10  xfs    defaults,noatime    0    2***

4) mount -a

5) usermod -a -G minio minioadmin; groupadd minio;


 
