# 6.1. EL SERVICIO DE TRANSPORTE
## 6.1.1. Servicios que se proporcionan a las capas superiores.
La meta fundamental de la capa de transporte es proporcionar un servicio de transmisión de datos eficiente, confiable y económico a sus usuarios, procesos normalmente de la capa de aplicación. Para lograrlo usa servicios proporcionados por la capa de red.

**Entidad de Transporte:** Hardware o software de la capa de transporte que se encarga del trabajo, se localiza en el kernel(núcleo) del sistema operativo.
 
Tipos de servicio de transporte:
* Orientado a conexión
* No orientado a conexión

Fases de la conexión:
* Establecimiento
* Transferencia de datos
* Liberación

## 6.1.2. Primitivas del servicios de transporte
* LISTEN: Se bloquea hasta que algún proceso intenta conectarse.
* CONNECT: Intenta establecer una conexión
* SEND: Envía info
* RECEIVE: Se bloquea hasta que llegue un paquete DATA
* DISCONNECT: Solicita que se libere a la conexión

## 6.1.3. Sockets de Berkeley (primitivas):
* SOCKET: Crea un nuevo punto terminal de comunicación
* BIND: Asocia una dirección local a un socket
* LISTEN: Anuncia la disposición de aceptar conexiones
* ACCEPT: Establece conexión entrante
* CONNECT: Intenta establecer conexión
* SEND: Envía datos
* RECEIVE: Recibe datos
* CLOSE: Libera la conexión

# ELEMENTOS DE LOS PROTOCOLOS DE TRANSPORTE
El servicio de transporte se implementa mediante un protocolo de transporte entre las dos entidades de transporte

# 6.5. LOS PROTOCOLOS DE TRANSPORTE DE INTERNET: TCP
## 6.5.1. Introducción a TCP
Se diseñó para proporcionar un flujo de bytes confiable de extremo a estremo a través de una interred no confiable.(RFC 793) 

## 6.5.2. El modelo del servicio TCP
* Todas las conexiones TCP son full dúplex y punto a punto
* TCP no soporta  multidifusión ni la difusión

## 6.5.3. El protocolo TCP
Protocolo Ventana Deslizante con un tamaño dinámico de ventana: 
Cuando un emisor transmite un segmento, inicia un temporizador. Cuando llega el segmento al destino, la entidad TCP receptora devuelve un segmento (con datos si existen) que contiene un número de confirmación de recepción igual al siguiente número de secuencia que espera recibir la confirmación de recepción, el emisor transmite de nuevo el segmento

El control de flujo de TCP se maneja mediante una ventana deslizante de tamaño variable. El campo tamaño de ventana indica la cantidad de bytes que se pueden enviar, comenzando por el byte cuya recepción se ha confirmado. 

## 6.5.8. Ventana deslizante de TCP
El receptor constantemente hace sabe el emisor el tamaño de ventana de disponible que tiene para recibir sus datos