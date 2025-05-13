# Proyecto Final - Redes y Comunicación de Datos
Sara Zuluaga, Carlos Montaña, Martin Pereira

## Introducción
Para la culminación del curso de Redes y Comunicación de Datos, se trabajó en una configuración e implementación de una red corporativa moderna simulada utilizando el programa Cisco Packet Tracer. El objetivo principal es integrar los conocimientos adquiridos durante el curso, tales como direccionamiento IPv4/IPv6, configuración de servicios de red, protocolos de enrutamiento, VLANs, listas de control de acceso (ACLs), y soluciones para monitoreo y seguimiento remoto de activos.

El escenario propuesto abarca una empresa con oficinas en Bogotá y Madrid, que deben estar interconectadas de forma eficiente y segura a través de una red WAN. El desafío era que la red soportara servicios críticos como HTTP/HTTPS, DNS, SNMP, VPN IPsec y mecanismos para la transición hacia IPv6. Además de permitir el monitoreo en tiempo real de los empleados mediante tecnología Bluetooth y aplicaciones desarrolladas sobre sockets TCP.

## Desarrollo de Solución
A partir del objetivo del proyecto, se diseñó e implemento la siguiente red domestica como propuesta de solución para el problema planteado. 


![image](https://github.com/user-attachments/assets/62d794d5-c618-4c40-a958-dfb299285d5f)


Para la creación de esta red se debió tener en cuenta cada uno de los elementos y dispositivos involucrados, los distintos tipos de redes que permiten la interconexión de los dispositivos, topología de red, arquitectura y servicios de red, y los modelos y protocolos pertinentes.

### Elementos de la Red
Cada uno de los elementos y sus respectivas funciones dentro de la red fueron los siguientes:
 
**Computadores y celulares personales**
* Estos son cada uno de los dispositivos de los miembros de la familia dentro de la vivienda. El objetivo es que cada uno de ellos sea capaz de navegar a través del servicio de Netflix.com.

* Estos dispositivos son conectador inalámbricamente a un Access Point instalado en un sector de la casa. Esto permite la creación de una topología de red tipo estrella y permite una mayor facilidad para la familia en cuanto al acceso y disminución de estructura física que podría estorbar tales como la conexión de cables.

**Access point**
* La función de este elemento de ampliar la cobertura de Wi-Fi dentro de la casa lo que permitirá que los dispositivos puedan recibir una señal fuerte y estable en distintos puntos de la vivienda. 

* Es el punto central dentro de una topología tipo estrella entre el Access Point y todos los dispositivos personales.

**Router inalámbrico**
* Este dispositivo es un elemento o nodo central en la red que permitirá una buena distribución de trafico de datos y señales entre los dispositivos internos y conexión con el módem y posteriormente el proveedor de internet. Para su configuración, se ingresó al apartado GUI en el dispositivo y en la pestaña Wireless se le asignó un nombre a la red (MiCasita). Luego, en la pestaña Setup se dejó como dirección de IP la agregada por defecto (192.168.0.1) con una máscara de red 255.255.255.0 y se habilitó el protocolo DHCP para que así a cada dispositivo que se conecte a la red se le asigne una dirección de IP automáticamente, teniendo un rango de 192.168.0.100 a 192.168.0.149. Por último se agregó el DNS de la página de Cisco (208.67.220.220), la explicación del uso de este DNS se presenta en la información del "Servidor Netflix" más adelante. 

**Cable módem**
* Este elemento es el encargado de conectar la red doméstica (LAN) a la red de internet (WAN) y al proveedor de servicios de internet. 

**Servidor Netflix**
* Este es el elemento externo que proporciona el servicio de streaming. Al estar configurado con un DNS que resuelve la URL "netflix.com", los dispositivos dentro de la red pueden localizar y acceder sin necesidad de conocer la dirección IP específica del servidor. Para su configuración, se accedió al apartado Services en el dispositivo, y allí se activó el servicio DCHP y se agregó una configuración con el nombre DHCPPool con una puerta de enlace y servidor DNS: 208.67.220.220, con una dirección de IP inicial 208.67.220.1, una máscara de red 255.255.255.0 y un máximo de 50 usuarios. Luego, en la pestaña DNS en el apartado Services se definió como URL: netflix.com con la dirección 208.67.220.220 (Página de Cisco) para que así desde cualquier dispositivo conectado a la red se pueda ingresar a la página con esa URL. Esta URL redirecciona a la página de Cisco debido a que el programa Cisco Packet Tracer no puede acceder a redes reales, por lo que se modificó el documento html de la página de Cisco para que mostrara la información de Netflix desde Services en la pestaña HTTP. Por último en la sección Config del servidor, en Settings se nombró al servidor como Netflix, y se estableció como puerta de enlace la dirección 208.67.220.1 y en servidor DNS la dirección 208.67.220.220. Y en Config, en la interfaz FastEthernet0 se definió como IPv4 Address: 208.67.220.220, y una máscara de red: 255.255.255.0. 

### Tipos de Redes
**Red LAN(Red de Área Local)**
Esta red está limitada a un sector o espacio geográfico reducido como se podrían ver en casas, oficinas o campus universitarios. Están caracterizadas también por ofrecer una alta velocidad y baja latencia. En el caso de la actividad este tipo de red es evidente y esta formada por los dispositivos personales que están conectados al access point y el mismo router inalámbrico. 

**Red WAN (Red de Área Amplia)**
Estas redes abarcan distancias mucho mayores y son las que interconectan múltiples redes LAN, estas suelen utilizar infraestructura externa tales como satélites o fibra óptica. En esta actividad planteamos una conexión de red WAN entre el router inalámbrico, modem, nube y servidor de Netflix. Podemos ver como estamos permitiendo una comunicación de elementos fuera de una red local y también un acceso a internet.

### Topología de red
El tipo de topología que fue utilizada es una topología en estrella, donde los dispositivos personales (computadores y celulares) están conectados a un nodo central, en este caso, el access point que permite una distribución de conexión pareja y de manera eficiente. Esta topología se escogió debido a la facilidad que presenta en su administración y composición, además de que es la topología por excelencia para redes LAN diseñadas para hogares.





