### Autores:
* Luis Ángel Bernal Pérez
* Camilo Andres Tarazona Viana
* Diego Andres Avila Colmenares

## Introducción 
La documentación contenida en esta Wiki tendra la siguiente información:
1. Explicación y desarrollo del esquema de direccionamiento del IPv4
2. Montaje y configuración de la topología requerida
3. Explicación y configuración de los servicios de red 
4. Respuestas a las preguntas solicitadas en la aplicación presentada.
5. Validaciones 

## 1. Esquema de direccionamiento del IPv4

Para el desarrollo de la topología propuesta en el laboratorio, se van a tener en cuenta en orden las siguientes consideraciones:
* El tamaño de la red
* Tipo de direccionamiento
* Reserva de direcciones y jerarquía de estas
* Enrutamiento

Requerimientos: 

![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/cbb5d9c7-5cf8-4c67-ac75-49ceaf55b766)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/4a3e3b48-4448-43b9-ae5d-32645d0f6ae7)

Tabla: 

![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/6ce87361-4d61-4363-895d-52b1a6c92420)


Procedimiento:
Dado que nuestro grupo era el numero 5, se realizo el direccionamiento adicionanando en el lugar de las x: 

![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/809ef6a2-d0e7-4033-90c2-7f364c957b19)

![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/33113e81-5b0e-451f-a704-f791e61794a9)


## 2. Montaje en cisco de la topología 

Solicitada: 

![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/2b4c67c2-35a1-4e34-b214-66a6eba6e338)

Construida: 

![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/e5914f9b-e937-4f70-a107-293243b78cc3)

Como fue solicitado, el montaje fue realizado con el modelo de router 2811, el modelo de switch 2960 y el modelo de multilayer switch 3650.

Para la configuración tuvimos en cuenta la configuración basica proveída por cisco teniendo en cuenta el esquema del punto 1

![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/24cd1f41-e9c3-44a3-8d54-1df0419b33ce)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/cf231206-c677-420e-a172-33351a09c535)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/8e44a7ec-305e-448c-93b4-801f05610733)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/6efd4b7d-3a97-47cd-bb5b-d9c74ad7769e)

Esto fue realizado con los siguientes comandos. Adicionalmente de las configuraciones basicas se realizo la configuración de las distintas vlans y ACL.

**Para el router bogota:** 
* Router#enable
* Router#configure terminal
* Enter configuration commands, one per line.  End with CNTL/Z.
* Router(config)#ip dhcp excluded-address 172.21.0.1
* Router(config)#ip dhcp excluded-address 172.21.1.1
* Router(config)#ip dhcp excluded-address 172.21.2.1
* Router(config)#ip dhcp excluded-address 172.21.2.65
* Router(config)#ip dhcp excluded-address 172.21.2.129
* Router(config)#ip dhcp pool guest
* Router(dhcp-config)#network 172.21.0.0 255.255.255.0
* Router(dhcp-config)#default-router 172.21.0.1
* Router(dhcp-config)#dns-server 161.130.6.1
* Router(dhcp-config)#exit
* Router(config)#ip dhcp pool internal
* Router(dhcp-config)#network 172.21.1.0 255.255.255.0
* Router(dhcp-config)#default-router 172.21.1.1
* Router(dhcp-config)#dns-server 161.130.6.1
* Router(dhcp-config)#exit
*¨Router(config)#ip dhcp pool server
* Router(dhcp-config)#network 172.21.2.0 255.255.255.192
* Router(dhcp-config)#default-router 172.21.2.1
* Router(dhcp-config)#dns-server 161.130.6.1
* Router(dhcp-config)#exit
* Router(config)#ip dhcp pool voip
* Router(dhcp-config)#network 172.21.2.64 255.255.255.192
* Router(dhcp-config)#default-router 172.21.2.65
* Router(dhcp-config)#dns-server 161.130.6.1
* Router(dhcp-config)#exit
* Router(config)#ip dhcp pool native
* Router(dhcp-config)#network 172.21.2.128 255.255.255.192
* Router(dhcp-config)#default-router 172.21.2.129
* Router(dhcp-config)#dns-server 161.130.6.1
* Router(dhcp-config)#exit
* Router(config)#end
* Router#copy running-config startup-config
* Destination filename [startup-config]? 
* Building configuration...
* [OK]

**vlans**

* Switch(config)#vlan 10
* Switch(config-vlan)#name guess
* Switch(config-vlan)#vlan 20
* Switch(config-vlan)#name internal
* Switch(config-vlan)#vlan 30 
* Switch(config-vlan)#name server
* Switch(config-vlan)#vlan 40
* Switch(config-vlan)#name 40
* Switch(config-vlan)#name voip
* Switch(config-vlan)#vlan 50
* Switch(config-vlan)#name 50
* Switch(config-vlan)#name native
* Switch(config-vlan)#do sh vlan
* int fa 0/1
* sw mode trunk
* int range fa 0/2
* sw mode trun
* Switch(config-if-range)#int range fa 0/3
* Switch(config-if-range)#switchport access vlan 20
* Switch(config-if-range)#int range fa 0/4
* Switch(config-if-range)#switchport access vlan 10
* Switch(config-if-range)#int range fa 0/5
*Switch(config-if-range)#switchport access vlan 40
* Switch(config-if-range)#int range fa 0/6
* Switch(config-if-range)#switchport access vlan 30
* Switch(config-if-range)#do sh vlan
* Switch(config-if-range)#interface range fa 0/7-24
* Switch(config-if-range)#switchport mode access
* Switch(config-if-range)#switchport access vlan 50
* Switch(config-if-range)#do sh vlan
* Switch(config)#interface vlan 10
* Switch(config-if)#ip add 10.5.0.1 255.255.255.0
* Switch(config-if)#no sh
* Switch(config-if)#interface vlan 20
* Switch(config-if)#ip 10.5.1.1 255.255.255.0	
* Switch(config-if)#no sh
* Switch(config-if)#interface vlan 30
* Switch(config-if)#ip add 10.5.2.1 255.255.255.192
* Switch(config-if)#no sh
* Switch(config-if)#interface vlan 40
* Switch(config-if)#ip add 10.5.2.65 255.255.255.192
* Switch(config-if)#no sh
* Switch(config-if)#interface vlan 50
* Switch(config-if)#ip add 10.5.2.129 255.255.255.192
* Switch(config-if)#no sh
* Switch(config-if)#

**Switch de Bogota:**

* Switch>enable
* Switch#
* Switch#configure terminal
* Enter configuration commands, one per line.  End with CNTL/Z.
* Switch(config)#
* Switch(config)#vlan 10
* Switch(config-vlan)# name guest
* Switch(config-vlan)#vlan 20
* Switch(config-vlan)# name internal
* Switch(config-vlan)#vlan 30
* Switch(config-vlan)# name server
* Switch(config-vlan)#vlan 40
* Switch(config-vlan)# name voip
* Switch(config-vlan)#vlan 50
* Switch(config-vlan)# name native
* Switch(config-vlan)#
* %CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on FastEthernet0/5 (40), with Switch FastEthernet0/1 (1).

* %CDP-4-NATIVE_VLAN_MISMATCH: Native VLAN mismatch discovered on FastEthernet0/5 (40), with Switch FastEthernet0/1 (1).

* Switch(config-vlan)#end
* Switch#configure terminal
* Enter configuration commands, one per line.  End with CNTL/Z.
* Switch(config)#interface FastEthernet0/5
* Switch(config-if)#
* %SYS-5-CONFIG_I: Configured from console by console

* Switch(config-if)#
* Switch(config-if)#switchport access vlan 1
* Switch(config-if)#
* Switch(config-if)#exit
* Switch(config)#interface FastEthernet0/6
* Switch(config-if)#
* Switch(config-if)#exit
* Switch(config)#interface FastEthernet0/1
* Switch(config-if)#
* Switch(config-if)#exit
* Switch(config)#interface FastEthernet0/2
* Switch(config-if)#
* Switch(config-if)#exit
* Switch(config)#interface FastEthernet0/3
* Switch(config-if)#exit
* Switch(config)#interface vlan 10
* Switch(config-if)#ip address 172.21.0.1 255.255.255.0
* Switch(config-if)#no shutdown
* Switch(config-if)#exit
* Switch(config)#interface vlan 20
* Switch(config-if)#ip address 172.21.1.1 255.255.255.0
* Switch(config-if)#no shutdown
* Switch(config-if)#exit
* Switch(config)#interface vlan 30
* Switch(config-if)#ip address 172.21.2.1 255.255.255.192
* Switch(config-if)#no shutdown
* Switch(config-if)#exit
* Switch(config)#interface vlan 40
* Switch(config-if)#ip address 172.21.2.65 255.255.255.192
* Switch(config-if)#no shutdown
* Switch(config-if)#exit
* Switch(config)#interface vlan 50
* Switch(config-if)#ip address 172.21.2.129 255.255.255.192
* Switch(config-if)#no shutdown
* Switch(config-if)#exit
* Switch(config)#exit

**Pantallazos de la configuración:**
**Switches**
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/2ff47556-0e9d-44f3-8dcc-87a72370ed92)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/ae1f83b2-d679-4e38-8620-ec400e202cc3)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/88c07e70-52d1-45e6-a1e7-bb828a50221e)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/e1a7da64-3f83-456d-bc75-3d3e9c6d9d70)

**Routers:**
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/586ffc82-86e4-41a8-b52d-27246fc80f4d)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/fc478078-4521-43a3-a92d-b80ba807ac56)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/ac3b8432-d6dc-4b15-a13d-a77cf50f2d93)

Por ultimo para la configuración basica, tocaba realizar la configuracion del multilayer switch:
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/fd0c1479-8d64-436b-9cff-1baffcecf30c)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/9d234f36-41db-41b9-bd6c-cb117c535d63)

Para realizar la configuración de este, adicionalmente de la configuración tradicional y a las vlan, teniamos que tener en cuenta el enrutamiento ip. 

![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/c7db96f4-12da-4088-bb90-de2f74f69dc4)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/295934fb-7918-4621-8e39-06d6d7f10b58)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/414cfc9b-e5b9-484d-a628-76e4402e5f12)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/e7bebf7a-2c25-4f0d-b26d-865054f6e331)

## 3. Configuración de los servicios de red

Dado a nuestras iniciales el nombre de la pagina a la que tendriamos que dar acceso es acd.net

![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/89d0b6b2-f551-4dba-804e-628fb9902960)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/6d6a8f67-f35a-4982-b63e-b57c86e5fbf0)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/21e2032d-ba49-4b99-9ec1-e323a3f0e40d)


4. Comprobación paquetes entre vlans

![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/134d51e9-9ea2-4d56-b09b-af63e552164d)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/419a8431-978a-49af-91c6-605da5450112)
![image](https://github.com/diegoac231/Lab-1-Redes-y-Servicios-IPv4/assets/125577841/ab460036-2926-46d0-8f30-e1bea84ff1d6)

# Actas de Reunión 

**Reunion 1:**

Fecha y hora de inicio de sesión: sábado 13 de agosto 8:00 pm

Asistentes:
* Luis Ángel Bernal Pérez
* Camilo Andres Tarazona Viana
* Diego Andres Avila Colmenares

Tema para abordar:
División de tareas y roles para la actividad.

Desarrollo:
Luis Ángel Bernal Pérez: Configuración basica switches y routers
Camilo Andres Tarazona Viana: Montaje de la topología
Diego Andres Avila Colmenares: Adelanto documentación y actas requeridas

**Reunión 2:**

Fecha y hora de inicio de sesión: Miercoles 16 de agosto 9:00 pm

Asistentes:
* Luis Ángel Bernal Pérez
* Camilo Andres Tarazona Viana

Tema para abordar:
Configuración inicial 

Desarrollo:
Luis Ángel Bernal Pérez: Direccionamiento
Camilo Andres Tarazona Viana: Configuración basica switches y routers

**Reunión 3:**

Fecha y hora de inicio de sesión: Jueves 17 de agosto 11:00 pm

Asistentes:
* Luis Ángel Bernal Pérez
* Camilo Andres Tarazona Viana
* Diego Andres Avila Colmenares

Tema para abordar:
Multilayer switch, dns, http, trunk 

Desarrollo:
Luis Ángel Bernal Pérez: Desarrollo Enrutamiento
Camilo Andres Tarazona Viana: Investigación y desarrollo trunk
Diego Andres Avila Colmenares: Investigación Dns y multilayer switch y documentación

**Reunión 4:**

Fecha y hora de inicio de sesión: Viernes 18 de agosto 11:00 pm

Asistentes:
* Luis Ángel Bernal Pérez
* Camilo Andres Tarazona Viana

Tema para abordar:
Dialogo routers isp

Desarrollo:
Luis Ángel Bernal Pérez: 
Camilo Andres Tarazona Viana: 

**Reunión 5:**

Fecha y hora de inicio de sesión: Sabado 19 de agosto 6:00 pm

Asistentes:
* Luis Ángel Bernal Pérez
* Camilo Andres Tarazona Viana
* Diego Andres Avila Colmenares}

Tema para abordar:
Comprobación de conexiones y dialogo dhcp

Desarrollo:
Luis Ángel Bernal Pérez: 
Camilo Andres Tarazona Viana: 
Diego Andres Avila Colmenares: 

### Referencias: 
* Jorge Armijo. Configuracion de Inter-VLAN Routing (Multilayer Switch) - Parte 2. (11 de abril de 2020). Accedido el 19 de agosto de 2023. [Video en línea]. Disponible: https://www.youtube.com/watch?v=VOX3gNV0Q58
* C. Virtual. "Configuracion basica de un switch Cisco - eClassVirtual - Cursos Cisco en línea". eClassVirtual - Cursos Cisco en línea. https://eclassvirtual.com/configuracion-basica-de-un-switch-cisco/
* InicioNG. Cisco Packet Tracer – video 2.1: Enrutamiento Estático con 2 Routers, conexión entre subredes. (15 de mayo de 2022) [Video en línea]. Disponible: https://www.youtube.com/watch?v=lK3a-6zzQs0
* R. W. "Puerto HTTPS: comprende qué es y cómo usarlo". Tutoriales Hostinger. https://www.hostinger.co/tutoriales/puerto-https 
* Cisco. "Configurar y filtrar listas de acceso IP". Cisco. https://www.cisco.com/c/es_mx/support/docs/security/ios-firewall/23602-confaccesslists.html 
* E. Mier. "Protocolos de Enrutamiento". ▷ Biblioteca Universitaria - UTB. https://biblioteca.utb.edu.co/notas/tesis/0045016.pdf 

