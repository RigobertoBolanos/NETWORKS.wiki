# 4. LA SUBCAPA DE CONTROL DE ACCESO AL MEDIO
Los enlaces de red pueden ser de dos tipos:
* Conexiones punto a punto (unicasting)
* Conexiones por medio de canales de difusión (broadcasting, multicasting)

Los protocolos usados para determinar quién sigue en un canal de difusión o multiacceso pertenecen a una subcapa de la capa de enlace de datos llamada subcapa **MAC (Control de Acceso al Medio : Medium Access Control)**, tiene gran importancia en las LAN, en especial inalámbricas puesto que el canal es de difusión por naturaleza

La subacapa MAC es la parte inferior de la capa de enlace

## 4.3. ETHERNET
Es un estándar de redes LAN, define características de cableado y señalización a nivel físico y formatos de tramas de datos de nivel de enlace de datos del modelo OSI
Diseños para redes personales, locales y de áreas metropolitanas están estandarizadas bajo IEEE 802
**Tipos de Ethernet:**

* Clásica: resuelve el problema del acceso múltiple
* Conmutada: Dispositivos llamados switches se usan conectar distintas computadoras 

### 4.3.1. Capa Física de Ethernet Clásica
* Computadores se concetan a cable coaxial en forma de bus
* Codificación Manchester se usaba para el envío de información

### 4.3.2. El protocolo de subcapa MAC de la Ethernet clásica
**FORMATO PARA ENVIAR TRAMAS** 

A)Ethernet (DIX): Preámbulo(8), Dirección destino(6), Dirección origen(6), Tipo (2), Datos(0-1500), Relleno (0-46), Suma de verificación (4)

B)IEEE 802.3: Preámbulo(8), Dirección destino(6), Dirección origen(6), Longitud (2), Datos(0-1500), Relleno (0-46), Suma de verificación (4)

Preámbulo: Indica al receptor si es una trama Ethernet o IEE 802.3, el primer bit despues del ultimo bit de preambulo indica si es multicasting(0) o broadcasting(1)

Tipo: Indica a qué proceso darle la trama: Ej: si es IPv4

Suma de verificación: Determina si los bits de la trama se recibieron correctamente

Datos: los datos son rellenados para completar el tamaño de la trama

### 4.3.4. Ethernet Conmutada
Nuevo patrón de cableado, en donde cada estación cuenta con un cable dedicado a que llegue a un hub (concentrador) central). Un hub simplemente conecta de manera eléctrica todos los cables que llegan a él, como si estuvieran soldados en conjuntos 

Los hub se saturaban y nació la Ethernet Conmutada, que se basa en un conmutador (switch), el  cual conecta a todos los puertos, cada cable conecta a una computadora, los switches sólo envían tramas a los puertos para los cuales están destinadas. Cada puerto es su propio dominio de colisión independiente

# CAPA DE ENLACE (CLASE)
**Transición de medio lógica a medio eléctrico**
Servicios:
* Proporciona a la capa de red una interfaz de servicio bien definida
* Manejar los errores de transmisión
* Regular el flujo de datos

**Actividdes para ofrecer el servicio:**
1. **Entramado: Proceso de creación de tramas**

* **Conteo de bytes:** Se hace una suma de verificación para validar si se recibió el mensaje sin errores de transmisión, en caso de presentarse errores se reenvía la trama. El bit de inicio da la longitud del paquete de bytes, sucesiivamente
* **Bytes bandera con relleno de bytes:** Hay un byte bandera como delimitador inicial y final. Dos bytes consecutivos señalan el final de la trama y el inicio de la siguiente. Si se pierde la sincronización entonces se busca el flag. Problema: puede que el byte bandera aparezca en los datos

2. **Control de Errores**

El proceso de regular la entrega confiable de datos a través de la retroalimentación del emisor
Se usan temporizadores para el tiempo de espera de los mensajes de confirmación

3. **Control de Flujo**
Supervisa que no haya colisiones en el uso de datos
* Control de flujo basado en retroalimentación
* Control de flujo basado en tasa

#QUÉ DISPOSITIVO PERTENECE A QUE CAPA
Física: hub, repetidor
Enlace: Puente, switch
Red: Enrutador
Transporte: Puerta de enlace de transporte
Aplicación: Puerta de enlace de aplicación