# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Базовый образ: Ubuntu 22.04 LTS
  config.vm.box = "ubuntu/jammy64"

  # Общие папки через NFS
  config.vm.synced_folder "./shared", "/vagrant_shared",
    type: "nfs", 
	create: true, 
	nfs_udp: false, 
	mount_options: ['rw,async,fsc,nolock,tcp,hard']

  # Создание 3 виртуальных машин
  (1..3).each do |i|
    config.vm.define "vm#{i}" do |vm|
      vm.vm.hostname = "ubuntu-vm#{i}"
      
      # Сеть: статические IP
      vm.vm.network "private_network", ip: "192.168.56.10#{i}"

      # Провижининг: копирование файла
      vm.vm.provision "file", source: "test.txt", destination: "/home/vagrant/test_provisioned.txt"

      # Настройки VirtualBox
      vm.vm.provider "virtualbox" do |vb|
        vb.name = "lab4-vm#{i}"
        vb.memory = 1024
        vb.cpus = 1
        vb.gui = false
      end
    end
  end
end