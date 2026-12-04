# Guion de demostración — 9 minutos y 40 segundos

Guion preparado; video pendiente. Los resultados deben narrarse según lo que realmente se vea. Consultar los comandos completos en [scripts/verificacion.txt](scripts/verificacion.txt). Preparar ventanas y usar herramientas ya instaladas, sin mostrar credenciales, datos personales ni notificaciones privadas.

| Tiempo | Imagen y explicación | Consulta o evidencia |
|---|---|---|
| 0:00–0:30 | «Esta práctica conecta dos sedes mediante una VPN IPsec con IKEv2 y VTI». Mostrar fecha y hora. | `date -Is` |
| 0:30–1:20 | Mostrar topología real y explicar routers, ISP, switch y clientes. | Captura pendiente; indicar enlaces WAN y LAN. |
| 1:20–2:05 | Recorrer direccionamiento y puerta de enlace de cada sede. | `show ip interface brief`, `ip -br address`, `ip route`. |
| 2:05–3:10 | Explicar DHCP, VLAN 23 y Port Security. Mostrar valores reales. | R1: `show ip dhcp binding`; SW1: `show vlan brief`, `show port-security interface GigabitEthernet0/1`. |
| 3:10–4:00 | Explicar NAT y su exclusión entre sedes. Comprobar Internet desde ambas Kali. | `show ip nat translations`, `show access-lists`, `ping -c 4 -W 2 8.8.8.8`. La exclusión exacta debe contrastarse con running-config. |
| 4:00–5:05 | Mostrar Tunnel0, negociación y asociaciones; comparar contadores antes y después del tráfico. | R1/R2: `show interfaces Tunnel0`, `show crypto ikev2 sa`, `show crypto ipsec sa`. |
| 5:05–6:15 | Demostrar ping, SSH, HTTP y recorrido desde Kali 1. | Comandos de Kali 1 de la guía. No narrar éxito si hay timeout. |
| 6:15–7:25 | Explicar la prueba reportada con túnel inactivo: LAN remota inaccesible e Internet operativo; luego recuperación. | Insertar evidencia real antes/durante/después. Este bloque queda pendiente: no se modifica el laboratorio para prepararlo. |
| 7:25–9:10 | Abrir las capturas reales: ESP, ICMP y comparación. Mostrar direcciones y filtro. | `esp`, `icmp && ip.addr == 8.8.8.8`. Explicar que ESP observado no prueba por sí solo el algoritmo negociado. |
| 9:10–9:40 | Concluir únicamente con los resultados demostrados. Mostrar el repositorio privado si ya existe. | Indicar pendientes honestamente si todavía quedan. |

## Preparación y límites

- Grabar las pruebas solo cuando los archivos y equipos correctos estén identificados. No incluir pantallas de running-config sin sanitizar.
- La demostración de caída necesita evidencia original o una sesión posterior autorizada expresamente para modificar el túnel. No se ejecutó aquí.
- El resumen previo menciona nombre, matrícula, rostro y voz como requisitos. Falta el enunciado para confirmarlos. Este borrador omite datos personales; cualquier requisito de identificación se coordinará por el canal privado del centro y no se incorporará al repositorio.
- Un enlace de video no listado puede ser reenviado. Revisar su contenido y el acceso solicitado antes de compartirlo.
- Si una prueba tarda más, reducir explicación; no editar para ocultar fallos ni presentar resultados simulados.
