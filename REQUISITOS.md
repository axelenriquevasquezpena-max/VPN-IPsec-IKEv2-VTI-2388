# Verificación contra el enunciado

Revisión documental: 2026-12-04. Base: enunciado «Laboratorio V1: VPN IPsec IKEv2 entre routers Cisco», cuatro running-config, salidas de R2, topología y cuatro capturas de Wireshark recibidas. Los puntos indican el peso del criterio, no una nota obtenida.

| Objetivo | Peso | Respaldo disponible | Pendiente para acreditar el objetivo |
|---|---:|---|---|
| 1. Direccionamiento y conectividad base | 1 | Direcciones de routers en configuraciones; hostnames con sufijo 2388; topología y salida de interfaces de R2 | Capturas de direcciones de Kali y conectividad básica. La topología recibida no incluye nombre y matrícula; resolver identificación con el profesor sin publicar datos personales. |
| 2. Internet, NAT, DHCP, VLAN y Port Security; ISP sin redes privadas | 2 | Configuraciones de rutas/NAT; capturas de concesión DHCP activa, VLAN 23 USUARIOS activa, Port Security Secure-up/sticky/Restrict y máximo 1; tabla ISP sin rutas específicas LAN | Capturas de Internet desde ambas Kali y traducciones NAT. |
| 3. IKEv2 y VTI con PSK; demostrar SA | 2 | Configuraciones y capturas IKEv2 READY con algoritmos negociados en ambos extremos; salidas IPsec con contadores no nulos y errores 0 | Completar la parte inferior de las salidas IPsec; comparar contadores antes/después para acreditar incremento. La PSK no se publica. |
| 4. Dependencia del túnel | 2 | Rutas LAN por Tunnel0; salida de R2 up/up y eventos down/up | Traceroute y pruebas identificadas con túnel activo/inactivo: ping, SSH y HTTP hacia el servidor, Internet aún operativo y recuperación. Los eventos de R2 no prueban por sí solos dependencia. |
| 5. Comparación de cifrado en ISP | 2 | Cuatro capturas originales: ESP entre WAN de sedes e ICMP hacia 8.8.8.8; título de captura indica enlace R1–ISP | Mostrar comparación en vivo en el video. ESP visible no identifica por sí solo algoritmo ni contenido interno. |
| 6. Repositorio organizado | 1 | Repositorio público, README, topología incrustada, tabla de IP, descripción, cuatro configuraciones sanitizadas, imágenes y guía de comandos | Enlace real del video al inicio; imágenes incrustadas que respalden todos los objetivos. Revisión final para retirar avisos de borrador cuando estén resueltos. |

## Entregables

- **Repositorio:** creado y público por petición del autor. La documentación aún está en preparación. Las configuraciones contienen redacciones de seguridad deliberadas, no secretos pendientes de rellenar.
- **Video:** el autor indica que ya lo grabó; enlace y revisión pendientes. Debe estar únicamente en YouTube, durar como máximo 10 minutos, mostrar fecha y hora, cara y voz, y contener solo demostración en vivo de los objetivos. Las capturas históricas y el guion no sustituyen la demostración.
- **TXT:** pendiente del enlace del video. Debe contener exactamente dos líneas: URL del repositorio y URL de YouTube. El nombre de archivo debe seguir el patrón exigido por el profesor: nombre, matrícula y sufijo PF separados por guiones bajos. No se publica identificación personal en este repositorio. El autor puede nombrarlo localmente para su entrega.
- **Práctica individual:** el autor debe realizar y explicar sus propias pruebas. No incorporar evidencias de otras prácticas ni presentar resultados simulados.
- **Documentación final:** redactada en español, sin comentarios editoriales ni campos ficticios. El README conserva avisos de pendientes mientras falta material; no debe presentarse como versión definitiva.

## Material que falta, en orden útil

1. Capturas de interfaces de R1/R2 y partes restantes de `show crypto ipsec sa`, con lecturas antes/después de tráfico si se documenta incremento. IKEv2 READY ya está respaldado en ambos extremos.
2. Capturas de traducciones NAT de R1, R2 e ISP después de probar Internet. DHCP, VLAN, Port Security y rutas/interfaces del ISP ya están respaldados.
3. Capturas de ambas Kali: dirección, ruta por defecto e Internet; desde Kali 1: ping al servidor, SSH, web y traceroute.
4. Evidencias de dependencia: resultados con túnel activo, inactivo y recuperado, incluyendo Internet durante la caída. No se modificó el laboratorio durante esta preparación.
5. Enlace de YouTube del video ya grabado para revisarlo e incorporarlo al README. Si las pruebas anteriores están allí, obtener capturas legibles de esos momentos en vez de repetirlas. Coordinar la identificación exigida por el profesor sin publicarla aquí.

Ya recibidos: los cuatro running-config, la topología, el enunciado, las salidas de R2, las cuatro capturas Wireshark y cinco capturas de SW1, DHCP, ISP y SA IKEv2/IPsec. No es necesario reenviarlos.
