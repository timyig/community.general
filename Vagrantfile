# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Ubuntu 24.04 VM Server
  config.vm.define "ubuntu24", primary: true do |server|
    server.vm.box = "cloud-image/ubuntu-24.04"
    server.vm.hostname = "vagrant-ubuntu24"
    server.vm.box_version = "20260307.0.0"
    server.vm.disk :disk, size: "20GB", primary: true
    server.vm.provider "libvirt" do |lv|
      lv.memory = "2048"
      lv.cpus = "2"
      lv.machine_virtual_size = 20
    end

    server.vm.synced_folder "./", "/home/vagrant/flatpak_module", create: true

    server.vm.provision "shell", inline: <<-SHELL
      # Resize the root filesystem to use full disk
      echo "🔧 Resizing root partition..."
      sudo apt update && sudo apt install -y cloud-guest-utils
      # Find the disk device and partition number for the root filesystem
      ROOT_PART=$(df / | tail -1 | awk '{print $1}')
      DISK_DEV=$(echo $ROOT_PART | sed 's/[0-9]*$//' | sed 's/p$//')
      PART_NUM=$(echo $ROOT_PART | grep -o '[0-9]*$')

      echo "Detected root partition: $ROOT_PART, Disk: $DISK_DEV, Partition: $PART_NUM"
      sudo growpart $DISK_DEV $PART_NUM || echo "growpart failed or partition already resized"
      sudo resize2fs $ROOT_PART
      # Configure user environment
      sudo chsh -s /bin/bash
      sudo chown -R vagrant:vagrant /home/vagrant/flatpak_module
      sudo apt install -y flatpak
      sudo -u vagrant bash <<'EOF'
        flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
        flatpak install --user flathub org.gottcode.NovProg -y
      EOF
    SHELL
  end
end
