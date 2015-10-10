To create a network bridge for the Pi, run the following (where the Pi is connected via `eth0` and the shared connection is `wlan0`):

```sh
$ sudo sysctl -w net.ipv4.ip_forward=1
$ sudo iptables -A FORWARD --in-interface eth0 -j ACCEPT
$ sudo iptables -t nat -A POSTROUTING --out-interface wlan0 -j MASQUERADE
```