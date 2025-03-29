# Redes SOHO y Servicios IPv4.
Sara Zuluaga, Carlos Montaña, Martin Pereira

## Introducción

Este documento describe el procedimiento, configuración y verificación de la red SOHO utilizando Cisco Packet Tracer. Se muestran las configuraciones realizadas, la validación de la conectividad entre los dispositivos, los desafíos presentados y las recomendaciones para optimizar la topología de red.

## Metodología

1.Diseño de la red:

Se determinó la cantidad de subredes necesarias para las respectivas VLAN. Luego, se asignaron las direcciones IP según las necesidades de cada VLAN y se definieron los dispositivos y su distribución en la red. Después, se eligió el tipo de conexión entre los dispositivos y se configuraron los parámetros de seguridad básicos.

2.Configuración de la red:

Se crearon las VLAN en los switches y se hizo la asignación de los puertos. También se configuró el direccionamiento estático en routers y servidores, luego se implementó DHCP en la VLAN 65 para la asignación dinámica de direcciones IP y, por último, se configuró el routing estático para la interconexión de subredes.

3.Verificación y pruebas:

Se validó la conectividad entre dispositivos mediante ping, luego se comprobó que la asignación de direcciones IP fuera la correcta. Posteriormente, se verificó que el funcionamiento de STP en los switches fuera el adecuado y, por último, se realizó la prueba de acceso remoto a los switches mediante Telnet.


## Configuración y Verificación del funcionamiento de la topología 

#     1.Procedimiento:
Diseño Estructurado:

1.¿Cuántas subredes necesitas?

Se requieren un mínimo de 4 subredes
-VLAN 30
-VLAN 50
-VLAN 99
-VLAN 65

2.¿Cuántos dispositivos/hosts necesita cada subred?

-VLAN 30  > 1022 hosts
-VLAN 50 > 1022 hosts
-VLAN 99 > 254 hosts
-VLAN 65 > 254 hosts

3.¿Qué dispositivos o interfaces forman parte de cada subred?

-VLAN 30 >  PC 1-3, Smartphone
-VLAN 50 > PC 2-4, Tablet
-VLAN 99 > Native
-VLAN 65 > Server, Printer, TI Staff (Laptop)

4.¿Qué partes de la red usan direcciones privadas y cuáles publicas?

En toda la red se usarán direcciones privadas

5.¿Dónde deben conservarse las direcciones?

-VLAN 30-50 > Requieren /22
-VLAN 65-99 > Requieren /24

6.¿Cómo se asignarán las direcciones a los dispositivos?

-Dispositivos finales (PCs, smartphone, Tablet) mediante DHCP.

#2.    Diseño de la red:
Se requieren 4 VLANs para segmentar la red.
--------tabla-----------
-------3 imagenes-------


#3.	Asignacion de direcciones IP:

Se utilizó asignación estática en los routers y servidores para mantener direcciones fijas en interfaces de red, puertas de enlace y servicios como DNS, Web y DHCP. Todos los dispositivos terminales (PCs, laptops, tablets, smartphones) obtienen sus direcciones de manera dinámica vía DHCP, de acuerdo con la VLAN a la que pertenecen. El DHCP Server se encuentra en VLAN 65 y es alcanzado por otras VLANs gracias al uso del comando ip helper-address en el router R_SOHO. Los servicios de red fueron configurados directamente en el DHCP Server, en los routers y en los switches de acceso para garantizar segmentación adecuada y entrega correcta de direcciones IP.

-	Las direcciones privadas se utilizan en toda la red.
-	La asignación es estática en routers y servidores.
-       La asignación es dinámica (DHCP) en dispositivos finales como PCs, laptops y smartphones.

Tabla de direccionamiento IP:
----IMAGEN-----
Para comprobar la asignación correcta de las direcciones IP en la topología de red debemos usar dos comandos básicos de TCP/IP. Para dispositivos como el router R_SOHO debemos usar show ip interface brief, De esta manera obtendremos información necesaria como direcciones ip y la interfaz con la que está vinculada. Y para dispositivos terminales de la red como lo puede ser el PC2 debemos usar el comando ipconfig, donde podremos ver información como la dirección ip del dispositivo, mascara y Gateway.

#4.	Configuración de VLAN y DHCP:

Se configuraron las VLAN en los switches mediante vlan database y se asignaron puertos a VLAN específicas. Por otro lado, se configuró el servidor DHCP en la VLAN 65 con el comando ip helper-address para permitir la distribución de direcciones a otras VLAN.

### Resultados de Configuración Y Verificación de Funcionamiento

-	Para verificar que las VLAN hayan quedado correctamente creadas y configuradas debemos usar el comando show vlan brief.
---DOS IMAGENES-----

-	Uso de show ip interface brief en routers para verificar el direccionamiento.
-	Para validar conectividad entre dispositivos lo más recomendado es utilizar el comando ping (dirección del dispositivo a comprobar conexión). Verificación de STP con show spanning-tree.

Conectividad PC1 a Smartphone (VLAN 30)
---IMAGEN----

Conectividad Tablet a su Gateway
----IMAGEN-----

Conectividad PC3 a PC4 (172.24.4.11) y PC1 (172.24.0.10)
---IMAGEN----

-	Para verificar el correcto funcionamiento del STP podemos verificar por medio del comando show spanning-tree en cada uno de los switches involucrados.
-	El switch SW3_Intranet fue asignado como puente raíz (root bridge).
Esto se debe a que su Bridge ID coincide con el Root ID, y el mensaje "This bridge is the root" aparece en su salida del comando. Además, tiene la dirección MAC más baja entre los tres switches, lo que le dio ventaja cuando todos tienen la misma prioridad.
-	Para comprobar la opción del telnet desde un pc a algunos de los switches debemos comprobar conectividad con ping y luego usar telnet lo que nos pedirá iniciar sesión al switch con la clave asignada de “cisco”. Para verificar que las VLAN hayan quedado correctamente creadas y configuradas debemos usar el comando show vlan brief.
----IMAGEN-----


###Resultados y análisis:
-	Se logro segmentar correctamente la red en VLANs.
-	La asignación de direcciones IP fue correcta.
-	Se verifico la conectividad entre dispositivos dentro de la misma VLAN y entre VLANs.
Capturas de SmartPhone (VLAN 30) – Inalambrico, PC1 (VLAN 30), PC4 (VLAN 50)
---TRES IMAGENES----

-	Se implemento routing estático por limitación de tiempo.
-	STP funciono correctamente, con SW3_Intranet como root bridge.
-	Se pudo acceder a switches mediante Telnet.


![image](https://github.com/user-attachments/assets/62d794d5-c618-4c40-a958-dfb299285d5f)

...  

### Preguntas Formuladas
...


### Retos Presentados Durante el Desarrollo de la Práctica

-	La configuración de WLC y LAP no se logró completar, por lo que se usaron tres Access Points para la segmentación de dispositivos inalámbricos en VLAN.
-	Se presentaron errores en la asignación de direcciones IP, ya que algunas direcciones de switches se sobreponían, requiriendo ajustes manuales.
-	No logramos hacer enrutamiento por OSPF o EIGRP, hicimos enrutamiento estático, lo cual era posible debido a que era una baja cantidad de routers. Pero no es la solución óptima.
-	Cada router fue configurado con rutas estáticas hacia las redes que necesitaba alcanzar. Por ejemplo, desde R_SOHO se configuró una ruta estática hacia la red DMZ a través de ISP_BOG, y viceversa


### Conclusiones y Recomendaciones

#Conclusiones:
-	La segmentación en VLANs mejora la administración y seguridad de la red.
-	La asignación dinámica de direcciones simplifica la configuración de dispositivos finales.
-	El routing estáticos es funcional en redes pequeñas, pero EIGRP es una mejor solución para escalabilidad.
-	STP evita bucles de red y garantiza estabilidad en la topología de red.

#Recomendaciones:
-	Implementrar EIGRP para mejorar la escalabilidad.
-	Automatizar la asignación de direcciones IP en switches para evitar errores.
-	Configurar adecuadamente un WLC y LAPs para mejorar la gestión de redes inalámbricas.


### Referencias

-	Cisco Systems. (2025). Guía de configuración de redes VLANs y DHCP en Packet Tracer.
-	Odom, W. (2023). CCNA 200-301 Official Cert Guide.

