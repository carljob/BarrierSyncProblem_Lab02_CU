# BarrierSyncProblem — Lab 02

**Escuela Colombiana de Ingeniería**
**Arquitecturas de Software (ARSW)**
**Taller: Sincronización — Patrón de sincronización por barrera**

---

## Descripción

Este laboratorio estudia el problema de condición de carrera (*race condition*) que surge cuando el hilo principal de un programa intenta leer resultados de hilos secundarios que aún no han terminado su ejecución. Como solución, se implementa el **patrón de sincronización por barrera**, que obliga al hilo principal a esperar hasta que todos los hilos secundarios hayan finalizado antes de continuar con el procesamiento de sus resultados.

---

## Estructura del proyecto

El proyecto contiene dos clases principales ubicadas en el paquete `edu.eci.arsw.samples`:

**HiloProc** representa un hilo de trabajo que simula una tarea de duración variable. Al inicializarse, cada instancia recibe un identificador numérico y genera aleatoriamente un período de espera entre 0 y 5000 milisegundos. Durante su ejecución, el hilo realiza 10 iteraciones imprimiendo su progreso en pantalla, y al finalizar registra el tiempo total que tardó en completar su tarea.

**Main** es el programa principal. Su responsabilidad es crear 20 instancias de `HiloProc`, lanzarlas todas, y una vez que hayan terminado, calcular e imprimir el promedio de sus tiempos de ejecución.

---

## El problema: condición de carrera

En la versión original del programa, el hilo principal lanza todos los hilos y de inmediato pasa a leer sus resultados, sin esperar a que terminen. Dado que los hilos apenas están comenzando su ejecución en ese momento, el tiempo registrado por cada uno es cero, lo que produce un promedio de cero, un resultado incorrecto.

Esto se evidencia al ejecutar el programa: el mensaje con el promedio aparece al inicio de la consola, antes de que los hilos hayan impreso siquiera su primer avance. El programa no falla ni lanza errores, simplemente produce un resultado inválido de forma silenciosa, lo cual hace que este tipo de bug sea especialmente difícil de detectar.

---

## La solución: patrón de barrera con join()

Para corregir el problema, se aplica el patrón de sincronización por barrera usando el método `join()` de la clase `Thread`. Este método hace que el hilo que lo invoca se bloquee y permanezca en espera hasta que el hilo objetivo haya terminado su ejecución.

Se agrega un ciclo entre el lanzamiento de los hilos y el cálculo del promedio, en el que el hilo principal llama a `join()` sobre cada uno de los 20 hilos. Esto crea una barrera efectiva: el hilo principal no puede avanzar hasta que el último hilo haya terminado. Solo entonces los valores de `getResultado()` son válidos y el promedio calculado refleja la realidad.

Con esta modificación, al ejecutar el programa el mensaje con el promedio aparece al final, después de que todos los hilos han impreso su progreso completo hasta el 100%, lo cual confirma que la sincronización funciona correctamente.

---

## Comparación de resultados

| Versión | Resultado del promedio | Correcto |
|---|---|---|
| Sin join() | 0 ms | No |
| Con join() | ~25000–35000 ms | Si |

---

## Conceptos clave

**Hilo (Thread):** unidad de ejecución concurrente dentro de un proceso. Varios hilos pueden correr simultáneamente y compartir la memoria del proceso.

**Condición de carrera (Race Condition):** error que ocurre cuando el resultado de un programa depende del orden no controlado en que los hilos acceden o modifican recursos compartidos.

**Patrón de barrera (Barrier Pattern):** mecanismo de sincronización que impide que uno o más hilos avancen hasta que un conjunto de operaciones concurrentes haya finalizado.

**Thread.join():** método que bloquea el hilo actual hasta que el hilo sobre el cual se invoca haya terminado su ejecución. Es la forma más directa de implementar una barrera en Java.

---

## Alternativas al patrón de barrera

Además de `join()`, Java ofrece otras herramientas para implementar barreras y sincronización:

`CountDownLatch` permite definir un contador que se decrementa cada vez que un hilo termina una operación. El hilo principal espera bloqueado hasta que el contador llega a cero.

`CyclicBarrier` es una barrera reutilizable en la que todos los hilos participantes se esperan mutuamente en un punto de encuentro antes de continuar.

`Phaser` es la versión más flexible de las anteriores, permitiendo sincronización en múltiples fases y con un número variable de participantes.

---

## Compilar y ejecutar

El proyecto se compila y ejecuta desde la carpeta raíz usando el compilador de Java. Es importante indicar el encoding ISO-8859-1 al compilar, ya que los archivos fuente contienen caracteres especiales del español codificados en ese formato.

---

## Autor

**Carl Job**
Arquitecturas de Software — ARSW
Escuela Colombiana de Ingeniería Julio Garavito