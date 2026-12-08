# Etapa 1 — Conmutación

## Diseño

Configuración inicial de switches Cisco 2960 y switch multicapa 3650 en Packet Tracer. Esta documentación describe el diseño de referencia ensayado; no constituye una exportación literal del running-config del archivo grabado.

## VLAN y direccionamiento

| VLAN | Nombre lógico | Subred | Gateway |
|---|---|---|---|
| 2 | Servidores | 50.79.74.128/25 | 50.79.74.129 |
| 3 | Empleados | 50.79.74.0/25 | 50.79.74.1 |
| 4 | Finanzas | 50.79.75.0/27 | 50.79.75.1 |
| 5 | TI | 50.79.75.64/27 | 50.79.75.65 |
| 6 | WIFI | 50.79.72.0/23 | 50.79.72.1 |
| 7 | Nativa empresarial | Sin SVI de usuario | — |
| 300 | Docentes/Estudiantes | 50.79.64.0/21 | 50.79.64.1 (HSRP) |
| 500 | Académicos | 50.79.75.32/27 | 50.79.75.33 (HSRP) |
| 999 | Admin/Nativa académica | 50.79.75.112/28 | 50.79.75.113 (HSRP) |

VLAN 6 y la subred /28 de VLAN 999 son decisiones de diseño ante datos no especificados en el ejercicio.

## SW1 — Acceso académico

- VLAN 300: Fa0/6, Fa0/20; VLAN 500: Fa0/9, Fa0/17.
- Gi0/1: troncal a R1, nativa 999, VLAN permitidas 300,500,999.
- Fa0/23–24: LACP grupo 1 hacia SW2.
- Rapid PVST+.

## SW2 — Acceso académico y raíz STP

- VLAN 300: Fa0/5 (Docente), Fa0/6, Fa0/20; VLAN 500: Fa0/9, Fa0/17.
- Gi0/1: troncal previsto a R2, nativa 999.
- Fa0/23–24: LACP grupo 1 hacia SW1.
- Raíz STP prevista para VLAN 300,500,999.

Configuración de referencia de ambos extremos de Po1:

```cisco
interface range fa0/23-24
 channel-group 1 mode active
exit
interface port-channel 1
 switchport mode trunk
 switchport trunk native vlan 999
 switchport trunk allowed vlan 300,500,999
```

En SW2:

```cisco
spanning-tree mode rapid-pvst
spanning-tree vlan 300,500,999 root primary
```

**Hallazgo del archivo oficial:** Po1 está operativo en ambos extremos (SU y miembros P), pero Gi0/1 de SW2 no aparece como troncal operativo. Se corregirá en la etapa 3.

## SW3 — Acceso empresarial

| Puertos | VLAN | Uso |
|---|---|---|
| Fa0/1–3 | 2 | MAIL, DNS-WEB_INTRANET, FTP |
| Fa0/4–8 | 3 | Empleados |
| Fa0/9–11 | 4 | Finanzas |
| Fa0/12–13 | 5 | TI |
| Fa0/14–18 | 6 | WIFI (asignación prevista) |
| Gi0/1–2 | Po2 | LACP hacia SWM1 |

## SWM1 — Distribución multicapa

- `ip routing`: habilita enrutamiento de capa 3.
- SVI de VLAN 2–6: gateways empresariales de la tabla.
- Gi1/0/22–23: LACP grupo 2 hacia SW3.
- Gi1/1/1: enlace enrutado a R3, 50.79.75.98/30.
- Gi1/0/24: troncal hacia SW4, nativa 7, VLAN permitidas 2–7.
- SSH v2 con autenticación local; credenciales omitidas.
- Las dos últimas conexiones físicas se completaron durante la parte 2.

Ejemplo de SVI:

```cisco
ip routing
interface vlan 3
 ip address 50.79.74.1 255.255.255.128
 no shutdown
```

### EtherChannel 2

Durante el ensayo, la formación del canal requirió establecer inicialmente los miembros como puertos de acceso compatibles en VLAN 1, habilitarlos y esperar a que se agregaran. Una vez operativo, se configuró Po2 como troncal nativa 7 con VLAN 2–7 permitidas. Este procedimiento es específico del comportamiento observado en el simulador.

## SW4 — Acceso inalámbrico (infraestructura cableada)

- Gi0/1: troncal hacia SWM1.
- Gi0/2: troncal previsto hacia WLC.
- Fa0/2: AP-BIBLIOTECA, acceso VLAN 6.
- Fa0/3: AP-LOBBY, acceso VLAN 6.
- Configuración funcional de WLAN y grupos de AP pendiente.

## Verificación

```cisco
show vlan brief
show interfaces trunk
show etherchannel summary
show spanning-tree
```

En el ensayo se observaron Po1 y Po2 operativos. La revisión posterior del archivo oficial confirmó Po1 operativo, VLAN de las PCs académicas correctas y trunk SW1 activo; falta corregir el trunk SW2. El acceso SSH a SWM1 fue comprobado durante la etapa de enrutamiento.

[Volver al README](../README.md)
