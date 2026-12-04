# Verificación contra el enunciado

Revisión documental: 2026-12-04. Base: enunciado «Laboratorio V1: VPN IPsec IKEv2 entre routers Cisco», cuatro running-config, salidas de R2, topología y cuatro capturas de Wireshark recibidas. Los puntos indican el peso del criterio, no una nota obtenida.

| Objetivo | Peso | Respaldo disponible | Pendiente para acreditar el objetivo |
|---|---:|---|---|
| 1. Direccionamiento y conectividad base | 1 | Direcciones de routers en configuraciones; hostnames con sufijo 2388; topología y salida de interfaces de R2 | Capturas de direcciones de Kali y conectividad básica. La topología recibida no incluye nombre y matrícula; resolver identificación con el profesor sin publicar datos personales. |
| 2. Internet, NAT, DHCP, VLAN y Port Security; ISP sin redes privadas | 2 | Rutas por defecto y exclusión NAT en R1/R2; DHCP en R1; NAT ISP; VLAN 23 en puertos y sticky/restrict en SW1 | Capturas de Internet desde ambas Kali, DHCP, traducciones NAT, VLAN activa y Port Security. Tabla de rutas del ISP: la ausencia de rutas estáticas LAN en running-config no descarta rutas aprendidas. |
| 3. IKEv2 y VTI con PSK; demostrar SA | 2 | Proposal, policy, keyring, profile, VTI y perfiles IPsec en ambos routers; secretos redactados | Capturas de SA IKEv2/IPsec en ambos extremos. La configuración no prueba la negociación efectiva. La PSK se comprueba dentro del laboratorio, sin publicarla. |
| 4. Dependencia del túnel | 2 | Rutas LAN por Tunnel0; salida de R2 up/up y eventos down/up | Traceroute y pruebas identificadas con túnel activo/inactivo: ping, SSH y HTTP hacia el servidor, Internet aún operativo y recuperación. Los eventos de R2 no prueban por sí solos dependencia. |
| 5. Comparación de cifrado en ISP | 2 | Cuatro capturas originales: ESP entre WAN de sedes e ICMP hacia 8.8.8.8; título de captura indica enlace R1–ISP | Mostrar comparación en vivo en el video. ESP visible no identifica por sí solo algoritmo ni contenido interno. |
| 6. Repositorio organizado | 1 | Repositorio público, README, topología incrustada, tabla de IP, descripción, cuatro configuraciones sanitizadas, imágenes y guía de comandos | Enlace real del video al inicio; imágenes incrustadas que respalden todos los objetivos. Revisión final para retirar avisos de borrador cuando estén resueltos. |

## Entregables

- **Repositorio:** creado y público por petición del autor. La documentación aún está en preparación. Las configuraciones contienen redacciones de seguridad deliberadas, no secretos pendientes de rellenar.
- **Video:** pendiente. Debe estar únicamente en YouTube, durar como máximo 10 minutos, mostrar fecha y hora, cara y voz, y contener solo demostración en vivo de los objetivos. Las capturas históricas y el guion no sustituyen la demostración.
- **TXT:** pendiente del enlace del video. Debe contener exactamente dos líneas: URL del repositorio y URL de YouTube. El nombre de archivo debe seguir el patrón exigido por el profesor: nombre, matrícula y sufijo PF separados por guiones bajos. No se publica identificación personal en este repositorio. El autor puede nombrarlo localmente para su entrega.
- **Práctica individual:** el autor debe realizar y explicar sus propias pruebas. No incorporar evidencias de otras prácticas ni presentar resultados simulados.
- **Documentación final:** redactada en español, sin comentarios editoriales ni campos ficticios. El README conserva avisos de pendientes mientras falta material; no debe presentarse como versión definitiva.

## Material que falta, en orden útil

1. Capturas de R1/R2: `show ip interface brief`, `show crypto ikev2 sa` y `show crypto ipsec sa` antes y después de tráfico.
2. Capturas de R1: `show ip dhcp binding`; de SW1: `show vlan brief` y `show port-security interface GigabitEthernet0/1`; de ISP: `show ip route` y `show ip interface brief`; de NAT: traducciones de R1, R2 e ISP después de probar Internet.
3. Capturas de ambas Kali: dirección, ruta por defecto e Internet; desde Kali 1: ping al servidor, SSH, web y traceroute.
4. Evidencias de dependencia: resultados con túnel activo, inactivo y recuperado, incluyendo Internet durante la caída. No se modificó el laboratorio durante esta preparación.
5. Enlace de YouTube tras grabar la demostración en vivo. Coordinar la identificación exigida por el profesor sin publicarla aquí.

Ya recibidos: los cuatro running-config, la topología, el enunciado, las salidas de R2 y las cuatro capturas Wireshark. No es necesario reenviarlos.
