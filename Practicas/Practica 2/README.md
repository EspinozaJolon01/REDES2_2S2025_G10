# Practica 2
Integrantes

    Helen Janet Rodas Castro - 202200066
    Jose Luis Espinoza Jolon - 202202182
    Nathan Antonio Valdéz Valdéz - 202001568


<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

Topología

</aside>

![](./assets/image.png)

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

Configuracion de vlans 

</aside>

| ADMIN | 11 |
| --- | --- |
| ESTUDIANTES | 21 |
| WEB_SERVERS | 31 |
| DHCP_SERVERS | 41 |

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

Asignación de direcciones de red

</aside>

> Piso 1
> 

 biblioteca de ingeniería comparten la red general de 192.198.11.0/24 - VLSM

| nombre VLAN | Nº de Hosts | IP de red | Máscara | Primera IP usable | Última IP usable | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| administración | 14 | 192.198.11.64 /28 | 255.255.255.240 | 192.198.11.65 | 192.198.11.78 | 192.198.11.79 |
| estudiantes | 62 | 192.198.11.0 /26 | 255.255.255.192 | 192.198.11.1 | 192.198.11.62 | 192.198.11.63 |

> Piso 2
> 

El piso 2 de la biblioteca de ingeniería comparten la red general de 192.198.21.0/24 - FLSM

| nombre VLAN | Nº de Hosts | IP de red | Máscara | Primera IP usable | Última IP usable | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| WLAN1 | 126 | 192.198.21.0 /25 | 255.255.255.128 | 192.198.21.1 | 192.198.21.126 | 192.198.21.127 |
| WLAN2 | 126 | 192.198.21.128 /25 | 255.255.255.128 | 192.198.21.129 | 192.198.21.254 | 192.198.21.255 |

> Piso 3
> 

El piso 3 de la biblioteca de ingeniería comparten la red general de 192.198.31.0/24 - FLSM

| nombre VLAN | Nº de Hosts | IP de red | Máscara | Primera IP usable | Última IP usable | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| WLAN1 | 126 | 192.198.31.0 /25 | 255.255.255.128 | 192.198.31.1 | 192.198.31.126 | 192.198.31.127 |
| WLAN2 | 126 | 192.198.31.128 /25 | 255.255.255.128 | 192.198.31.129 | 192.198.31.254 | 192.198.31.255 |

> biblioteca central
> 

La biblioteca central divide la red general 192.198.100.0/24

| nombre VLAN | Nº de Hosts | IP de red | Máscara | Primera IP usable | Última IP usable | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| Server Web | 126 | 192.198.100.0 /25 | 255.255.255.128 | 192.198.100.1 | 192.198.100.126 | 192.198.100.127 |
| Server DHCP | 126 | 192.198.100.128 /25 | 255.255.255.128 | 192.198.100.129 | 192.198.100.254 | 192.198.100.255 |

> Se ha asignado la red 10.2.x.0/24 para el enrutamiento de la biblioteca de
ingeniería (incluyendo el tramo biblioteca central-ingeniería).
> 

| nombre VLAN | Nº de Hosts | IP de red | Máscara | Primera IP usable | Última IP usable | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| Subred 1 | 2 | 10.2.1.0 /30 | 255.255.255.252 | 10.2.1.1 | 10.2.1.2 | 10.2.1.3 |
| Subred 2 | 2 | 10.2.1.4 /30 | 255.255.255.252 | 10.2.1.5 | 10.2.1.6 | 10.2.1.7 |
| Subred 3 | 2 | 10.2.1.8 /30 | 255.255.255.252 | 10.2.1.9 | 10.2.1.10 | 10.2.1.11 |
| Subred 4 | 2 | 10.2.1.12 /30 | 255.255.255.252 | 10.2.1.13 | 10.2.1.14 | 10.2.1.15 |
| Subred 5 | 2 | 10.2.1.16 /30 | 255.255.255.252 | 10.2.1.17 | 10.2.1.18 | 10.2.1.19 |
| Subred 6 | 2 | 10.2.1.20 /30 | 255.255.255.252 | 10.2.1.21 | 10.2.1.22 | 10.2.1.23 |
| Subred 7 | 2 | 10.2.1.24 /30 | 255.255.255.252 | 10.2.1.25 | 10.2.1.26 | 10.2.1.27 |
| Subred 8 | 2 | 10.2.1.28 /30 | 255.255.255.252 | 10.2.1.29 | 10.2.1.30 | 10.2.1.31 |
| Subred 9 | 2 | 10.2.1.32 /30 | 255.255.255.252 | 10.2.1.33 | 10.2.1.34 | 10.2.1.35 |
| Subred 10 | 2 | 10.2.1.36 /30 | 255.255.255.252 | 10.2.1.37 | 10.2.1.38 | 10.2.1.39 |
| Subred 11 | 2 | 10.2.1.40 /30 | 255.255.255.252 | 10.2.1.41 | 10.2.1.42 | 10.2.1.43 |

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

Comando a piso 1

</aside>

> VTP SW0
> 

```bash
enable
conf t
hostname SW0

#creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode server

#
vlan 11
name ADMIN
exit

vlan 21
name ESTUDIANTES
exit

```

> Mode access
> 

```bash
#SW0

interface FastEthernet0/24
switchport mode access
switchport access vlan 11
exit

interface FastEthernet0/23
switchport mode access
switchport access vlan 21
exit

```

> Mode trunk
> 

```bash
#SW0

interface gigabitEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 11,21
no shutdown

interface gigabitEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 11,21
no shutdown

```

> Puerta de enlace predeterminada
> 

```bash
#Router0

enable
conf t
interface gi0/1
no shut
exit

interface gi0/1.11
encapsulation dot1Q 11
ip address 192.198.11.66 255.255.255.240
no shut
exit

interface gi0/1.21
encapsulation dot1Q 21
ip address 192.198.11.2 255.255.255.192
no shut
exit

#Router1

enable
conf t
interface gi0/1
no shut
exit

interface gi0/1.11
encapsulation dot1Q 11
ip address 192.198.11.67 255.255.255.240
no shut
exit

interface gi0/1.21
encapsulation dot1Q 21
ip address 192.198.21.3 255.255.255.192
no shut
exit
```

> Enrutamiento
> 

```bash

#R1

enable 
conf t
hostname R1

#router 1

interface gigabitEthernet 0/0
ip address 10.2.1.13 255.255.255.252
no shut
exit

router ospf 10
network 10.2.1.12 0.0.0.3 area 0
network 192.198.11.64 0.0.0.15 area 0
network 192.198.11.0 0.0.0.63 area 0

exit

#R0
enable 
conf t
hostname R1

#router 1

interface gigabitEthernet 0/0
ip address 10.2.1.17 255.255.255.252
no shut
exit

router ospf 10
network 10.2.1.16 0.0.0.3 area 0
network 192.198.11.64 0.0.0.15 area 0
network 192.198.11.0 0.0.0.63 area 0

exit

#SW1

enable 
conf t
interface gi 0/1
no switchport 
ip address 10.2.1.14 255.255.255.252
no shut

interface gi 0/2
no switchport 
ip address 10.2.1.18 255.255.255.252
no shut

ip routing
router ospf 10
network 10.2.1.16 0.0.0.3 area 0
network 10.2.1.12 0.0.0.3 area 0
```

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

Comando de biblioteca central 

</aside>

> VTP SW1
> 

```bash
enable
conf t
hostname S3

#creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode server

#creacion de vlans
vlan 31
name WEB_SERVERS
exit

vlan 41
name DHCP_SERVERS
exit

```

> Mode access
> 

```bash
#SW0

interface FastEthernet0/24
switchport mode access
switchport access vlan 31
exit

interface FastEthernet0/23
switchport mode access
switchport access vlan 41
exit

```

> Mode trunk
> 

```bash
#SW0

interface gigabitEthernet0/1
switchport mode trunk
switchport trunk allowed vlan 31,41
no shutdown

interface gigabitEthernet0/2
switchport mode trunk
switchport trunk allowed vlan 31,41
no shutdown

```

> Puerta de enlace predeterminada
> 

```bash
#Router2

enable
conf t
interface gi0/1
no shut
exit

interface gi0/1.31
encapsulation dot1Q 31
ip address 192.198.100.2 255.255.255.128
no shut
exit

interface gi0/1.41
encapsulation dot1Q 41
ip address 192.198.100.130 255.255.255.128
no shut
exit

#Router3

enable
conf t
interface gi0/1
no shut
exit

interface gi0/1.31
encapsulation dot1Q 31
ip address 192.198.100.3 255.255.255.128
no shut
exit

interface gi0/1.41
encapsulation dot1Q 41
ip address 192.198.100.131 255.255.255.128
no shut
exit
```

> Enrutamiento
> 

```bash

#R2

enable 
conf t
hostname R1

interface gigabitEthernet 0/0
ip address 10.2.1.37 255.255.255.252
no shut
exit

router ospf 10
network 10.2.1.36 0.0.0.3 area 0
network 192.198.100.0 0.0.0.127 area 0
network 192.198.100.128 0.0.0.127 area 0

exit

#R3
enable 
conf t
hostname R1

interface gigabitEthernet 0/0
ip address 10.2.1.41 255.255.255.252
no shut
exit

router ospf 10
network 10.2.1.40 0.0.0.3 area 0
network 192.198.100.0 0.0.0.127 area 0
network 192.198.100.128 0.0.0.127 area 0

exit

#SW5

enable 
conf t
interface gi 0/1
no switchport 
ip address 10.2.1.38 255.255.255.252
no shut

interface gi 0/2
no switchport 
ip address 10.2.1.41 255.255.255.252
no shut

ip routing
router ospf 10
network 10.2.1.40 0.0.0.3 area 0
network 10.2.1.36 0.0.0.3 area 0
```

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

Configuracion LACP

</aside>

```bash
#SW0

enable
conf t

interface fa0/23
no shiwtchport
ip address 10.2.1.2 255.255.255.252
no shut
exit

interface fa0/24
no shiwtchport
ip address 10.2.1.6 255.255.255.252
no shut
exit

interface range fa 0/1 - 4
channel-protocol lacp
channel-group 1 mode active
no shut
exit

interface port-channel 1
no switchport
ip address 10.2.1.9 255.255.255.252
no shut
exit

#SW4
enable
conf t
interface range fa 0/1 - 4
channel-protocol lacp
channel-group 1 mode passive
no shut
exit

interface port-channel 1
no switchport
ip address 10.2.1.10 255.255.255.252
no shut
exit

------------------

#SW4
enable
conf t
interface range fa 0/5 - 8
channel-protocol lacp
channel-group 2 mode active
no shut
exit

interface port-channel 2
no switchport
ip address 10.2.1.21 255.255.255.252
no shut
exit

#SW3

interface gi0/1
no shutdown
ip address 10.2.1.26 255.255.255.252
no shut
exit

interface gi0/2
no shutdown
ip address 10.2.1.30 255.255.255.252
no shut
exit

enable
conf t
interface range fa 0/5 - 8
channel-protocol lacp
channel-group 2 mode passive
no shut
exit

interface port-channel 2
no switchport
ip address 10.2.1.22 255.255.255.252
no shut
exit

------------------

#SW4
enable
conf t
interface range fa 0/9 - 12
channel-protocol lacp
channel-group 3 mode active
no shut
exit

interface port-channel 3
no switchport
ip address 10.2.1.33 255.255.255.252
no shut
exit

#SW5
enable
conf t
interface range fa 0/9 - 12
channel-protocol lacp
channel-group 3 mode passive
no shut
exit

interface port-channel 3
no switchport
ip address 10.2.1.34 255.255.255.252
no shut
exit
```

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

enrutamiento 

</aside>

```bash
#MS0

ip routing
router ospf 10
network 10.2.1.0 0.0.0.3 area 0
network 10.2.1.4 0.0.0.3 area 0
network 10.2.1.8 0.0.0.3 area 0
exit

#MS4

ip routing
router ospf 10
network 10.2.1.8 0.0.0.3 area 0
network 10.2.1.20 0.0.0.3 area 0
network 10.2.1.32 0.0.0.3 area 0
exit

#MS3

ip routing
router ospf 10
network 10.2.1.24 0.0.0.3 area 0
network 10.2.1.28 0.0.0.3 area 0
network 10.2.1.20 0.0.0.3 area 0
exit

#MS5

ip routing
router ospf 10
network 10.2.1.32 0.0.0.3 area 0

exit
```

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

HSRP

</aside>

> Piso 1
> 

```bash

#R1
enable
conf t

interface GigabitEthernet0/1.11
standby 1 ip 192.198.11.65
standby 1 priority 150
standby 1 preempt

#R0
enable
conf t

interface GigabitEthernet0/1.11
standby 1 ip 192.198.11.65

--------------------
#R1
interface GigabitEthernet0/1.21
standby 2 ip 192.198.11.1
standby 2 priority 150
standby 2 preempt

#R0
enable
conf t

interface GigabitEthernet0/1.21
standby 2 ip 192.198.11.1

```

> Biblioteca central
> 

```bash

#R2
enable
conf t

interface GigabitEthernet0/1.31
standby 3 ip 192.198.100.1
standby 3 priority 150
standby 3 preempt

#R3
enable
conf t

interface GigabitEthernet0/1.31
standby 3 ip 192.198.100.1

--------------------
#R2
interface GigabitEthernet0/1.41
standby 4 ip 192.198.100.129
standby 4 priority 150
standby 4 preempt

#R3
enable
conf t

interface GigabitEthernet0/1.41
standby 4 ip 192.198.100.129

```

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

Configuración Inalámbrica

</aside>

### Piso 2

Wireless Router 1

![](./assets/image1.png)

![](./assets/image2.png)

![](./assets/image3.png)

![](./assets/image4.png)

Wireless Router 2

![](./assets/image5.png)

![](./assets/image6.png)

![](./assets/image7.png)

![](./assets/image8.png)

### Piso 3

Wireless Router 1

![](./assets/image9.png)

![](./assets/image10.png)

![](./assets/image11.png)

![](./assets/image12.png)

Wireless Router 3

![](./assets/image13.png)

![](./assets/image14.png)

![](./assets/image15.png)

![](./assets/image16.png)

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

DHCP

</aside>

Server Web

![](./assets/image17.png)

Server DHCP

![](./assets/image18.png)

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

DNS

</aside>

Server Web

![](./assets/image19.png)

<aside>
<img src="https://www.notion.so/icons/computer-chip_lightgray.svg" alt="https://www.notion.so/icons/computer-chip_lightgray.svg" width="40px" />

HTTP

Server Web

![](./assets/image20.jpg)