# Inventario de evidencias originales

Origen: adjuntos recuperados de la conversación «Proyecto ARTEX explicado». Revisión visual realizada el 2026-12-04. Copias sin edición, recorte ni generación artificial. No se observaron credenciales o identificación personal en las cuatro capturas. No se dispone del PCAP original.

| Archivo | Adjunto de origen | SHA-256 |
|---|---|---|
| wireshark-comparacion.png | image(20261204-141309).png | C0009D9CC0385C7CA0FE1ED8405FB690E719747052422B9249E5F075B6C05696 |
| wireshark-icmp-internet.png | image(20261204-141151).png | 17848029813EC62C2A2DCB69C455AF028F951714511A07A941C09B79EE1035A9 |
| wireshark-esp.png | image(20261204-141122).png | BFA162C4D871F381616DCD78A8BAEFBF3E52D85BF864348B128ADA7C9033D8B7 |
| wireshark-esp-inicial.png | image(20261204-141028).png | 57D7D05D68074322D55BECADAA13D740EBB6A105AF806634DD74C96885CE527E |

## Topología recibida posteriormente

Captura proporcionada directamente por el autor el 2026-12-04. Copia sin edición. Se ven los siete nodos y los enlaces del diseño; no acredita por sí sola conectividad de extremo a extremo ni estado de la VPN. No muestra nombre ni matrícula.

| Archivo | Origen | SHA-256 |
|---|---|---|
| topologia.png | Adjunto de topología del autor | 19F8FB429005C51086534ED163B21015B70C218A4F53A6A99B2E7A6101FD6D71 |

## Verificación de acceso, DHCP, ISP y VPN

Cinco capturas originales recibidas del autor el 2026-12-04, revisadas visualmente y conservadas sin edición. Muestran identificadores de red del laboratorio, pero no claves PSK ni credenciales. Las salidas IPsec están incompletas en su parte inferior. No se reconstruyen las secciones ausentes.

| Archivo | Origen | SHA-256 |
|---|---|---|
| sw1-vlan-port-security.png | Captura del autor | BDB4044686E47E0FC7E2D531F5FED3E087D0A9B2C642D93A808BACC4A9192FE6 |
| r1-dhcp.png | Captura del autor | 439A3ABF3514A9722154BEF6936DDEAC2D1310846DA9CADBC46E888235FD9F4B |
| isp-rutas-interfaces.png | Captura del autor | A72D5B3124EE0571F48289F426116D5EACDBEEF6DFE15239019CF3228BBDF020 |
| r1-ikev2-ipsec.png | Captura del autor | CBC00508449C45452E6E88060B891238E10EC081F1131CEF7F2AE446D41D94C4 |
| r2-ikev2-ipsec.png | Captura del autor | C2DB0D8927B0DD3EF0FC7077DA6DFA11D4165A436C19CF67651368DD43144B50 |

## NAT, contadores posteriores y reactivación

Seis capturas originales del autor recibidas el 2026-12-04, revisadas visualmente y copiadas sin edición. Las imágenes de clientes se mantuvieron inicialmente fuera del repositorio hasta recibir autorización expresa. Su publicación posterior se registra en la sección siguiente.

| Archivo | Origen | SHA-256 |
|---|---|---|
| r1-nat.png | Captura del autor | 56BBAA109533448AB5C2C3AF587C45172A620F06676EF6460764B0EC0A35A642 |
| r2-nat.png | Captura del autor | 1F4F58B2D3AE247A00C4AD3C2744D240BC4113299E021079DF6BB1E7FD7D491B |
| isp-nat.png | Captura del autor | 96C96A30F1BB3AF7D59663CF924C5A9922415C742A00E4EB37C447E387868A21 |
| r1-ipsec-posterior.png | Captura del autor | 072F402BE3BDBD8B8FE28D297A4609B07747B33AF719B6A38D2D97BA59EE7646 |
| r2-ipsec-posterior.png | Captura del autor | F7F51BA33386F672FC8A798A187E42A431C9404B30B547DEFB9C1CD2FB2A0E0D |
| r1-reactivacion.png | Captura del autor | 006299D7CCBB219B664C4C9B37D41EBE66D8D233F9C5E2C174925B0C16182D53 |


## Capturas de clientes autorizadas para publicación

El autor autorizó expresamente publicar sin edición las capturas de las máquinas virtuales. Se conservan los nombres de usuario y rótulos del laboratorio tal como aparecen. No hay contraseñas visibles. Se publica el traceroute válido de tres saltos; las dos capturas previas de un solo salto no se utilizan como evidencia entre sedes.

| Archivo | Origen | SHA-256 |
|---|---|---|
| kali1-internet.png | Captura del autor | 360FCCAB5975093709AA658CDDE2E5ECD52C695DAB6DA636EBD4ABCAAA1C400C |
| kali2-internet.png | Captura del autor | AAF65F30D4BAAA5BE70BBCAD5D37A214531A795C47A4D8C33D4D4A69C34A5400 |
| kali1-ping-servidor.png | Captura del autor | 8A913BC2EFD88E357351B9817E9FD16AB23D491B43E86F3B2CCCE902362F0419 |
| kali1-web-servidor.png | Captura del autor | 3D0997C621CAB276E679563E3E6EBF3AB75D8397EEE244BBE8A97DD6CF7F89F3 |
| kali1-ssh-servidor.png | Captura del autor | E4DAC7EDFA2D83B58AA901BF7E99AD974506D13740710D018986D84741C67F89 |
| kali1-vpn-inactiva.png | Captura del autor | AD1BE5B828F04F925B504CC24F68F8E8B34EA54E158270F941410E1BE6E18789 |
| kali1-vpn-recuperada.png | Captura del autor | 02A7AD39B5758D9FF1666FA16B32870B9DB255C88D562A7F61648F4FFAF73D12 |
| kali1-traceroute.png | Captura del autor | 36F5B95D67CCB6A08C97B953E98B094E700583784E8C515B73C4DBE87DA88612 |
