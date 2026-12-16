# networks_project_DUT

## Motivation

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
