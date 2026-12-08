# Proyecto Final — Fundamentos de Enrutamiento

**ITLA · Seguridad Informática · Cisco Packet Tracer**

Proyecto académico de diseño e implementación de una infraestructura de red empresarial y académica, con segmentación lógica, redundancia de gateway, direccionamiento automático y conectividad hacia un ISP simulado.

> Estado al 8 de diciembre de 2026: implementación en curso. Las partes 1 y 2 se han grabado; quedan correcciones del segmento académico, configuración inalámbrica y seguridad.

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
| 3. WLAN y seguridad | Pendiente | Por implementar |
| Entrega final | PKT, evidencias y enlaces | Pendiente |

## Tecnologías

VLAN · IEEE 802.1Q · LACP · Rapid PVST+ · SVI · SSH · HSRP v2 · DHCP Relay · Enrutamiento estático · WLAN (pendiente) · Seguridad de capa 2 (pendiente).

## Alcance y reproducibilidad

Las configuraciones corresponden a un laboratorio simulado, no a una red de producción. Se emplea el direccionamiento asignado al ejercicio; las direcciones públicas del laboratorio no implican autorización para operar redes reales. Los documentos distinguen el diseño previsto, los resultados observados y los errores pendientes. Se omiten credenciales y datos personales innecesarios. Los enlaces de grabaciones no listadas se reservan para la entrega académica.

## Autor

Edwin Ruiz — Proyecto académico de Fundamentos de Enrutamiento, ITLA.
