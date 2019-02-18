# SISTEMAS CLIENTE/SERVIDOR MULTIHILO
## 7.1 GENERAR UN HILO PARA CADA CLIENTE
**Ventajas:**

* Orden: El procesamiento del servidor se escribe en una clase diferente
* No hay espera: los cliente no tienen que esperar hasta que el servidor termine solicitudes anteriores
* Servidor escalable: Puede aceptar nuevas solicitudes, independientemente de la velocidad a la cuál las atienda

**Clases necesarias:**

* Clase Servidor: encargada de la recepción inicial de las solicitudes y puede comportarse o no como hilo
* Clase HiloServidor: contendrá todas las instrucciones para realizar las solicitudes del cliente cuyas instancias deben actual como hilos independientes

## 7.2. OPCIONES DE IMPLEMENTACIÓN
A) Creando una clase que herede de Thread
B) Creando una clase que implemente la interfaz Runnable