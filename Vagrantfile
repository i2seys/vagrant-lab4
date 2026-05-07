Vagrant.configure("2") do |config| # Версия Vagrant конфигурации 2
  # Базовый образ: Ubuntu 22.04 LTS
  config.vm.box = "ubuntu/jammy64"

  # Общие папки через NFS
  config.vm.synced_folder "./shared", "/vagrant_shared", type: "nfs"

  # Создание 3 виртуальных машин
  (1..3).each do |i|
    config.vm.define "vm#{i}" do |vm|
      vm.vm.hostname = "ubuntu-vm#{i}"
      
      # Сеть: private_network для доступа с хоста - ip захардкожены для простоты
	  vm.vm.network "private_network", ip: "192.168.56.10#{i}"

      # Провижининг: копирование локального файла в гостевую ОС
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