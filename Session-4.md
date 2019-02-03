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
