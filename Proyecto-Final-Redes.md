# Proyecto Final - Redes y Comunicación de Datos
Sara Zuluaga, Carlos Montaña, Martin Pereira

## Introducción
Para la culminación del curso de Redes y Comunicación de Datos, se trabajó en una configuración e implementación de una red corporativa moderna simulada utilizando el programa Cisco Packet Tracer. El objetivo principal es integrar los conocimientos adquiridos durante el curso, tales como direccionamiento IPv4/IPv6, configuración de servicios de red, protocolos de enrutamiento, VLANs, listas de control de acceso (ACLs), y soluciones para monitoreo y seguimiento remoto de activos.

El escenario propuesto abarca una empresa con oficinas en Bogotá y Madrid, que deben estar interconectadas de forma eficiente y segura a través de una red WAN. El desafío era que la red soportara servicios críticos como HTTP/HTTPS, DNS, SNMP, VPN IPsec y mecanismos para la transición hacia IPv6. Además de permitir el monitoreo en tiempo real de los empleados mediante tecnología Bluetooth y aplicaciones desarrolladas sobre sockets TCP.

## Desarrollo de Solución
Topología utilizada


![image](https://hdiew0w560.ufs.sh/f/KiaKC5IYb10Gd80k4r6FEKHs7uGLg6SDibp58mlxcOJnPN2X)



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

### Tipos de Redes
**Red LAN(Red de Área Local)**
Esta red está limitada a un sector o espacio geográfico reducido como se podrían ver en casas, oficinas o campus universitarios. Están caracterizadas también por ofrecer una alta velocidad y baja latencia. En el caso de la actividad este tipo de red es evidente y esta formada por los dispositivos personales que están conectados al access point y el mismo router inalámbrico. 

**Red WAN (Red de Área Amplia)**
Estas redes abarcan distancias mucho mayores y son las que interconectan múltiples redes LAN, estas suelen utilizar infraestructura externa tales como satélites o fibra óptica. En esta actividad planteamos una conexión de red WAN entre el router inalámbrico, modem, nube y servidor de Netflix. Podemos ver como estamos permitiendo una comunicación de elementos fuera de una red local y también un acceso a internet.

### Topología de red
El tipo de topología que fue utilizada es una topología en estrella, donde los dispositivos personales (computadores y celulares) están conectados a un nodo central, en este caso, el access point que permite una distribución de conexión pareja y de manera eficiente. Esta topología se escogió debido a la facilidad que presenta en su administración y composición, además de que es la topología por excelencia para redes LAN diseñadas para hogares.





