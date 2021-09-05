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
$ sudo adduser <user>           #'adduser' creates a new its own group and home directory    
$ sudo userdel --remove <user>  # remove user   
$ getent passwd <user>          # confirm newuser was created and   
```
#### Change passwords
``` Bash
$ passwd                        # change password for current user     
$ sudo passwd <user>            # change password for other user    
$ sudo chage -l <user>          # confirm password rules    
```
### Groups management
#### Create group
`$sudo groupadd <group>`           # Create a new group
#### Assign users to groups
``` Bash
$ sudo usermod -aG <group> <user>  # Assign user to a group
$ sudo adduser <username> user42
$ getent group <group>             # confirm user is in the specified group
$ groups <user>                    # confirm all groups a user is part of
```                                
#### Delete groups
``` Bash
$ groupdel mygroup                 # Delete group
$ getent group | grep mygroup      # Confirm deletion
```












confirm user is in the specified group
confirm all groups a user is part of


Delete group
Confirm deletion

***

# UFW
``` Bash
$ sudo apt install ufw                  # confirm installation
$ dpkg -l | grep ufw                    # confirm installation                     
$ sudo ufw allow ssh                    # Rule for allowing ports         
$ sudo ufw allow <port>                 # List active rules        
$ sudo ufw status                                 
$ sudo ufw enable                       # enable ufw           
$ sudo systemctl enable ufw             # If ssh is not active at boot run           
$ sudo ufw delete <allow/deny> <port>   # Delete previous rules           
$ sudo systemctl status                  # Confirm that ssh is running         
```






