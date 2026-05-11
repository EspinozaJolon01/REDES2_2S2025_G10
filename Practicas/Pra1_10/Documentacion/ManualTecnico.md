# Practica 1

#### Integrantes
- Helen Janet Rodas Castro - 202200066
- Jose Luis Espinoza Jolon - 202202182
- Nathan Antonio Valdéz Valdéz - 202001568
<aside>
💻

Topología

</aside>

![image.png](topologia.png)

<aside>
💡

Vlan usadas

</aside>

> Edificio Izquierdo
> 

| Numero | Nombre | Subred | Máscara |
| --- | --- | --- | --- |
| 11 | Primaria11 | 192.178.11.0 | 255.255.255.0 |
| 21 | Basica21 | 192.178.21.0  | 255.255.255.0 |
| 31 | Diversificado31 | 192.178.31.0  | 255.255.255.0 |

> Edificio derecha
> 

| Numero | Nombre | Subred | Máscara |
| --- | --- | --- | --- |
| 61 | Primaria61 | 192.178.61.0 | 255.255.255.0 |
| 71 | Basica71 | 192.178.71.0  | 255.255.255.0 |
| 81 | Diversificado81 | 192.178.81.0  | 255.255.255.0 |

<aside>
💡

 IP´s asignadas dispositivos 

</aside>

> PRIMARIA
> 

| Dispositivo | IP | VLAN | Mascara | Gateway | Edificio  | Puerto |
| --- | --- | --- | --- | --- | --- | --- |
| PC1 | 192.178.11.2 | 11 | 255.255.255.0 | 192.178.11.1 | Izquierdo | Fa0/0 |
| PC7 |  192.178.61.2 | 61 | 255.255.255.0 | 192.178.61.1 | Derecho | Fa0/0 |
| LAPTOP  |  192.178.61.3 | 61 | 255.255.255.0 | 192.178.61.1 | Derecho | Fa0/0 |

> BÁSICOS
> 

| Dispositivo | IP | VLAN | Mascara | Gateway | Edificio  | Puerto |
| --- | --- | --- | --- | --- | --- | --- |
| PC4 | 192.178.21.2 | 21 | 255.255.255.0 | 192.178.21.1 | Izquierdo | Fa0/0 |
| PC5 | 192.178.21.3 | 21 | 255.255.255.0 | 192.178.21.1 | Izquierdo | Fa0/0 |
| PC3 | 192.178.71.2 | 71 | 255.255.255.0 | 192.178.71.1 | Derecho | Fa0/0 |
| PC8 | 192.178.71.3 | 71 | 255.255.255.0 | 192.178.71.1 | Derecho | Fa0/0 |

> DIVERSIFICADO
> 

| Dispositivo | IP | VLAN | Mascara | Gateway | Edificio  | Puerto |
| --- | --- | --- | --- | --- | --- | --- |
| PC2 | 192.178.31.2 | 31 | 255.255.255.0 | 192.178.31.1 | Izquierdo | Fa0/0 |
| LAPTOP1 | 192.178.31.3 | 31 | 255.255.255.0 | 192.178.31.1 | Izquierdo | Fa0/0 |
| PC8 | 192.178.81.2 | 81 | 255.255.255.0 | 192.178.81.1 | Derecho | Fa0/0 |

<aside>
💡

 IP´s asignadas router

</aside>

| Enrutamiento | Subred | Máscara |
| --- | --- | --- |
| OSPF | 10.8.11.0 | 255.255.255.0 |
| RIP | 10.8.12.0 | 255.255.255.0 |
| EIGRP | 10.8.13.0 | 255.255.255.0 |

| Protocolo | Router | Puerto | IP | Máscara |
| --- | --- | --- | --- | --- |
| OSPF | Router3 | Gi0/0 | 10.8.11.1 | 255.255.255.0 |
|  | Router4 | Gi0/1 | 10.8.11.2 | 255.255.255.0 |
| RIP | Router4 | Gi0/0 | 10.8.12.2 | 255.255.255.0 |
|  | Router1 | Gi0/1 | 10.8.12.1 | 255.255.255.0 |
| EIGRP | Router1 | Gi0/0 | 10.8.13.2 | 255.255.255.0 |
|  | Router0 | Gi0/0 | 10.8.13.1 | 255.255.255.0 |

<aside>
💡

Configuración VTP lado izquierdo 

</aside>

```sql
//// CONFIRGURACION DE VTP
//Switch0

enable
conf t
hostname SWO_G10
enable secret redes2grupo10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode server

//creacion vlan

vlan 11
name Primaria11

vlan 21
name Basicos21

vlan 31
name Diversificados31

//mode trunk

interface range fastEthernet 0/2 - 4
switchport mode trunk
switchport trunk allowed vlan 11,21,31

////Switch1

enable
conf t
hostname SW1A_G10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk

interface range fastEthernet 0/1 - 3
switchport mode trunk
switchport trunk allowed vlan 11,21,31

////Switch12

enable
conf t
hostname SW12_G10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk

interface range fastEthernet 0/1 - 2
switchport mode trunk
switchport trunk allowed vlan 11,21,31

////Switch2

enable
conf t
hostname SW2_G10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk

interface range fastEthernet 0/1 - 3
switchport mode trunk
switchport trunk allowed vlan 11,21,31

////Switch4

enable
conf t
hostname SW4_G10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk

interface range fastEthernet 0/1 - 4
switchport mode trunk
switchport trunk allowed vlan 11,21,31

////Switch3

enable
conf t
hostname SW3_G10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk

interface range fastEthernet 0/1 - 10
switchport mode trunk
switchport trunk allowed vlan 11,21,31

////Switch5

enable
conf t
hostname SW5_G10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk

interface range fastEthernet 0/1 - 4
switchport mode trunk
switchport trunk allowed vlan 11,21,31

////Switch7

enable
conf t
hostname SW7_G10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk

interface range fastEthernet 0/1 - 2
switchport mode trunk
switchport trunk allowed vlan 11,21,31

////Switch6

enable
conf t
hostname SW6_G10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk

interface range fastEthernet 0/1 - 2
switchport mode trunk
switchport trunk allowed vlan 11,21,31

////Switch8

enable
conf t
hostname SW8_G10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk

interface fastEthernet 0/1 
switchport mode trunk
switchport trunk allowed vlan 11,21,31

////Switch9

enable
conf t
hostname SW9_G10

//creacion vtp

vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk

interface range fastEthernet 0/1 - 2 
switchport mode trunk
switchport trunk allowed vlan 11,21,31

///CONFIGURACION DE MODE ACCES

//switch 7

interface fastEthernet 0/3
switchport mode access
switchport access vlan 11

//switch 6 

interface fastEthernet 0/3
switchport mode access
switchport access vlan 31

//switch 8

interface fastEthernet 0/2
switchport mode access
switchport access vlan 31

//switch 9

interface fastEthernet 0/3
switchport mode access
switchport access vlan 21

//switch 10

interface fastEthernet 0/3
switchport mode access
switchport access vlan 21 
```

## VTP Lado derecho

```sql
//// CONFIRGURACION DE VTP
//Switch(0)1
enable
conf t
hostname SW0B_G10
enable secret redes2grupo10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode server

//creacion vlan
vlan 61
name Primaria61
vlan 71
name Basicos71
vlan 81
name Diversificados81

//mode trunk
interface range fastEthernet 0/2 - 4
switchport mode trunk
switchport trunk allowed vlan 61,71,81
exit

////Switch(1)1
enable
conf t
hostname SW1B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface range fastEthernet 0/1 - 3
switchport mode trunk
switchport trunk allowed vlan 61,71,81
exit

////Switch11
enable
conf t
hostname SW11B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface range fastEthernet 0/1 - 2
switchport mode trunk
switchport trunk allowed vlan 61,71,81
exit

////Switch(2)1
enable
conf t
hostname SW2B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface range fastEthernet 0/1 - 3
switchport mode trunk
switchport trunk allowed vlan 61,71,81
exit

////Switch(3)1
enable
conf t
hostname SW3B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface range fastEthernet 0/1 - 4
switchport mode trunk
switchport trunk allowed vlan 61,71,81
exit

////Switch(5)1
enable
conf t
hostname SW5B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface range fastEthernet 0/1 - 4
switchport mode trunk
switchport trunk allowed vlan 61,71,81
exit

////Switch(4)1
enable
conf t
hostname SW4B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface range FastEthernet0/1 - 10
switchport mode trunk
switchport tunk allowed vlan 61,71,81
exit

////Switch(6)1
enable
conf t
hostname SW6B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface range FastEthernet0/1 - 2
switchport mode trunk
switchport tunk allowed vlan 61,71,81
exit

////Switch(7)1
enable
conf t
hostname SW7B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface range FastEthernet0/1 - 2
switchport mode trunk
switchport tunk allowed vlan 61,71,81
exit

////Switch(8)1
enable
conf t
hostname SW8B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface FastEthernet0/1
switchport mode trunk
switchport tunk allowed vlan 61,71,81
exit

////Switch(9)1
enable
conf t
hostname SW9B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface range FastEthernet0/1 - 2
switchport mode trunk
switchport tunk allowed vlan 61,71,81
exit

////Switch(10)1
enable
conf t
hostname SW10B_G10

//creacion vtp
vtp version 2
vtp domain g10
vtp password g10
vtp mode client

//mode trunk
interface range FastEthernet0/1 - 2
switchport mode trunk
switchport tunk allowed vlan 61,71,81
exit

///CONFIGURACION DE MODO ACCES
//Switch(6)1 -> PC6
interface FastEthernet0/3
switchport mode access
switchport access vlan 81

//Switch(7)1 -> PC7
interface FastEthernet0/3
switchport mode access
switchport access vlan 61

//Switch(8)1 -> Laptop2
interface FastEthernet0/2
switchport mode access
switchport access vlan 61

//Switch(9)1 -> PC3
interface FastEthernet0/3
switchport mode access
switchport access vlan 71

//Switch(10)1 -> PC8
interface FastEthernet0/3
switchport mode access
switchport access vlan 71
```

<aside>
💡

Puerta de enlace predeterminada (Lado Izquierdo)

</aside>

```sql
//Router0
enable
conf t
interface gi0/1
no shut
exit

interface gi0/1.11
encapsulation dot1Q 11
ip address 192.178.11.1 255.255.255.0
no shut
exit

interface gi0/1.21
encapsulation dot1Q 21
ip address 192.178.21.1 255.255.255.0
no shut
exit

interface gi0/1.31
encapsulation dot1Q 31
ip address 192.178.31.1 255.255.255.0
no shut
exit

//configuracion trunk switch

//switch0
enable
conf t
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 11,21,31
no shut
exit
```

<aside>
💡

Puerta de enlace predeterminada (Lado derecho )

</aside>

```sql
//Router0
enable
conf t
interface gi0/1
no shut
exit

interface gi0/1.61
encapsulation dot1Q 61
ip address 192.178.61.1 255.255.255.0
no shut
exit

interface gi0/1.71
encapsulation dot1Q 71
ip address 192.178.71.1 255.255.255.0
no shut
exit

interface gi0/1.81
encapsulation dot1Q 81
ip address 192.178.81.1 255.255.255.0
no shut
exit

//configuracion trunk switch

//switch0
enable
conf t
interface fa0/1
switchport mode trunk
switchport trunk allowed vlan 61,71,81
no shut
exit

```

<aside>
💡

Configuración de STP PVST (Lado izquierdo)

</aside>

```sql
//range switch1 - 10
conf t
spanning-tree mode pvst

//verificar cual es el switch raiz

//en nuestro caso nuestro switch raiz , fue el switch 1

enable 
show spanning-tree vlan 11
show spanning-tree vlan 21
show spanning-tree vlan 31

```

<aside>
💡

Configuración de STP Rapid PVST (Lado derecho)

</aside>

```sql
//range switch(0)1 - (10)1
conf t
spanning-tree mode rapid-pvst
//verificar cual es el switch raiz

//en nuestro caso nuestro switch raiz , fue el switch 11

enable 
show spanning-tree vlan 61
show spanning-tree vlan 71
show spanning-tree vlan 81

```

<aside>
💡

Prueba de convergencia 

</aside>

> PVST (Lado izquierdo)
> 

```sql
//Prueba de convergencia

//1. dentificar los enlaces activos  y bloqueados 
//PVST (Lado izquierdo)
//switch 0
show spanning-tree vlan 11,21,31
interface 01-4 --- FW  forwarding

//switch 1 
show spanning-tree vlan 11,21,31
interface 01-3 --- FW  forwarding

//switch 12
show spanning-tree vlan 11,21,31
interface 01 --- FW  forwarding
interface 02 --- BLK  blocked

//switch 2
show spanning-tree vlan 11,21,31
interface 01 --- FW  forwarding
interface 02 --- BLK  blocked
interface 03 --- FW  forwarding

//switch 4
show spanning-tree vlan 11,21,31
interface 01 --- FW  forwarding
interface 02 --- BLK  blocked
interface 03 --- FW  forwarding
interface 04 --- FW  forwarding

//switch 3
show spanning-tree vlan 11,21,31
interface 01-10 --- FW  forwarding

//switch 5
show spanning-tree vlan 11,21,31
interface 01 --- FW  forwarding
interface 02 --- BLK  blocked
interface 03 --- BLK  blocked
interface 04 --- BLK  blocked

//switch 7
show spanning-tree vlan 11
interface 01 --- BLK  blocked
interface 02 --- FW  forwarding
interface 03 --- FW  forwarding

show spanning-tree vlan 21,31
interface 01 --- BLK  blocked
interface 02 --- FW  forwarding

//switch 6
show spanning-tree vlan 11,21
interface 01 --- BLK  blocked
interface 02 --- FW  forwarding

show spanning-tree vlan 31
interface 01 --- BLK  blocked
interface 02 --- FW  forwarding
interface 03 --- FW  forwarding

//switch 8
show spanning-tree vlan 11,21
interface 01 --- FW  forwarding

show spanning-tree vlan 31
interface 01-02 --- FW  forwarding

//switch 9
show spanning-tree vlan 11,31
interface 01 --- FW  forwarding
interface 02 --- FW  forwarding

show spanning-tree vlan 21
interface 01-03 --- FW  forwarding

//switch 10
show spanning-tree vlan 11,31
interface 01 --- FW  forwarding
interface 02 --- FW  forwarding

show spanning-tree vlan 21
interface 01-03 --- FW  forwarding

```

> Rapid PVST (Lado derecho)
> 

```sql
//Prueba de convergencia

//1. dentificar los enlaces activos  y bloqueados 
//Rapid PVST (Lado derecho)
//switch 0
show spanning-tree vlan 61,71
interface 01 --- FW  forwarding
interface 02 --- BLK  blocked
interface 03 --- FW  forwarding
interface 04 --- FW  forwarding

show spanning-tree vlan 81
interface 01-04 --- FW  forwarding

//switch 1 
show spanning-tree vlan 61,71
interface 01 --- FW  forwarding
interface 02 --- BLK  blocked
interface 03 --- FW  forwarding

show spanning-tree vlan 81
interface 01 --- BLK  blocked
interface 02 --- BLK  blocked
interface 03 --- FW  forwarding

//switch 11
show spanning-tree vlan 61,71,81
interface 01 --- FW  forwarding
interface 02 --- FW  forwarding

//switch 2
show spanning-tree vlan 61,71,81
interface 01 --- BLK  blocked
interface 02 --- FW  forwarding
interface 03 --- FW  forwarding

//switch 4
show spanning-tree vlan 61,71,81
interface 01-10 --- FW  forwarding

//switch 3
show spanning-tree vlan 61,71,81
interface 01 --- FW  forwarding
interface 02 --- FW  forwarding
interface 03 --- BLK  blocked
interface 04 --- BLK  blocked

//switch 5
show spanning-tree vlan 61,71,81
interface 01 --- FW  forwarding
interface 02 --- BLK  blocked
interface 03 --- BLK  blocked
interface 04 --- FW  forwarding

//switch 7
show spanning-tree vlan 61
interface 01-03 --- FW  forwarding

show spanning-tree vlan 71,81
interface 01 --- FW  forwarding
interface 02 --- FW  forwarding

//switch 6
show spanning-tree vlan 61,71
interface 01 --- FW  forwarding
interface 02 --- FW  forwarding

show spanning-tree vlan  81
interface 01-03 --- FW  forwarding

//switch 8
show spanning-tree vlan 61
interface 01-2 --- FW  forwarding

show spanning-tree vlan 71,81
interface 01 --- FW  forwarding

//switch 9
show spanning-tree vlan 61,81
interface 01 --- BLK  blocked
interface 02 --- FW  forwarding

show spanning-tree vlan 71
interface 01 --- BLK  blocked
interface 02 --- FW  forwarding
interface 03 --- FW  forwarding

//switch 10
show spanning-tree vlan 61,81
interface 01 --- FW  forwarding
interface 02 --- FW  forwarding

show spanning-tree vlan 71
interface 01-3 --- FW  forwarding

```

<aside>
💡

Rapid PVST (Lado derecho)

</aside>

| Escenario | Protocolo | Red Primaria | Red Básicos | Red Diversificado |
| --- | --- | --- | --- | --- |
| 1 | PVST |        40 (s) |           30(s) |          30(s) |
|  |  |  |  |  |

> Primaria 11
> 

Se verifico con el switcht4, la interface fa0/1 se realizo el shutdown, de la siguiente manera se quedo la configuracion

```sql
//switch 4
show spanning-tree vlan 11,21,31
interface 02 --- FW  forwarding
interface 03 --- BLK  blocked
interface 04 --- BLK  blocked
```

> Basicos 21
> 

Se verifico con el switcht5, la interface fa0/1 se realizo el shutdown, de la siguiente manera se quedo la configuracion

```sql
//switch 5
show spanning-tree vlan 11,21,31
interface 02 --- BLK  blocked
interface 03 --- BLK  blocked
interface 04 --- FW  forwarding
```

> Diversificado 31
> 

Se verifico con el switcht6, la interface fa0/2 se realizo el shutdown, de la siguiente manera se quedo la configuracion

```sql
//switch 5
show spanning-tree vlan 11,21,31
interface 01 --- FW  forwarding
interface 03 --- FW  forwarding
```

| Escenario | Protocolo | Red Primaria | Red Básicos | Red Diversificado |
| --- | --- | --- | --- | --- |
| 1 | Rapid PVST |       0 |          0 |         0 |
|  |  |     |     |  |

> Primaria 61
> 

Se verifico con el switcht1, la interface fa0/3 se realizo el shutdown, de la siguiente manera  se quedo la configuración

```sql
//switch 1
show spanning-tree vlan 61,71,81
interface 01 --- FW  forwarding
interface 02 --- FW  forwarding

```

> Básicos 71
> 

Se verifico con el switcht5, la interface fa0/1 se realizo el shutdown, de la siguiente manera se  quedo la configuración

```sql
//switch 5
interface 02 --- FW  forwarding
interface 03 --- BLK  blocked
interface 04 --- FW  forwarding

```

> Diversificado 81
> 

Se verifico con el switcht7, la interface fa0/2 se realizo el shutdown, de la siguiente manera se  quedo la configuración

```sql
//switch 7
interface 01 --- FW  forwarding
```

<aside>
💡

Comparación de Rapid PVST vs  PVST

</aside>

| Escenario | Protocolo | Red Primaria | Red Básicos | Red Diversificado |
| --- | --- | --- | --- | --- |
| 1 | PVST |        40 (s) |           30(s) |          30(s) |
| 2 | Rapid PVST |       0 |          0 |         0 |

Se elige el escenario 2 debido a que  Rapid PVST converge más rápido por su optimización, pues pasaba menos tiempo pensando como hacer la convergencia y ya al instante cambiaba las interfaces, algunas pasaban de BLK a FW, en cambio en PVST después de eliminar el enlace activo tardaba un tiempo notorio para volver a restablecerse.

<aside>
💡

Seguridad de interfaces de red

</aside>

```sql

//lado izquierdo 
//switch 9 - 10

enable
conf t
interface fa0/3

switchport mode access
switchport access vlan 21
switchport port-security
switchport port-security maximum 1
switchport port-security violation shutdown
switchport port-security mac-address sticky
end 
wr

//lado rechero
//switch(9)1 - 10

enable
conf t
interface fa0/3

switchport mode access
switchport access vlan 71
switchport port-security
switchport port-security maximum 1
switchport port-security violation shutdown
switchport port-security mac-address sticky
end 
wr

```

<aside>
💡

Enrutamiento 

</aside>

```sql
//router 0

interface gigabitEthernet 0/0
ip address 10.8.13.1 255.255.255.0
no shut
exit

//EIGRP 

conf t
router eigrp 10
network 10.8.13.1 0.0.0.255
network 192.178.11.1 0.0.0.255
network 192.178.21.1 0.0.0.255
network 192.178.31.1 0.0.0.255
no auto-summary
exit

//router 1

interface gigabitEthernet 0/
ip addreess 10.8.13.2 255.255.255.0
no shut

interface gigabitEthernet 0/1
ip addreess 10.8.12.1 255.255.255.0
no shut

//EIGRP 

conf t
router eigrp 10
network 10.8.13.2 0.0.0.255
network 10.8.12.1 0.0.0.255

no auto-summary
exit

//rip

router rip
version 2

network 10.8.13.2
network 10.8.12.1

exit

//router3
interface gigabitEthernet 0/0
ip address 10.8.11.1 255.255.255.0
no shut
exit

router ospf 10
network 10.8.11.1 0.0.0.255 area 0
network 192.178.61.0 0.0.0.255 area 0
network 192.178.71.0 0.0.0.255 area 0
network 192.178.81.0 0.0.0.255 area 0
exit

//router4

interface gigabitEthernet 0/1
ip address 10.8.11.2 255.255.255.0
no shut
exit

interface gigabitEthernet 0/0
ip address 10.8.12.2 255.255.255.0
no shut
exit

router ospf 10
network 10.8.11.2 0.0.0.255 area 0
network 10.8.12.2 0.0.0.255 area 0

exit

//rip

router rip
version 2

network 10.8.11.2
network 10.8.12.2

exit
```

<aside>
💡

Redistribute

</aside>

```sql
//router 1

//Redistribute EIGRP
conf t
router rip
 version 2
 redistribute eigrp 10 metric 5
 no auto-summary
 exit
 
 
 //Redistribute RIP
 
 conf t
router eigrp 10
 redistribute rip metric 10000 100 255 1 1500
 no auto-summary
exit

//router4

//Redistribute RIP
conf t
	router ospf 10
	redistribute rip subnets
exit

//Redistribute OSPF

conf t
	router rip
	version 2
	redistribute ospf 10 metric 5
exit

sh run | section eigrp

sh run | section ospf

sh run | section rip

```

<aside>
➡️

Enlace al repositorio

</aside>

[https://github.com/helenrodas/REDES2_2S2025_G10.git](https://github.com/helenrodas/REDES2_2S2025_G10.git)