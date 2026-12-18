this repository contains two ways of setting up an NFS server and two clients:

1. manual setup using VirtualBox
2. automated setup using Vagrant

the point of this is to create a small network of machines that are able to share files between them using NFS (Network File Sharing).

the NFS server exports directory /srv/nfs/share
clients mount directory with /mnt/nfs/share

servers:

corpIT_server (manual)
v-corpIT-server (vagrant)

clients:

corpIT_client_1 (manual)
corpIT_client_2 (manual)
v-corpIT-client-1 (vagrant)
v-corpIT-client-2 (vagrant)

1. manual setup:

there are a lot of steps for setting up the manual server/clients, so i wont list them all in detail (check uppgift1.md for a full description) but among other things, it involves cloning an existing vm, configure its ssh and performance settings, installing necessary nfs tools, changing permissions/ownership and setting a mountpoint for the client vm:s.

setting mountpoint:
![setting mountpoint](images/mountpoint.png)

powering up vm:s:
![powering up vm:s](images/powerup.png)

nfs in action:
![sharing in action](images/inaction.png)


2. Vagrant setup:

for the Vagrant setup, i used Visual Studio Code to get a better overview. i downloaded Vagrantfile, wich is the configuration file for the vm:s, picked a suitable box (a set of configurations) for it to use. then i set the vm performance (memory, and number of cpu:s) collectively. individually, i set the names, network types and ip for each vm so that they form a private network. finally i ran the 'vagrant up' command to create the vm:s. 

box setup:
![box setup](images/box.png)

vagrantfile:
![vagrantfile](images/vagrantfile.png)
