1. run 

vagrant init

to get Vagrantfile, it is used to configure the type of vm you want. here you pick a box with predefined vm settings:

```ruby
Vagrant.configure("2") do |config|
      config.vm.box = "oraclelinux/9"
      config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/9.json"
```
then you need to give instructions to your virtual machine program so it knows how much memory and number of cpus to use for these new vm:s:

 ```ruby 
 config.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
  end
```
then you might want to disable file synchronization between project folder on the host computer and /vagrant directory in the vm:

```ruby
config.vm.synced_folder ".", "/vagrant", disabled:  true
```
then to define vm name, hostname for ssh, network type and ip:

```ruby
 config.vm.define "v_corpIT_server" do |s|
        s.vm.hostname = "v_corpIT_server"
        s.vm.network "private_network", ip: "192.168.56.10"
```
these three lines can be copied and used again if you want more than one vm, wich i do. just pick a unique name and ip for each vm, as long as the first 8 numbers in the ip adress are the same they will belong to the same subnet:

```ruby
config.vm.define "v1_corpIT_client" do |s|
        s.vm.hostname = "v1_corpIT_client"
        s.vm.network "private_network", ip: "192.168.56.11"

config.vm.define "v2_corpIT_client" do |s|
        s.vm.hostname = "v2_corpIT_client"
        s.vm.network "private_network", ip: "192.168.56.12"
```

2. make a .gitignore file to ignore .vagrant and anything else you want it to ignore

3. to create the vm:s, run:

vagrant up

to check if they are up and running:

vagrant status

and to ssh into them:

vagrant ssh <vm_name>
