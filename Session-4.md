# 4. CLIENTE/SERVIDOR
Esquema para intercambio de datos en una red

## 4.1. ¿QUÉ ES CLIENTE/SERVIDOR?
* Es una ARQUITECTURA
* Un cliente y servidor se conectan a través de una red, el cliente solicita un servicio al servidor

### 4.1.1 PROCESO CLIENTE
Se encarga de enviar un mensaje al servidor solicitándole que realice una tarea
Sus responsabilidades incluyen 
1. Manejo de interfaz de usuario
1. Validación de los datos
1. Despacho de solicitudes a servidores
1. Interfaz entre usuario y la aplicación
1. Manejo de recursos locales en la estación de usuario

### 4.1.2. PROCESO SERVIDOR
Es cualquier nodo que tenga uno o más recursos que puedan ser compartidos o realice un proceso específico con los datos enviados por el cliente
Sus responsabilidades son:
1. Recepción, ejecución y despacho de solicitudes
1. Manejo de la lógica del negocio común
1. Back-end para tareas que resultan comunes para aplicaciones similares

## 4.2. TIPO DE ARQUITECTURAS CLIENTE/SERVIDOR
### 4.2.1. ARQUITECTURA DE DOS NIVELES
El proceso cliente se comunica **directamente** con el porceso servidor y consta de dos computadores un cliente y un servidor

Componentes básicos de una Aplicación:
* Presentación
* Procesamiento de datos
* Datos
Se dividen en:
* Código Cliente de la Aplicación
* Servidor de Bases de Datos

### 4.2.2. ARQUITECTURA DE 3 NIVELES
Adiciona un agente entre cliente y servidor y se divide en 3 capas separadas en entidades distintas:
* Capa Presentación
* Capa Funcionalidad
* Capa Lógica de Datos

**Agente:** 
* Actúa como Monitor de Transacciones limitando el número de solicitudes simultáneas a un servidor
* Traslada solicitudes de servidores
* Recolecta y retorna resultados al cliente

### 4.2.3. ARQUITECTURA DE N-NIVELES
Los servicios requeridos por el cliente se encuentran dispersos en varios servidores los cuales pueden ser contactados directamente por el cliente o a través de servidores intermedios

## 4.3. VENTAJAS Y DESVENTAJAS DE CLIENTE SERVIDOR
Ventajas:
* Sistema abierto
* Heterogeneidad
* Interoperabilidad
* Escalabilidad
* Adaptabilidad
Desventajas:
* Genera costos inesperados

## 4.4. MECANISMOS  INVOLUCRADOS EN LA INTERACCIÓN CLIENTE/SERVIDOR
1. Debe conocerse la IP de cliente y de servidor para saber el origen y destino del mensaje
1. Para identificar a que proceso en el servidor va dirigido el mensaje se usa el **puerto** que identifica al proceso específico
1. Se debe definir si se requiere un mecanismo TCP o uno UDP
1. Si se requiere TCP se debe proveer un canal de comunicaciones que permita el flujo de datos entre cliente y servidor
1. Si se requiere se debe dar la capacidad al servidor de manejar multihilos.

### 4.4.1. ¿QUÉ ES UN PUERTO?
Es un número entre 0 y 65536 que permite identificar a un proceso en un computador. Esto hace posible que el mensaje sea entregado al proceso correcto
Esquemas de asignación de puertos:
**Asignación universal:**  Se maneja un rango de números fijos asociados a los procesos más utilizados. Ej: TCP reserva los primeros 1024 puertos para sus protocolos específicos (well known ports)

**Asignación dinámica:** El emisor solicita al receptor que le asigne un puerto  por medio del cual se pueda establecer la comunicación y se usa una autoridad central que se encarga de asignar puertos a los procesos, verificando previamente que dichos puertos no estén siento usados por otros procesos

### 4.4.2. ¿QUÉ ES UN SOCKET?
Es un conector de red, extremo de un enlace de comunicación de dos-vías entre dos programas que se ejecutan en la red, se asocian con un número de puerto para que el protocolo de transporte puedan identificar la aplicación a la que se envían los datos
Para crear un socket se debe especificar:
* IP del equipo
* Puerto de la aplicación utilizada
* Tipo de servicio (TCP o UDP)
Normalmente se usan sockets a ambos lados de la comunicación:
* Servidor: Tiene un socket enlazado a un número de puerto
* Cliente: Conoce el nombre de host de la máquina donde esta ejecutándose el servidor y el número de puerto al que está conectado

