# Contents

- [Prep Script](#prepscript)
- [Configure VM](#configure)
- [Enter Root](#root)
- [Check Prerequisites](#prereq)
- [Partition Drive](#partition)
- [Mount Partitions](#mount)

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
The script will print out the IP address you would use to connect via ssh
```
ip= ifconfig | grep "inet "|awk '{print $2}'
echo "$ip"
```
Would then display a template on how you would connect to the system and the credentials needed to get access.
```
echo "ssh -p 2222 liveuser@ip"
echo "liveuser pass: root"
```