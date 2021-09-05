# VirtualBox

> New (Ctrl+N)

### ----- Create Virtual Machine -----
**Expert Mode**

Name: debian10
Machine Folder: C:\Users\User\VirtualBox\VMs   
**Type**: Linux   
**Version**: Debian (64-bit)   
**Memory size**: 1024 MB   
**Hard disk**:  Create a virtual hard disk now   
`Create`

## ----- Create Virtual Hard Disk -----
**File Location:**  C:\Users\User\VirtualBox\VMs\debian\debian.vdi   
**File size:** 30.3 G   
**Hard disk file type:** VDI (VirtualBox Disk Image)   
**Storage on physical hard disk:** Dynamically allocated   
`Create`  
`Settings (Ctrl-S)`  
  
**debian10 - Settings**    
`Storage -> Storage Devices -> Controller: IDE -> Add debian10.iso`   
`Normal Start`   
     
***

# Debian 10: Installation (Bonus)  
`Install`   
> Choose language   
> Access software for a blind person using braille display   
> Configure the keyboard    
> Detect and mount CD-ROM   
> Load installer components from CD   
> Detect network hardware   

### ----- Configure the network----- 
**Hostname**: <user>42   
Domain name: ...   
Root password: ...   
Repeat Root password: ...   
Full name for the new user: ...   
Username for your account: <username>
Choose a password for the new user: ...
   
### ----- Partition disks -----
`Manual`   
SCSI2 (0,0,0) (sda) -33.1 GB ATA VBOX HARDDISK -> `yes`   
     
### ----- Create a new partition ----- ( sd1 )
pri/log 33.1 GB FREE SPACE -> `Create a new partition`   
New partition size: 500M -> `Primary `-> `Beginning`  
    
### ----- Partition settings -----
Use as: Ext4 journaling file system   
Mount point: /boot   
< ----- default values ----- > `Done setting up the partition`   
   
### ----- Configure encrypted volumes ----- ( sda5_crypt )
New partition size: max -> `logical `-> "Do not mount it"   
Create encrypted volumes -> /dev/sda #5   
Erase partition data   
Add password (if not prompt it didn't went well)   
< ----- default values ----- > `Done setting up the partition`
    
    
### ----- Configure the Logical Volume Manager ----- ( sda5_crypt )
Create volume group   
Volume group name : LVMGroup `continue`   
/dev/sda5 `yes`   
    
    
### ----- Create Logical Volume ----- 
Volume group: LVMGroup -> (root; swap; home; var; srv; tmp; var-log) 
----- Partition settings -----

Finish partitioning and write changes to disk `yes`
Install GRUB boot loader

***
# User/groups 

### Users management
#### Add and remove users 
``` Bash
sudo adduser <user>           #'adduser' creates a new its own group and home directory    
sudo userdel --remove <user>  # remove user   
getent passwd <user>          # confirm newuser was created and   
```
#### Change passwords
``` Bash
passwd                        # change password for current user     
sudo passwd <user>            # change password for other user    
sudo chage -l <user>          # confirm password rules    
```
### Groups management
#### Create group

``` Bash
sudo groupadd <group>           # Create a new group
```
#### Assign users to groups

``` Bash
sudo usermod -aG <group> <user>  # Assign user to a group
sudo adduser <username> user42
getent group <group>             # confirm user is in the specified group
groups <user>                    # confirm all groups a user is part of
```                                
#### Delete groups
``` Bash
groupdel mygroup                 # Delete group
getent group | grep mygroup      # Confirm deletion
```
#### Hostname
```Bash
sudo hostnamectl set-hostname linuxconfig #Change hostname
/etc/hosts                                #Edit this file
```

***

# UFW
``` Bash
sudo apt install ufw                  # confirm installation
dpkg -l | grep ufw                    # confirm installation                     
sudo ufw allow ssh                    # Rule for allowing ports         
sudo ufw allow <port>                 # List active rules        
sudo ufw status                                 
sudo ufw enable                       # enable ufw           
sudo systemctl enable ufw             # If ssh is not active at boot run           
sudo ufw delete <allow/deny> <port>   # Delete previous rules           
sudo systemctl status                 # Confirm that ssh is running         
```
***
#Sudo
#### Confirm installation
Enter 'root' mode
```Bash
apt-get install sudo                      # install package
sudo -v                                   # confirm  
sudo --version                            # confirm 
sudo update-alternatives --config editor  # Change visudo text editor
```
#### Sudo group
``` Bash`
sudo usermod -aG <group> <user>           # Assign new user (-a stands for 'add', -G stands for Group)
groups <user>                             # confirm the user is in the group 
getent group sudo                         # confirm the user is in the group
Reboot                                    # confirm it worked
```
##### ERROR! <user> is not in the sudoers file.
```Bash
cp /etc/sudoers /etc/sudoers.orginal      # Backup file
sudo visudo /etc/sudoers                  # Confirm permissions
Logout user and login again               # confirm it worked
```
#### Not writting 'sudo' all the time 
```Bash
sudo -s   # User shell
```
#### Keeping Output/input & sudo logs
```Bash
sudo vim /etc/sudoers.d/defaults
add -> Defaults      passwd_tries=3
add -> Defaults      badpass_message="<custom-error-message>"
sudo mkdir /var/log/sudo                                    # create sudo folder
add -> Defaults     logfile="/var/log/sudo/<filename>"
add -> Defaults     log_input,log_output
add -> Defaults     iolog_dir="/var/log/sudo"               # log of inputs & outputs
add -> Defaults     requiretty                              # enable TTY
add -> Defaults     secure_path="/usr/local/sbin:/usr(...)"
```
#### Check if user have sudo privileges
```Bash
sudo -l 
``` 
***

#SSH
#### Installation
```Bash
sudo apt-get update                    # update packages
sudo apt-get install openssh-server    # install package

#On Debian, the default behavior of OpenSSH server is that it will start automatically as soon as it is installed
```

#### Enable SSH
```Bash
sudo systemctl status ssh (or sshd)                        # confirm that 'ssh' was installed
sudo service ssh status                                    # confirm that ssh is running
sudo systemctl list-unit-files | grep enabled | grep ssh   # confirm that ssh is enabled
sudo systemctl enable ssh                                  # enable ssh                      
```
#### Change ports
```Bash
ss -tulpn | grep <port>            # check if ssh is running
sudo vim /etc/ssh/ssh_config 
change > #port22 > port4242                 
```
#### Disabling Root Login on your SSH server
```Bash
sudo vim /etc/ssh/ssh_config // sudo vim /etc/ssh/sshd_config      # check if ssh is running
change > #PermitRootLogin -> PermitRootLogin no
```

#### Connecting to your SSH server
```Bash
ssh-keygen        # Creating SSH Keys  
hostname -I       # Read IP Address
ip address            
ssh <username>@<ip-address> -p 4242
```

***
#Password Rules
```Bash 
sudo vim /etc/login.defs

change -> PASS_MAX_DAYS   30           # Max nº of days until pass expires
change -> PASS_MIN_DAYS   2            # Min nº of days allowed between pass changes
change -> PASS_WARN_AGE   7            # Nº of days warning before pass expires

sudo apt-get install libpam-pwquality  # install package
sudo vi /etc/pam.d/common-password     # edit configurations file

-> in line 25 add after 'retry=3 ':
    
    retry=3                            # prompt the user 3 times before exiting and returning an error
    minlen= 10                         # password cannot be less than 10 characters
    ucredit=-1                         # at least one uppercase character
    dcredit=-1                         # at least one digit character
    maxrepeat=3                        # a maximum of 3 repeated consecutive characters
    reject_username                    # rejects a password if it contains the username
    difok=7                            # min nº of characters that differ from old password
    enforce_for_root                   # root is not asked for an old password so the checks that compare the old and new password are not performed
```

***

# Script "monitoring.sh"
```Bash
#!/bin/bash

USED_RAM=$(free -m | awk '$1 == "Mem:" {print $3}')
FREE_RAM=$(free -m | awk '$1 == "Mem:" {print $2}')
PRCT_RAM=$(free -m | awk '$1 == "Mem:" {printf("%.2f"), $3/$2*100}')

USED_DISK=$(df -BM | grep mapper | awk '{used += $3} END {print used}')
FREE_DISK=$(df -H  | grep mapper | awk '{free += $2} END {print free}')
PRCT_DISK=$(df -BM | grep mapper | awk '{used += $3 ; free += $2} END {printf "%d", used/free*100}')

LVM=$(lsblk | grep -c "lvm")
LVM1=$(if [ $LVM -eq 0 ]; then echo no; else echo yes; fi)

wall "  #Architecture: $(uname -snrvmo) -->  ( or --all or `-snrvmo` )
        #CPU physical : $(nproc --all)
        #vCPU : $(grep processor /proc/cpuinfo | grep -c processor)
        #Memory Usage: $USED_RAM/${FREE_RAM}MB ($PRCT_RAM%)
        #Disk Usage: $USED_DISK/${FREE_DISK}Gb ($PRCT_DISK%)
        #CPU load: $(top -bn1 | grep '^%Cpu' | awk '{printf("%.1f%%"), $1 + $2}')
        #Last boot: $(who -b | awk '{print $3 " " $4}')
        #LVM use: $LVM1
        #Connexions TCP: $(cat /proc/net/sockstat{,6} | awk '$1 == "TCP:" {print $3}') ESTABLISHED
        #User log: $(users | wc -w)
        #Network: IP $(hostname -I)$(ip link show | awk '$1 == "link/ether" {print "("$2")"}')
        #Sudo : $ journalctl _COMM=sudo | grep "COMMAND" | wc -l 
"
```

***
# Cron configuration 

```Bash
$ sudo crontab -u root -e                                             # crontab - Schedules commands execution at Specified time or time interval
# m h  dom mon dow   command   ->  */10 * * * * sh /path/to/script    
$ readlink -f monitoring.sh                                           # Find path for a specific file
$ sudo crontab -u root -l                                             # To List other user crontab entries
$ sudo /etc/init.d/cron stop                                          #  Stop script from running without changing cron configuration
$ systemctl restart crond.service                                     
 
```

### Other useful commands:

uname - print system information
-a, --all
-s, --kernel-name
-n, --nodename
-r, --kernel-release
-v, --kernel-version
-m, --machine
-o, --operating-system

nproc - print the number of processing units available   
/proc/cpuinfo: collection of CPU and system architecture dependent items    
free - Display amount of free and used memory in the system (-m in mebibytes)    
df - report file system disk space usage    
top -bn1 - top receives info permanently. '-b' "Starts top in Batch mode, which could be useful for sending output from top to other programs or to a file. In this mode, top will not accept input and runs until the iterations limit you've 
set with '-n' command-line option or until killed." '-n1' defines the number of iterations to one.   
who - show who is logged on ( -b time of last system boot )   

lsblk                         - See partitions
less /etc/group               - See all groups
who                           - List active sessions
ps -u <user>                  - List the processes the 
                                   specified user is running
top -U <user>                 - Same as before with more info
dpkg -l | grep <package>      - Details about installed packages

 
#### Installed packages
-> openssh-server - secure shell (SSH) server, for secure access from remote machines
-> sudo - Provide limited super user privileges to specific users
-> ufw - program for managing a Netfilter firewall
-> libpam-pwquality - PAM module to check password strenght


































