##  3.2. DNS: DOMAIN NAME SYSTEM
* Nace como mecanismo que facilita recordar la identificación de IP's
* Inventado en 1984
* Permite usar nombres jerárquicos sencillos
* Es una base de datos distribuida que permite identificar los equipos en Internet
### 3.2.2. CÓMO TRABAJA EL DNS?
Trabaja usando 3 componentes principales:
1. Resolutores (resolvers)
1. Servidores de nombres (name servers)
1. Espacio de nombre de dominios (domain name space)

Proceso:
1. Resolver envía peticiones a name servers
1. El name server devuelve la info solicitada, dirige la solicitud a otro name server o devuelve un mensaje de error

### 3.2.3. DOMAIN NAME SPACE
* Las bases de datos DNS son estructuras tipo árbol, llamada **Espacio de nombres de dominio**. Cada nodo tiene un nombre asignado y puede contener subdominios

### 3.2.4. NOMBRES DE LOS DOMINIOS
* Cada subdominio debe tener un nombre único dentro de su dominio padre para garantizar su unicidad
* Los nombres de los dominios DNS estan formados por su ruta de ubicación en el árbol DNS
### 3.2.5.1. JERARQUÍA DNS
#### 3.2.5.1. DOMINIO RAÍZ (ROOT)
* Nodo de origen de toda la jerarquía DNS
#### 3.2.5.1. DOMINIOS DE ALTO NIVEL
* Agrupan a las organizaciones, dependiendo del servicio que ofrecen

## 3.3. MANEJO DE DIRECCIONES IP Y NOMBRES DNS CON JAVA: CLASE INETADDRES
*La clase **InetAddress** encapsula tanto las direcciones IP numércias como el DNS de dichas direcciones
* Proporciona acceso neutro a las IP, es decir quien utiliza los objetos de esta clase no necesita conocer la estructura y funcionamiento de las mismas
* Trabaja en el nivel de red

### 3.3.1. FACTORY METHODS (CONSTRUCTORES)
* Métodos estáticos que devuelven una instancia de esa misma clase
* **static InetAddress getLocalHost():** Devuelve objeto InetAddress correspondiente a la máquina local
* **static InetAddress getByName(String host):** Devuelve objeto InetAddress para el host especificado en el parámetro
* **static InetAddress[] getAllByName(String host):** Devuelve arreglo de objetos InetAddress de cada unoa de las direcciones IP conocidas por el nombre de host especificado

### 3.3.2. INTROSPECCIÓN: MÉTODOS DE INSTANCIA
* **byte[] getAddress():** Devuelve arreglo de bytes de la dirección IP representada por el objeto InetAddress
* **String getHostName():** Devuelve el nombre del host representado por el objeto
* **String getHostAddress():** Devuelve la IP del host
* **boolean isMulticastAddress():** Permite conocer si el objeto InetAddress representa una IP multicast (Clase D)
* **String toString():** Devuelve cadena que contiene el nombre del nodo y la IP
* **boolean equals(Object other):** Devuelve true si el objeto InetAddress tiene la misma IP del nodo de parámetro

### 3.3.3. EXCEPCIONES
* UnknownHostException: No pudo identificarse el host
* SecurityException: El SecurityManager no permite una operación

### 3.3.4.