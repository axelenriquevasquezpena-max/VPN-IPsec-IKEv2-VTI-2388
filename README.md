# VPN Site-to-Site IPsec con IKEv2 y VTI

**Video de demostración: pendiente de recibir el enlace real.**

**Estado: borrador documental para el repositorio público VPN-IPsec-IKEv2-VTI-2388, pendiente de completar evidencias.** No es todavía una entrega final. Se omiten los datos personales por petición del autor.

## Introducción y objetivos

Este proyecto documenta una práctica de conexión entre dos sedes en GNS3 mediante IPsec, negociación IKEv2 y una interfaz de túnel virtual (VTI). Busca separar la conectividad entre sedes, protegida por la VPN, de la salida a Internet y documentar las pruebas de red y servicios.

La descripción de diseño procede del resumen técnico de la conversación «Proyecto ARTEX explicado». Se recuperaron cuatro imágenes originales de Wireshark y se revisaron visualmente. No se recibieron los running-config ni las restantes capturas. Las afirmaciones del resumen se identifican como **reportadas**, no como verificadas de nuevo. No se ejecutó ninguna acción sobre GNS3.

## Topología reportada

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

La captura de topología está pendiente. Esta tabla describe el resumen recibido; no sustituye una captura real.

## Direccionamiento reportado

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

Puertas de enlace reportadas o derivadas del diseño: Kali 1 → 10.23.88.1; Kali 2 → 10.88.23.1; ISP → 192.168.42.1. Pendientes de contrastar con las configuraciones reales.

## Configuración descrita en el resumen

- **Acceso:** VLAN 23, USUARIOS, y Port Security con máximo de una MAC, aprendizaje sticky y modo restrict. R1 proporciona DHCP a la sede 1.
- **Enrutamiento:** rutas predeterminadas para Internet y rutas estáticas hacia la LAN remota por Tunnel0. Se reporta que el ISP no tiene rutas hacia las LAN de las sedes.
- **NAT:** overload en R1 y R2, excluyendo el tráfico entre sedes; NAT adicional en el ISP hacia NAT1.
- **IKEv2:** proposal, policy, keyring y profile; autenticación PSK. El resumen indica AES-256, SHA-256 y DH grupo 14. La asignación exacta de algoritmos a cada fase y su negociación real quedan pendientes de revisión.
- **IPsec y VTI:** transform set, perfil IPsec y protección de Tunnel0. No se reconstruyen comandos de configuración.
- **Servicios:** OpenSSH y Apache2 en Kali 2, accesibles desde Kali 1 según el resumen.

Los cuatro archivos reales se incorporarán en [configuraciones](configuraciones/README.md) tras recibirlos sanitizados. La [guía de comandos](scripts/verificacion.txt) sirve para recoger evidencia; no es una transcripción de resultados.

## Evidencias originales disponibles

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

El resumen menciona ping entre sedes sin pérdida, Internet desde ambas Kali, IKEv2 READY, Tunnel0 up/up, asociaciones IPsec ACTIVE, aumento de contadores sin errores, SSH y HTTP operativos. También describe pérdida de conectividad entre sedes con el túnel desactivado, mantenimiento de Internet y recuperación al reactivarlo. **Estas pruebas no se verificaron en esta preparación y faltan sus evidencias originales.**

Para respaldarlas se necesitan capturas o salidas antes/durante/después, identificando el dispositivo y momento. Un único contador IPsec no acredita un incremento: hacen falta dos lecturas comparables. La prueba de caída requiere observaciones separadas de ping, SSH, HTTP e Internet.

## Video y entrega

El [guion de video](GUION_VIDEO.md) propone una duración de 9 minutos y 40 segundos. La [matriz de requisitos](REQUISITOS.md) separa lo preparado de lo pendiente. El enunciado original es necesario para confirmar los criterios del profesor.

No se genera un archivo final de entrega con enlaces ficticios. Cuando estén disponibles los enlaces del repositorio y del video, el archivo de entrega contendrá esos dos enlaces, uno por línea. Cualquier identificación exigida por el centro se entregará por su canal privado, fuera de este repositorio.

## Conclusión provisional

Las imágenes recuperadas respaldan la presencia de ESP entre los extremos y de ICMP hacia Internet en el enlace observado. Para concluir que la práctica cumple todos los objetivos faltan los running-config sanitizados, la topología, las evidencias de servicios y estados y el video. Este borrador conserva esa separación sin inventar resultados.
