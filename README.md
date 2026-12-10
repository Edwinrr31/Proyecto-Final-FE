# Proyecto Final — Fundamentos de Enrutamiento

**ITLA · Seguridad Informática · Cisco Packet Tracer**

Proyecto académico de diseño e implementación de una infraestructura de red empresarial y académica, con segmentación lógica, redundancia de gateway, direccionamiento automático y conectividad hacia un ISP simulado.

> Estado al 10 de diciembre de 2026: las tres grabaciones están completadas y el archivo final de Packet Tracer está preparado por el autor. Los TXT documentan el diseño y el procedimiento; la configuración exacta debe contrastarse con el archivo final.

## Objetivos

- Segmentar los departamentos mediante VLAN y enlaces troncales 802.1Q.
- Implementar agregación de enlaces LACP y controlar la topología mediante STP.
- Interconectar las redes mediante un switch multicapa, Router-on-a-stick y rutas estáticas.
- Centralizar DHCP y proporcionar redundancia mediante HSRP.
- Incorporar WLAN y controles de seguridad de capa 2 en la etapa final.

## Arquitectura lógica

```mermaid
flowchart LR
  A[Academico] --- SW1
  D[Docente] --- SW2
  SW1 ---|LACP Po1| SW2
  SW1 --- R1
  SW2 --- R2
  R1 --- R3[R3-DHCP]
  R2 --- R3
  R3 --- ISP
  ISP --- G[Servidor externo]
  R3 --- SWM1
  SWM1 ---|LACP Po2| SW3
  SW3 --- S[Servidores y PCs]
  SWM1 --- SW4
  SW4 --- WLC
  SW4 --- AP[Puntos de acceso]
```

## Documentación por etapas

| Etapa | Documento | Estado |
|---|---|---|
| 1. Conmutación | [Configuración de switches](Documentacion/01-Conmutacion.md) | Grabada; revisar trunk SW2 |
| 2. Enrutamiento y DHCP | [Configuración de routers y servicios](Documentacion/02-Enrutamiento-DHCP.md) | Grabada; correcciones pendientes |
| 3. WLAN y seguridad | [Configuración inalámbrica y seguridad](Documentacion/03-WLAN-Seguridad.md) | Grabada |
| Entrega final | Archivo PKA y PDF de enlaces | Entrega académica |

## Tecnologías

VLAN · IEEE 802.1Q · LACP · Rapid PVST+ · SVI · SSH · HSRP v2 · DHCP Relay · Enrutamiento estático · WLAN · Seguridad de capa 2.

## Alcance y reproducibilidad

Las configuraciones corresponden a un laboratorio simulado, no a una red de producción. Se emplea el direccionamiento asignado al ejercicio; las direcciones públicas del laboratorio no implican autorización para operar redes reales. Los documentos distinguen el diseño previsto, los resultados observados y los errores pendientes. Se omiten credenciales y datos personales innecesarios. Las grabaciones y el archivo PKA constituyen la evidencia de ejecución; los documentos no sustituyen una exportación del estado final.

## Grabaciones

- [Parte 1: Conmutación](https://youtu.be/2PEq0hgJ2E8) — 1:02:25
- [Parte 2: Enrutamiento y servicios](https://youtu.be/xDOZJRM8vvU) — 49:56
- [Parte 3: WLAN y verificación final](https://youtu.be/NBCd-wVoFRo) — 1:12:46
- [Lista de reproducción](https://www.youtube.com/playlist?list=PLWPRZZ7O0pHs)

## Configuración por dispositivo

Consultar los archivos TXT de la carpeta [Configuraciones](Configuraciones/). Cada archivo explica el propósito del equipo, los parámetros de diseño y las comprobaciones recomendadas. No son volcados literales del running-config final.

## Autor

Edwin Ruiz — Proyecto académico de Fundamentos de Enrutamiento, ITLA.
