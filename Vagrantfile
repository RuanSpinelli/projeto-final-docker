# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  
  # Configuração da máquina Master
  config.vm.define "master" do |master|
    master.vm.box = "ubuntu/focal64"
    master.vm.hostname = "master"
    master.vm.network "private_network", ip: "192.168.56.10"
    master.vm.provider "virtualbox" do |vb|
      vb.name = "master-swarm"
      vb.memory = "1024"
      vb.cpus = 1
    end
    master.vm.provision "shell", path: "docker.sh"
    master.vm.provision "shell", inline: <<-SHELL
      # Inicializar o Swarm como manager
      sudo docker swarm init --advertise-addr 192.168.56.10
      # Salvar o token de worker para arquivo
      sudo docker swarm join-token -q worker > /vagrant/worker_token.txt
    SHELL
  end

  # Configuração da máquina Node01
  config.vm.define "node01" do |node01|
    node01.vm.box = "ubuntu/focal64"
    node01.vm.hostname = "node01"
    node01.vm.network "private_network", ip: "192.168.56.11"
    node01.vm.provider "virtualbox" do |vb|
      vb.name = "node01-swarm"
      vb.memory = "1024"
      vb.cpus = 1
    end
    node01.vm.provision "shell", path: "docker.sh"
    node01.vm.provision "shell", inline: <<-SHELL
      # Aguardar o arquivo de token ser criado
      sleep 10
      # Juntar-se ao cluster como worker
      TOKEN=$(cat /vagrant/worker_token.txt)
      sudo docker swarm join --token $TOKEN 192.168.56.10:2377
    SHELL
  end

  # Configuração da máquina Node02
  config.vm.define "node02" do |node02|
    node02.vm.box = "ubuntu/focal64"
    node02.vm.hostname = "node02"
    node02.vm.network "private_network", ip: "192.168.56.12"
    node02.vm.provider "virtualbox" do |vb|
      vb.name = "node02-swarm"
      vb.memory = "1024"
      vb.cpus = 1
    end
    node02.vm.provision "shell", path: "docker.sh"
    node02.vm.provision "shell", inline: <<-SHELL
      sleep 15
      TOKEN=$(cat /vagrant/worker_token.txt)
      sudo docker swarm join --token $TOKEN 192.168.56.10:2377
    SHELL
  end

  # Configuração da máquina Node03
  config.vm.define "node03" do |node03|
    node03.vm.box = "ubuntu/focal64"
    node03.vm.hostname = "node03"
    node03.vm.network "private_network", ip: "192.168.56.13"
    node03.vm.provider "virtualbox" do |vb|
      vb.name = "node03-swarm"
      vb.memory = "1024"
      vb.cpus = 1
    end
    node03.vm.provision "shell", path: "docker.sh"
    node03.vm.provision "shell", inline: <<-SHELL
      sleep 20
      TOKEN=$(cat /vagrant/worker_token.txt)
      sudo docker swarm join --token $TOKEN 192.168.56.10:2377
    SHELL
  end

end
