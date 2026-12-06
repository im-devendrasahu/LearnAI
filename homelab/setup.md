# Homelab setup

## Machine Ready

1. Install Ubuntu server 
2. Jio router : http://192.168.29.1/
   Homelab@101
   assets/screenshot/Screenshot 2026-11-22 143329.png
```sh
# to get mach address
escape@homelab01:~$ ip link
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: enp19s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc pfifo_fast state DOWN mode DEFAULT group default qlen 1000
    link/ether 78:84:3c:f3:39:02 brd ff:ff:ff:ff:ff:ff
    altname enx78843cf33902
3: wlp7s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP mode DORMANT group default qlen 1000
    link/ether 94:39:e5:a8:97:fd brd ff:ff:ff:ff:ff:ff
    altname wlx9439e5a897fd
```

understand DHCP

now lets setup docker so eveything can be done quickly and portable

https://docs.docker.com/engine/install/ubuntu/
https://stackoverflow.com/questions/48957195/how-to-fix-docker-permission-denied