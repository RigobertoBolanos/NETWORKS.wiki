# SOCKETS
Puntos iniciales y finales de la comunicación cliente/servidor, posteriormente se debe establecer un canal de comunicaciones entre los puntos, el cual puede ser TCP o UDP

## 5.1. SOCKETS EN JAVA
Representación Java de una conexión de red TCP
Para comunicarse se necesita:
1. Crear socket hacia el equipo remoto
1. nombre o dirección IP del equipo, es necesario especificar un número de puerto (1 hasta 65535)
1. En el equipo remoto debe haber un servidor escuchando el puerto especificado
**Tipos de Sockets:**

* **Socket:** Usados por el cliente, clase Socket de java, permite la comunicación en la red independiente de la plataforma, esta diseñada para conectarse a un servidor
* **ServerSocket:** Usados por el servidor, clase ServerSocket, permite escuchar y aceptar las conexiones con los clientes

## 5.2. CLASE SOCKET (CONECTORES TCP/IP PARA CLIENTES)
**Socket conexion = new Socket(equipo, númeroPuerto);**
El socket esta abierto y preparado para la comunicación

### 5.2.1 CONSTRUCTORES
* **Socket(String equipo, int numeroPuerto) throws IOException:** crea un socket y lo conecta al puerto del computador especificado. El equipo se especifica mediante DNS o IP
* **Socket(InetAddress direccion, int numeroPuerto) throws IOException:** crea un socket y se conecta al numero de puerto y dirección.
* **Socket(String equipo, int numeroPuerto, InetAddress direcciónLocal, puertoLocal):** crea socket, lo une a la dirección y puertos locales y conecta al equipo y número de puerto remotos
* **Socket(InetAddress dirección, int puerto, InetAddresss direcciónLocal, int puertoLocalPort) throws IOException:** crea socket, lo une a dirección y puerto remotos}

### 5.2.2. MÉTODOS DE INSTANCIA
* **InputStream getInputStream() throws IOException:** devuelve un flujo de datos, que permite las comunicaciones basadas en flujos a través de TCP. Todos los datos escritos por el servidor en el extremo remoto podrán ser leídos por el cliente a través del flujo de entrada
* **OutputStream getOutputStream() throes IOException:** devuelve un OutputStream que permite comunicaciones basadas en TCP. Todos los datos escritos hacia este flujo deben ser leídos por el servidor en el extremo remoto de la conexión
* **void close() throes IOException:** cierra el socket, liberando recurso de red y sistema
* **InetAddress getInetAddresss(): devuelve la IP del equipo remoto al cual está conectado el socket
* **int getPort():** devuelve el número de puerto del equipo remoto al cual se encuentra conectado el socket
* **InetAddress getLocalAddress():** devuelve la dirección local a la que se encuentra unido el socket, la interfaz IP local 
* **int getLocalPort():** devuelve el número de puerto local al cual se encuentra unido el socket
* **String toString():** devuelve una cadena con la información asociada al socket(dirección y el puerto del equipo remoto y local

### 5.2.4. ESTABLECIMIENTO DE LA CONEXIÓN
//Crea el socket
Socket conexión = new Socket(equipo, númeroPuerto);

//Obtener el flujo de escritura que permita enviar datos al servidor
BufferedWriter escrito = new BufferedWriter (new OutputStreamWriter(conexión.getOutputStream()));

//Para obtener el flujo de lectura que permita recibir los datos enviados por el servidor
BufferedReader lector = new BufferedReader (new InputStreamReader(conexión.getInputStream()));

Al terminar la comunicación se debe ejecutar:
escrito.close();
lector.close();
conexión();

## 5.3. CLASE SERVERSOCKET (CONECTORES TCP/IP PARA SERVIDORES)
Para clases servidoras que escuchan tanto a programas clientes locales como remotos. Actúa abriendo puertos adicionales asociados a procesos hijos, para atender a cada uno de los clientes y así dejar libre el puerto por el cuál se escuchan las solicitudes

### 5.3.1. CONSTRUCTORES
* **ServerSocket(int puerto):** Crea conector de servidor en puerto especificado, con una longitud de cola igual a 50
* **ServerSocket(int puerto, int longitudCola):** Crea conector de servidor en puerto especificando longitud de cola
* **ServerSocket(int puerto, int longitudCola, InetAddress dirección):** crea conector de servidor en puerto con cola de longitud especificada y asociado a la interfaz de red de dirección especificada

### 5.3.2. MÉTODOS DE INSTANCIA
* **Socket accept() throws IOException:** Este método bloquea la ejecución del servidor, espera a que un cliente inicie la comunicación y después devuelve un Socket normal que es el que utiliza para la comunicación con el cliente
* ** void close() IOException:** Este método cierra el ServerSocket, liberando recursos 
* **InetAddress getInetAddresss():** devuelve la IP local a la cuál está conectado el ServerSocket
* **int getLocalPort():** devuelve el número de puerto local al cuál se encuentra unido el ServerSocket
* **String toString():** devuelve una cadena con la información asociada (dirección y puerto local)

### 5.3.3. ESTABLECIMIENTO DE LA CONEXIÓN
**ServerSocket conexiónServido = new ServerSocket(8000);**
Crea la asociación entre el programa y el puerto y en este caso fija el tamaño de la loca al valor por defecto de 50
Socket unSocket = conexiónServidor.accept();
Ya es posible escuchar las conexiones
