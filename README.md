# Packet Tracer — Prácticas de redes

Colección de escenarios de Cisco Packet Tracer y archivos de comandos para practicar enrutamiento estático, configuración de DHCP y retransmisión de solicitudes DHCP entre subredes. Los nombres de las sedes y organismos se conservan tal como aparecen en el material.

Estos ejercicios prácticos fueron realizados durante el cursado de diversas materias mientras estudiaba la **Licenciatura en Análisis de Sistemas (Plan 2010)** de la **Universidad Nacional de Salta**.

**Materia: Redes de la Computadoras I & II**

## Contenido

- [Packet Tracer — Prácticas de redes](#packet-tracer--prácticas-de-redes)
  - [Contenido](#contenido)
  - [Estructura](#estructura)
  - [Escenarios y configuraciones](#escenarios-y-configuraciones)
  - [Organización del enrutamiento](#organización-del-enrutamiento)
    - [DHCP](#dhcp)
  - [Cómo utilizar el material](#cómo-utilizar-el-material)
  - [Estado y validación](#estado-y-validación)
  - [Licencia](#licencia)

## Estructura

```text
.
├── SAF.pkt
├── SAF-Noviembre.pkt
├── SAF-Dic2021.pkt
├── confrouter
├── RoutingIP/
│   ├── Routing GRAL
│   ├── 1.H-Materno
│   ├── ...                       # Configuraciones por sede
│   ├── 8/                        # Poder Judicial y dependencias
│   └── 17/                       # Senadores y otras dependencias
├── LICENSE
└── README.md
```

## Escenarios y configuraciones

| Archivo o carpeta | Contenido |
| --- | --- |
| [SAF.pkt](SAF.pkt) | Escenario guardado en formato de Packet Tracer. |
| [SAF-Noviembre.pkt](SAF-Noviembre.pkt) | Otra variante del escenario, identificada como noviembre. |
| [SAF-Dic2021.pkt](SAF-Dic2021.pkt) | Variante identificada como diciembre de 2021. |
| [confrouter](confrouter) | Bloques de configuración para un router denominado GB: exclusiones de direcciones, pools DHCP, puerta de enlace, dominio y servidores DNS. Incluye un ejemplo de relay con `ip helper-address`. |
| [RoutingIP/Routing GRAL](RoutingIP/Routing%20GRAL) | Listado general de rutas estáticas a redes de las sedes. |
| [RoutingIP](RoutingIP/) | Archivos de comandos por sede, principalmente sentencias `ip route` con sus destinos, máscaras y siguientes saltos. |

Los archivos de configuración son texto sin extensión; se pueden abrir en un editor. Los `.pkt` deben abrirse con Packet Tracer para inspeccionar su topología, dispositivos y configuración guardada. Los nombres de archivo por sí solos no establecen qué cambios hay entre los tres escenarios.

## Organización del enrutamiento

Las rutas documentadas utilizan redes de destino `192.168.x.0` con máscara `255.255.255.0` y siguientes saltos dentro de `192.168.255.0/24`.

La carpeta conserva las siguientes agrupaciones:

| Ubicación | Sedes identificadas por sus archivos |
| --- | --- |
| Archivos de `RoutingIP/` | H-Materno, ServPenitenciario, Auditoria, Derechos, UCEPE, Seg911, Financiamiento, Policia, Vialidad, IPPIS, TyC, Rentas, Justicia, IPDUV y Educacion. |
| [RoutingIP/8](RoutingIP/8/) | PJ, TribunalElectoral, MinisterioPublico y Esc.Magistratura. |
| [RoutingIP/17](RoutingIP/17/) | Senadores, Diputados, Oñativia, SanBernardo y UCC. |

Por ejemplo, el listado general incluye:

```text
ip route 192.168.6.0 255.255.255.0 192.168.255.19
```

Esta línea expresa una ruta hacia `192.168.6.0/24` mediante el siguiente salto `192.168.255.19`. La disponibilidad de ese salto y de la ruta de regreso debe comprobarse en el escenario que se esté utilizando.

### DHCP

`confrouter` contiene pools para servicioPenitenciario, senadores, poderJudicial, auditoria, ministerioPublico, policia, derechos y grandBourg. Cada bloque especifica la red, su puerta de enlace y datos de DNS; las exclusiones reservan rangos para evitar su asignación dinámica.

El bloque de subred configura `ip helper-address 192.168.255.1` sobre `FastEthernet 1/0`. La interfaz y la dirección corresponden al ejemplo y deben coincidir con los dispositivos del escenario elegido.

## Cómo utilizar el material

Se necesita Cisco Packet Tracer para abrir y simular los escenarios. No se requiere compilación.

Para obtener los archivos desde una terminal Bash:

```bash
git clone https://github.com/GabrielUnsa/Packet-Tracer-Exercises.git
cd Packet-Tracer-Exercises
```

1. Abrir uno de los archivos `.pkt` desde Packet Tracer y guardar una copia para practicar.
2. Identificar los routers, interfaces, redes locales y enlaces de tránsito del escenario.
3. Consultar el archivo de `RoutingIP/` correspondiente a la sede y contrastar sus siguientes saltos con las direcciones configuradas.
4. Introducir los comandos pertinentes en la CLI del router simulado. Los archivos de rutas ya contienen `enable` y `configure terminal`; `confrouter` mezcla títulos y bloques separados, por lo que se deben seleccionar solo los comandos del dispositivo que se está configurando.
5. Si se practica DHCP, revisar los pools, exclusiones, puerta de enlace y relay antes de solicitar una dirección desde un cliente.
6. Verificar las rutas y la conectividad, y guardar los cambios en la copia del escenario.

En los dispositivos simulados que admitan estos comandos, se pueden utilizar:

```text
show ip interface brief
show ip route
show running-config
show ip dhcp pool
show ip dhcp binding
```

Desde un equipo final, comprobar la dirección obtenida y realizar un `ping` a su puerta de enlace y a un destino de otra subred. El modo de simulación permite seguir el recorrido de los paquetes.

## Estado y validación

Se revisaron los archivos de texto de enrutamiento y DHCP. Packet Tracer no se utilizó en el entorno de documentación: no se abrieron los `.pkt`, no se verificó la conectividad ni se determinó su versión de creación.

Los comandos de texto constituyen material de apoyo, no una exportación completa de todos los dispositivos. Los archivos de rutas no definen las direcciones de las interfaces y no se incluye una tabla independiente de direccionamiento. La correspondencia entre cada archivo de comandos y cada variante `.pkt` debe comprobarse dentro del simulador.

## Licencia

Distribuido bajo la [licencia MIT](LICENSE). Copyright © 2025 Gabriel Marmanillo.
