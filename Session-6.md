# 6. MULTIHILOS
#### 6.1.1.1. TIPOS DE RECURSOS
* Físicos (disp. de entrada o salida) y No físicos (datos)
* Compartidos o que no pueden ser compartidos

#### 6.1.1.2. GESTIÓN DE PROCESOS
Estados de un proceso:
* **Nuevo:** El proceso existe pero aún no hay recursos para ejecutarlo
* **Listo:** El proceso tiene lo necesario para ejecutarse, excepto el procesador, espera turno para ser ejecutado
* **En Ejecución:** Se ejecuta
* **En Espera:** Durante la ejecución, el proceso necesita algo más de lo que le fue asignado, se pone en espera para obtenerlo
* **Terminado:** El proceso terminó su ejecución

#### 6.1.1.3. GESTIÓN DE MEMORIA
* **ROM:** Memoria que contiene las instrucciones básicas que el computador puede realizar. No modificable
** **RAM:** Es la memoria de trabajo, se guarda la información que está en ejecución y datos con que se trabajan. Es modificable, se pierde cuando no hay fuente de energía
* **Secundaria:** Disco duro, usb.

## 6.2. MULTIHILOS
**Multihilo:** Parecido a multiproceso, pero divide el trabajo en un nivel más, permite que un programa haga varias cosas simultáneamente, cada tarea es un hijo

**Multiproceso:** Se diferencia en que cada proceso tiene su propio conjunto de variables, los hilos comparten sus variables

### 6.3.1. LA CLASE THREAD
Permite crear clases cuyo camino de ejecución se ejecute como un hilo independiente dentro de la máquina virtual de Java y el sistema operativo

#### 6.3.1.1 CONSTRUCTORES
* **Thread():** Construye hijo, al cuál se le debe sobreescribir el método run() para especificar operaciones a realizar
* **Thread(String nombre):** Permite especificar un nombre para identificar al hilo
* **Thread(Runnable objetivo):** Hace que el objeto que implementa la interfaz Runnable, se convierta en un objeto de la clase Thread para utilizar sus métodos
* **Thread(Runnable objetivo, String nombre):** Combina los dos anteriores

#### 6.3.1.2. MÉTODOS
* **void run():** Especifica las tareas del hilo
* **void start():** Inicia el hilo
* **static void sleep(long milisegundos):** Detiene la ejecución del hilo durante el tiempo especificado
* **boolean isAlive():** Responde si se llamó el método start() y no a terminado la ejecución del hilo
* **final void join():** Espera que un hilo muera. Quien espera es el hilo de ejecución de la clase desde donde se llama al método join() de otro hilo, luego sigue la ejecución
* **final synchronized void join(long milisegundos):** Espera por la muerte del hilo, o a que transcurra el tiempo que se dió para seguir la ejecución
* **void interrupt():** Envía requerimiento de interrupción para un hilo
* **static boolean interrupted():** Desinterrumpe el hilo
* **boolean isInterrupted():** Chequea si el hilo a sido interrumpido
* **boolean isInterrupted(boolean clearInterrupted):** Si esta interrumpido lo cambia
* **void setPriority(int nuevaPrioridad):** Da un valor de prioridad al hilo
* **static void yield():** Causa que el hilo que está en ejecución renuncio a seguir en ella
* **Final void wait():** Hace que el hilo actual espere hasta que otro llame al método notify() o notifyAll()

### 6.3.3. PROPIEDADES DE LOS HILOS
#### 6.3.3.1 ESTADOS DE LOS HILOS
* new: se ha creado
* runnable: se ha invocado start()
* blocked: se ha llamado sleep(), hay bloqueo E/S, ha cogido un objeto usado por otro hilo
* dead: se termino run(), excepción no capturada

#### INTERRUPCIÓN DE HILOS ?

#### 6.3.3.3. PRIORIDADES DE LOS HILOS
* Un hilo hereda la prioridad de su padre
* Un hilo de la más alta prioridad se ejecuta hasta que, renuncia a su invocación con yield(), termina su ejecución, se bloquea.

### 6.3.5. GRUPOOS DE HILOS: CLASE THREADGROUP
* Agrupar hilos según su función
* Trabajar simultáneamente con todos los hilos que pertenecen al grupo

#### 6.3.5.1. CONSTRUCTORES
* **ThreadGroup(String nombre):** Crea grupo de hilos identificado con el nombre especificado
* **ThreadGroup(ThreadGroup pare, String nombre):** Permite especificar el padre del grupo

#### 6.3.5.2. MÉTODOS
* **Thread(ThreadGroup grupo, String nombre):** permite especificar el grupo del hilo
* **Thread(ThreadGroup grupo, Runnable):** Igual que el anterior pero hilo mediante runnable
* **void interrupt():** Interrumpe todos los hilos del grupo
* **int activeCount():** Retorna la cantidad de hilos activos en el grupo
* **int enumerate (Threar[] list):** Devuelve referencias a todos los hilos activos en el grupo
* **ThreadGroup getParent():** Devuelve el padre del grupo

### 6.3.6. SINCRONIZACIÓN DE HILOS
Cuando se necesita que dos o más hilos compartan el acceso a un objeto, se debe aprender a sincronizar las operaciones que se hacen sobre el objeto durante el acceso. En java se utiliza la etiqueta synchronized tal como se muestra a continuación:
**public synchronized void setValorCuenta(int numCuenta, int valor){};**


