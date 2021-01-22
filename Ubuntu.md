# Ubuntu Cheat Sheet

## Forensics Questions
1. Googling is nice but if you can't figure it out I can do them.

## Terminal Commands (Control + Shift + T)
* HELPFUL TIP: When entering a file, use 'Control + W' and type to search for what you are looking for. If it's not what you're looking for, use 'Control + W' again without typing again to go to the next match of the search.
1. Update and upgrade: `sudo apt update && sudo apt upgrade`
2. Network Security (NOTE: Not alll will work but some should. The reason is because the difference in Ubuntu versions)
> * Enable firewall: `sudo ufw enable`
> * Enable syn cookie protection: `sudo sysctl -n net.ipv4.tcp_syncookies`
> * Disable IP forwarding: `echo 0 | sudo tee /proc/sys/net/ipv4/ip_forward`
3. SSH Security
> Enter ssh file: `sudo nano /etc/ssh/sshd_config`
> > * Find `PermitRootLogin` and set it to 'no'
> > * Find `Port` and change it to anything other than 22
> > * Find `Protocol` and change it to 2
4. Remove Unnecessary Programs (NOTE: Not all programs may exist but remove them regardless - unless **NO** in README)
> Samba: `sudo apt purge samba*`
> Vsftpd: `sudo apt purge vsftpd`
> FTP: `sudo apt purge ftp`
> TELNET `sudo apt purge telnet`
5. Changing Passwords and Policies (REBOOT AFTER)
> Expiration
> * Enter file: `sudo nano /etc/login.defs`
> > * Find `PASS_MIN_DAYS` and change it to `7`
> > * Find `PASS_MAX_DAYS` and change it to `90`
> > * Find `PASS_WARN_AGE` and change it to `14`
> * Enter file: `sudo nano /etc/pam.d/common-password`
> > * Add `minlen=8` and `remember=5` to the end of the line that has `pam_unix.so` in it.
> > * I haven't tried [THIS LINK](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/7/html/security_guide/chap-hardening_your_system_with_tools_and_services) but it might have useful info.
> Change a users' password: `sudo passwd [username]`
> Change root password: `sudo passwd`
6. [THIS LINK](https://drive.google.com/drive/folders/1bN8HY3F9xt2pASdjHNsCF36srM7laXOb?usp=sharing) has a slideshow and a LARGE table of linux commands
7. To search for a specific file extension and delete it `sudo find . -type f -iname \*.(file extension) -delete`
8. To see all processes running: `ps -ef` --> to search for a specific word or phrase in this command `ps -ef | grep [word or phrase]`

## GUI
1. Settings
> * In settings go to users and unlock it to make changes then delete, add, or change users based on the README.
> * In settings go to updates and make sure it updates daily
2. Other
> * Secure Firefox (just like Windows)

