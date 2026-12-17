Vagrant.configure("2") do |config|
      config.vm.box = "oraclelinux/9"
      config.vm.box_url = "https://oracle.github.io/vagrant-projects/boxes/oraclelinux/9.json"
     
      config.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
    end

  config.vm.synced_folder ".", "/vagrant", disabled:  true

      config.vm.define "v-corpIT-server" do |s|
        s.vm.hostname = "v-corpIT-server"
        s.vm.network "private_network", ip: "192.168.56.10"
      end
      config.vm.define "v1-corpIT-client" do |s|
        s.vm.hostname = "v1-corpIT-client"
        s.vm.network "private_network", ip: "192.168.56.11"
      end
      config.vm.define "v2-corpIT-client" do |s|
        s.vm.hostname = "v2-corpIT-client"
        s.vm.network "private_network", ip: "192.168.56.12"     
      end
    end   