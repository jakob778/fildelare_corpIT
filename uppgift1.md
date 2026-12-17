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

vbox modifyvm "corpIT_server" --memory 1024 --cpus 1 --vram 16
modifyvm "corpIT_server" --graphicscontroller vmsvga --accelerate3d off
vbox showvminfo "corpIT_server" | grep -Ei 'memory|cpus|vram'

5. repeated steps 1-3 for corpIT_client_1 and corpIT_client_2

6. removed graphical login and installed nfs utils on server:

sudo systemctl set-default multi-user.target
sudo dnf install -y nfs-utils
sudo systemctl enable --now corpIT_server

7. created share folder and changed ownership so i can write to it:

sudo mkdir -p /srv/nfs/share
sudo chown $USER:$USER /srv/nfs/share

8. added the client ip:s to allowed connections in exports file, so they get read-write by default, changes get confirmed when they have been saved, and no checks so that changes can be made a bit smoother and with less server work.

/srv/nfs/share <corpIT_client_1_ip>/24(rw,sync,no_subtree_check)
/srv/nfs/share <corpIT_client_2_ip>/24(rw,sync,no_subtree_check)

then exported the changes:

sudo exportfs -ra
sudo exportfs -v (to verify)

9. added exception to the firewall for the nfs service:

sudo firewall-cmd --permanent --add-service=nfs
sudo firewall-cmd --reload
sudo firewall-cmd --info-service=nfs

10. installed and mounted nfs in clients:

sudo dnf install -y nfs-utils
sudo mkdir -p /mnt/nfs/share
sudo mount -t nfs <corpIT_server_ip>:/srv/nfs/share /mnt/nfs/share

in etc/fstab:

<corpIT_server_ip>:/srv/nfs/share  /mnt/nfs/share  nfs  defaults,_netdev  0  0



11. added group nfsusers and put my user in the group, in clients and server:

sudo groupadd -g 2000 nfsusers
sudo usermod -aG nfsusers jakob

then in server, set nfusers as owner, permissions, and made sure subdirectories in /share get the permissions of the group:

sudo chgrp -R nfsusers /srv/nfs/share
sudo chmod -R 775 /srv/nfs/share
sudo chmod g+s share


now the server and clients are set up and work as intended.
