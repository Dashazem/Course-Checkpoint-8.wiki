`async` y `await` nos permiten escribir código asíncrono de una manera mucho más clara y legible. Gracias a estas palabras clave de JavaScript, podemos manejar tareas asíncronas de forma más sencilla, evitando el anidamiento excesivo de callbacks o la necesidad de usar promesas de manera explícita.

Con `async` y `await`, podemos hacer que una función asíncrona espere la resolución de una promesa, lo que simplifica enormemente la estructura del código y facilita su comprensión. Además, podemos gestionar los errores de manera más efectiva utilizando bloques try-catch.

`async` y `await` nos ayudan a escribir código asíncrono de una manera más clara, concisa y fácil de seguir, lo que mejora la legibilidad y mantenibilidad de nuestro código.

# Funciones async

Comencemos con la palabra clave `async`. Puede ser ubicada delante de una función como aquí:

![async sintaxis](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img1.jpg)

La palabra “async” ante una función significa solamente una cosa: que la función siempre devolverá una promesa. Otros valores serán envueltos y resueltos en una promesa automáticamente.

Por ejemplo, esta función devuelve una promesa resuelta con el resultado de `1`; Probémosla:

![async sintaxis](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img2.jpg)

Podríamos explícitamente devolver una promesa, lo cual sería lo mismo:

![async sintaxis](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img3.jpg)

Entonces, `async` se asegura de que la función devuelva una promesa, o envuelve las no promesas y las transforma en una. Bastante simple, ¿correcto? Pero no solo eso. Hay otra palabra, `await`, que solo trabaja dentro de funciones `async` y es muy interesante.

# Await
## La sintaxis:

![await sintaxis](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img4.jpg)

`await` hace que JavaScript espere hasta que la promesa responda y devuelve su resultado.

Aquí hay un ejemplo con una promesa que resuelve en 1 segundo:

![await ejemplo](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img5.jpg)

La ejecución de la función es pausada en la línea `(*)` y se reanuda cuando la promesa responde, con `result` volviéndose su resultado. Entonces el código arriba muestra “¡Hecho!” en un segundo.

Enfaticemos: `await` literalmente suspende la ejecución de la función hasta que se establezca la promesa, y luego la reanuda con el resultado de la promesa. Eso no cuesta ningún recurso de CPU, porque el motor de JavaScript puede hacer otros trabajos mientras tanto: ejecutar otros scripts, manejar eventos, etc.

Es simplemente una sintaxis más elegante para tener el resultado de una promesa que `promise.then`, es más fácil de leer y de escribir.

**No se puede usar `await` en funciones comunes**

Si tratamos de usar `await` en una función no async, tendremos un error de sintaxis:

![no usar await en funciones comunes](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img6.jpg)

Es posible que obtengamos este error si olvidamos poner `async` antes de una función. Como se dijo, “await” solo funciona dentro de una función `async`.


Tomemos el ejemplo `showAvatar()` y rescribámoslo usando async/await:

1. Necesitaremos reemplazar los llamados `.then` con `await`.
1. También debemos hacer que la función sea `async` para que aquellos funcionen.

![ejemplo showAvatar()](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img7.jpg)

Bien limpio y fácil de leer, ¿no es cierto? Mucho mejor que antes.

**Los navegadores modernos permiten `await` en el nivel superior de los módulos**

En los navegadores modernos, `await` de nivel superior funciona, siempre que estamos dentro de un módulo. 
Si no estamos usando módulos, o necesitamos soportar navegadores antiguos, tenemos una receta universal: envolverlos en una función `async` anónima.
Así:

![envolverlos en una función async anónima](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img8.jpg)

**`await` acepta “thenables”**

Tal como `promise.then`, `await` nos permite el uso de objetos “thenable” (aquellos con el método `then`). La idea es que un objeto de terceras partes pueda no ser una promesa, sino compatible con una: si soporta `.then`, es suficiente para el uso con `await`.

Aquí hay una demostración de la clase `Thenable`; el `await` debajo acepta sus instancias:

![demostración de la clase Thenable](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img9.jpg)

Si `await` obtiene un objeto no-promesa con `.then`, llama tal método proveyéndole con las funciones incorporadas `resolve` y `reject` como argumentos (exactamente como lo hace con ejecutores `Promise` regulares). Entonce `await` espera hasta que une de ellos es llamado (en el ejemplo previo esto pasa en la línea `(*)`) y entonces procede con el resultado.

**Métodos de clase `Async`**

Para declarar un método de clase `async`, simplemente se le antepone `async`:

![declarar un método de clase async](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img10.jpg)

El significado es el mismo: Asegura que el valor devuelto es una promesa y habilita await.

## Manejo de Error

Si una promesa se resuelve normalmente, entonces `await promise` devuelve el resultado. Pero en caso de rechazo, dispara un error, tal como si hubiera una instrucción `throw` en aquella línea.

![manejo de error](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img11.jpg)

En situaciones reales, la promesa tomará algún tiempo antes del rechazo. En tal caso habrá un retardo antes de que `await` dispare un error.

Podemos atrapar tal error usando `try..catch`, de la misma manera que con un `throw` normal:

![atrapar el error](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img12.jpg)

En el caso de un error, el control salta al bloque `catch`. Podemos también envolver múltiples líneas:

![envolver múltiples líneas](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img13.jpg)

Si no tenemos `try..catch`, entonces la promesa generada por el llamado de la función async `f()` se vuelve rechazada. Podemos añadir `.catch` para manejarlo:

![añadir .catch para manejar](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img14.jpg)

Si olvidamos añadir `.catch` allí, obtendremos un error de promesa no manejado (visible en consola). Podemos atrapar tales errores usando un manejador de evento global `unhandledrejection`.

**`async/awai`t y `promise.then/catch`**

Cuando usamos `async/await`, raramente necesitamos `.then`, porque `await` maneja la espera por nosotros. Y podemos usar un `try..catch` normal en lugar de `.catch`. Esto usualmente (no siempre) es más conveniente.

Pero en el nivel superior del código, cuando estamos fuera de cualquier función `async`, no estamos sintácticamente habilitados para usar `await`, entonces es práctica común agregar `.then/catch` para manejar el resultado final o errores que caigan a través, como en la línea `(*)` del ejemplo arriba.

**`async/await` funciona bien con `Promise.all`**

Cuando necesitamos esperar por múltiples promesas, podemos envolverlas en un `Promise.all` y luego `await`:

![múltiples promesas](https://github.com/Dashazem/Images-for-wiki/blob/main/async-img15.jpg)

En caso de error, se propaga como es usual, desde la promesa que falla a `Promise.all`, y entonces se vuelve una excepción que podemos atrapar usando `try..catch` alrededor del llamado.

# Resumen

El comando `async` antes de una función tiene dos efectos:

1. Hace que siempre devuelva una promesa.
1. Permite que sea usado `await` dentro de ella.

El comando `await` antes de una promesa hace que JavaScript espere hasta que la promesa responda. Entonces:

1. Si es un error, la excepción es generada — lo mismo que si `throw error` fuera llamado en ese mismo lugar.
1. De otro modo, devuelve el resultado.

Juntos proveen un excelente marco para escribir código asincrónico que es fácil de leer y escribir.

Con `async/await` raramente necesitamos escribir `promise.then/catch`, pero aún no deberíamos olvidar que están basados en promesas porque a veces (ej. como en el nivel superior de código) tenemos que usar esos métodos. También `Promise.all` es adecuado cuando esperamos por varias tareas simultáneas.