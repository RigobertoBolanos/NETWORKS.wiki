# 4.8. CONMUTACIÓN DE LA CAPA DE ENLACE DE DATOS
Las redes LAN pueden conectarse mediante **puentes (switches)**. Los puentes operan en la capa de enlace de datos, examinan las direcciones de la capa para reenviar tramas. 
Pueden manejar:
* Paquetes IP
* AppleTalk
* Tramas
Los enrutadores examinan las direcciones de los paquetes y realizan su trabajo de enrutamiento con base a ellas, por tanto sólo funcionan para protocolos para los cuales se diseñaron

## 4.8.1. USOS DE LOS PUENTES
* Diferenciar departamentos pero con necesidad de comunicación entre ellos
* Cuando hay distancias geográficas es económico usar redes LAN independientes y conectarlas con puentes
* Necesidad de divider una LAN en varias redes individuales para manejar la carga

Para crear puentes transparentes se usan 2 algoritmos:
* Algoritmo de aprendizaje hacia atrás para detener el tráfico que se envía a donde no sea necesario
* Algoritmo de árbol de expansión para romper los ciclos que se pueden formar cuando los switches se conectan entre si de manera no intencional

## 4.8.2. Puentes de aprendizaje
Si la tecnología de LAN es Ethernet, los puentes son mejor conocidos como switches Ethernet, al puente se pueden conectar tanto los hosts como los hubs.
* Todas las estaciones conectadas al mismo puerto en un puente pertenecen al mismo dominio de colisión, para resolver se usa el protocolo CSMA/CD para enviar tramas
* Para conectar redes LAN multiderivación con puentes, se agrega un puente como una nueva estación en cada LAN
* Para conectar redes LAN punto a punto mediante puentes, los hubs se conectan a un puente o se reemplazan con un puenta para incrementar el desempeño

Cada puente opera en modo promiscuo, es decir, acepta cada una de las tramas que transmiten las estaciones conectadas a cada uno de sus puertos. Así  analizan las direcciones de origen para saber que máquinas están disponibles en qué puertos

**Procedimiento de Enrutamiento: **

1. Si el puerto para la dirección de destino es el mismo que el puerto de origen, se desecha la trama.
1. Si el puerto para la dirección y el puerto de origen son diferentes, se reenvía la trama por el puerto
de destino.
1. Si se desconoce el puerto de destino, se recurre a la inundación y envía la trama por todos los
puertos excepto el de origen. 

## 4.8.3. Puentes con árbol de expansión
* Asegura que si se corta un enlace, la red no se dividirá en dos conjuntos de computadoras que no se pueden comunicar entre si, usando dos enlaces en paralelo entre un par de puentes
* Crea ciclos en la topología por lo que se usa la estructura de un árbol de expansión para evitar problemas de ciclos indefinidos

## 4.8.4. Repetidores, hubs, puentes, switches, enrutadores y puertas de enlace (gateways)
Capa Física:
* **Repetidores:** Dispositivos analógiccos que funcionan con señales de los cables.

* **Hubs:** Une varias líneas de entrada eléctricamente.

Capa de Enlace:
* **Puentes:** Conectan dos o mas redes LAN, cada puerto es aislado

* **Switches:** Término moderno para un puente, tiene objetivos variados dependiendo de su uso

Capa de Red:
* **Enrutador:** Utiliza los encabezados de las tramas para definir su camino de envío

Capa de Transporte:
* **Puertas de Enlace:** Conectan dos computadoras que utilizan diferentes protocolos de transporte orientados a conexión

Capa de Aplicación:
* **Puertas de Enlace de Aplicación:** Entienden el formato y contenido de los datos y pueden traducir los mensajes de un formato a otro

## 4.8.5. Redes LAN virtuales
Razones para dividir y clasificar las redes LAN:
* Seguridad
* Carga: unas redes se usan mas que otras
* Tráfico de difusión: Los puentes difunden el tráfico cuando no conocen la ubicación de destino

Como respuesta a la demanda de mayor flexibilidad los fabricantes de redes empezaron a trabajar en una forma de volver a cablear edificios completos mediante software, el concepto que surgió de denominó VLAN (LAN Virtual).

**Redes VLAN:** Se basan en switches especialmente diseñados para este propósito.El administrador decide cuántas VLAN habrá y que computadores habrán en cuál red VLAN. Para que funcionen se necesita establecer tablas de configuración en los puentes, indicando cuales VLAN se pueden acceder a través de que puertos 