# Etapa 3 — WLAN, seguridad y cierre

En esta etapa se integra el WLC con los AP y se configuran los perfiles Corporativos, Biblioteca y Campus. El AP de Biblioteca debe anunciar Corporativos y Biblioteca; el de Lobby, Campus y Corporativos. La autenticación prevista es WPA2-Personal. La VLAN 6 transporta el segmento inalámbrico (50.79.72.0/23, gateway 50.79.72.1).

Durante la grabación, el principal inconveniente fue la asociación de las laptops. Para diagnosticarlo se revisan la unión AP-WLC, el SSID, el perfil de seguridad, la asignación de VLAN, DHCP y las pruebas de conectividad. La configuración de seguridad del mandato incluye port-security con máximo dos MAC y modo shutdown, protección STP, DHCP snooping y protección ARP donde corresponda. No se dispone de una exportación final para certificar cada comando aplicado.

[Evidencia de la etapa 3](https://youtu.be/NBCd-wVoFRo)
