# Contents

- [Prep Script](#prep-script)
- [Configure VM](#configure-vm)
- [Enter Root](#enter-root)
- [Check Prerequisites](#check-prerequisites)
- [Partition Drive](#partition-drive)
- [Mount Partitions](#mount-partition)

# Prep Script
The prep script is made to configure the specified system to ensure it will have everything needed to build Linux From Scratch.
```
*********************************
******** LFS  Prep Script *******
*********************************

1. Configure VM
2. Enter Root
3. Check Prerequisites
4. Partition Drive
5. Mount Partitions
6. Return to Installer
```

# Configure VM
Here is everything that is written within the first option...
```
sudo pacman -Syy
echo 'y' | sudo pacman -S rxvt-unicode
sudo systemctl start sshd
ip= ifconfig | grep "inet "|awk '{print $2}'
echo "You can now SSH. Here are your local IPs"
echo "$ip"
echo "ssh -p 2222 liveuser@ip"
echo "liveuser pass: root"
        if [ "$EUID" -ne 0 ]
            then echo "Please run as root"
            
        fi
```

The script starts by ensuring the package manager is up to date.
```
sudo pacman -Syy
```
Will then install rxvt-unicode to the system. My terminal is rxvt-unicode so I need such if I was to ssh into the system I am building LFS on.

```
echo 'y' | sudo pacman -S rxvt-unicode
```
Will then enable ssh to access the system from another device.
```
sudo systemctl start sshd
```
Print's out the IP address needed to connect via ssh
```
ip= ifconfig | grep "inet "|awk '{print $2}'
echo "$ip"
```
Display's a template on how to connect to the system and the credentials needed to get access.
```
echo "ssh -p 2222 liveuser@ip"
echo "liveuser pass: root"
```
Prompt's for user to enter root after all configuration is completed
```
if [ "$EUID" -ne 0 ]
   then echo "Please run as root"
            
fi
```
# Enter Root
A menu will display asking if you would like to configure root or enter as root.
```
1. Configure Root
2. Enter Root
3. Return to Prep Script    
```
By selecting "Configure Root", the script will emit your current path and change the root password to root. Will then enter you as root. The reason for "sudo su" being specified twice is due to you having to leave the root environment to rerun ".bashrc" to allow certain variables to be defined later when configured.
```
WARNING: You will need to rerun the script
Here is your current path:
echo "$PATH"
sleep 3
( echo 'root' ; echo 'root' ) | passwd
sudo su
sudo su
```
Selecting "Enter Root" would skip changing the password to root and enter you straight into the root environment.
```
sudo su
sudo su
```
# Check Prerequisites
The script will call another script to then check if the system has all the needed tools to continue building Linux From Scratch. Here is that [list](https://www.linuxfromscratch.org/lfs/view/stable/chapter02/hostreqs.html) showing all the system requirements.
```
. prereq.sh
```
# Partition Drive
Here is everything written within the 4th option...
```
        fdisk -l
        echo "What drive are we working with?"
        read device
        echo "Are you sure you want to format $device ? [y/n]"
        read erase
        if [[ $erase == "y" ]]; then
        echo "This will take a minute depending on size."
        shred -n 5 -vz $device
        mkfs.ext4 "$device"
        echo "Will now partition the drive"
        ( echo 'n' ; echo 'p' ; echo '1' ; echo '2048' ; echo '+1G' ; echo 't' ; echo '82' ; echo 'w' ) | fdisk "$device"
        ( echo 'n' ; echo 'p' ; echo '2' ; echo ' ' ; echo ' ' ; echo 'y' ; echo 'w' ) | fdisk "$device"
        mkfs -v -t ext4 ${device}2
        mkswap ${device}1
        fdisk -l
        echo "for drive $device you should see 2 partitions "
        sleep 3
        elif [[ $erase == "n" ]]; then
        echo "Returning to Menu"
        fi
```