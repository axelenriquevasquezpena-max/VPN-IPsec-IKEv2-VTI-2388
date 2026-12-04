# Configuraciones de los cuatro equipos

Transcripciones de las salidas `show running-config` proporcionadas por el autor el 2026-12-04:

- [R1-2388](R1-2388.txt)
- [R2-2388](R2-2388.txt)
- [ISP-2388](ISP-2388.txt)
- [SW1-2388](SW1-2388.txt)

Se decodificaron los espacios HTML y escapes introducidos al pegar en el chat. Se retiraron prompts, encabezados de tamaño, líneas vacías y separadores `!` repetidos. Se preservaron los comandos de configuración y los avisos de licencia del switch. Son transcripciones normalizadas, no copias idénticas byte a byte.

Se sustituyeron por `[REDACTADO]` las claves precompartidas y los números de serie de R1/R2, así como la dirección MAC sticky de SW1. Estos marcadores indican una supresión deliberada de datos, no valores pendientes que deban publicarse. Los archivos no deben pegarse en un equipo como scripts de despliegue.

Las configuraciones acreditan parámetros configurados; no sustituyen las salidas de estado ni pruebas de conectividad. La captura de SW1 incorporada al README confirma VLAN 23 USUARIOS activa y un máximo de una MAC para Port Security, valores que no aparecían explícitos en este running-config.

El ISP usa DHCP en Fa1/0. La captura posterior de `show ip route` confirma una ruta predeterminada por 192.168.42.1 y la ausencia de rutas específicas hacia las LAN en ese momento.
