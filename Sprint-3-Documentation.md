# Tasks
## Create an Alexa user and install Alexa
* This process was similar to my [[Project 2 Alexa Setup]] except using a user named alexa with sudo privileges.
* After install I tested to make sure the sample app worked and it did.

## Hardening Script
Rather than harden a user by hand and leave room for less reproducibility I decided to create a simple bash script to automate the process. Full script available [here](https://github.com/colinChamp/Capstone/blob/master/scripts/lockdown.sh).

### Safe code stuff
In an effort the make the script as nice as possible I added some simple if statements to make the script run nicer for others.
* Safe part 1 - making sure the script is run as root so commands work
```
if [ `whoami` != root ]; then
	echo "Run this script as root or with sudo"
	exit
fi
```
* Safe part 2 - using the alexa user specifically
```
USER=$(echo $SUDO_USER)

# Moves to working directory
cd /home/$USER/
```
* Safe part 3 - creating .bash_profile if it does not already exist
```
if [ -f .bash_profile ]; then
	echo ".bash_profile already exists, skipping creation."
else
	echo ".bash_profile does not exist, creating it."
	touch .bash_profile
	echo "if [ -f ~/.bashrc ]; then" >> .bash_profile
	echo "        . ~/.bashrc" >> .bash_profile
	echo "fi" >> .bash_profile
	echo ".bash_profile created successfully"
fi
```

### Disable `export` in Linux
* Simple one liner here
`echo "alias export='printf \"Permission Denied\n\"'" >> .bashrc`

### Disable editing of .bashrc and .bash_profile
* This requires quite a bit of stuff to do so lets go through it all
* File permissions - disabling write access for .bashrc and .bash_profile and disabling chmod
* This disables removing the disabling of `export` from above
```
echo "alias chmod='printf \"Permission Denied\n\"'" >> .bashrc
chmod 444 .bashrc
chown root:root .bashrc
chmod 444 .bash_profile
chown root:root .bash_profile
```
* Text editors - text editors like vim can ignore file permissions if the user who invoked them have write access in the directory
* Only way to prevent this and continue allowing write access in /home/$USER/ is to disable all text editors
```
echo "alias nano='printf \"Permission Denied\n\"'" >> .bashrc
echo "alias emacs='printf \"Permission Denied\n\"'" >> .bashrc
echo "alias pico='printf \"Permission Denied\n\"'" >> .bashrc
echo "alias sed='printf \"Permission Denied\n\"'" >> .bashrc
echo "alias vi='printf \"Permission Denied\n\"'" >> .bashrc
echo "alias vim='printf \"Permission Denied\n\"'" >> .bashrc
```

### Disable ssh access for alexa
* Not exactly needed but an extra security measure is disabling direct ssh access.
```
echo "DenyUsers $USER" >> /etc/ssh/sshd_config
systemctl restart sshd
```

### Remove sudo privileges from alexa
* Another one liner here `deluser $USER sudo`
* Notably the user will maintain sudo privileges until the active session is closed, so far I have not found a way to mitigate this besides logging out and logging back into the user

### Apply changes
* Yet another some liner to apply the edits to .bashrc to the active session `su - $USER -c "source /home/$USER/.bashrc"`
* An alternative is to log out of and log back into the alexa user

## Things that didn't quite work`
* Initially I wanted to also change the default shell for alexa to rbash, which is the restricted version of bash with `chsh -s /bin/rbash $USER`
* However rbash disables usage of `cd` which is needed for the `startsample.sh` script
* That script of course could be modified to not use cd but I decided to leave it for reproducibility purposes.
