1. cloned an existing vm to HDD and registered it to VirtualBox:

vbox clonevm "oracle_linux2" --name=corpIT_server --basefolder "D:/" --register

2. started vm and logged on to check ip:

vbox startvm "corpIT_server"

(in GUI terminal)
ip a

3. ssh:d into vm and configured ssh settings:

vbox startvm --type headless
ssh jakob@<ip>
sudo vim /etc/ssh/sshd_config
(password id "no" --> "yes")

(in Git Bash)
ssh-copy-id jakob@<ip>
vim ~/.ssh/config
Host corpIT_server
    HostName <ip>
    User jakob
    Port 22

4. nerfed vm performance, setup headless mode and verified settings: 

vbox modifyvm "oracle_linux_nfs_server" --memory 1024 --cpus 1 --vram 16
modifyvm "oracle_linux_nfs_server" --graphicscontroller vmsvga --accelerate3d off
vbox showvminfo "corpIT_server" | grep -Ei 'memory|cpus|vram'

5. 



