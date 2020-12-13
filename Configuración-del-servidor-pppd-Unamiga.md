## Por Jaime Pérez de la Fuente | [Enlace a la distribucion de linux](https://mega.nz/file/KKgn2CKT#M4OAW1yXYRI_Wzh8iYTw57KatgbYEgw3304Cm0GoDk4)

Si se posee una raspberry conectada a internet por red o wifi , los pasos para crear una conexión con el únamiga son los siguientes:


### 1.- En la partición de inicio fat32 de la pi de raspbian stretch

#### *sudo mount /dev/mmcblk0p1 /mnt*
#### *sudo cd /mnt*
#### *sudo cp cmdline.txt cmdline-orig.txt*
#### *sudo nano cmdline.txt*

### tiene que quedar el fichero de la siguiente forma (tener cuidado todos tenemos un PARTUUID diferente)

#### *dwc_otg.lpm_enable=0 console=tty1 root=PARTUUID=b4bedae3-02 rootfstype=ext4 elevator=deadline fsck.repair=yes rootwait*

------------------------------

### 2.- El fichero /boot/config.txt tiene que quedar así si se usa una raspian stretch

#### *sudo nano /boot/config.txt*

### tiene que aparecer habilitar la uart añadir al final del archivo

#### *enable_uart=1*

------------------------------

### 3.- Habilitar ipv4 forwarding editando el fichero /etc/sysctl.conf

#### *sudo nano /etc/sysctl.conf*

### buscar la siguiente linea en el fichero y dejarla descomentada o en su lugar al final añadirla

#### *net.ipv4.ip_forward=1*

------------------------------

### 4.- Ejecutar el siguiente comando para crear el dns y las ips del servidor pppd        

#### *sudo crontab -e *

### Agregar al final del fichero la siguiente línea el 8.8.8.8 es un servidor dns de google

#### *@reboot /usr/sbin/pppd /dev/ttyAMA0 115200 noauth local passive xonxoff persist ms-dns 8.8.8.8 10.0.0.1:10.0.0.2*

------------------------------

### 5.- Último paso instalar los paquetes necesarios para el servidor pppd

#### *sudo iptables --table nat --append POSTROUTING --jump MASQUERADE*
#### *sudo apt-get install iptables-persistent*

