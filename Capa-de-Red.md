La capa de red se encarga de llevar los paquetes todo el camino, desde el origen al destino, debe conocer la topología de red (es decir, el conjunto de todos los enrutadores y enlaces) y elegir las rutas apropiadas.

# 5.1. ASPECTOS DE DISEÑO DE LA CAPA DE RED.
## 5.1.1. Conmutación de paquetes de almacenamiento y reenvío.
Componentes:
* **Equipo del proveedor del Servicio de Internet (ISP):** Enrutadores conectados mediante líneas de transmisión

* **Equipo de los clientes**

**Conmutación de almacenamiento y envío**

Un host desea enviar un paquete lo transmite al enrutador más cercano, luego se reenvía al siguiente enrutdor de la ruta hasta que llega al host destino.

## 5.1.2. Servicios proporcionados a la capa de transporte.
Proporciona servicios a la capa de transporte en la interfaz entre la capa de red y de transporte. Sus funcionalidades deben tener en cuenta:
* Los servicios deben ser independientes de la tecnología del enrutador.
* La capa de transporte debe estar aislada de la cantidad, tipo y topología de los enrutadores presentes.
* Las direcciones de red disponibles para la capa de transporte deben usar un plan de numeración uniforme, a través de redes LAN y WAN.

## 5.5.3. Tunelización.
Solución al problema de conexión entre redes distintas con protocolos distintos de red como IPv4 e IPv6. Para resolver el problema se usa un enrutador multiprotocolo que en este caso encapsula el paquete IPv6 en un encabezado IPv4

## 5.5.4. Enrutamiento entre redes.
Genera problemas de enrutamiento ya que cada red puede manejar diferentes algoritmos de enrutamiento, por esto se utiliza un algoritmo de enrutamiento de dos niveles. Dentro de cada red se usa un protocolo **intradominio** o **puerta de enlace interior** para el enrutamiento. A través de las redes que conforman la interred se utiliza un protocolo **interdominio** o de **puerta de enlace exterior** denominado **BGP (Border Gate Protocol)**.
Como cada red se opera de manera independiente de todas las demás se denomina un **AS** o **sistema autónomo**  

# 5.6. LA CAPA DE RED DE INTERNET
En la capa de red, la internet puede verse como un conjunto de redes o sistemas autónomos interconectados. Existen varias redes troncales(backbones) principales, son redes de **Nivel 1**. Conectadas a redes troncales hay ISP (**Nivel medio o 2**).

El protocolo de capa de red *IP* proporciona un medio de mejor esfuerzo no orientado a conexión para transportar paquetes de la fuente al destino. La capa de transporte toma flujos de datos y los divide para poder enviarlos como paquetes IP. Los enrutadores IP reenvían cada paquete a través de Internet, a lo largo de una ruta de un enrutador a otro, hasta llegar al destino. En el destino, la capa de red entrega los datos a la capa de transporte, que a su vez los entrega al proceso receptor. Cuando todas las piezas llegan finalmente a la máquina de destino, la capa de red las vuelve a ensamblar para formar el datagrama original. A continuación este datagrama se entrega a la capa de transporte.

## 5.6.1. Protocolo IP versión 4
Datagrama IPv4 consiste en 2 partes: 
* Encabezado
* Cuerpo o carga útil

## 5.6.2. Direcciones IP
**Una dirección IP en realidad no se refiere a un host, sino a una interfaz de red**

## 5.6.3. IP versión 6
* Direcciones más largas
*  Simplificación del encabezado, mejora la velocidad de transmisión real y el retardo
* Soporte mejorado para las opciones, campos de encabezado opcionales
* Grandes avances de seguridad
* Énfasis en la calidad del servicio


