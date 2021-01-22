# Ubuntu Cheat Sheet

## Forensics Questions
1. Googling is nice

## Terminal Commands (Control + Shift + T)
1. Update and upgrade: `sudo apt update && sudo apt upgrade`
2. Network Security (NOTE: Not alll will work but some should. The reason is because the difference in Ubuntu versions)
> * Enable firewall: `sudo ufw enable`
> * Enable syn cookie protection: `sudo sysctl -n net.ipv4.tcp_syncookies`
> * Disable IP forwarding: `echo 0 | sudo tee /proc/sys/net/ipv4/ip_forward`
3. SSH Security
> Enter ssh file: `sudo nano /etc/ssh/sshd_config`
> > * Find 'PermitRootLogin' and set it to 'no'
> > * Find 'Port' and change it to anything other than 22
> > * Find 'Protocol' and change it to 2
4. Remove Unnecessary Programs (NOTE: Not all programs may exist but remove them regardless - unless **NO** in README)
> Samba: `sudo apt purge samba*`
> Vsftpd: `sudo apt purge vsftpd`
> FTP: `sudo apt purge ftp`
> TELNET `sudo apt purge telnet`
5. Changing Passwords and Policies
> Expiration
> Enter file: `sudo nano /etc/login.defs`
> > Find 'PASS_MIN_DAYS' and change it to '7'


## GUI
1. Users
> In settings go to users and unlock it to make changes then delete, add, or change users based on the README.


