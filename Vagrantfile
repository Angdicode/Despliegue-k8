Vagrant.configure("2") do |config|
  config.vm.box = "generic/rocky9"

  nodes = [
    { name: "bastion", cpu: 1, mem: 1024, ip: "192.168.56.10", mac5: "080027BB0001" },
    { name: "master",  cpu: 2, mem: 2048, ip: "192.168.56.11", mac5: "080027BB0002" },
    { name: "worker",  cpu: 1, mem: 2048, ip: "192.168.56.12", mac5: "080027BB0003" }
  ]

  nodes.each do |node|
    config.vm.define node[:name] do |node_config|
      node_config.vm.hostname = node[:name]

      # NIC1: NAT (Vagrant default - no se declara)
      # NIC2: Bridge → eth0
      node_config.vm.network "public_network", bridge: "wlp1s0"
      # NIC3: Host-Only → eth1
      node_config.vm.network "private_network", ip: node[:ip]
      # NIC4: cluster-internal → eth2 (MAC fija)
      node_config.vm.network "private_network",
        virtualbox__intnet: "cluster-internal"

      node_config.vm.provider "virtualbox" do |vb|
        vb.name   = node[:name]
        vb.memory = node[:mem]
        vb.cpus   = node[:cpu]
        vb.customize ["modifyvm", :id, "--nictype1", "virtio"]
        # NIC4 = eth2 = cluster-internal (MAC única)
        vb.customize ["modifyvm", :id, "--macaddress4", node[:mac5]]
      end
    end
  end
end