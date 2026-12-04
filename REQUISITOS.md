# Verificación contra el enunciado

Revisión documental: 2026-12-04. Base: enunciado «Laboratorio V1: VPN IPsec IKEv2 entre routers Cisco», cuatro running-config, salidas de R2, topología y cuatro capturas de Wireshark recibidas. Los puntos indican el peso del criterio, no una nota obtenida.

| Objetivo | Peso | Respaldo disponible | Pendiente para acreditar el objetivo |
|---|---:|---|---|
| 1. Direccionamiento y conectividad base | 1 | Configuraciones, topología y salidas de R2; capturas recibidas de ambas Kali con direcciones, rutas e Internet | Versiones publicables de capturas de clientes. La identificación exigida en la topología debe resolverse con el profesor sin publicarla aquí. |
| 2. Internet, NAT, DHCP, VLAN y Port Security; ISP sin redes privadas | 2 | Configuraciones, DHCP/VLAN/Port Security y tabla ISP; traducciones activas R1/ISP; estadísticas R2; Internet sin pérdida en ambas Kali en capturas recibidas | Versiones publicables de capturas de Kali. R2 no muestra traducciones activas en su captura; no se presenta como una prueba de traducción actual. |
| 3. IKEv2 y VTI con PSK; demostrar SA | 2 | Configuraciones, IKEv2 READY, IPsec ACTIVE en ambos sentidos y extremos; contadores posteriores mayores con los mismos SPI visibles y errores 0 | Verificar demostración en vivo en el video. La PSK no se publica. |
| 4. Dependencia del túnel | 2 | Capturas recibidas de acceso, fallo entre sedes con Internet conservado y recuperación; reactivación R1 publicada; traceroute de tres saltos por el extremo remoto del túnel | Incorporar versiones publicables de las capturas de clientes y revisar la secuencia en el video. No se ha recibido captura de la orden de desactivación; el fallo observado por sí solo no identifica su causa. |
| 5. Comparación de cifrado en ISP | 2 | Cuatro capturas originales: ESP entre WAN de sedes e ICMP hacia 8.8.8.8; título de captura indica enlace R1–ISP | Mostrar comparación en vivo en el video. ESP visible no identifica por sí solo algoritmo ni contenido interno. |
| 6. Repositorio organizado | 1 | Repositorio público, README, topología incrustada, tabla de IP, descripción, cuatro configuraciones sanitizadas, imágenes y guía de comandos | Enlace real del video al inicio; imágenes incrustadas que respalden todos los objetivos. Revisión final para retirar avisos de borrador cuando estén resueltos. |

## Entregables

- **Repositorio:** creado y público por petición del autor. La documentación aún está en preparación. Las configuraciones contienen redacciones de seguridad deliberadas, no secretos pendientes de rellenar.
- **Video:** el autor indica que ya lo grabó; enlace y revisión pendientes. Debe estar únicamente en YouTube, durar como máximo 10 minutos, mostrar fecha y hora, cara y voz, y contener solo demostración en vivo de los objetivos. Las capturas históricas y el guion no sustituyen la demostración.
- **TXT:** pendiente del enlace del video. Debe contener exactamente dos líneas: URL del repositorio y URL de YouTube. El nombre de archivo debe seguir el patrón exigido por el profesor: nombre, matrícula y sufijo PF separados por guiones bajos. No se publica identificación personal en este repositorio. El autor puede nombrarlo localmente para su entrega.
- **Práctica individual:** el autor debe realizar y explicar sus propias pruebas. No incorporar evidencias de otras prácticas ni presentar resultados simulados.
- **Documentación final:** redactada en español, sin comentarios editoriales ni campos ficticios. El README conserva avisos de pendientes mientras falta material; no debe presentarse como versión definitiva.

## Material que falta, en orden útil

1. Enlace de YouTube del video ya grabado para revisar duración, identificación requerida, demostración en vivo y secuencia de desactivación/recuperación; incorporarlo al inicio del README y preparar el TXT de entrega.
2. Versiones aptas para publicación de las capturas de Kali: ya se revisaron las originales, pero muestran identificación personal y el autor indicó dejarlas sin editar. Se mantienen fuera del repositorio público.
3. Coordinar la identificación de la topología exigida por el profesor sin publicarla aquí. Para el nombre del TXT, el autor puede renombrarlo localmente conforme al formato docente.
4. Opcional para reforzar NAT: capturar una traducción activa de R2 mientras Kali 2 usa Internet. La captura actual muestra cero entradas activas y estadísticas históricas; no equivale a fallo.

Ya recibidos: los cuatro running-config, topología, enunciado, salidas de R2, Wireshark, verificaciones de SW1/DHCP/ISP/SA, NAT, lecturas posteriores de IPsec y reactivación; además capturas de clientes, servicios, caída/recuperación y traceroute de tres saltos. No es necesario repetir las pruebas para la revisión documental. No se modificó GNS3 durante esta preparación.
