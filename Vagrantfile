Vagrant.configure("2") do |config|

  config.vm.box = "bento/ubuntu-24.04"
  config.vm.box_version = "202510.26.0"
  #Debug chaque VM echo Hello
  
  (1..2).each do |i|
    config.vm.define "vm#{i}" do |node|
      node.vm.provision "shell", inline: "echo Hello"
      node.vm.hostname = "vm#{i}"
      node.vm.network "private_network", ip: "10.10.10.1#{i}", virtualbox__intnet: "lab"
    end
  end

  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "main.yaml"
    ansible.groups = { "virtualmachines" => ["vm1", "vm2"] }
  end
end