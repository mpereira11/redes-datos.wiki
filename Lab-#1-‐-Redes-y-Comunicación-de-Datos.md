# Desafío de la navegación por la red
Sara Zuluaga, Carlos Montaña, Martin Pereira

## Introducción
El desafío propuesto en esta actividad de laboratorio fue llevado a cabo con la intención de implementar una red domestica dentro de un software simulado como _**Cisco Packet Tracer**_. El propósito principal de la red a crear era que permitiera a Anita Pérez y los miembros de su familia tener la posibilidad de navegar y acceder a servicios de navegación en línea tales como _**Netflix.com**_.
Era necesario que esta red permitiera a esta familia acceder a la pagina web desde el navegador de cada uno de sus dispositivos personales sin inconvenientes dentro de un entorno local como lo es su propia vivienda, dentro de estos dispositivos personales se encuentran los computadores y los celulares de cada uno. 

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
* Este dispositivo es un elemento o nodo central en la red que permitirá una buena distribución de trafico de datos y señales entre los dispositivos internos y conexión con el módem y posteriormente el proveedor de internet.

**Cable módem**
* Este elemento es el encargado de conectar la red doméstica (LAN) a la red de internet (WAN) y al proveedor de servicios de internet. 

**Servidor Netflix**
* Este es el elemnto externo que proporciona el servicio de streaming. Al estar configurado con un DNS que resuelve la URL "netflix.com", los dispositivos dentro de la red pueden localizar y acceder sin necesidad de conocer la dirección IP específica del servidor.

### Tipos de Redes
**Red LAN(Red de Área Local)**
Esta red está limitada a un sector o espacio geográfico reducido como se podrían ver en casas, oficinas o campus universitarios. Están caracterizadas también por ofrecer una alta velocidad y baja latencia. En el caso de la actividad este tipo de red es evidente y esta formada por los dispositivos personales que están conectados al access point y el mismo router inalámbrico. 

**Red WAN (Red de Área Amplia)**
Estas redes abarcan distancias mucho mayores y son las que interconectan múltiples redes LAN, estas suelen utilizar infraestructura externa tales como satélites o fibra óptica. En esta actividad planteamos una conexión de red WAN entre el router inalámbrico, modem, nube y servidor de Netflix. Podemos ver como estamos permitiendo una comunicación de elementos fuera de una red local y también un acceso a internet.

### Topología de red
El tipo de topología que fue utilizada es una topología en estrella, donde los dispositivos personales (computadores y celulares) están conectados a un nodo central, en este caso, el access point que permite una distribución de conexión pareja y de manera eficiente. Esta topología se escogió debido a la facilidad que presenta en su administración y composición, además de que es la topología por excelencia para redes LAN diseñadas para hogares.





