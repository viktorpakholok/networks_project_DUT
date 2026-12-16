# networks_project_DUT
The idea of our project is to allow to use a physical device in a virtual topology.

## Motivation
In a lot of cases one would find it useful to be able to test some new device without having to build or buy the whole infrustructure

## High-level solution

## What we have managed to do?

## Connection to the server
### Setup wireguard
```
sudo apt install wireguard-tools
sudo ip l add dev wg0 type wireguard
sudo ip a add dev wg0 <address>
sudo wg set wg0 private-key <private-key-path> peer <peer-hash> preshared-key <preshared-key-path> endpoint <endpoint.ip:endpoint.port> allowed-ips <ip1,ip2,...> persistent-keepalive <keepalive-time>
sudo ip l set dev wg0 up
sudo wg
```
### Setup routing
```
sudo ip route add <network-address> via <wg ip-address>
```

## Setup containerlab
### Download containerlab
```
echo "deb [trusted=yes] https://netdevops.fury.site/apt/ /" | \
sudo tee /etc/apt/sources.list.d/netdevops.list

sudo apt update && sudo apt install containerlab
```

### Download docker
```
./setup_scripts/install_docker.sh
```

### Launch containerlab
```
mkdir ~/clab-quickstart 
cd ~/clab-quickstart
curl -LO https://raw.githubusercontent.com/srl-labs/containerlab/main/lab-examples/srlceos01/srlceos01.clab.yml

sudo containerlab deploy
```
First download configuration for the virtual topology, then launch the containerlab. Before that check that requested images are present.
