## 1. Host System Requirements

> **Ensuring the git installed in host machine**  
 
    sudo apt-get install git
      
> **Create work directory** 
    
    mkdir -p calixto_workdir && cd calixto_workdir  

> **Clone Prebuild binaries from repository**

    git clone https://github.com/eaglelinuxplatform/calixto-imx6ull-debian.git 
>
    cd calixto-imx6ull-debian

> **Download the required Debian Filesystem**
   
* [Debian Bullseye](https://drive.google.com/file/d/1tqc4r-uqj9GZ8cpnKAqNpBw7W4DsDQP-/view?usp=drive_link)

> **Copy the Filesystem tarball to Target Image folder**

>[!Note]
>
>Select the required `TARGET-IMAGE` variable from the table and use it in the following commands. 

   | `TARGET-IMAGE` | Target |
   | :--- | :--- | 
   | imx6ull-versa256MB | IMX6ULL-VERSA-SOM, 256MB RAM  |
   | imx6ull-versa512MB | IMX6ULL-VERSA-SOM, 512MB RAM  |
   | imx6ull-versa1024MB | IMX6ULL-VERSA-SOM, 1024MB RAM  |
   | imx6ull-tiny256MB | IMX6ULL-TINY-SOM, 256MB RAM  |
   | imx6ull-tiny512MB | IMX6ULL-TINY-SOM, 512MB RAM  |
   | imx6ull-tiny1024MB | IMX6ULL-TINY-SOM, 1024MB RAM  |

    cp /home/${USER}/Downloads/rootfs.tar calixto-images/{TARGET-IMAGE}

> **Copy the script files to Target Image folder**

    cp scripts/create-sdcard-boot.sh calixto-images/{TARGET-IMAGE}


## 2. SD Card Preparation

>[!Note]
>
>SD Card size should be 4GB minimum. Should run the script as **root user**

> **Insert SD card to Host machine and run SD card preparation script**

    cd calixto-images/{TARGET-IMAGE}         
>
    ./create-sdcard-boot.sh

## 3. Board power-up and Booting

> **Insert SD card on SD card connector and connect 12V DC power supply to J1 connector**

  Login Details - Serial 
  
   | `Username` | `Password` |
   | :--- | :--- | 
   | calixto_admin | calixto123  |
   | root | root  |
  
   | `Parameter` | `Value` |
   | :--- | :--- | 
   | `Baud rate` | 115200  |
   | `Data bits` | 8  |
   | `Parity` | None  |
   | `Stop bits` | 1  |
  
  Login Details - SSH 
  
   | `Username` | `Password` |
   | :--- | :--- | 
   | calixto_admin | calixto123  |
  
  Domain name: calixto-debian.local

## 4. Customizing the OS

>**Modify the Linux kernel by following the instructions in the Linux wiki**

* [NXP-LINUX-WIKI](https://github.com/eaglelinuxplatform/calixto-nxp-linux/wiki)
  
  > Copy the Kernel image to SD Card
      
      cp calixto_workdir/calixto-nxp-linux/arch/arm/boot/zImage /media/${USER}/rootfs/boot

  > Copy the appropriate dtb file to SD Card

      cp calixto_workdir/calixto-nxp-linux/arch/arm/boot/dts/{KERNL-SRC-DTB} /media/${USER}/rootfs/boot/{TARGET-DTB}
  
   | `KERNL-SRC-DTB` | `TARGET-DTB` |
   | :--- | :--- | 
   | imx6ull-calixto-versa256.dtb | imx6ull-calixto-versa.dtb |
   | imx6ull-calixto-versa512.dtb | imx6ull-calixto-versa.dtb |
   | imx6ull-calixto-versa1024.dtb | imx6ull-calixto-versa.dtb |
   | imx6ull-calixto-tiny256.dtb | imx6ull-calixto-tiny.dtb |
   | imx6ull-calixto-tiny512.dtb | imx6ull-calixto-tiny.dtb |
   | imx6ull-calixto-tiny1024.dtb | imx6ull-calixto-tiny.dtb |

>**Boot the board and use appropriate commands on booted console to Modify the Filesystem packages** 

  | `Command` | `Description` |
  | :--- | :--- | 
  | sudo apt-get update | Updates the package index files |
  | sudo apt-get upgrade | Installs newer versions of the packages |
  | sudo apt-get install <package_name> | Install package |
  | sudo apt-get remove --purge <package_name> | Remove package  |

## 5. Flashing eMMC

>**Insert SD Card into the Host machine and create tarball**

>[!Note]
>
>Following commands should be executed as **root user**. 
     
     cd /media/${USER}/rootfs
>
     sed -i '2d' etc/fstab
>
     sh -c "echo '/dev/mmcblk1p1  /  auto  errors=remount-ro  0  1' >> etc/fstab"
>
     tar -cvf rootfs.tar ./*
>
     mv rootfs.tar etc/
>
     sed -i '2d' etc/fstab
>
     sh -c "echo '/dev/mmcblk0p1  /  auto  errors=remount-ro  0  1' >> etc/fstab"

>**Insert the SD card into the target board and run the flashing script on the booted target board**
  
     cd etc
>
     ./emmc_flasher.sh

>**Reboot the board and Change U-boot environment variable to boot from eMMC**

>[!Note]
>
>Stop the booting process at the U-Boot prompt.

     setenv boot_targets emmc
>
     saveenv
>
     boot