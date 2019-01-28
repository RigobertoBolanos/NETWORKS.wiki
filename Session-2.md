# 2.9. MODELO DE REFERENCIA OSI (Open System Interconnection)
* Publicado por ISO en 1984
* Formado por niveles que preparan los datos para entregarlos a otro equipo  través de la red
* los niveles están separados entre sí por interfaces

1. **Nivel de Aplicación:** Inicia o acepta una petición
1. **Nivel de Presentación:** Agrega información de formato, presentación y codificación al paquete
1. **Nivel de Sesión:** Agrega información de flujo de tráfico para determinar cuándo se enviará el paquete
1. **Nivel de Transporte:** Agrega información de control de errores
1. **Nivel de Red:** Agrega al paquete información de dirección y secuencia
1. **Nivel de Enlace:** Agrega información de comprobación de errores y prepara los datos ara la conexión física
1. **Nivel Físico:** Envía los paquetes como una secuencia de bits

## 2.9.1. RELACIÓN ENTRE LOS NIVELES DEL MODELO OSI
* Los niveles están configurados de forma que cada nivel actúa como si se estuviera comunicando con su nivel asociado en el otro equipo
* Cada nivel maneja un formato específico de mensaje formado por los datos recibidos del nivel anterior, más datos del nivel actual
* En el emisor cada nivel agrega información de control al mensaje
* En el receptor el mensaje pasa a través de los niveles en sentido inverso

### 2.9.1.1. NIVEL FÍSICO (1)
* Establece el circuito físico para que la información se mueva a través.
* Manipula BITS
* Transmite los bits de un equipo a otro
* Define la codificación de datos y sincronización de bits

### 2.9.1.2 NIVEL DE ENLACE DE DATOS (2)
* Proporciona una transmisión libre de errores y realiza el acceso al medio de comunicaciones
* Maneja la unidad de información TRAMAS
* Desde el emisor envía las tramas de datos desde el nivel de red al nivel físico
* Desde el receptor empaqueta los bits en bruto desde el nivel físico a tramas de datos
* Contiene medios para distinguir entre datos y la información de control
* Responsable de proporcionar la transferencia sin errores de tramas por los niveles físicos
* Retransmite y corrige errores de transmisión
* Supervisa la conexión física
* Se habla de direcciones MAC (Medium Access Control) de los adaptadores de red, únicas y vienen grabadas en el adaptador o tarjeta de red

### 2.9.1.3. NIVEL DE RED (3)
* Responsable del direccionamiento de mensajes y conversión de direcciones y nombres lógicos a direcciones físicas
* Define el enrutamiento desde el origen al destino
* Maneja la unidad de información DATAGRAMA
* Administra problemas de tráfico de red
* Se habla de direcciones lógicas para identificar equipos en la red

### 2.9.1.4. NIVEL DE TRANSPORTE (4)
* Establece, controla y libera las conexiones de transporte, que son conexiones de extremo a extremo entre los sistemas de comunicaciones
* Maneja la unidad de información PAQUETE o SEGMENTO
* Proporciona un canal de comunicación libre de errores para la entrega de paquetes
* En el emisor reempaqueta los mensajes, dividiéndolos para hacer eficiente su transporte por la red
* En el receptor desempaqueta los mensajes, montando denuevo los mensajes originales y confirma la recepción

### 2.9.1.5. NIVEL DE SESIÓN (5)
* Establece y termina la relación de comunicación ordenadamente lo que se denomina Servicio de administración de la sesión
* Una sesión se establece cada que un equipo necesita utilizar recursos de otro
* Actual como interfaz entre el usuario y la red
* Realiza el reconocimiento de nombres y funciones como seguridad
* Sincroniza tareas entre usuarios

### 2.9.1.6. NIVEL DE PRESENTACIÓN (6)
* Traductor de la red
* En el emisor convierte los datos desde un formato enviado por el nivel de aplicación a uno intermedio reconocido
* Ene el receptor convierte el formato intermedio en uno útil para el nivel de aplicación del equipo
* Comprime datos para reducir el número de bits necesario para transmitirse

### 2.9.1.7. NIVEL DE APLICACIÓN (7)
* NO es completamente transparente al usuario, lo utiliza para su interacción con el software y el hardware en la red
* Lleva los servicios de red al usuario final

# 2.10. PILA DE PROTOCOLOS TCP/IP (Transmission Control Protocol / Internet Protocol)
* Grupo de protocolos para la comunicación de equipos a través de redes interconectadas
* Funciona con redes LAN y WAN

Usa un modelo de comunicación de datos basado en tres agentes:
* Procesos: Programas que se ejecutan en los equipos
* Equipos
* Redes

## 2.10.1. NIVEL DE ENLACE O DE INTERFAZ DE RED(1)
* Conformado por la tarjeta de red del equipo y el software necesario para enlazar la tarjeta con el sistema operativo

## 2.10.2. NIVEL DE RED
* Se encarga del movimiento de los paquetes a través de la red
Protocolos Principales:
* IP (Internet Protocol)
* ICMP (Internet Control Message Protocol)
* IGMP (Internet Group Management Protocol)

### 2.10.2.1 PROTOCOLO IP (Internet Protocol)
No es orientado a conexión (NOAC), por lo tanto:
* No garantiza control de flujo, control de secuencia ni reconocimientos
* No se establece una sesión antes de transmitir los datos

* Provee las funciones que permiten liberar un paquete desde una fuente a un destino
* No garantiza la entrega de los datos
* Transmite Datagramas IP y escoge su ruta de envío

### 2.10.2.2. PROTOCOLO ICMP (Internet Control Message Protocol)
* Es utilizado por IP para transmitir info de control y errores sobre transmisión de paquetes IP

## 2.10.3. NIVEL DE TRANSPORTE
* Proporciona un flujo de datos entre dos equipos
* Asegura la confiabilidad de los datos
Protocolos que lo conforman:
* TCP (Transmission Control Protocol)
* UDP (User Datagram Protocol)

### 2.10.3.1. PROTOCOLO TCP (Transmission Control Protocol)
* Provee comunicaciones confiables orientadas a conexión para aplicaciones que transmiten grandes cantidades de datos y que requieren reconocimiento de los datos recibidos
* Orientado a conexión significa que debe establecerse una sesión antes de que los dispositivos puedan intercambiar datos
* Usa un tipo de comunicación denominado flujo de bytes por lo que los datos son tratados como una secuencia de bytes
* Los flujos de datos se dividen en "segmentos TCP" y se transmiten mediante IP
* Utiliza puertos lógicos para identificar las aplicaciones que intercambian datos

### 2.10.3.2. PROTOCOLO UDP (User Datagram Protocol)
* Provee comunicaciones no orientadas a conexión
* No garantiza la entrega de paquetes

## 2.10.4. NIVEL DE APLICACIÓN
* Ejecuta el procesamiento final sobre los datos
* Maneja los detalles de una aplicación particular
Incluye los protocolos:
* SMTP (Protocolo Simple de Transferencia de Correo): Para correo electrónico
* FTP (Protocolo de Transferencia de Archivos): Para intercambiar archivos entre equipos
* SNMP (Protocolo Simple de Administración de Redes): Para administración de red
* Telnet: para login remoto

Los servicios del nivel de aplicación se implementan como procesos Demonios
**Demonios:** Procesos que, una vez inicializados esperan a ser llamados para realizar una tarea específica
**Demonios Stand-Alone:** Ejecuta toda la tarea del demonio, es invocado por el root como una tarea en background
**Demonios Servidor:** Divide la tarea en dos procesos: Padre e hijo. El demonio padre espera y escucha por una solicitud; una vez ocurre, genera un proceso hijo para atender el trabajo actual. El proceso hijo hereda la conexión realizada por el padre. Cuando el hijo termina su tarea muere, pero el proceso padre continúa esperando solicitudes

### 2.1.4.1. PROTOCOLO TELNET
* Permite convertir la máquina del usuario en una terminal de la máquina remota
* Por medio del protocolo el usuario digita la información desde la máquina local directamente en la máquina remota

### 2.10.4.2. PROTOCOLO FTP (File Transmission Protocol)
* Aisla al usuario de las variaciones en los sistemas de almacenamiento de archivos entre dos hosts
Esta relacionado con los protocolos TCP y telnet