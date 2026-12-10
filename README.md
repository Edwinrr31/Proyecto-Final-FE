# Proyecto final FE

Fundamentos de Enrutamiento - ITLA

Edwin Ruiz | Seguridad Informática

En este proyecto configuré una red empresarial y académica en Packet Tracer. Dividí la implementación en tres videos: primero la conmutación, luego el enrutamiento y los servicios, y finalmente la parte inalámbrica y las pruebas.

## Videos

- [Parte 1 - Conmutación](https://youtu.be/2PEq0hgJ2E8)
- [Parte 2 - Enrutamiento y servicios](https://youtu.be/xDOZJRM8vvU)
- [Parte 3 - WLAN y verificación final](https://youtu.be/NBCd-wVoFRo)
- [Lista de reproducción](https://www.youtube.com/playlist?list=PLWPRZZ7O0pHs)

## Configuración de los dispositivos

En los TXT están los pasos y comandos de referencia utilizados para configurar los equipos. Son apuntes del guion de configuración, con comandos de comprobación adicionales. La ejecución se encuentra en los videos y la configuración final en el PKA.

- [Switches y switch multicapa](Configuraciones/)
- [R1](Configuraciones/R1.txt), [R2](Configuraciones/R2.txt), [R3-DHCP](Configuraciones/R3-DHCP.txt) e [ISP](Configuraciones/ISP.txt)
- [WLC](Configuraciones/WLC.txt), [AP Biblioteca](Configuraciones/AP-BIBLIOTECA.txt) y [AP Lobby](Configuraciones/AP-LOBBY.txt)
- [Servidores y clientes](Configuraciones/)

## Notas de la implementación

Se trabajó con VLAN, trunks, EtherChannel, STP, HSRP, DHCP, rutas estáticas, SSH y WLAN. Durante la última parte tuve inconvenientes para asociar algunas laptops a la red inalámbrica, por lo que revisé la configuración y la conectividad en la grabación. En SW3 se desactivó DHCP snooping y no se implementó DAI por incompatibilidad observada en las pruebas.

En [Documentacion](Documentacion/) dejé las tablas de direccionamiento y una explicación de cada etapa. No se publican las contraseñas del laboratorio.
