# Etapa 2 — Enrutamiento y DHCP

Estado: grabación completada; segmento empresarial operativo en las pruebas realizadas, segmento académico pendiente de corrección en el archivo oficial. Los valores siguientes representan el diseño objetivo, no una exportación literal de la configuración.

## Enlaces de capa 3

| Enlace | Extremo A | Extremo B | Prefijo |
|---|---|---|---|
| R3–R1 | R3 Gi0/0/0: 50.79.75.101 | R1 Gi0/0/0: 50.79.75.102 | /30 |
| R3–R2 | R3 Gi0/1/0: 50.79.75.105 | R2 Gi0/1/0: 50.79.75.106 | /30 |
| R3–SWM1 | R3 Gi0/2/0: 50.79.75.97 | SWM1 Gi1/1/1: 50.79.75.98 | /30 |
| R3–ISP | R3 Gi0/3/0: 209.165.200.225 | ISP Gi0/0/0: 209.165.200.226 | /29 |
| ISP–Google simulado | ISP Gi0/0: 8.8.8.1 | Servidor: 8.8.8.8 | /24 |

## R1 y R2 — Router-on-a-stick y HSRP v2

| VLAN | Máscara | IP R1 | IP R2 | IP virtual |
|---|---|---|---|---|
| 300 | 255.255.248.0 | 50.79.64.2 | 50.79.64.3 | 50.79.64.1 |
| 500 | 255.255.255.224 | 50.79.75.34 | 50.79.75.35 | 50.79.75.33 |
| 999 (nativa) | 255.255.255.240 | 50.79.75.114 | 50.79.75.115 | 50.79.75.113 |

R1 utiliza Gi0/0 y R2 Gi0/1 como interfaces físicas hacia los switches. Prioridades 100 y 110, respectivamente, con preempt. Los helpers apuntan a 50.79.75.101 en R1 y 50.79.75.105 en R2.

Ejemplo de configuración prevista en R2:

```cisco
interface gi0/1
 no shutdown
interface gi0/1.300
 encapsulation dot1q 300
 ip address 50.79.64.3 255.255.248.0
 ip helper-address 50.79.75.105
 standby version 2
 standby 300 ip 50.79.64.1
 standby 300 priority 110
 standby 300 preempt
```

## SWM1 — DHCP Relay

En cada SVI de VLAN 2, 3, 4, 5 y 6 se configura `ip helper-address 50.79.75.97`.

## R3-DHCP — Pools centralizados

| Pool | Red | Gateway | Exclusiones |
|---|---|---|---|
| SERVIDORES | 50.79.74.128/25 | 50.79.74.129 | .129–132 |
| EMPLEADOS | 50.79.74.0/25 | 50.79.74.1 | .1 |
| FINANZAS | 50.79.75.0/27 | 50.79.75.1 | .1 |
| TI | 50.79.75.64/27 | 50.79.75.65 | .65 |
| WIFI | 50.79.72.0/23 | 50.79.72.1 | .1–10 |
| DOCENTES_ESTUDIANTES | 50.79.64.0/21 | 50.79.64.1 | .1–3 |
| ACADEMICOS | 50.79.75.32/27 | 50.79.75.33 | .33–35 |
| ADMIN_NATIVA | 50.79.75.112/28 | 50.79.75.113 | .113–115 |

DNS previsto para todos los pools: 50.79.74.131. Las exclusiones abreviadas corresponden a los tres primeros octetos de la red de su fila.

Ejemplo:

```cisco
ip dhcp excluded-address 50.79.75.33 50.79.75.35
ip dhcp pool ACADEMICOS
 network 50.79.75.32 255.255.255.224
 default-router 50.79.75.33
 dns-server 50.79.74.131
```

## Rutas estáticas previstas

R3:

```cisco
ip route 50.79.74.128 255.255.255.128 50.79.75.98
ip route 50.79.74.0 255.255.255.128 50.79.75.98
ip route 50.79.75.0 255.255.255.224 50.79.75.98
ip route 50.79.75.64 255.255.255.224 50.79.75.98
ip route 50.79.72.0 255.255.254.0 50.79.75.98
ip route 50.79.64.0 255.255.248.0 50.79.75.106
ip route 50.79.75.32 255.255.255.224 50.79.75.106
ip route 50.79.75.112 255.255.255.240 50.79.75.106
ip route 50.79.64.0 255.255.248.0 50.79.75.102 100
ip route 50.79.75.32 255.255.255.224 50.79.75.102 100
ip route 50.79.75.112 255.255.255.240 50.79.75.102 100
ip route 0.0.0.0 0.0.0.0 209.165.200.226
```

| Dispositivo | Ruta | Siguiente salto |
|---|---|---|
| R1 | 0.0.0.0/0 | 50.79.75.101 |
| R2 | 0.0.0.0/0 | 50.79.75.105 |
| SWM1 | 0.0.0.0/0 | 50.79.75.97 |
| ISP | 50.79.64.0/20 | 209.165.200.225 |

La ruta de retorno del ISP resume las redes internas. Las rutas flotantes no garantizan por sí solas recuperación ante cualquier fallo de capa 2 o del enlace ascendente del router activo HSRP; la recuperación integral no ha sido probada.

## Servidores y clientes

MAIL: 50.79.74.130; DNS-WEB_INTRANET: 50.79.74.131; FTP: 50.79.74.132. Máscara /25, gateway 50.79.74.129 y DNS 50.79.74.131. Los siete clientes cableados deben recibir IP por DHCP. Los servicios específicos de aplicación no han sido validados.

## Verificaciones

```cisco
show ip interface brief
show standby brief
show ip route
show ip dhcp binding
```

En la copia de ensayo se observaron nueve asignaciones DHCP, conectividad entre segmentos, ping externo y acceso SSH. En el archivo oficial se observaron fallas DHCP de Academico y Docente y de ping a los gateways académicos. Los enlaces R1–R3 y R2–R3 respondieron al 100% durante el diagnóstico posterior.

## Hallazgos pendientes de corregir en la etapa 3

| Equipo | Hallazgo | Corrección prevista |
|---|---|---|
| R2 | Gi0/1 administrativamente down | Habilitar interfaz |
| R2 | Gi0/1.999 sin IP | Completar subinterfaz nativa |
| SW2 | Gi0/1 no opera como trunk | Configurar trunk 300,500,999, nativa 999 |
| R1 | VIP grupo 500 incorrecta: 50.79.75.101 | Establecer 50.79.75.33 |
| R3 | Ruta principal 50.79.75.32/31 | Sustituir por /27 |
| R3 | Gateway ADMIN_NATIVA incorrecto | Establecer 50.79.75.113 |
| R3 | DNS ADMIN_NATIVA ausente | Establecer 50.79.74.131 |

Estas correcciones aún no se han ejecutado ni validado en el archivo oficial. Tras aplicarlas, comprobar HSRP, renovar DHCP y repetir pings. No se ha verificado la configuración completa de las subinterfaces de R1/R2.

[Volver al README](../README.md)
