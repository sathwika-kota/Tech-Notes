![[linuxConfig's/images/000 Linux fileSystem]]

| Color         | Meaning                                           |                                                    |                                             |
| ------------- | ------------------------------------------------- | -------------------------------------------------- | ------------------------------------------- |
| 🔵 **Blue**   | Directory (folder)                                |                                                    |                                             |
| 🟢 **Green**  | Executable (program/script)                       |                                                    |                                             |
| ⚪ **White**   | Normal file (text, config, etc.)                  |                                                    |                                             |
| 🔷 **Cyan**   | Symbolic link (shortcut)                          |                                                    |                                             |
| 🟡 **Yellow** | Special file / permissions (setuid, device, etc.) |                                                    |                                             |
| 🔴 **Red**    | Archive or broken link (depends on theme)         |                                                    |                                             |
| purple        | Inter process Commmunication                      |                                                    |                                             |


| Directory | Meaning                                                 | Mainly contains                                                                                       | Examples                                    |
| --------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `/bin`    | **Binaries**                                            | Essential commands for normal users and the system                                                    | `ls`, `cp`, `mv`, `cat`, `mkdir`, `rm`      |
| `/sbin`   | **System binaries**                                     | Commands mainly for **system administration**                                                         | `mount`, `fsck`, `ip`, `shutdown`, `reboot` |
| `/boot`   | Contains files needed to **start/boot Linux**           |                                                                                                       | 🚀 **Starting Linux**                       |
| `/root`   | The **home directory of the root (administrator) user** | personal files                                                                                        | 👑 **Admin's home**                         |
| /home     | for normal users                                        | personal files                                                                                        |                                             |
| /proc     |                                                         | Running processes/kernel info                                                                         | `/proc/cpuinfo`, `/proc/meminfo`            |
| /run      |                                                         | "What does this running service need right now?"                                                      |                                             |
| /srv      |                                                         | is intended to store **data that your computer provides to other computers/users through a service**. |                                             |
| /var      |                                                         | Data that changes frequently while the system runs                                                    | Logs, caches, package databases             |
| /sys      |                                                         | Live information about hardware and the Linux kernel                                                  | CPU, USB, disks, devices                    |


`Systemd`  = *systemd as the manager of your entire Linux system**.

When you turn on your computer, Linux has to do a huge number of things:

- Start the kernel
- Start networking
- Start your display manager
- Start Bluetooth
- Start audio
- Mount disks
- Start background services
- Keep those services running
- Stop everything properly when you shut down

`journalctl` = It is the command you use to **view logs collected by `systemd`**.