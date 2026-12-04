# VPN Site-to-Site IPsec con IKEv2 y VTI

**Video de demostración: pendiente de recibir el enlace real.**

**Estado: borrador documental para el repositorio público VPN-IPsec-IKEv2-VTI-2388, pendiente de completar evidencias.** No es todavía una entrega final. Se omiten los datos personales por petición del autor.

## Introducción y objetivos

Este proyecto documenta una práctica de conexión entre dos sedes en GNS3 mediante IPsec, negociación IKEv2 y una interfaz de túnel virtual (VTI). Busca separar la conectividad entre sedes, protegida por la VPN, de la salida a Internet y documentar las pruebas de red y servicios.

La documentación se apoya en los cuatro running-config proporcionados por el autor, una captura de topología, cuatro capturas originales de Wireshark y salidas de interfaces y rutas de R2. Se recibieron también los requisitos del laboratorio. Las configuraciones están sanitizadas; las pruebas que aún carecen de evidencia se identifican como pendientes. No se ejecutó ninguna acción sobre GNS3 durante la preparación documental.

## Topología

![Topología original del laboratorio en GNS3](imagenes/topologia.png)

| Equipo | Plataforma o función |
|---|---|
| R1-2388 / R2-2388 | Cisco CSR1000v, extremos de la VPN |
| ISP-2388 | Cisco 2691, tránsito y salida hacia NAT1 |
| SW1-2388 | Cisco IOSvL2, acceso de la sede 1 |
| Kali 1 | Cliente en la sede 1 |
| Kali 2 | Servidor SSH y HTTP en la sede 2 |
| NAT1 | Salida a Internet de GNS3 |

| Extremo A | Extremo B |
|---|---|
| R1 Gi1 | ISP Fa0/0 |
| R2 Gi1 | ISP Fa0/1 |
| ISP Fa1/0 | NAT1 |
| R1 Gi2 | SW1 Gi0/0 |
| SW1 Gi0/1 | Kali 1 eth0 |
| R2 Gi2 | Kali 2 eth0 |

La captura recibida confirma estos enlaces y muestra los nodos NAT1, ISP, R1, R2, SW1 y dos Kali. No muestra identificación personal. El requisito docente de nombre y matrícula en la topología sigue pendiente de resolver por un canal de entrega adecuado; esta imagen pública no se presenta como cumplimiento de ese requisito.

## Direccionamiento

| Equipo | Interfaz | Dirección |
|---|---|---|
| R1 | Gi1 | 172.23.88.1/30 |
| R1 | Gi2 | 10.23.88.1/24 |
| R1 | Tunnel0 | 172.23.88.9/30 |
| R2 | Gi1 | 172.23.88.5/30 |
| R2 | Gi2 | 10.88.23.1/24 |
| R2 | Tunnel0 | 172.23.88.10/30 |
| ISP | Fa0/0 | 172.23.88.2/30 |
| ISP | Fa0/1 | 172.23.88.6/30 |
| ISP | Fa1/0 | 192.168.42.80/24, DHCP; puede cambiar |
| Kali 1 | eth0 | 10.23.88.21/24, DHCP; puede cambiar |
| Kali 2 | eth0 | 10.88.23.10/24, estática |

Las direcciones y máscaras de R1, R2 y Fa0/0–Fa0/1 del ISP están respaldadas por sus configuraciones. Las direcciones de Kali y la concesión de Fa1/0 proceden del resumen previo y necesitan salidas actuales. El pool DHCP de R1 anuncia 10.23.88.1 como gateway; 10.88.23.1 es el gateway previsto para Kali 2. La puerta de enlace del ISP reportada, 192.168.42.1, está pendiente de contrastar con su tabla de rutas.

## Configuración documentada

- **Acceso:** SW1 configura Gi0/0 y Gi0/1 como puertos de acceso en VLAN 23. Gi0/1 tiene Port Security, aprendizaje sticky y modo restrict. El nombre USUARIOS y el máximo de una MAC proceden del resumen, pendientes de salidas de verificación. R1 configura DHCP para 10.23.88.0/24, excluye .1–.20 y anuncia gateway .1 y DNS 8.8.8.8/1.1.1.1.
- **Enrutamiento:** R1 tiene ruta por defecto a 172.23.88.2 y R2 a 172.23.88.6; ambos dirigen la LAN remota por Tunnel0. La tabla suministrada de R2 confirma ambas rutas. El ISP no contiene rutas estáticas hacia las LAN en su configuración; falta su tabla de rutas para verificar el requisito completo.
- **NAT:** R1/R2 aplican overload por Gi1 con la ACL NAT-INTERNET. Cada ACL excluye de la traducción el tráfico entre las dos LAN y permite el restante tráfico de su LAN. Estos `deny` pertenecen a la selección de NAT, no a una ACL de filtrado aplicada a la interfaz. El ISP aplica overload por Fa1/0 para las dos subredes WAN /30.
- **IKEv2:** ambos routers configuran proposal AES-CBC-256, integridad SHA-256 y grupo DH 14, una policy que referencia esa proposal, un keyring con el peer remoto y un profile con autenticación PSK local/remota. Las claves están redactadas. Faltan las salidas de SA para demostrar la negociación efectiva.
- **IPsec y VTI:** ambos configuran TS-VPN con `esp-aes 256`, `esp-sha256-hmac` y modo tunnel. PROFILE-IPSEC referencia ese transform set y PROFILE-IKEV2. Tunnel0 usa `tunnel mode ipsec ipv4`, origen Gi1, destino WAN del peer y protección con PROFILE-IPSEC.
- **Servicios:** OpenSSH y Apache2 en Kali 2, accesibles desde Kali 1 según el resumen.

Los cuatro archivos recibidos están en [configuraciones](configuraciones/README.md), con los cambios de sanitización documentados. La [guía de comandos](scripts/verificacion.txt) sirve para recoger evidencia; no es una transcripción de resultados.

## Evidencias originales disponibles

### Interfaces, rutas y eventos de R2

La [salida de R2](evidencias/R2-estado-rutas.txt) muestra Gi1, Gi2 y Tunnel0 up/up, la ruta por defecto por 172.23.88.6 y la ruta a 10.23.88.0/24 por Tunnel0. Incluye eventos de protocolo del túnel down a las 14:40:45.557 y up a las 14:41:58.958 del 4 de diciembre. Son salidas suministradas por el autor; los eventos por sí solos no prueban el fallo de SSH/HTTP, la continuidad de Internet ni la causa de la caída. Falta la captura de pantalla de estas salidas para el requisito de imágenes incrustadas.

### ESP entre extremos de la VPN

![Tráfico ESP entre R1 y R2](imagenes/wireshark-esp.png)

La captura muestra paquetes ESP en ambos sentidos entre 172.23.88.1 y 172.23.88.5. Esto documenta tráfico ESP en el enlace R1–ISP. La lista de paquetes no demuestra por sí sola AES-256, IKEv2 READY ni que todo el tráfico entre sedes esté protegido.

### ICMP hacia Internet

![Peticiones y respuestas ICMP con 8.8.8.8](imagenes/wireshark-icmp-internet.png)

Se observan peticiones y respuestas ICMP entre 172.23.88.1 y 8.8.8.8, con secuencias 1–10 visibles. El ICMP aparece sin encapsulación ESP en este punto de captura. Esto no prueba la salida de ambas Kali ni equivale a afirmar que todo el tráfico de Internet carece de cifrado de aplicación.

### Comparación

![ESP e ICMP en la misma captura](imagenes/wireshark-comparacion.png)

| Observación | ESP entre routers | ICMP hacia 8.8.8.8 |
|---|---|---|
| Protocolo visible en el enlace | ESP | ICMP |
| Direcciones visibles | 172.23.88.1 ↔ 172.23.88.5 | 172.23.88.1 ↔ 8.8.8.8 |
| Alcance de la evidencia | Transporte ESP observado | Echo request/reply observado |

La captura comparativa contiene además solicitudes ICMP hacia 192.168.16.1 y 192.168.16.2 con la anotación «no response found». No se presentan como pruebas exitosas ni como parte del direccionamiento confirmado. Las imágenes se conservan sin alteración.

### Captura ESP inicial

![Captura inicial con paquetes ESP](imagenes/wireshark-esp-inicial.png)

El [inventario de evidencias](imagenes/INVENTARIO.md) registra origen, límites y hashes para comprobar que las copias conservan los bytes originales.

## Pruebas reportadas y pendientes de respaldo

El resumen menciona ping entre sedes sin pérdida, Internet desde ambas Kali, IKEv2 READY, asociaciones IPsec ACTIVE, aumento de contadores sin errores, SSH y HTTP operativos. También describe pérdida de conectividad entre sedes con el túnel desactivado, mantenimiento de Internet y recuperación al reactivarlo. **Faltan evidencias originales de estas pruebas.** El estado up/up de Tunnel0 en R2 sí aparece en la salida recibida, pero no sustituye esas comprobaciones.

Para respaldarlas se necesitan capturas o salidas antes/durante/después, identificando el dispositivo y momento. Un único contador IPsec no acredita un incremento: hacen falta dos lecturas comparables. La prueba de caída requiere observaciones separadas de ping, SSH, HTTP e Internet.

## Video y entrega

El [guion de video](GUION_VIDEO.md) organiza una demostración en vivo de 9 minutos y 40 segundos. La [matriz de requisitos](REQUISITOS.md) contrasta el material disponible con los seis objetivos y entregables del enunciado recibido. Faltan el video de YouTube y las imágenes de varias pruebas para cerrar la entrega.

No se genera un archivo final de entrega con enlaces ficticios. Cuando estén disponibles los enlaces del repositorio y del video, el archivo de entrega contendrá esos dos enlaces, uno por línea. Cualquier identificación exigida por el centro se entregará por su canal privado, fuera de este repositorio.

## Conclusión provisional

Las configuraciones respaldan el diseño IKEv2/VTI, NAT y DHCP, y la configuración de acceso del switch. Las imágenes respaldan la topología, ESP entre extremos e ICMP hacia Internet en el enlace observado. La salida de R2 añade evidencia de interfaces y rutas. Para cerrar la práctica faltan las imágenes de las restantes pruebas, la identificación docente por un canal adecuado y la demostración en vivo en YouTube.
