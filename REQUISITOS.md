# Verificación de requisitos

Fecha de revisión documental: 2026-12-04. Base: solicitud actual y resumen recuperado del chat. No se dispone del enunciado original; esta matriz no certifica la calificación ni el cumplimiento de criterios desconocidos.

| Requisito | Estado | Evidencia o pendiente |
|---|---|---|
| Nombre VPN-IPsec-IKEv2-VTI-2388 | Preparado | Nombre del repositorio y carpeta del borrador |
| Repositorio GitHub público | Creado | Visibilidad pública solicitada por el autor; contenido en estado de borrador. |
| README en español | Preparado como borrador | README.md; pendientes declarados |
| configuraciones/, imagenes/, scripts/ | Preparado | Directorios con documentación y comandos |
| Cuatro running-config reales | Pendiente | R1, R2, ISP y SW1 sanitizados |
| Topología real | Pendiente | Captura completa sin datos personales |
| Direccionamiento | Reportado | Tabla del resumen; contrastar con configuraciones |
| DHCP, VLAN y Port Security | Reportado | Faltan salidas/capturas originales |
| NAT y exclusión entre sedes | Reportado | Faltan configuraciones y traducciones |
| Internet desde ambas Kali | Parcial | ICMP request/reply visible en WAN de R1; faltan pruebas identificadas de ambas Kali |
| IKEv2 READY y algoritmos | Reportado | Faltan estados, parámetros y running-config |
| Tunnel0 up/up e IPsec ACTIVE | Reportado | Faltan salidas originales |
| Incrementos IPsec sin errores | Reportado | Faltan lecturas antes/después |
| Ping entre sedes, SSH y HTTP | Reportado | Faltan pruebas originales de clientes y servicios |
| Traceroute | Pendiente | No recuperado |
| VPN inactiva: fallo entre sedes e Internet operativo | Reportado | Faltan pruebas de ping, SSH, HTTP e Internet |
| Reactivación y recuperación | Reportado | Falta evidencia original |
| ESP en Wireshark | Verificado visualmente | wireshark-esp.png y captura inicial |
| ICMP sin ESP hacia 8.8.8.8 | Verificado visualmente | wireshark-icmp-internet.png |
| Comparación ESP/ICMP | Verificado visualmente | wireshark-comparacion.png |
| Guion de hasta 10 minutos | Preparado | 9:40 propuestos; grabación pendiente |
| Enlace del video | Pendiente | No se inventa URL |
| Archivo final con dos enlaces | Pendiente | Requiere URL real de repositorio y video |
| Enunciado original | Pendiente | Solicitar versión sin identificación personal |
| Datos personales y secretos | Revisión del borrador | No se incorporan credenciales ni identificación personal; revisar nuevamente cada nuevo archivo |
| GNS3 sin modificaciones | Respetado | No se accedió a consolas ni se ejecutaron acciones sobre el laboratorio |

## Material que falta

1. Cuatro running-config sanitizados de R1, R2, ISP y SW1.
2. Captura completa de la topología, sin identificación personal.
3. Enunciado original de la práctica, ocultando información personal.
4. Enlace real del video cuando esté grabado.
5. Evidencias originales de DHCP, VLAN, Port Security, NAT, direcciones, Internet desde ambas Kali, estados IKEv2/IPsec/Tunnel0, contadores antes/después, ping entre sedes, SSH, HTTP, traceroute y caída/recuperación del túnel. Las cuatro capturas Wireshark ya se recuperaron y no es necesario reenviarlas.

El autor solicitó que el repositorio fuera **público**. Revisar y sanitizar cada material nuevo antes de incorporarlo. Nunca compartir tokens ni contraseñas por el chat.
