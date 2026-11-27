
# Tarea · Parking público · Semáforos, synchronized y monitores

PSP · Tema 6 · 2.º A DAM · Curso 2026/2027

## Estado de la tarea

| Nivel | Clase | Qué se ha hecho | Estado |
|---|---|---|---|
| 1 | `Nivel1SinControl` | Ejecutado varias veces para observar la condición de carrera. Código original sin modificar. | COMPLETADO |
| 2 | `Nivel2Synchronized` | TODO 2a-2c: `entrar()`, `salir()` y los tres getters protegidos con `synchronized`. | OK |
| 3 | `Nivel3Semaforos` | TODO 3a-3g: semáforo justo, coche impaciente, cajero binario, `finally` y caja protegida. | OK |
| 4 | `Nivel4Monitor` | TODO 4a-4c: `while`, `wait()`, `notifyAll()` y métodos sincronizados. | OK |

## Capturas

Las capturas muestran la salida final de IntelliJ con todas las comprobaciones en OK.

- Nivel 2: <img width="527" height="182" alt="image" src="https://github.com/user-attachments/assets/5e90ccd3-1a69-40db-ab17-0282ffb30a2e" />

- Nivel 3: <img width="580" height="201" alt="image" src="https://github.com/user-attachments/assets/3676b6dc-1bf5-4751-8603-46b6227241e1" />

- Nivel 4: <img width="469" height="146" alt="image" src="https://github.com/user-attachments/assets/8603465e-bce7-4559-9d54-17ee78416d6d" />


## Respuestas a «Para pensar»

### Nivel 1

**1. Quita `Util.dormir(5);` de `entrar()` y ejecuta diez veces. ¿Sigue fallando siempre? ¿Significa eso que el programa ya es correcto?**

No tiene por qué fallar siempre. Al quitar la pausa se reduce el tiempo en el que los hilos pueden interferir entre sí, por lo que el error puede aparecer menos veces. Sin embargo, el programa sigue teniendo una condición de carrera y no es correcto, aunque en diez ejecuciones no falle.

**2. Si cambias `libres--` por `libres = libres - 1`, ¿se arregla algo? ¿Por qué?**

No se arregla nada, porque las dos instrucciones realizan una lectura, una resta y una escritura de la variable. Si dos coches ejecutan estas operaciones al mismo tiempo, pueden leer el mismo valor y modificarlo incorrectamente. El problema no está en cómo se escribe la resta, sino en que no está protegida frente a otros hilos.

### Nivel 2

**3. `entrar()` devuelve las plazas que quedan en vez de que el coche las lea después con `getLibres()`. ¿Qué podría pasar si las leyera después?**

Podría ocurrir que otro coche entrase o saliese antes de que el primer coche consultase `getLibres()`. Por tanto, obtendría un número de plazas diferente al que quedaba justo después de su entrada. Al devolver el valor directamente desde `entrar()`, se obtiene el resultado de esa operación dentro de la sección sincronizada.

**4. Quita `synchronized` solo de `salir()`. ¿Qué comprobación puede fallar ahora?**

Puede fallar la comprobación de que la caja cuadra, porque dos coches podrían leer al mismo tiempo el dinero recaudado y sobrescribir sus modificaciones, haciendo que se pierda algún pago. También podrían producirse errores al modificar el número de plazas libres. Por eso es necesario sincronizar también `salir()`.

### Nivel 3

**5. Cambia `new Semaphore(PLAZAS, true)` por `new Semaphore(PLAZAS)`. ¿Siguen entrando en orden de llegada? ¿Qué problema podría aparecer con muchos coches?**

No se garantiza que los coches entren en orden de llegada, porque el semáforo deja de ser justo. Un coche que llegue después podría conseguir una plaza antes que otro que lleve más tiempo esperando. Con muchos coches podría aparecer inanición, haciendo que alguno espere demasiado tiempo para conseguir una plaza.

**6. Mueve `plazas.release()` fuera del `finally`, justo después de pagar. ¿En qué situación dejaría de funcionar?**

Dejaría de funcionar correctamente si se produjese una excepción o una interrupción después de conseguir la plaza y antes de ejecutar `release()`. En ese caso no se devolvería el permiso al semáforo y otros coches podrían quedarse esperando aunque hubiese una plaza libre. Por eso se utiliza `finally`, para garantizar la devolución del permiso.

**7. ¿Qué pasaría si el cajero fuera `new Semaphore(2)`? ¿Y `new Semaphore(0)`?**

Con `Semaphore(2)` podrían pagar dos coches al mismo tiempo, porque habría dos permisos disponibles. Con `Semaphore(0)` ningún coche podría conseguir permiso para utilizar el cajero, por lo que todos se quedarían esperando y no podrían terminar el pago.

### Nivel 4

**8. En el panel, ¿en qué estado está un coche que espera plaza? ¿Y uno que está aparcado? ¿Por qué no son el mismo?**

El coche que espera una plaza está en estado `WAITING`, porque utiliza `wait()` y queda esperando a que otro coche libere una plaza. El coche que está aparcado normalmente está en `TIMED_WAITING`, porque está ejecutando `Util.dormir()` durante un tiempo determinado. No son el mismo estado porque uno espera una notificación y el otro espera que termine un tiempo.

**9. Cambia `notifyAll()` por `notify()`. Aquí sigue funcionando. ¿En qué tipo de programa dejaría de funcionar?**

Podría dejar de funcionar en un programa donde existan diferentes condiciones de espera dentro del mismo monitor. `notify()` despierta solamente a un hilo y podría despertar a uno que no pueda continuar, dejando dormido al que sí podría hacerlo. `notifyAll()` despierta a todos los hilos que esperan para que cada uno compruebe si puede continuar.

**10. Cambia el `while` por `if` y ejecuta varias veces. ¿Qué comprobación falla? Explica con una secuencia concreta de coches por qué ocurre.**

Puede fallar la comprobación de que nunca haya más coches que plazas. Por ejemplo, si el parking está lleno y dos coches están esperando, cuando sale uno se ejecuta `notifyAll()` y ambos se despiertan. El primero consigue entrar y ocupa la plaza libre. Cuando el segundo consigue continuar, con `if` no vuelve a comprobar si quedan plazas y también entra, superando la capacidad del parking. Con `while` vuelve a comprobar la condición y espera otra vez si el parking sigue lleno.

## Uso de IA

Se ha utilizado ChatGPT como apoyo para comprender los conceptos de concurrencia, revisar los cambios de código y resolver dudas sobre los métodos `synchronized`, los semáforos y los monitores. No se ha utilizado NotebookLM.
