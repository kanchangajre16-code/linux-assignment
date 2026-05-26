#linux asignment
##commands
#file and directory commands
-pwd
-ls
-cd
-mkdir
-touch
-rm
-cp
-mv
-clear
-rmdir
#user management 
-whoami
-id
-adduser
-passwd
-su
-sudo
-man
#file permissions
-r
-w
-x
-chmod
-chown
-ls -l
#networking commands
-ping
-ip a
-ifconfig
-netstat
-hostname
-curl
#process management commands
-ps
-ps aux
-top
-htop
-kill
-killall
-jobs
#package installation commands
-apt update
-apt upgrade
-apt install
-apt remove
-apt search
## shell scripts
##file backup
#!/bin/bash

# File Backup Script

cp important.txt important_backup.txt

echo "Backup created successfully"
##folder creation
#!/bin/bash

# Folder Creation Script

mkdir Projects
mkdir Assignments
mkdir Notes

echo "Folders created successfully"
##system information display 
#!/bin/bash

# System Information Script

echo "System Information"
echo "------------------"

echo "Operating System:"
uname -o

echo ""

echo "Kernel Version:"
uname -r

echo ""

echo "Current User:"
whoami

echo ""

echo "Current Directory:"
pwd

echo ""

echo "Date and Time:"
date
##CPU and memory monitoring script
#!/bin/bash

# CPU and Memory Monitoring Script

echo "CPU Information"
echo "---------------"

top -bn1 | head -5

echo ""

echo "Memory Information"
echo "------------------"

free -m
## linux development tools
-gcc
-gdb
-make
-vim/nano
-git
-valgrind
