# Guion de demostración en vivo — 9 minutos y 40 segundos

Preparar las ventanas y practicar el recorrido antes de grabar. El enunciado exige solo demostración en vivo, cara y voz, fecha y hora, duración máxima de 10 minutos y publicación únicamente en YouTube. No sustituir una prueba por una captura anterior ni editar para ocultar fallos.

| Tiempo | Demostración en vivo | Consultas y observaciones |
|---|---|---|
| 0:00–0:25 | Mostrar fecha y hora, cara y voz; indicar brevemente que se conecta una LAN de usuarios con un servidor mediante IKEv2/VTI. | `date -Is`; evitar notificaciones y credenciales en pantalla. |
| 0:25–1:15 | Mostrar topología e interfaces de routers y clientes. | `show ip interface brief`, `ip -br address`, `ip route`. Resolver antes de grabar la identificación docente de la topología. |
| 1:15–2:30 | Demostrar DHCP, VLAN de usuarios y seguridad del puerto. | R1: `show ip dhcp binding`; SW1: `show vlan brief`, `show port-security interface GigabitEthernet0/1`. Ocultar la MAC si se muestra. |
| 2:30–3:35 | Probar Internet desde ambas Kali y mostrar NAT y rutas. | `ping -c 4 -W 2 8.8.8.8` en cada Kali; `show ip nat translations` en los routers; `show ip route` en ISP para comprobar que no conoce las LAN. |
| 3:35–4:40 | Mostrar asociaciones IKEv2/IPsec y Tunnel0 de ambos extremos. | `show crypto ikev2 sa`, `show crypto ipsec sa`, `show interfaces Tunnel0`. Comparar contadores antes/después del tráfico. No mostrar keyring ni PSK. |
| 4:40–5:55 | Demostrar acceso al servidor desde la LAN de usuarios. | Ping a 10.88.23.10; sesión SSH con una cuenta ya existente; `curl --connect-timeout 5 --max-time 10 http://10.88.23.10/`; `traceroute -n -m 8 -w 1 10.88.23.10`. |
| 5:55–7:35 | Demostrar dependencia: caída del túnel, fallo de acceso entre sedes, Internet conservado y recuperación. | Repetir ping, SSH y HTTP con tiempos de espera acotados; comprobar Internet durante la caída y el acceso al servidor tras recuperar el túnel. Esta parte exige una sesión autorizada para cambiar el estado del túnel; no se ha ejecutado en esta preparación. |
| 7:35–9:20 | Capturar en el enlace R1–ISP mientras se genera tráfico entre sedes y hacia Internet. | Filtros `esp` e `icmp && ip.addr == 8.8.8.8`; comparar protocolos, direcciones y campos visibles. Mostrar que los contadores IPsec cambian con el tráfico entre sedes. |
| 9:20–9:40 | Mostrar brevemente el repositorio y cerrar con lo demostrado. | No afirmar resultados que no aparecieron en la demostración. |

## Preparación

- Usar solo herramientas ya instaladas. No ejecutar cambios de red desde este guion automáticamente.
- Confirmar que el servidor SSH/web está funcionando y que se conocen sus credenciales, sin ponerlas en archivos, comandos grabados ni pantalla.
- Consultar [scripts/verificacion.txt](scripts/verificacion.txt) para los comandos. Son consultas propuestas, no resultados obtenidos.
- El requisito de identificación y cara debe resolverse de acuerdo con el profesor y la petición de no publicar datos personales en el repositorio. Un enlace no listado de YouTube puede reenviarse; no equivale a acceso privado.
- No grabar running-config completo: contiene secretos. Demostrar estados de SA sin revelar claves.
- El video sigue pendiente y no puede certificarse su duración ni cumplimiento hasta revisarlo.
