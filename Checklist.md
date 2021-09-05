

### ----- SYSTEM-----
* script display info every 10 minutes
* No graphical environment at launch
* Password request before connection to the machine
* Connect with a user (not root) with strong password
* UFW service is started
* SSH service is started
* Check OS is debian (10) or CentOS

### ----- USER -----
* user must have been created
* user belongs to the 'sudo' and 'user42' groups
* Create new user 
* A "strong policy" password must be required
* Create a group named 'evaluating'
* Assign new user to 'evaluating' group

### ----- HOSTNAME & PARTITIONS -----
* Check hostname of the machine (user42)
* Hostname must be alterable (restart; confirm alteration and restore to the original)
* View partitions in the virtual machine
* Confirm they are correct

### ----- SUDO -----
* 'sudo' must be properly installed
* Assign new user to 'sudo' group
* strong configuration for your sudo group

### ----- UFW -----
* 'UFW' must be properly installed
* "UFW" works properly
* List active rules 
* Rule for port 4242 must exist
* Add new rule to open port 8080
* Confirm port was added
* Delete the 8080 rule

### ----- SSH -----
* 'SSH' must be properly installed
* 'SSH' works properly
* 'SSH' must only use port 4242
* Use SSH to login with new user (key or password)
* Not possible to connect using SSH as root

### ----- SCRIPT-----
* Setup the script so it runs every 10 minutes from when the server starts
* Change it to run every minute (with dynamic values)
* Make script stop when the server has started up (without modifying the script itself)
* Restart the server and confirm that the script still exists at the same place and that rights have remained unchanged and has not been modified 

### ----- BONUS -----
* Setting partitions
* Setting WordPress
* Free choice service (NGINX and Apache2 prohibited)
* Verify and test the extra services
 
