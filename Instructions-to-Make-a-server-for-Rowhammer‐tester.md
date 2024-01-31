For boards that are using the etherbone, the following steps are necessary to get a server running on the board:

1. Make sure you built and loaded the bit-stream to the board used, and connect the board to your computer using an ethernet cable.

2. Run ``` ip link show ``` to find network name and the mac address. Your terminal should output something like this:
```
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: enp0s31f6: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 74:86:e2:1a:08:2a brd ff:ff:ff:ff:ff:ff
4: wlp0s20f3: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DORMANT group default qlen 1000
    link/ether 00:93:37:2f:e8:5b brd ff:ff:ff:ff:ff:ff
5: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN mode DEFAULT group default 
    link/ether 02:42:d8:39:af:13 brd ff:ff:ff:ff:ff:ff
7: enxa0cec8744ccb: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN mode DEFAULT group default qlen 1000
    link/ether a0:ce:c8:74:4c:cb brd ff:ff:ff:ff:ff:ff
``` 

In this case, the dongle is the ```enxa0cec8744ccb``` <br>

3. Give the dongle an alternate name like: fpga0:
```
sudo ip link property add dev enxa0cec8744ccb altname fpga0
```

Check to see if the alternate name is correct:
```
ip addr show dev fpga0
```
4. Edit /etc/netplan/01-network-manager-all.yaml as described below:

```sudoedit /etc/netplan/01-network-manager-all.yaml```

Example of netplan document with network with altname fpga0:
```
# Let NetworkManager manage all devices on this system
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    fpga0:
      dhcp4: no
      addresses:
        - 192.168.100.2/24
```

5. Apply changes and see if they worked:
```
sudo netplan apply
ip link show
```

6. Change the status of the interface to up:

``` sudo ip link set fpga0 up ``` <br>
``` ip link show``` <br>
``` sudo ip addr add 192.168.100.2/24 dev fpga0 ``` <br>

7. Export the target based on the board you are using: 
``` export TARGET=TARGET_NAME``` <br>
change the TARGET_NAME with the board you are using. 

* To make the server for the ``` ddr4_datacenter_test_board ``` & ``` arty ```
run the following command: ``` make srv ``` <br>
* To make the server for the ``` nexys_video ``` & ``` nexys4_ddr ```
run the following command: ``` litex_server --uart --uart-port /dev/ttyUSBX```
replace X with the right USB number for the board







