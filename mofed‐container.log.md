`[12-Aug-25_20:39:45] NVIDIA driver container exec start`
`[12-Aug-25_20:39:45] Container full version: 25.04-0.6.1.0-2`
`[12-Aug-25_20:39:45] Verifying loaded modules will not prevent future driver restart`
`[12-Aug-25_20:39:45] Executing driver sources container`
`[12-Aug-25_20:39:45] Drivers inventory path is set: /mnt/drivers-inventory`
`[12-Aug-25_20:39:45] Unsetting driver ready state`

`[12-Aug-25_20:39:45] Query VFs info from [1] devices`
`[12-Aug-25_20:39:45] Query representors info from [1] devices`

`Get:1 http://archive.ubuntu.com/ubuntu jammy InRelease [270 kB]`
`Get:2 http://archive.ubuntu.com/ubuntu jammy-updates InRelease [128 kB]`
`Get:3 http://archive.ubuntu.com/ubuntu jammy-backports InRelease [127 kB]`
`Get:4 http://security.ubuntu.com/ubuntu jammy-security InRelease [129 kB]`
`Get:5 http://archive.ubuntu.com/ubuntu jammy/main amd64 Packages [1792 kB]`
`Get:6 http://archive.ubuntu.com/ubuntu jammy/restricted amd64 Packages [164 kB]`
`Get:7 http://archive.ubuntu.com/ubuntu jammy/multiverse amd64 Packages [266 kB]`
`Get:8 http://archive.ubuntu.com/ubuntu jammy/universe amd64 Packages [17.5 MB]`
`Get:9 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 Packages [3520 kB]`
`Get:10 http://archive.ubuntu.com/ubuntu jammy-updates/multiverse amd64 Packages [75.9 kB]`
`Get:11 http://archive.ubuntu.com/ubuntu jammy-updates/universe amd64 Packages [1575 kB]`
`Get:12 http://archive.ubuntu.com/ubuntu jammy-updates/restricted amd64 Packages [5299 kB]`
`Get:13 http://archive.ubuntu.com/ubuntu jammy-backports/main amd64 Packages [83.2 kB]`
`Get:14 http://archive.ubuntu.com/ubuntu jammy-backports/universe amd64 Packages [35.2 kB]`
`Get:15 http://security.ubuntu.com/ubuntu jammy-security/restricted amd64 Packages [5111 kB]`
`Get:16 http://security.ubuntu.com/ubuntu jammy-security/universe amd64 Packages [1270 kB]`
`Get:17 http://security.ubuntu.com/ubuntu jammy-security/main amd64 Packages [3209 kB]`
`Get:18 http://security.ubuntu.com/ubuntu jammy-security/multiverse amd64 Packages [48.5 kB]`
`Fetched 40.6 MB in 2s (23.6 MB/s)`
`Reading package lists...`
`debconf: unable to initialize frontend: Dialog`
`debconf: (TERM is not set, so the dialog frontend is not usable.)`
`debconf: falling back to frontend: Readline`
`debconf: unable to initialize frontend: Readline`
`debconf: (This frontend requires a controlling tty.)`
`debconf: falling back to frontend: Teletype`
`dpkg-preconfigure: unable to re-open stdin: `
`Reading package lists...`
`Building dependency tree...`
`Reading state information...`
`pkg-config is already the newest version (0.29.2-1ubuntu3).`
`The following NEW packages will be installed:`
  `linux-azure-headers-5.15.0-1091 linux-headers-5.15.0-1091-azure`
`0 upgraded, 2 newly installed, 0 to remove and 48 not upgraded.`
`Need to get 15.0 MB of archives.`
`After this operation, 102 MB of additional disk space will be used.`
`Get:1 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 linux-azure-headers-5.15.0-1091 all 5.15.0-1091.100 [12.3 MB]`
`Get:2 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 linux-headers-5.15.0-1091-azure amd64 5.15.0-1091.100 [2633 kB]`
`Fetched 15.0 MB in 1s (11.8 MB/s)`
`Selecting previously unselected package linux-azure-headers-5.15.0-1091.`
`(Reading database ... `
`(Reading database ... 5%`
`(Reading database ... 10%`
`(Reading database ... 15%`
`(Reading database ... 20%`
`(Reading database ... 25%`
`(Reading database ... 30%`
`(Reading database ... 35%`
`(Reading database ... 40%`
`(Reading database ... 45%`
`(Reading database ... 50%`
`(Reading database ... 55%`
`(Reading database ... 60%`
`(Reading database ... 65%`
`(Reading database ... 70%`
`(Reading database ... 75%`
`(Reading database ... 80%`
`(Reading database ... 85%`
`(Reading database ... 90%`
`(Reading database ... 95%`
`(Reading database ... 100%`
`(Reading database ... 46486 files and directories currently installed.)`
`Preparing to unpack .../linux-azure-headers-5.15.0-1091_5.15.0-1091.100_all.deb ...`
`Unpacking linux-azure-headers-5.15.0-1091 (5.15.0-1091.100) ...`
`Selecting previously unselected package linux-headers-5.15.0-1091-azure.`
`Preparing to unpack .../linux-headers-5.15.0-1091-azure_5.15.0-1091.100_amd64.deb ...`
`Unpacking linux-headers-5.15.0-1091-azure (5.15.0-1091.100) ...`
`Setting up linux-azure-headers-5.15.0-1091 (5.15.0-1091.100) ...`
`Setting up linux-headers-5.15.0-1091-azure (5.15.0-1091.100) ...`
`/etc/kernel/header_postinst.d/dkms:`
 `* dkms: running auto installation service for kernel 5.15.0-1091-azure`
   `...done.`
`[12-Aug-25_20:39:56] Starting driver build`
`Logs dir: /tmp/OFED.366.logs`
`General log file: /tmp/OFED.366.logs/general.log`
`[33mUnsupported package: kmp[0m`
`[32m`
`Below is the list of OFED packages that you have chosen`
	
`(some may have been added by the installer due to package dependencies):`
`[0m`
`mlnx-tools`
`mlnx-ofed-kernel-utils`
`mlnx-ofed-kernel-modules`
`iser-modules`
`isert-modules`
`srp-modules`
`mlnx-nfsrdma-modules`
`mlnx-nvme-modules`
`kernel-mft-modules`
`knem-modules`
`xpmem`
`xpmem-modules`

`This program will install the OFED package on your machine.`
`Note that all other Mellanox, OEM, OFED, RDMA or Distribution IB packages will be removed.`
`Those packages are removed due to conflicts with OFED, do not reinstall them.`

`Installing new packages`
`Building DEB for mlnx-tools-25.01 (mlnx-tools)...`
`Running  /usr/bin/dpkg-buildpackage -us -uc `
`Building DEB for mlnx-ofed-kernel-utils-25.04.OFED.25.04.0.6.1.1 (mlnx-ofed-kernel)...`

`-W- --with-mlx5-ipsec is enabled`
`Running  /usr/bin/dpkg-buildpackage -us -uc  -Pmodules`
`Extracting mlnx-ofed-kernel sources to /var/tmp/ofed_src ...`
`dpkg -x '/run/mellanox/src/MLNX_OFED_SRC-25.04-0.6.1.0/DEBS/ubuntu22.04/x86_64/mlnx-ofed-kernel-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb' /var/tmp/ofed_src >/dev/null `
`Building DEB for iser-modules-25.04.OFED.25.04.0.6.1.1 (iser)...`
`Running  /usr/bin/dpkg-buildpackage -us -uc  -Pmodules`
`Building DEB for isert-modules-25.04.OFED.25.04.0.6.1.1 (isert)...`
`Running  /usr/bin/dpkg-buildpackage -us -uc  -Pmodules`
`Building DEB for srp-modules-25.04.OFED.25.04.0.6.1.1 (srp)...`
`Running  /usr/bin/dpkg-buildpackage -us -uc  -Pmodules`
`Building DEB for mlnx-nfsrdma-modules-25.04.OFED.25.04.0.6.1.1 (mlnx-nfsrdma)...`
`Running  /usr/bin/dpkg-buildpackage -us -uc  -Pmodules`
`Building DEB for mlnx-nvme-modules-25.04.OFED.25.04.0.6.1.1 (mlnx-nvme)...`
`Running  /usr/bin/dpkg-buildpackage -us -uc  -Pmodules`
`Building DEB for kernel-mft-modules-4.32.0.120 (kernel-mft)...`
`Running  /usr/bin/dpkg-buildpackage -us -uc  -Pmodules`
`Building DEB for knem-modules-1.1.4.90mlnx3 (knem)...`
`Running  /usr/bin/dpkg-buildpackage -us -uc  -Pmodules`
`Building DEB for xpmem-2.7.4 (xpmem)...`
`Running  /usr/bin/dpkg-buildpackage -us -uc  -Pmodules`
`[32mBuild passed successfully[0m`

`[12-Aug-25_20:43:37] Stored driver packages at /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0`
`[12-Aug-25_20:43:37] Storing the check sum for build artifacts at /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0.checksum, check sum: 8f17af56acd7b06e0564cb57a4bf047a`


`debconf: unable to initialize frontend: Dialog`
`debconf: (TERM is not set, so the dialog frontend is not usable.)`
`debconf: falling back to frontend: Readline`
`debconf: unable to initialize frontend: Readline`
`debconf: (This frontend requires a controlling tty.)`
`debconf: falling back to frontend: Teletype`
`dpkg-preconfigure: unable to re-open stdin: `
`Hit:1 http://archive.ubuntu.com/ubuntu jammy InRelease`
`Hit:2 http://archive.ubuntu.com/ubuntu jammy-updates InRelease`
`Hit:3 http://archive.ubuntu.com/ubuntu jammy-backports InRelease`
`Hit:4 http://security.ubuntu.com/ubuntu jammy-security InRelease`
`Reading package lists...`
`Package: linux-modules-extra-5.15.0-1091-azure`
`Filename: pool/main/l/linux-azure/linux-modules-extra-5.15.0-1091-azure_5.15.0-1091.100_amd64.deb`
`Reading package lists...`
`Building dependency tree...`
`Reading state information...`
`The following additional packages will be installed:`
  `dmsetup grub-common grub-gfxpayload-lists grub-pc grub-pc-bin grub2-common`
  `libdevmapper1.02.1 libefiboot1 libefivar1 libfuse3-3 linux-base`
  `linux-base-sgx linux-image-5.15.0-1091-azure linux-modules-5.15.0-1091-azure`
  `os-prober wireless-regdb`
`Suggested packages:`
  `multiboot-doc grub-emu mtools xorriso desktop-base console-setup fuse3`
  `fdutils linux-azure-doc-5.15.0 | linux-azure-source-5.15.0 linux-azure-tools`
  `initramfs-tools | linux-initramfs-tool`
`The following NEW packages will be installed:`
  `dmsetup grub-common grub-gfxpayload-lists grub-pc grub-pc-bin grub2-common`
  `libdevmapper1.02.1 libefiboot1 libefivar1 libfuse3-3 linux-base`
  `linux-base-sgx linux-image-5.15.0-1091-azure linux-modules-5.15.0-1091-azure`
  `linux-modules-extra-5.15.0-1091-azure os-prober wireless-regdb`
`0 upgraded, 17 newly installed, 0 to remove and 48 not upgraded.`
`Need to get 65.6 MB of archives.`
`After this operation, 272 MB of additional disk space will be used.`
`Get:1 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 libdevmapper1.02.1 amd64 2:1.02.175-2.1ubuntu5 [139 kB]`
`Get:2 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 dmsetup amd64 2:1.02.175-2.1ubuntu5 [81.7 kB]`
`Get:3 http://archive.ubuntu.com/ubuntu jammy/main amd64 libfuse3-3 amd64 3.10.5-1build1 [81.2 kB]`
`Get:4 http://archive.ubuntu.com/ubuntu jammy/main amd64 libefivar1 amd64 37-6ubuntu2 [51.0 kB]`
`Get:5 http://archive.ubuntu.com/ubuntu jammy/main amd64 libefiboot1 amd64 37-6ubuntu2 [42.8 kB]`
`Get:6 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 grub-common amd64 2.06-2ubuntu7.2 [2214 kB]`
`Get:7 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 grub2-common amd64 2.06-2ubuntu7.2 [652 kB]`
`Get:8 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 grub-pc-bin amd64 2.06-2ubuntu7.2 [1083 kB]`
`Get:9 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 grub-pc amd64 2.06-2ubuntu7.2 [132 kB]`
`Get:10 http://archive.ubuntu.com/ubuntu jammy/main amd64 grub-gfxpayload-lists amd64 0.7 [3658 B]`
`Get:11 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 linux-base all 4.5ubuntu9+22.04.1 [19.1 kB]`
`Get:12 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 linux-base-sgx all 4.5ubuntu9+22.04.1 [4410 B]`
`Get:13 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 linux-modules-5.15.0-1091-azure amd64 5.15.0-1091.100 [20.3 MB]`
`Get:14 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 linux-image-5.15.0-1091-azure amd64 5.15.0-1091.100 [11.1 MB]`
`Get:15 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 wireless-regdb all 2024.10.07-0ubuntu1~22.04.1 [10.3 kB]`
`Get:16 http://archive.ubuntu.com/ubuntu jammy-updates/main amd64 linux-modules-extra-5.15.0-1091-azure amd64 5.15.0-1091.100 [29.6 MB]`
`Get:17 http://archive.ubuntu.com/ubuntu jammy/main amd64 os-prober amd64 1.79ubuntu2 [19.3 kB]`
`Fetched 65.6 MB in 1s (102 MB/s)`
`Selecting previously unselected package libdevmapper1.02.1:amd64.`
`(Reading database ... `
`(Reading database ... 5%`
`(Reading database ... 10%`
`(Reading database ... 15%`
`(Reading database ... 20%`
`(Reading database ... 25%`
`(Reading database ... 30%`
`(Reading database ... 35%`
`(Reading database ... 40%`
`(Reading database ... 45%`
`(Reading database ... 50%`
`(Reading database ... 55%`
`(Reading database ... 60%`
`(Reading database ... 65%`
`(Reading database ... 70%`
`(Reading database ... 75%`
`(Reading database ... 80%`
`(Reading database ... 85%`
`(Reading database ... 90%`
`(Reading database ... 95%`
`(Reading database ... 100%`
`(Reading database ... 70705 files and directories currently installed.)`
`Preparing to unpack .../00-libdevmapper1.02.1_2%3a1.02.175-2.1ubuntu5_amd64.deb ...`
`Unpacking libdevmapper1.02.1:amd64 (2:1.02.175-2.1ubuntu5) ...`
`Selecting previously unselected package dmsetup.`
`Preparing to unpack .../01-dmsetup_2%3a1.02.175-2.1ubuntu5_amd64.deb ...`
`Unpacking dmsetup (2:1.02.175-2.1ubuntu5) ...`
`Selecting previously unselected package libfuse3-3:amd64.`
`Preparing to unpack .../02-libfuse3-3_3.10.5-1build1_amd64.deb ...`
`Unpacking libfuse3-3:amd64 (3.10.5-1build1) ...`
`Selecting previously unselected package libefivar1:amd64.`
`Preparing to unpack .../03-libefivar1_37-6ubuntu2_amd64.deb ...`
`Unpacking libefivar1:amd64 (37-6ubuntu2) ...`
`Selecting previously unselected package libefiboot1:amd64.`
`Preparing to unpack .../04-libefiboot1_37-6ubuntu2_amd64.deb ...`
`Unpacking libefiboot1:amd64 (37-6ubuntu2) ...`
`Selecting previously unselected package grub-common.`
`Preparing to unpack .../05-grub-common_2.06-2ubuntu7.2_amd64.deb ...`
`Unpacking grub-common (2.06-2ubuntu7.2) ...`
`Selecting previously unselected package grub2-common.`
`Preparing to unpack .../06-grub2-common_2.06-2ubuntu7.2_amd64.deb ...`
`Unpacking grub2-common (2.06-2ubuntu7.2) ...`
`Selecting previously unselected package grub-pc-bin.`
`Preparing to unpack .../07-grub-pc-bin_2.06-2ubuntu7.2_amd64.deb ...`
`Unpacking grub-pc-bin (2.06-2ubuntu7.2) ...`
`Selecting previously unselected package grub-pc.`
`Preparing to unpack .../08-grub-pc_2.06-2ubuntu7.2_amd64.deb ...`
`Unpacking grub-pc (2.06-2ubuntu7.2) ...`
`Selecting previously unselected package grub-gfxpayload-lists.`
`Preparing to unpack .../09-grub-gfxpayload-lists_0.7_amd64.deb ...`
`Unpacking grub-gfxpayload-lists (0.7) ...`
`Selecting previously unselected package linux-base.`
`Preparing to unpack .../10-linux-base_4.5ubuntu9+22.04.1_all.deb ...`
`Unpacking linux-base (4.5ubuntu9+22.04.1) ...`
`Selecting previously unselected package linux-base-sgx.`
`Preparing to unpack .../11-linux-base-sgx_4.5ubuntu9+22.04.1_all.deb ...`
`Unpacking linux-base-sgx (4.5ubuntu9+22.04.1) ...`
`Selecting previously unselected package linux-modules-5.15.0-1091-azure.`
`Preparing to unpack .../12-linux-modules-5.15.0-1091-azure_5.15.0-1091.100_amd64.deb ...`
`Unpacking linux-modules-5.15.0-1091-azure (5.15.0-1091.100) ...`
`Selecting previously unselected package linux-image-5.15.0-1091-azure.`
`Preparing to unpack .../13-linux-image-5.15.0-1091-azure_5.15.0-1091.100_amd64.deb ...`
`Unpacking linux-image-5.15.0-1091-azure (5.15.0-1091.100) ...`
`Selecting previously unselected package wireless-regdb.`
`Preparing to unpack .../14-wireless-regdb_2024.10.07-0ubuntu1~22.04.1_all.deb ...`
`Unpacking wireless-regdb (2024.10.07-0ubuntu1~22.04.1) ...`
`Selecting previously unselected package linux-modules-extra-5.15.0-1091-azure.`
`Preparing to unpack .../15-linux-modules-extra-5.15.0-1091-azure_5.15.0-1091.100_amd64.deb ...`
`Unpacking linux-modules-extra-5.15.0-1091-azure (5.15.0-1091.100) ...`
`Selecting previously unselected package os-prober.`
`Preparing to unpack .../16-os-prober_1.79ubuntu2_amd64.deb ...`
`Unpacking os-prober (1.79ubuntu2) ...`
`Setting up linux-base (4.5ubuntu9+22.04.1) ...`
`debconf: unable to initialize frontend: Dialog`
`debconf: (TERM is not set, so the dialog frontend is not usable.)`
`debconf: falling back to frontend: Readline`
`Setting up wireless-regdb (2024.10.07-0ubuntu1~22.04.1) ...`
`Setting up linux-base-sgx (4.5ubuntu9+22.04.1) ...`
`Setting up libfuse3-3:amd64 (3.10.5-1build1) ...`
`Setting up libdevmapper1.02.1:amd64 (2:1.02.175-2.1ubuntu5) ...`
`Setting up dmsetup (2:1.02.175-2.1ubuntu5) ...`
`Setting up linux-modules-5.15.0-1091-azure (5.15.0-1091.100) ...`
`Setting up libefivar1:amd64 (37-6ubuntu2) ...`
`Setting up linux-image-5.15.0-1091-azure (5.15.0-1091.100) ...`
`I: /boot/vmlinuz.old is now a symlink to vmlinuz-5.15.0-1091-azure`
`I: /boot/initrd.img.old is now a symlink to initrd.img-5.15.0-1091-azure`
`I: /boot/vmlinuz is now a symlink to vmlinuz-5.15.0-1091-azure`
`I: /boot/initrd.img is now a symlink to initrd.img-5.15.0-1091-azure`
`Setting up libefiboot1:amd64 (37-6ubuntu2) ...`
`Setting up grub-common (2.06-2ubuntu7.2) ...`
`update-rc.d: warning: start and stop actions are no longer supported; falling back to defaults`
`invoke-rc.d: could not determine current runlevel`
`invoke-rc.d: policy-rc.d denied execution of start.`
`Setting up os-prober (1.79ubuntu2) ...`
`Setting up linux-modules-extra-5.15.0-1091-azure (5.15.0-1091.100) ...`
`Setting up grub2-common (2.06-2ubuntu7.2) ...`
`Setting up grub-pc-bin (2.06-2ubuntu7.2) ...`
`Setting up grub-pc (2.06-2ubuntu7.2) ...`
`debconf: unable to initialize frontend: Dialog`
`debconf: (TERM is not set, so the dialog frontend is not usable.)`
`debconf: falling back to frontend: Readline`

`Creating config file /etc/default/grub with new version`
`Setting up grub-gfxpayload-lists (0.7) ...`
`Processing triggers for libc-bin (2.35-0ubuntu3.9) ...`
`Processing triggers for man-db (2.10.2-1) ...`
`Processing triggers for linux-image-5.15.0-1091-azure (5.15.0-1091.100) ...`
`/etc/kernel/postinst.d/dkms:`
 `* dkms: running auto installation service for kernel 5.15.0-1091-azure`
   `...done.`
`debconf: unable to initialize frontend: Dialog`
`debconf: (TERM is not set, so the dialog frontend is not usable.)`
`debconf: falling back to frontend: Readline`
`debconf: unable to initialize frontend: Readline`
`debconf: (This frontend requires a controlling tty.)`
`debconf: falling back to frontend: Teletype`
`dpkg-preconfigure: unable to re-open stdin: `
`Reading package lists...`
`Building dependency tree...`
`Reading state information...`
`The following NEW packages will be installed:`
  `iser-modules isert-modules kernel-mft-modules knem knem-modules`
  `mlnx-nfsrdma-modules mlnx-nvme-modules mlnx-ofed-kernel-modules`
  `mlnx-ofed-kernel-utils mlnx-tools srp-modules xpmem xpmem-modules`
`0 upgraded, 13 newly installed, 0 to remove and 48 not upgraded.`
`Need to get 0 B/3769 kB of archives.`
`After this operation, 24.4 MB of additional disk space will be used.`
`Get:1 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/mlnx-tools_25.01-0.2504061_amd64.deb mlnx-tools amd64 25.01-0.2504061 [74.7 kB]`
`Get:2 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/mlnx-ofed-kernel-utils_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb mlnx-ofed-kernel-utils amd64 25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure [29.6 kB]`
`Get:3 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/mlnx-ofed-kernel-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb mlnx-ofed-kernel-modules amd64 25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure [2412 kB]`
`Get:4 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/iser-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb iser-modules amd64 25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure [25.7 kB]`
`Get:5 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/isert-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb isert-modules amd64 25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure [27.9 kB]`
`Get:6 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/kernel-mft-modules_4.32.0.120-1.kver.5.15.0-1091-azure_all.deb kernel-mft-modules all 4.32.0.120-1.kver.5.15.0-1091-azure [358 kB]`
`Get:7 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/knem_1.1.4.90mlnx3-OFED.23.10.0.2.1.1.kver.5.15.0-1091-azure_amd64.deb knem amd64 1.1.4.90mlnx3-OFED.23.10.0.2.1.1.kver.5.15.0-1091-azure [40.4 kB]`
`Get:8 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/knem-modules_1.1.4.90mlnx3-OFED.23.10.0.2.1.1.kver.5.15.0-1091-azure_amd64.deb knem-modules amd64 1.1.4.90mlnx3-OFED.23.10.0.2.1.1.kver.5.15.0-1091-azure [23.4 kB]`
`Get:9 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/mlnx-nfsrdma-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb mlnx-nfsrdma-modules amd64 25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure [44.4 kB]`
`Get:10 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/mlnx-nvme-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb mlnx-nvme-modules amd64 25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure [281 kB]`
`Get:11 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/srp-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb srp-modules amd64 25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure [42.3 kB]`
`Get:12 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/xpmem_2.7.4-1.2504061.kver.5.15.0-1091-azure_all.deb xpmem all 2.7.4-1.2504061.kver.5.15.0-1091-azure [1850 B]`
`Get:13 /mnt/drivers-inventory/5.15.0-1091-azure/25.04-0.6.1.0/xpmem-modules_2.7.4-1.2504061.kver.5.15.0-1091-azure_amd64.deb xpmem-modules amd64 2.7.4-1.2504061.kver.5.15.0-1091-azure [407 kB]`
`Selecting previously unselected package mlnx-tools.`
`(Reading database ... `
`(Reading database ... 5%`
`(Reading database ... 10%`
`(Reading database ... 15%`
`(Reading database ... 20%`
`(Reading database ... 25%`
`(Reading database ... 30%`
`(Reading database ... 35%`
`(Reading database ... 40%`
`(Reading database ... 45%`
`(Reading database ... 50%`
`(Reading database ... 55%`
`(Reading database ... 60%`
`(Reading database ... 65%`
`(Reading database ... 70%`
`(Reading database ... 75%`
`(Reading database ... 80%`
`(Reading database ... 85%`
`(Reading database ... 90%`
`(Reading database ... 95%`
`(Reading database ... 100%`
`(Reading database ... 74605 files and directories currently installed.)`
`Preparing to unpack .../00-mlnx-tools_25.01-0.2504061_amd64.deb ...`
`Unpacking mlnx-tools (25.01-0.2504061) ...`
`Selecting previously unselected package mlnx-ofed-kernel-utils.`
`Preparing to unpack .../01-mlnx-ofed-kernel-utils_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb ...`
`Unpacking mlnx-ofed-kernel-utils (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package mlnx-ofed-kernel-modules.`
`Preparing to unpack .../02-mlnx-ofed-kernel-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb ...`
`Unpacking mlnx-ofed-kernel-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package iser-modules.`
`Preparing to unpack .../03-iser-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb ...`
`Unpacking iser-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package isert-modules.`
`Preparing to unpack .../04-isert-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb ...`
`Unpacking isert-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package kernel-mft-modules.`
`Preparing to unpack .../05-kernel-mft-modules_4.32.0.120-1.kver.5.15.0-1091-azure_all.deb ...`
`Unpacking kernel-mft-modules (4.32.0.120-1.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package knem.`
`Preparing to unpack .../06-knem_1.1.4.90mlnx3-OFED.23.10.0.2.1.1.kver.5.15.0-1091-azure_amd64.deb ...`
`Unpacking knem (1.1.4.90mlnx3-OFED.23.10.0.2.1.1.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package knem-modules.`
`Preparing to unpack .../07-knem-modules_1.1.4.90mlnx3-OFED.23.10.0.2.1.1.kver.5.15.0-1091-azure_amd64.deb ...`
`Unpacking knem-modules (1.1.4.90mlnx3-OFED.23.10.0.2.1.1.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package mlnx-nfsrdma-modules.`
`Preparing to unpack .../08-mlnx-nfsrdma-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb ...`
`Unpacking mlnx-nfsrdma-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package mlnx-nvme-modules.`
`Preparing to unpack .../09-mlnx-nvme-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb ...`
`Unpacking mlnx-nvme-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package srp-modules.`
`Preparing to unpack .../10-srp-modules_25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure_amd64.deb ...`
`Unpacking srp-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package xpmem.`
`Preparing to unpack .../11-xpmem_2.7.4-1.2504061.kver.5.15.0-1091-azure_all.deb ...`
`Unpacking xpmem (2.7.4-1.2504061.kver.5.15.0-1091-azure) ...`
`Selecting previously unselected package xpmem-modules:amd64.`
`Preparing to unpack .../12-xpmem-modules_2.7.4-1.2504061.kver.5.15.0-1091-azure_amd64.deb ...`
`Unpacking xpmem-modules:amd64 (2.7.4-1.2504061.kver.5.15.0-1091-azure) ...`
`Setting up knem-modules (1.1.4.90mlnx3-OFED.23.10.0.2.1.1.kver.5.15.0-1091-azure) ...`
`Setting up mlnx-tools (25.01-0.2504061) ...`
`Setting up xpmem (2.7.4-1.2504061.kver.5.15.0-1091-azure) ...`
`Setting up knem (1.1.4.90mlnx3-OFED.23.10.0.2.1.1.kver.5.15.0-1091-azure) ...`
`Setting up kernel-mft-modules (4.32.0.120-1.kver.5.15.0-1091-azure) ...`
`Setting up xpmem-modules:amd64 (2.7.4-1.2504061.kver.5.15.0-1091-azure) ...`
`Setting up mlnx-ofed-kernel-utils (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Configured /etc/security/limits.conf`
`Setting up mlnx-ofed-kernel-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`update-alternatives: using /usr/src/ofa_kernel/x86_64/5.15.0-1091-azure to provide /usr/src/ofa_kernel/default (ofa_kernel_headers) in auto mode`
`Setting up mlnx-nvme-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Setting up isert-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Setting up srp-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Setting up iser-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Setting up mlnx-nfsrdma-modules (25.04.OFED.25.04.0.6.1.1-1.kver.5.15.0-1091-azure) ...`
`Processing triggers for man-db (2.10.2-1) ...`




`[12-Aug-25_20:44:03] Apply blacklisted mofed modules file to host (/host/etc/modprobe.d/blacklist-ofed-modules.conf)`
`Function: generate_ofed_modules_blacklist`
`Unloading HCA driver:[60G[  [1;32mOK[0;39m  ]`
`Loading HCA driver and Access Layer:[60G[  [1;32mOK[0;39m  ]`
`[12-Aug-25_20:44:23] Remove blacklisted mofed modules file from host`
`[12-Aug-25_20:44:23] Current mlx5_core driver version: 25.04-0.6.1`
`[12-Aug-25_20:44:23] Mounting Mellanox OFED driver container shared kernel headers`




`[12-Aug-25_20:44:23] Setting driver ready state`


`[12-Aug-25_20:44:23] NVIDIA driver container exec end, sleeping`
