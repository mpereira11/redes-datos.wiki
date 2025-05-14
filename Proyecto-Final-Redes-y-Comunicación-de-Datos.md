**Sara Zuluaga, Carlos Montaña, Martin Pereira**

# Introducción
Para la culminación del curso de Redes y Comunicación de Datos, se trabajó en una configuración e implementación de una red corporativa moderna simulada utilizando el programa Cisco Packet Tracer. El objetivo principal es integrar los conocimientos adquiridos durante el curso, tales como direccionamiento IPv4/IPv6, configuración de servicios de red, protocolos de enrutamiento, VLANs, listas de control de acceso (ACLs), y soluciones para monitoreo y seguimiento remoto de activos.

El escenario propuesto abarca una empresa con oficinas en Bogotá y Madrid, que deben estar interconectadas de forma eficiente y segura a través de una red WAN. El desafío era que la red soportara servicios críticos como HTTP/HTTPS, DNS, SNMP, VPN IPsec y mecanismos para la transición hacia IPv6. Además de permitir el monitoreo en tiempo real de los empleados mediante tecnología Bluetooth y aplicaciones desarrolladas sobre sockets TCP.

# Síntesis de la Metodología
**Diseño de Red y Subneteo**

Se analizó la topología dada y se desarrolló el esquema de direccionamiento IPv4 e IPv6. Se definieron subredes específicas para cada zona (DMZ, INTRANET BOG, INTRANET MAD e INTERNET).

**Montaje Físico y Cableado**

Se conectaron interfaces correctas entre routers, switches y PCs. Además, se creó una tabla con todos los conexiones de cableado para mayor facilidad. Se validó conectividad básica usando comandos ping.

**Configuración de Dispositivos**

Se configuraron routers, switches capa 2 y capa 3, y servidores para soportar servicios de DHCP, DNS, HTTPs, VPN, ACLs, y túneles IPv6-over-IPv4. Las interfaces fueron asignadas, las VLANs definidas y los puertos asignados correctamente.

**Verificación de Servicios**

Se probó funcionalidad de servicios como DHCPv6, resolución DNS con AAAA records, VPN IPsec, y protocolos de enrutamiento (OSPF).

**Implementación de la Aplicación Employee Tracker**

Se desarrollaron 3 scripts en Python con sockets TCP:
* PC4 (Tracker App): Genera coordenadas y estado de actividad.
* Tracker Server (Relay): Recibe el mensaje y lo reenvía a PC7.
* PC7 (Dashboard): Visualiza en tiempo real los mensajes del empleado.


# Diseño estructurado de topología
El diseño de la red corporativa propuesta incluye una variedad de dispositivos y servicios que trabajan de manera conjunta para ofrecer conectividad, seguridad y funcionalidad a los usuarios internos y externos. A continuación, se describen los elementos más relevantes y sus funciones dentro de la solución.

![image](https://github.com/user-attachments/assets/c08583b2-4c5b-4f95-bca4-e149daaf917c)

La topología de red diseñada se encuentra segmentada en distintas zonas funcionales, cada una con roles definidos, políticas de seguridad específicas, direccionamiento propio y configuraciones personalizadas. Esto permite una arquitectura modular, escalable y segura que refleja escenarios empresariales reales.

## Descripción general por Zona

### Intranet BOG (IPv6)
Aloja las estaciones de trabajo de los empleados en la sede principal (BOG).

**Componentes**
* PCs: PC1, PC2, PC3, PC4 (Tracker App)
* Switches (2960): SW1_BOG, SW2_BOG, SW3_BOG
* Router(2811): R1_BOG
* Impresoras
* Servidor: DHCP_Server

### Intranet MAD (IPv6)
Aloja las estaciones de trabajo de los empleados en la sede de Madrid (MAD).

**Componentes**

* PCs: PC5, PC6, PC7 (Tracker Dashboard), PC8
* Switches (2960): SW4_MAD, SW5_MAD, SW_MAD
* Router (2811): R2_ESP
* Impresoras

### DMZ (Zona Desmilitarizada) - (IPv6)
Aloja servidores públicos de la organización como Web Server, DNS Server y el servidor intermedio del sistema Tracker (Tracker Server). Esta zona está protegida por ACLs y acceso segmentado.

**Componentes**

* Servidores: Web Server, DNS Server, Tracker Server
* Switches (2960): SW_DMZ
* Router (2811): R1_BOG (interfaz conectada directamente a la DMZ)

### Internet (IPv4)
Conecta la sede principal (BOG) y la sede remota (MAD) mediante enlaces WAN. Permite la propagación de rutas mediante OSPFv2 y el establecimiento de túneles para la comunicación de direcciones IPv6 e IPv4.

**Componentes**
* Routers: R1_BOG, R2_ESP
* Routers: ISP_BOG, ISP_NET, ISP_FL, ISP_ESP

## Tabla de VLANs
Tanto la zona de Intranet BOG, como la zona de Intranet MAD tienen las mismas 4 VLANs en cuanto a nombre, sin embargo cada una de ellas tiene diferentes IP address space dependiendo de la zona. 

**VLANs**

![image](https://github.com/user-attachments/assets/3d69a4b6-0bd5-4a41-8a5d-de2746947d05)

## Conexiones Cableado
Se creo una tabla para tener con mayor facilidad información acerca de cuales son las conexiones entre los dispositivos y principalmente sus respectivas interfaces. Estos es importante tenerlo documentado ya que para poder realizar una correcta configuración de los dispositivos es necesario saber cual es la interfaz conectada.

![image](https://github.com/user-attachments/assets/4f6c770e-1b81-4824-bb3e-b94142c8660c)

![image](https://github.com/user-attachments/assets/e2489dee-ff25-4d4e-a00f-21e9eba53acc)

![image](https://github.com/user-attachments/assets/291d7a25-4e88-4556-be7e-527530eaba83)

![image](https://github.com/user-attachments/assets/f5f07ed1-dc83-4ebc-a2b1-7be6564e04da)

## Tablas de Direccionamiento
**Zona Intranet BOG**

![image](https://github.com/user-attachments/assets/90054708-b86e-4405-ac5c-bacd3cafdcc8)

**Zona Intranet MAD**

![image](https://github.com/user-attachments/assets/3940cf5a-c35d-43b8-89e1-4eb482b06b0c)

**Zona DMZ**

![image](https://github.com/user-attachments/assets/ea4eb90f-5008-4ef6-8718-7fabf8eed7d4)




# Configuración de Dispositivos
### Switches

[SW1#show running-config.txt](https://github.com/user-attachments/files/20207460/SW1.show.running-config.txt)

[SW2#show running-config.txt](https://github.com/user-attachments/files/20207497/SW2.show.running-config.txt)

[SW3#show running-config.txt](https://github.com/user-attachments/files/20207551/SW3.show.running-config.txt)

[SW_MAD#show running-config.txt](https://github.com/user-attachments/files/20207604/SW_MAD.show.running-config.txt)

[SW4#show running-config.txt](https://github.com/user-attachments/files/20207631/SW4.show.running-config.txt)

[SW5#show running-config.txt](https://github.com/user-attachments/files/20207662/SW5.show.running-config.txt)

### Routers

[R1_BOG#show running-config.txt](https://github.com/user-attachments/files/20207757/R1_BOG.show.running-config.txt)

[R2_ESP#show running-config.txt](https://github.com/user-attachments/files/20207803/R2_ESP.show.running-config.txt)

[ISP_BOG#show running-config.txt](https://github.com/user-attachments/files/20207828/ISP_BOG.show.running-config.txt)

[ISP_NET#show running-config.txt](https://github.com/user-attachments/files/20207857/ISP_NET.show.running-config.txt)

[ISP_FL#show running-config.txt](https://github.com/user-attachments/files/20207887/ISP_FL.show.running-config.txt)

[ISP_ESP#show running-config.txt](https://github.com/user-attachments/files/20207900/ISP_ESP.show.running-config.txt)

### Servidores

**Web Server**

![image](https://github.com/user-attachments/assets/f02a7222-7d53-41ef-92b0-852e052aba36)

![image](https://github.com/user-attachments/assets/7de937b6-8bc0-4741-88a3-609d3b5d852c)

**DNS Server**

![image](https://github.com/user-attachments/assets/b13cb769-0306-47c6-805b-5bebd79be0b8)

![image](https://github.com/user-attachments/assets/a1a4176f-dd3b-45f8-a2bc-b45dc94c1156)

**Tracker Server**

![image](https://github.com/user-attachments/assets/6ec9493d-e285-402e-93ff-5d9afd0fd88b)

# Verificaciones de conectividad y red

### Configuración de Interfaces Router 1 (BOG)

![image](https://hdiew0w560.ufs.sh/f/KiaKC5IYb10GvaXOHRbsZe0mX1DENzYg9P3QibKrACkJ6qIf)

### Verificacion de comunicación VLAN, Inter-VLAN, Interzona

Se implementó una segmentación lógica de la red mediante VLANs, lo que permitió separar grupos de usuarios por funciones, aumentar la seguridad interna y reducir el dominio de broadcast.

![image](https://github.com/user-attachments/assets/4dd89348-13ba-46a7-a6d4-a88d58d06c25)

![image](https://github.com/user-attachments/assets/a363f489-4c94-499b-9f45-4f767ae8a0f2)

### Configuración ACLs Router 1 (BOG)

![image](https://hdiew0w560.ufs.sh/f/KiaKC5IYb10GqJnZma8CgoD7GQLX3s0TIp6Z8xeYrycv2BSj)

### Verificacion de ACLs para Web Server

Se configuraron para controlar el acceso a servicios según la ubicación y el perfil del usuario. Se impusieron restricciones como que los usuarios internos en Bogotá solo pueden acceder al servidor web por HTTPS (puerto 443) y los invitados acceden únicamente por HTTP (puerto 80). De esta forma, en Madrid los usuarios internos también acceden por HTTPS, y los invitados solo por HTTP.

**Zona BOG**

![image](https://github.com/user-attachments/assets/9c897ee0-ed91-4659-9bd2-8a24ed278f3d)

![image](https://github.com/user-attachments/assets/8542e1cc-8a91-4e8a-ae43-156e184ab899)

**Zona MAD**

![image](https://github.com/user-attachments/assets/563d0cb4-ec27-4137-be3f-1fc00a97e4ff)

![image](https://github.com/user-attachments/assets/a43feb99-5875-45b6-a4df-fc254edbb033)


### Comprobación de rutas y OSPF

**R1_BOG**

![image](https://github.com/user-attachments/assets/8d754c42-f45e-4769-808f-74172d9884af)

**R2_ESP**

![image](https://github.com/user-attachments/assets/7c1ee790-d2c0-4262-afa2-d3171a333926)

### Tunel IPv6 - IPv4

![image](https://github.com/user-attachments/assets/cf9982af-914b-4006-8202-a83bfc4825f3)

![image](https://github.com/user-attachments/assets/a3007f6a-6462-4301-8148-895bdf99e16b)

![image](https://github.com/user-attachments/assets/27e7bfd5-b149-43bb-8fed-c25cf7a75107)











# Problematicas presentadas



# App Employee Tracker

Durante el desarrollo del proyecto, no se logró completar la implementación funcional de la solución Employee Tracker, debido a limitaciones de tiempo y la complejidad técnica que implicaba el uso de sockets TCP para la comunicación entre aplicaciones distribuidas en la red. Aunque se estructuró la lógica general del sistema y se intentaron pruebas iniciales de conectividad, no fue posible finalizar una versión funcional que cumpliera con todos los requerimientos definidos en el enunciado del proyecto.










## Desarrollo de Solución
En esta topología se agrupan dispositivos por áreas funcionales (VLANs) y se interconectan por switches de capa 2 y 3. Se establecen enlaces troncales IEEE 802.1Q para permitir la comunicación inter-VLAN, y se utilizaron protocolos como OSPF para el enrutamiento dinámico y su redistribución.


> ![image](https://hdiew0w560.ufs.sh/f/KiaKC5IYb10Gd80k4r6FEKHs7uGLg6SDibp58mlxcOJnPN2X)



### Elementos de la Red
* El diseño de la red corporativa propuesta incluye una variedad de dispositivos y servicios que trabajan de manera conjunta para ofrecer conectividad, seguridad y funcionalidad a los usuarios internos y externos. A continuación, se describen los elementos más relevantes y sus funciones dentro de la solución.

**Dispositivos:**
* Estos son los dispositivos presentes en la topología del proyecto.

**Routers**
* Los routers son dispositivos encargados de interconectar redes distintas y de enrutar paquetes de datos entre ellas. También fueron configurados para soportar protocolos de enrutamiento dinámico como OSPF o EIGRP, tanto para IPv4 como IPv6, además de participar en la configuración de túneles VPN IPsec para garantizar seguridad en la transmisión de datos sensibles.

**Switches**
* Los switches operan en el nivel de enlace de datos del modelo OSI y se encargan de interconectar dispositivos dentro de una misma red local (LAN), formando las distintas VLANs. Se utilizaron para segmentar la red corporativa en áreas lógicas como administración, invitados, recursos humanos, etc., lo cual mejora la seguridad y eficiencia del tráfico.

**Servidor Web**
* Este servidor aloja una página web personalizada con un nombre de dominio gestionado por un servidor DNS interno. Se configuraron ACLs para permitir el acceso desde distintas VLANs solo a través del protocolo autorizado (HTTP o HTTPS) según el rol del usuario. La ubicación de 3 de los 4 dispositivos en la zona DMZ asegura que se pueda acceder desde el exterior sin comprometer la seguridad de la red interna.

**Servidor DNS**
* Es el encargado de resolver nombres de dominio a direcciones IP dentro de la red simulada. La configuración DNS es esencial para permitir que los dispositivos accedan a servicios web utilizando URLs amigables y no direcciones IP.

**Servidor Tracker**
* Ubicado también en la DMZ, este servidor ejecuta la aplicación Tracker Relay, la cual recibe paquetes de localización enviados desde la Tracker App instalada en un PC de la sede Bogotá. Su función es reenviar estos datos al Tracker Dashboard ubicado en la sede Madrid. Este componente centraliza el seguimiento de empleados usando tecnología Bluetooth simulada.

**PCs**
* Estos dispositivos representan a los usuarios finales. El PC4 en la sede de Bogotá, ejecuta la aplicación Tracker App, que simula la detección de beacons BLE (Bluetooth Low Energy) y el envío de datos por sockets TCP. Y el PC7 en la sede de Madrid, ejecuta la Tracker Dashboard, que visualiza la ubicación y nivel de actividad de los empleados.

### Servicios y Configuraciones
**Esquema de Direccionamiento IPv4 e IPv6**
* Se diseñó un esquema dual-stack que permite la coexistencia y transición entre IPv4 e IPv6. Donde para IPv4 se utilizaron bloques privados con segmentación por VLAN (subneteo) y direcciones estáticas o dinámicas según el rol del dispositivo. Y para IPv6 se aplicaron prefijos específicos por segmento de red con asignación automática mediante SLAAC (Stateless Address Autoconfiguration) y DHCPv6 donde fue necesario.

**VLANs y Troncales**
* Se implementó una segmentación lógica de la red mediante VLANs, lo que permitió separar grupos de usuarios por funciones, aumentar la seguridad interna y reducir el dominio de broadcast.

**Enrutamiento Inter-VLAN**
* Se hizo uso de protocolos como:
- OSPFv2: Es un protocolo de enrutamiento de estado de enlace diseñado para redes IPv4 que calcula la ruta más corta usando el algoritmo de Dijkstra y también organiza la red en áreas jerárquicas para mejorar el rendimiento y escalabilidad.
- EIGRP: Es un protocolo de enrutamiento que usa características tanto de vector distancia como de estado de enlace y mantiene una tabla con las mejores rutas y rutas de respaldo.

**Listas de Control de Acceso (ACLs)**
* Se configuraron para controlar el acceso a servicios según la ubicación y el perfil del usuario. Se impusieron restricciones como que los usuarios internos en Bogotá solo pueden acceder al servidor web por HTTPS (puerto 443) y los invitados acceden únicamente por HTTP (puerto 80). De esta forma, en Madrid los usuarios internos también acceden por HTTPS, y los invitados solo por HTTP.








