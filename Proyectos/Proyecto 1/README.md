# Proyecto 1

#### Integrantes
- Helen Janet Rodas Castro - 202200066
- Jose Luis Espinoza Jolon - 202202182
- Nathan Antonio Valdéz Valdéz - 202001568


# Topologia propuesta
![](./assets/topologia.png)

# Subnetting

Se eligio FLSM porque permite optimizar el uso de las direcciones IP al asignar máscaras de subred de diferentes tamaños según las necesidades de cada segmento de la red, evitando el desperdicio como pasa con VLSM . Tambien se tomo en cuenta que VLSM facilita el enrutamiento  con protocolos como EIGRP y OSPF. 

### Subnetting para VLANs (192.188.10.0/24)

- Red base: 192.188.10.0/24
- 5 VLANS

| nombre VLAN | Numero de Vlans | IP de red | Máscara | Numero de hosts | Rango de direcciones | Primera IP usable | Última IP usable | Broadcast |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Naranja_E_IZQ_10 | 2 | 192.188.10.0 /27 | 255.255.255.224 | 30 | 192.188.10.0 - 192.188.10.63 | 192.188.10.1 | 192.188.10.30 | 192.188.10.31 |
| Verde_E_IZQ_10 | 4 | 192.188.10.32 /27 | 255.255.255.224 | 30 | 192.188.10.64 - 192.188.10.127 | 192.188.10.33 | 192.188.10.62 | 192.188.10.63 |
| Naranja_E_DER_10 | 6 | 192.188.10.64 /27 | 255.255.255.224 | 30 | 192.188.10.128 - 192.188.10.191 | 192.188.10.65 | 192.188.10.94 | 192.188.10.95 |
| Verde_E_DER_10 | 8 | 192.188.10.96 /27 | 255.255.255.224 | 30 | 192.188.10.192 - 192.188.10.223 | 192.188.10.97 | 192.188.10.126 | 192.188.10.127 |
| ADMIN_10 | 10 | 192.188.10.128 /27 | 255.255.255.224 | 30 | 192.188.10.224 - 192.188.10.239 | 192.188.10.129 | 192.188.10.158 | 192.188.10.159 |

### Subnetting para Enrutamiento (VLSM desde 10.4.10.0/24)

Se divide en 10 subredes fijas con /30 (2 hosts usables por subred, ideal para enlaces punto-a-punto como fiber entre edificios, LACP/PAGP, inter-VLAN).

| Red de enrutamiento | Subred | Máscara | Hosts disponibles | Primera IP usable | Última IP usable | Broadcast |
| --- | --- | --- | --- | --- | --- | --- |
| Subred 1 | 10.4.10.0/28 | 255.255.255.240 | 14 | 10.4.10.1 | 10.4.10.14 | 10.4.10.15 |
| Subred 2 | 10.4.10.16/28 | 255.255.255.240 | 14 | 10.4.10.17 | 10.4.10.30 | 10.4.10.31 |
| Subred 3 | 10.4.10.32/28 | 255.255.255.240 | 14 | 10.4.10.33 | 10.4.10.46 | 10.4.10.47 |
| Subred 4 | 10.4.10.48/28 | 255.255.255.240 | 14 | 10.4.10.49 | 10.4.10.62 | 10.4.10.63 |
| Subred 5 | 10.4.10.64/28 | 255.255.255.240 | 14 | 10.4.10.65 | 10.4.10.78 | 10.4.10.79 |
| Subred 6 | 10.4.10.80/28 | 255.255.255.240 | 14 | 10.4.10.81 | 10.4.10.94 | 10.4.10.95 |
| Subred 7 | 10.4.10.96/28 | 255.255.255.240 | 14 | 10.4.10.97 | 10.4.10.110 | 10.4.10.111 |
| Subred 8 | 10.4.10.112/28 | 255.255.255.240 | 14 | 10.4.10.113 | 10.4.10.126 | 10.4.10.127 |
| Subred 9 | 10.4.10.128/28 | 255.255.255.240 | 14 | 10.4.10.129 | 10.4.10.142 | 10.4.10.143 |
| Subred 10 | 10.4.10.144/28 | 255.255.255.240 | 14 | 10.4.10.145 | 10.4.10.158 | 10.4.10.159 |

# DHCP

> LADO IZQUIERDO
> 

![image.png](./assets/DHCP_izq.png)

```bash
#SW2

enable
conf t
interface vlan 2
ip helper-address 10.4.10.82
exit

interface vlan 4
ip helper-addres 10.4.10.82
exit

do wr

```

> Lado derecho
> 

![image.png](./assets/DHCP_der.png)

```bash
#SW1

enable
conf t
interface vlan 10
ip helper-address 10.4.10.98
exit

#SW11
interface vlan 6
ip helper-addres 10.4.10.98
exit

interface vlan 8
ip helper-addres 10.4.10.98
exit
do wr
```

# ACL 


> Lado derecho
> 

```bash
#SW1
#Naranja_E_IZQ_10

access-list 100 permit icmp any any echo-reply
access-list 100 deny icmp any 192.188.10.32 0.0.0.31
access-list 100 deny icmp any 192.188.10.96 0.0.0.31
access-list 100 deny icmp any 192.188.10.128 0.0.0.31
access-list 100 permit icmp any any echo
access-list 100 permit ip any any
inteface vlan 2
ip access-group 100 in

---------------------------------------------

#Verde_E_IZQ_10
access-list 101 permit icmp any any echo-reply
access-list 101 deny icmp any 192.188.10.0 0.0.0.31
access-list 101 deny icmp any 192.188.10.64 0.0.0.31
access-list 101 deny icmp any 192.188.10.128 0.0.0.31
access-list 101 permit icmp any any echo
access-list 101 permit ip any any
inteface vlan 4
ip access-group 101 in

```

> Lado izquierdo
> 

```bash
#SW1
#Naranja_E_IZQ_10

access-list 102 permit icmp any any echo-reply
access-list 102  deny icmp any 192.188.10.32 0.0.0.31
access-list 102 deny icmp any 192.188.10.96 0.0.0.31
access-list 102 deny icmp any 192.188.10.128 0.0.0.31
access-list 102 permit icmp any any echo
access-list 102 permit ip any any
inteface vlan 6
ip access-group 102  in

---------------------------------------------

#Verde_E_IZQ_10
access-list 103 permit icmp any any echo-reply
access-list 103 deny icmp any 192.188.10.0 0.0.0.31
access-list 103 deny icmp any 192.188.10.64 0.0.0.31
access-list 103 deny icmp any 192.188.10.128 0.0.0.31
access-list 103 permit icmp any any echo
access-list 103 permit ip any any
inteface vlan 8
ip access-group 103 in
```

# Comandos utilizados

## Configuración lado izquierdo
> VTP
> 

```bash
#Multilayer Switch1
#este va ser el servidor 

#MS1

enable
conf t
hostname SW1

#creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

#SW8
enable
conf t
hostname SW8

#creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode server

#MS6
enable
conf t
hostname SW6

#creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

#S5
enable
conf t
hostname S5

#creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

#S6
enable
conf t
hostname S6

#creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client
```

> Creación de vlans
> 

```bash
#creacion vlan
#este va ser el servidor 
#MS8

vlan 2
name Naranja_E_IZQ_10
exit

vlan 4
name Verde_E_IZQ_10
exit

```

> Etherchannel  LACP.
> 

```bash
#S5
enable
conf t
interface range fa 0/1 - 2
channel-protocol lacp
channel-group 1 mode active
no shut
exit

interface port-channel 1
switchport mode trunk
switchport trunk allowed vlan 2,4
no shut
exit

#SW8
enable
conf t
interface range fa 0/23 - 24
channel-protocol lacp
channel-group 1 mode passive
no shut
exit

interface port-channel 1
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 2,4
no shut
exit

#S6
enable
conf t
interface range fa 0/1 - 2
channel-protocol lacp
channel-group 2 mode active
no shut
exit

interface port-channel 2
switchport mode trunk
switchport trunk allowed vlan 2,4
no shut
exit

#SW6
enable
conf t
interface range fa 0/23 - 24
channel-protocol lacp
channel-group 2 mode passive
no shut
exit

interface port-channel 2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 2,4
no shut
exit

#MS8
enable
conf t
interface range fa 0/1 - 3
channel-protocol lacp
channel-group 3 mode passive
no shut
exit

interface port-channel 3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 2,4
no shut
exit

#MS6

enable
conf t
interface range fa 0/1 - 3
channel-protocol lacp
channel-group 3 mode active
no shut
exit

interface port-channel 3
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 2,4
no shut
exit

----------------

interface range fa 0/4 - 6
channel-protocol lacp
channel-group 4 mode passive
no shut
exit

interface port-channel 4
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 2,4
no shut
exit

#MS1

enable
conf t
interface range gi 1/0/4 - 6
channel-protocol lacp
channel-group 4 mode active
no shut
exit

interface port-channel 4
switchport mode trunk
switchport trunk allowed vlan 2,4
no shut
exit

---------------
interface range gi 1/0/1 - 3
channel-protocol lacp
channel-group 5 mode active
no shut
exit

interface port-channel 5
switchport mode trunk
switchport trunk allowed vlan 2,4
no shut
exit

#MS8

interface range fa 0/4 - 6
channel-protocol lacp
channel-group 5 mode passive
no shut
exit

interface port-channel 5
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk allowed vlan 2,4
no shut
exit

```

> Modo trunk
> 

```bash
#S5

interface FastEthernet0/24
switchport mode access
switchport access vlan 2
exit

interface FastEthernet0/23
switchport mode access
switchport access vlan 4
exit

#S6

interface FastEthernet0/24
switchport mode access
switchport access vlan 2
exit

interface FastEthernet0/23
switchport mode access
switchport access vlan 4
exit
```

> STP ravid
> 

```bash
#S5 Y 6

conf t
spanning-tree mode rapid-pvst

```

> Enalace predeterminado
> 

```bash
#SW1
conf t
ip routing 
interface vlan 2
ip address 192.188.10.1 255.255.255.224  
no shutdown
exit
interface vlan 4
ip address 192.188.10.33 255.255.255.224  
no shutdown
exit
```

> Enrutamiento OFSP
> 

```bash
#SW1
ip routing
router ospf 10
network 192.188.10.0 0.0.0.31 area 0  
network 192.188.10.32 0.0.0.31 area 0  

```

## Configuración lado derecho

> VTP
> 

```bash
#Multilayer Switch0
#este va ser el servidor 

#MS11

enable
conf t
hostname SW11

#creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode server

#S3

enable
conf t
hostname S3

#creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

#S4

enable
conf t
hostname S4

#creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

```

> Creación de vlans
> 

```bash
#creacion vlan
#este va ser el servidor 
#SW11

vlan 6
name Naranja_E_DER_10
exit

vlan 8
name Verde_E_DER_10
exit

```

> Etherchannel  PAGP.
> 

```bash
#MS3
enable
conf t

interface range GigabitEthernet1/0/1 - 3
channel-protocol pagp
channel-group 1 mode auto
no shut
exit

interface port-channel 1
no switchport
ip address 10.4.10.113 255.255.255.240
no shut

#MS12

enable
conf t

interface range FastEthernet0/1 - 3 
channel-protocol pagp
channel-group 1 mode desirable  
no shut
exit

interface port-channel 1
no switchport
ip address 10.4.10.114 255.255.255.240
no shut
exit

-------------------

interface range FastEthernet0/10 - 13 
channel-protocol pagp
channel-group 2 mode auto
no shut
exit

interface port-channel 2
no switchport
ip address 10.4.10.129 255.255.255.240
no shut
exit

#MS7

enable
conf t

interface range FastEthernet0/10 - 12
channel-protocol pagp
channel-group 2 mode desirable
no shut
exit

interface port-channel 2
no switchport
ip address 10.4.10.130 255.255.255.240
no shut
exit

---------------------

interface range FastEthernet0/4 - 5
channel-protocol pagp
channel-group 3 mode auto
no shut
exit

interface port-channel 3
no switchport
ip address 10.4.10.145 255.255.255.240
no shut
exit

#SW11

interface range FastEthernet0/4 - 5
channel-protocol pagp
channel-group 3 mode desirable
no shut
exit

interface port-channel 3
no switchport
ip address 10.4.10.158 255.255.255.240
no shut
exit
```

> Modo trunk
> 

```bash
#MS11

enable
conf t

interface range fa 0/1 - 2
switchport trunk encapsulation dot1q
switchport mode trunk 
switchport trunk allowed vlan 6,8
exit

#S3
interface fa 0/1
switchport mode trunk
switchport trunk allowed vlan 6,8
exit

interface FastEthernet0/24
switchport mode access
switchport access vlan 8
exit

interface FastEthernet0/23
switchport mode access
switchport access vlan 6
exit

#S4
interface fa 0/2
switchport mode trunk
switchport trunk allowed vlan 6,8
exit

interface FastEthernet0/24
switchport mode access
switchport access vlan 8
exit

interface FastEthernet0/23
switchport mode access
switchport access vlan 6
exit
```

> Enlace predeterminado
> 

```bash

#SW11
conf t
ip routing 
interface vlan 6
ip address 192.188.10.65 255.255.255.224 
no shutdown
exit
interface vlan 8
ip address 192.188.10.97 255.255.255.224  
no shutdown
exit
```

> Enrutamiento OSPF
> 

```bash
#SW3

ip routing
router ospf 10
network 10.4.10.112 0.0.0.15 area 0

#SW12

ip routing
router ospf 10
network 10.4.10.112 0.0.0.15 area 0
network 10.4.10.128 0.0.0.15 area 0

#SW0
ip routing
router ospf 10
network 10.4.10.128 0.0.0.15 area 0
network 10.4.10.144 0.0.0.15 area 0

#SW11
ip routing
router ospf 10
network 10.4.10.144 0.0.0.15 area 0
network 192.188.10.64 0.0.0.31 area 0  
network 192.188.10.96 0.0.0.31 area 0 
```


## Configuración del sistema central 

```bash
#MS2

enable
conf t
hostname MS2

#creacion de vlans
vlan 10
name ADMIN_10
exit

#modo trunk
interface gi 1/0/1
switchport mode access
switchport access vlan 10

#get
ip routing 
interface vlan 10
ip address 192.188.10.129 255.255.255.224 
no shutdown
exit

```

```bash
#MS4

ip routing 
interface gi 1/0/1
no switchport
ip address 10.4.10.81 255.255.255.240
no shutdown
exit

interface gi 1/0/2
no switchport
ip address 10.4.10.97 255.255.255.240
no shutdown
exit

```

> Enrutamiento EIGRP
> 

```bash
#MS1
enable 
conf t
interface gi 1/1/2
no switchport 
ip address 10.4.10.1 255.255.255.240
no shut

interface gi 1/1/1
no switchport 
ip address 10.4.10.17 255.255.255.240
no shut

interface gi 1/1/3
no switchport 
ip address 10.4.10.33 255.255.255.240
no shut

#enrutameintos
conf t
router eigrp 10
network 10.4.10.0 0.0.0.15
network 10.4.10.16 0.0.0.15
network 10.4.10.32 0.0.0.15
no auto-summary
exit

#MS2
enable
conf t
interface gi 1/1/3
no switchport 
ip address 10.4.10.34 255.255.255.240
no shut

interface gi 1/1/2
no switchport 
ip address 10.4.10.49 255.255.255.240
no shut
exit

router eigrp 10
network 10.4.10.32 0.0.0.15
network 10.4.10.48 0.0.0.15
networl 192.188.10.128 0.0.0.31
no auto-summary
exit

#MS3
enable 
conf t
interface gi 1/1/2
no switchport 
ip address 10.4.10.50 255.255.255.240
no shut
exit

interface gi 1/1/1
no switchport 
ip address 10.4.10.18 255.255.255.240
no shut
exit

interface gi 1/1/3
no switchport 
ip address 10.4.10.65 255.255.255.240
no shut
exit

router eigrp 10
network 10.4.10.16 0.0.0.15
network 10.4.10.48 0.0.0.15
network 10.4.10.64 0.0.0.15
no auto-summary
exit

#MS4
enable 
conf t
interface gi 1/1/3
no switchport 
ip address 10.4.10.66 255.255.255.240
no shut
exit
interface gi 1/1/2
no switchport 
ip address 10.4.10.2 255.255.255.240
no shut
exit
router eigrp 10
network 10.4.10.0 0.0.0.15
network 10.4.10.64 0.0.0.15
network 10.4.10.80 0.0.0.15
network 10.4.10.96 0.0.0.15
no auto-summary
exit
```

> restribución
> 

```bash

#MS1 
router eigrp 10
redistribute ospf 10 metric 10000 100 255 1 1500
exit
router ospf 10
redistribute eigrp 10 subnets

#MS3

router eigrp 10
redistribute ospf 10 metric 10000 100 255 1 1500
exit
router ospf 10
redistribute eigrp 10 subnets
```

