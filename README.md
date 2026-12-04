# VPN Site-to-Site IPsec con IKEv2 y VTI

**Video de demostración: [Ver en YouTube](https://youtu.be/AaxX0k6K_Gk)**

## Introducción y objetivos

Este proyecto documenta una práctica de conexión entre dos sedes en GNS3 mediante IPsec, negociación IKEv2 y una interfaz de túnel virtual (VTI). Busca separar la conectividad entre sedes, protegida por la VPN, de la salida a Internet y documentar las pruebas de red y servicios.

La documentación se apoya en los cuatro running-config, la topología, las capturas de Wireshark, las verificaciones de routers y switch y las pruebas de conectividad y servicios de ambas Kali proporcionadas por el autor. Se recibieron también los requisitos del laboratorio. Las configuraciones están sanitizadas; las pruebas que aún carecen de evidencia se identifican como pendientes. No se ejecutó ninguna acción sobre GNS3 durante la preparación documental.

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

Las direcciones y máscaras de R1, R2 y Fa0/0–Fa0/1 del ISP están respaldadas por sus configuraciones. La captura del ISP confirma Fa1/0 con 192.168.42.80 por DHCP, la red conectada 192.168.42.0/24 y la ruta predeterminada por 192.168.42.1. R1 muestra una concesión activa para 10.23.88.21; las capturas de ambos clientes confirman sus direcciones y rutas. El pool DHCP anuncia 10.23.88.1 como gateway; la ruta predeterminada de Kali 2 utiliza 10.88.23.1.

## Configuración documentada

- **Acceso:** SW1 configura Gi0/0 y Gi0/1 como puertos de acceso en VLAN 23. La captura confirma VLAN 23 USUARIOS activa en ambos puertos y Port Security enabled, Secure-up, Restrict, máximo de una MAC, una MAC sticky y cero violaciones en Gi0/1. R1 configura DHCP para 10.23.88.0/24, excluye .1–.20 y anuncia gateway .1 y DNS 8.8.8.8/1.1.1.1.
- **Enrutamiento:** R1 tiene ruta por defecto a 172.23.88.2 y R2 a 172.23.88.6; ambos dirigen la LAN remota por Tunnel0. La tabla de R2 confirma ambas rutas. La tabla del ISP muestra las dos redes WAN /30, la red 192.168.42.0/24 y la ruta por defecto; no contiene rutas específicas hacia 10.23.88.0/24 ni 10.88.23.0/24 en la captura recibida.
- **NAT:** R1/R2 aplican overload por Gi1 con la ACL NAT-INTERNET. Cada ACL excluye de la traducción el tráfico entre las dos LAN y permite el restante tráfico de su LAN. Estos `deny` pertenecen a la selección de NAT, no a una ACL de filtrado aplicada a la interfaz. El ISP aplica overload por Fa1/0 para las dos subredes WAN /30.
- **IKEv2:** ambos routers configuran proposal AES-CBC-256, integridad SHA-256 y grupo DH 14, una policy que referencia esa proposal, un keyring con el peer remoto y un profile con autenticación PSK local/remota. Las claves están redactadas. Las capturas muestran READY en ambos extremos, AES-CBC con clave de 256 bits, PRF/hash SHA256, DH 14 y autenticación PSK.
- **IPsec y VTI:** ambos configuran TS-VPN con `esp-aes 256`, `esp-sha256-hmac` y modo tunnel. PROFILE-IPSEC referencia ese transform set y PROFILE-IKEV2. Tunnel0 usa `tunnel mode ipsec ipv4`, origen Gi1, destino WAN del peer y protección con PROFILE-IPSEC.
- **Servicios:** OpenSSH y Apache2 en Kali 2, accesibles desde Kali 1 según el resumen.

Los cuatro archivos recibidos están en [configuraciones](configuraciones/README.md), con los cambios de sanitización documentados. La [guía de comandos](scripts/verificacion.txt) sirve para recoger evidencia; no es una transcripción de resultados.

## Evidencias originales disponibles

### VLAN y Port Security en SW1

![VLAN 23 USUARIOS y Port Security en Gi0/1](imagenes/sw1-vlan-port-security.png)

VLAN 23 USUARIOS está activa en Gi0/0 y Gi0/1. Gi0/1 figura Secure-up, con modo Restrict, máximo de una dirección MAC, una dirección sticky y cero violaciones. Esto muestra el estado observado, no una prueba de provocar una infracción.

### Concesión DHCP en R1

![Concesión DHCP activa en R1](imagenes/r1-dhcp.png)

La dirección 10.23.88.21 aparece como concesión automática activa por GigabitEthernet2. La captura del router no sustituye una comprobación de conectividad desde el cliente.

### Rutas e interfaces del ISP

![Tabla de rutas e interfaces del ISP](imagenes/isp-rutas-interfaces.png)

Fa0/0, Fa0/1 y Fa1/0 aparecen up/up. La ruta por defecto usa 192.168.42.1 y no se observan rutas específicas hacia las LAN de las sedes. Esta tabla no implica aislamiento por sí sola ni demuestra salida efectiva a Internet desde los clientes.

### Asociaciones IKEv2 e IPsec

![IKEv2 e IPsec en R1](imagenes/r1-ikev2-ipsec.png)

![IKEv2 e IPsec en R2](imagenes/r2-ikev2-ipsec.png)

Ambos extremos muestran IKEv2 READY. Las salidas IPsec corresponden a Tunnel0 y muestran el transform ESP AES-256/SHA256-HMAC. Los contadores visibles son:

| Router | Encapsulados / cifrados | Desencapsulados / descifrados | Errores envío / recepción |
|---|---:|---:|---:|
| R1 | 15 / 15 | 13 / 13 | 0 / 0 |
| R2 | 51 / 51 | 55 / 55 | 0 / 0 |

Son lecturas individuales tomadas en momentos distintos, no una medición sincronizada ni una demostración de incremento. La salida de R1 está recortada y la de R2 termina en `--More--`; no se atribuye a ellas información de las secciones no visibles. La línea `PFS (Y/N): N` corresponde a IPsec y no contradice el grupo DH 14 mostrado para IKEv2.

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

## Pruebas de los clientes y servicios

### Direcciones, rutas e Internet desde ambas sedes

![Kali 1: dirección, ruta e Internet](imagenes/kali1-internet.png)

Kali 1 muestra eth0 con 10.23.88.21/24, ruta por defecto a 10.23.88.1 y cuatro respuestas de cuatro al ping a 8.8.8.8, sin pérdida.

![Kali 2: dirección, ruta e Internet](imagenes/kali2-internet.png)

Kali 2 muestra eth0 con 10.88.23.10/24, ruta por defecto a 10.88.23.1 y cuatro respuestas de cuatro al ping a 8.8.8.8, sin pérdida.

### Acceso al servidor con la VPN disponible

![Ping al servidor de la sede 2](imagenes/kali1-ping-servidor.png)

El ping a 10.88.23.10 obtiene cuatro respuestas de cuatro, sin pérdida.

![Página web de la sede 2](imagenes/kali1-web-servidor.png)

El navegador muestra la página «Servidor Web - Sede 2» en http://10.88.23.10/. La captura de recuperación incluida más abajo confirma también la recepción del HTML mediante curl.

![Sesión SSH al servidor](imagenes/kali1-ssh-servidor.png)

La conexión SSH a 10.88.23.10 llega al intérprete de comandos remoto y permite ejecutar hostname. Se ve el aviso de contraseña, pero no su valor. Ambas máquinas usan el hostname kali; por eso el nombre por sí solo no diferencia las sedes y se contrastan las direcciones mostradas en las demás pruebas.

### Traceroute entre sedes

![Traceroute desde la sede de usuarios al servidor](imagenes/kali1-traceroute.png)

La captura muestra 10.23.88.1 → 172.23.88.10 → 10.88.23.10, coherentes con el gateway de usuarios, el extremo remoto de Tunnel0 y el servidor. Se utiliza esta captura de tres saltos; las capturas previas de un solo salto no acreditaban el recorrido desde el cliente.

### Fallo entre sedes e Internet conservado

![Fallo de acceso al servidor con Internet disponible](imagenes/kali1-vpn-inactiva.png)

Durante la prueba reportada con el túnel desactivado, el ping a 10.88.23.10 pierde los cuatro paquetes; HTTP termina por timeout y SSH no puede establecer conexión con el puerto 22. El ping a 8.8.8.8 obtiene cuatro respuestas sin pérdida. El nombre genérico escrito en el intento SSH no explica este resultado: el timeout ocurre antes de la autenticación. La página visible detrás de la terminal es una ventana anterior y no se cuenta como respuesta HTTP durante la caída.

No se recibió una captura de la orden shutdown ni del estado del túnel en ese mismo instante. La secuencia completa de desactivación debe contrastarse con el video; el fallo de conectividad aislado no prueba su causa.

### Recuperación de ping, HTTP y SSH

![Acceso al servidor recuperado](imagenes/kali1-vpn-recuperada.png)

La captura posterior muestra cuatro respuestas al ping del servidor sin pérdida, HTML devuelto por curl y una nueva sesión SSH. El comando de ping a Internet figura en la secuencia escrita, pero su resultado posterior no está visible porque la terminal está dentro de SSH; no se atribuye a esta imagen un resultado que no muestra. La continuidad de Internet durante el fallo sí aparece en la imagen anterior.

### Traducciones NAT y estadísticas

![Traducciones y estadísticas NAT en R1](imagenes/r1-nat.png)

R1 muestra traducciones de la LAN 10.23.88.0/24 hacia 172.23.88.1, Gi2 como interfaz interna y Gi1 como externa, y 29 traducciones dinámicas activas. La captura conserva un error de escritura inicial del comando de estadísticas y su ejecución correcta posterior. Algunas columnas de las traducciones están recortadas a la derecha.

![Estadísticas NAT en R2 sin entradas activas](imagenes/r2-nat.png)

R2 muestra cero traducciones activas en ese instante, 186 hits y 63 traducciones expiradas. Se documenta lo observado, sin presentarlo como una tabla con sesiones activas ni como prueba de fallo. Para mostrar una traducción actual de esa sede se puede consultar la tabla mientras Kali 2 genera tráfico hacia Internet.

![Traducciones y estadísticas NAT en ISP](imagenes/isp-nat.png)

El ISP muestra traducciones de 172.23.88.1 hacia 192.168.42.80, Fa0/0 y Fa0/1 como interfaces internas y Fa1/0 como externa, con 32 traducciones dinámicas activas. La imagen respalda el segundo nivel de NAT para el tráfico visible de R1; no muestra una entrada de R2 en ese momento.

### Lecturas posteriores de IPsec

![Asociaciones IPsec completas en R1](imagenes/r1-ipsec-posterior.png)

![Asociaciones IPsec completas en R2](imagenes/r2-ipsec-posterior.png)

Las nuevas capturas muestran asociaciones ESP de entrada y salida ACTIVE(ACTIVE) en ambos extremos. Comparadas con las primeras capturas, mantienen los SPI visibles y muestran estos incrementos:

| Router | Encapsulados: anterior → posterior | Desencapsulados: anterior → posterior | Errores envío / recepción posteriores |
|---|---|---|---|
| R1 | 15 → 242 (+227) | 13 → 208 (+195) | 0 / 0 |
| R2 | 51 → 246 (+195) | 55 → 282 (+227) | 0 / 0 |

Los contadores de cifrado y descifrado coinciden con encapsulación y desencapsulación, respectivamente. Esto respalda tráfico IPsec adicional entre las lecturas; no se atribuye todo el incremento a un único ping ni se supone que las capturas fueron simultáneas.

### Reactivación de Tunnel0 en R1

![Reactivación de Tunnel0 y negociación IKEv2 en R1](imagenes/r1-reactivacion.png)

La captura contiene `no shutdown`. La consulta inmediata de interfaces todavía muestra Tunnel0 up/down; después aparece el evento de protocolo up y una nueva asociación IKEv2 READY, junto con la anterior en DELETE. Se conserva esta transición sin describir la primera consulta como up/up. Las pruebas de recuperación del cliente se muestran en la sección anterior.

## Conclusión

Las configuraciones respaldan el diseño IKEv2/VTI, NAT y DHCP, y la configuración de acceso del switch. Las imágenes respaldan la topología, ESP entre extremos e ICMP hacia Internet en el enlace observado. La salida de R2 añade evidencia de interfaces y rutas. Las capturas de clientes respaldan Internet desde ambas sedes, acceso a servicios, traceroute y recuperación. El video de demostración está enlazado al inicio. La imagen de topología no incluye nombre completo y matrícula, requisito docente que aún debe resolverse.
