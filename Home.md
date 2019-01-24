2.FUNDAMENTOS DE REDES
2.2.RED: Sistema de comunicación que permite el intercambio de información entre un conjunto de dispositivos autónomos geográficamente dispersos, sobre una base de tiempos total o parcial

DISPOSITIVO AUTÓNOMO: Lleva a cabo algún tipo de procesamiento propio y se comunica con otros para servicios adicionales

2.2.1.ELEMENTOS DE UNA RED DE COMUNICACIONES.
Físicos:
* nodos
* enlaces
Lógicos:
* Control y Administración de la Red
* Software Básico de Comunicaciones

Servidores: Equipos que proporcionan recursos compartidos a los usuarios de la red
Clientes: Equipos que tienen acceso a los recursos compartidos de la red, ofrecidos por un servidor
Medios: La forma de conexión de los equipos
Datos Compartidos: Archivos que los servidores proporciona a través de la red
Recursos: Archivos y elementos que utilizan los usuarios de la red que proporcionan los servidores

2.3.CLASIFICACIÓN DE LAS REDES.
POR SU DISTANCIA GEOGRÁFICA:
* local Area Network: LAN
* Metropolitan Area Network: MAN
* Wide Area Network: WAN

2.3.1.LOCAL AREA NETWORKS (LAN)
* Suelen ser propiedad de la organización a la que pertenecen los usuarios
* Usan lineas de muy alta velocidad y son de relativa "buena calidad"
* 200 metros

2.3.2.METROPOLITAN AREA NETWORK (MAN)
* Abarcan áreas de campus o ciudad
* Estan entre LAN Y WAN
* 5 Y 50 km de diámetro
* Administrada por un consorcio de usuarios cuyo objetivo es compartir recursos regionales y establecer negociaciones conjuntas con proveedores de servicios de red

2.4.ESTRUCTURA DE UNA RED
TOPOLOGÍA: Forma de configurar la red, sus nodos y enlaces
Estructura formada por:
* Máquinas Hosts (Nodos): Máquinas que se interconectan
* Subred de Comunicaciones (Aristas): Interconecta los hosts, su misión es la de TRANSPORTAR MENSAJES entre ellos

2.4.1.TOPOLOGÍA EN BUS: Línea o segmento principal conecta a todos los equipos en serie
* Usando frecuentemente en LAN's
* La falla en un nodo NO afecta el funcionamento de la red

2.4.2.TOPOLOGÍA EN ESTRELLA: Los equipos se conectan por segmentos de cable a un componente central llamado concentrador
* Las señales siempre pasan por el concentrador para luego ir al equipo destino
* El concentrador hace las veces de CONMUTADOR ya que esta involucrado en todas las transmisiones
* La red solo se bloquea si falla el concentrador

2.4.3.TOPOLOGÍA EN ANILLO: Los equipos se conectan en círculo
* Los mensajes se mueven en una misma dirección y pasan por todos los equipos
* Cada equipo actúa como un repetidor para realzar la señal y enviarla al siguiente equipo
* Si uno falla la red se interrumpe

2.5.FUNCIONAMIENTO DE UNA RED
Para poder comunicar dos o mas equipos se necesitan:
* Nodos
* Enlaces
El intercambio de información debe cumplir 3 características:
* Seguridad
* Confiabilidad
* Oportunidad

2.6.REDES PUNTO A PUNTO VS. REDES BASADAS EN SERVIDOR

2.6.1.REDES PUNTO A PUNTO: No hay equipos que funcionen como servidores especializados, todos los equipos son semejantes
* Cada usuario es administrador de su propio equipo
* Generalmente son de tamaño pequeño (menos de 10)
* La seguridad no es un problema

2.6.2.REDES BASADAS EN SERVIDOR: Un servidor dedicado es un equipo que presta los servicios a los demás equipos de la red
* Puede soportar miles de usuarios

2.7.INTERREDES (INTERNETWORKING)
Los interrequerimientos de interconectividad en las organizaciones han evolucionado pasando por diferentes etapas:
1. EQUIPOS AISLADOS resolviendo problemas de personas
2. EQUIPOS EN RED resolviendo problemas de áreas funcionales
3. RED INSTITUCIONAL resolviendo problemas de la organización
4. RED DE REDES resolviendo problemas de las organizaciones
Internetworking consiste en en la conexión entre redes diferentes
* Separa aspectos de COMUNICACIÓN y TECNOLOGÍA DE RED
* Oculta los detalles de bajo nivel al usuario

2.8.MODELOS DE REFERENCIA, PROTOCOLOS Y REDES BASADAS EN NIVELES

2.8.1.REDES BASADAS EN NIVELES

2.8.2.MODELO DE REFERENCIA: Aquel que permite definir el alcance y arquitectura de un sistema, visión, esquema que define el alcance, la estructura y los mecanismos de un sistema

2.8.3. PROTOCOLOS DE COMUNICACIONES: Reglas procedimientos que rigen la comunicación entre dispositivos

2.8.3.1.COMO FUNCIONAN LOS PROTOCOLES:Para llevar a cabo la tarea de comunicación a través de la red es preciso dividir el trabajo

* En el equipo del emisor las tareas se realizan de arriba a abajo:
1. Divide los paquetes en secciones más pequeñas (paquetes)
2. Agrega información para que el equipo de destino sepa que le corresponde el mensaje
3. Prepara los datos para su transmisión real a través de la tarjeta adaptadora de red y hacia el cable de red

* En el equipo del receptor de abajo a arriba
3. Saca del cable los paquetes de datos
2. Trae los paquetes al equipo por la tarjeta adaptadora de red
1. Elimina de los paquetes la información agregada por el equipo emisor
0. Copia los datos a un buffer para reagruparlos y pasa los datos a un formato utilizable

2.8.3.2. PILAS DE PROTOCOLOS: Combinación de protocolos, cada nivel indica uno distinto con reglas propias
Niveles inferiores: Especifican como pueden los fabricantes hacer que sus equipos se conecten con los de otro fabricante
Niveles Superiores: Especifican las reglas para dirigir las sesiones de comunicaciones e interpretación de aplicaciones.
* Entre más arriba se este más sofisticado todo

NIVELES:
Aplicación
Presentación
Sesión
Transporte
Red
Enlace
Físico
