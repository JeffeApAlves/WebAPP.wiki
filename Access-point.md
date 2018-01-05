# hostapd

`sudo nano /etc/hostapd/hostapd.conf`

Editar a propriedade _net.ipv4.ip_forward=1_ 

`sudo nano /etc/sysctl.conf`

ou        

`sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"`