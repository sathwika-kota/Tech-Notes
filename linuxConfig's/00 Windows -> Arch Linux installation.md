### Create a Boot-able USB 

Go To Arch Linux website -> Downloads -> Choose the closest mirror -> Download the latest ISO file -> Download Rufus -> Connect USB ->  
- Select  boot Selection = archlinux.iso then "select" dropdown menu u get the green tick mark
- Select partition Schema = GPT 
- target System = UEFI (non CSM)
->  Start -> OK

### Booting the System in BIOS mood
 
Turn off u r pc (reboot) & press (f10 / esc continuously) `(or)`  hold shift+restart (u'll get into windows Option menu)  ->  click on "Trouble Shooting"   ->  Advanced Options 
 ->  UEFI (Fimware settings)  ->  Restart into Bios  ->  f10  ->  Boot-Options  ->  "Enable" -USB Boot  ->  in UEFI order Keep USB as Primary  ->  "Disable" secure Boot  ->  Save Changes & Exit  ->  Now System Will Boot into Arch from USB Drive 
 [[AdvancedOptions.jpg]]
 [[TroubleShooting.jpg]]

setfont ter -132n  ->  ping -C 5 google.com (if packets displayed u r connected to internet) else ->  iwctl(enter the iwt shell mode)  ->   device list  -> look for wlan0  = on -> if not on "On" enable it by station wlan0 get-networks -> Station wlan0 connect "NETWORK_NAME"   ->  it will ask for password  ->  enter "PASSWORD"  -> connection successful then no output ->  exit ( exiting the [iwt] shell Mode)  ->  ping -C 5 google.com  (press "ctrl + c" to stop the flow of packages)  

### Formatting drive & prepare it for Arch Linux installation

lsblk (To view list of all connected devices )   -> you will see something like this   
[[lsblk.webp]]  ( u can also use "fdisk -1") to see more about drives i.e( SDB / SDA) also nvme0
Once u confirm the correct drive => gdisk /dev/nvme0n1 press enter  ->  command(? for help): X (press X to enter the expert mode)  ->  command(? for help): Z (press Z to erase drive then next "Y" to confirm )  ->  lsblk  (now at this point nvme01 must be  brand new )   

```
sda 
  |
  -> sda1
nvme01 => No partiontions  
```

### Synchronizing package Databases

pacman -Sy (to synchronize package database)  ->  pacman -S archlinux-keyring  (It updates the “trust system” that proves packages are real and not hacked)  ->   pacman -S archinstall ( **Arch Linux’s official guided installer tool** called **archinstall**.)
->  archinstall (run this script ) "u'll open a window for configuration. use arrow keys for nav. option  -> 

|Step Area|Option / Action|What to Select / Do|Notes|
|---|---|---|---|
|Language|Archinstall language|English (US)|Default|
|Locale|Keyboard layout|US||
|Locale|Locale language|en_US.UTF-8||
|Locale|Locale encoding|UTF-8||
##### Disk Configuration & Partitioning

diskConfigurstion  ->  partioning  -> select " use a best-effort partition default layout "  -> select path  (can do that by using space bar or tab )in my case its nvme0n1 -> or if u choose sda it will be installed in pendrive  ->   btrfs  -> for subvolumes - press "Yes"  -> for compression - "use  compression"  -> then select Bootloader - System-Boot(default) -> Hostname : Archlinux  -> set password for root user -> user Account  -> give username & password for "Superuser" -yes  -> confirm & exit -> profile(select)  -> type  -> Desktop  ->"Choosed KDE plasma"  -> select  'Graphic drivers accordingly'  -> then Greeter -sddm -> back   -> audio - "Pipewire"  -> kernels -linux(default) ->select network configuration -Use NetworkManger(..) -> Additional packages  -> simply press '/packagename' & press tab to select it "ctrl + /" to type the package name(fastfetch , git , hop , nano, dolphin)  -> select Timezone  ->Now check all the options and "save  configuration" then press "install".  -> Now archscript will do install all the changes .  -> Now u'll see the prompt to perform "post installation steps" like  would you like to donext? > Exit archlinux >reboot system > Chroot into installation for past-installation configuration  -> select this 3rd option chroot  ->now u will see like this [root@archlinuxiso/] -> type fastfetch , htop  -> 

Now its time to install Some "GUI application"  -> sudo pacman -Syyu  -> pacman -S firefox libreoffice-fresh spectacle gwenview power-profiles-daemon wget curl make cmake gcc cargo vim flatpak  -> exit ( u exit chroot)  -> lsblk (TO UNMOUNT) -> root@archiso~# unmount -lR /mnt  -> lsblk  ->shutdown now -> now remove the USB (eject)  -> " yoooo Arch is installed "

Now open up & login choose plasma (wayland)   -> now u r inside plasma evn