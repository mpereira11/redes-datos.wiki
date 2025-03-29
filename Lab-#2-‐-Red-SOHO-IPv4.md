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

#1.Procedimiento:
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

#2.Diseño de la red:
Se requieren 4 VLANs para segmentar la red.
--------tabla-----------
-------3 imagenes-------



![image](https://github.com/user-attachments/assets/62d794d5-c618-4c40-a958-dfb299285d5f)



...

### Resultados de Configuración Y Verificación de Funcionamiento
...  

### Preguntas Formuladas
...

### Sección de Resultados y Análisis
...

### Retos Presentados Durante el Desarrollo de la Práctica
...


### Conclusiones y Recomendaciones
...


### Referencias


