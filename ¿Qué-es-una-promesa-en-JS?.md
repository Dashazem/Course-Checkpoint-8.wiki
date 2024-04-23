El objeto `Promise` representa la eventual finalización (o falla) de una operación asincrónica y su valor resultante.

# Descripción
Una Promesa (`Promise`) es un proxy de un valor que no necesariamente se conoce cuando se crea la promesa. Le permite asociar controladores con el valor eventual de éxito o el motivo de falla de una acción asíncrona. Esto permite que los métodos asíncronos devuelvan valores como los métodos síncronos: en lugar de devolver inmediatamente el valor final, el método asíncrono devuelve la promesa de proporcionar el valor en algún momento en el futuro.

Un `Promise` está en uno de estos estados:

* **pending (pendiente)**: estado inicial, ni cumplido ni rechazado.
* **fulfilled (cumplida)**: lo que significa que la operación se completó con éxito.
* **rejected (rechazada)**: lo que significa que la operación falló.

Una promesa pendiente puede cumplirse con un valor o rechazarse con un motivo (error). Cuando ocurre cualquiera de estas opciones, se llama a los controladores asociados en cola por el método `then` de una promesa. Si la promesa ya se ha cumplido o rechazado cuando se adjunta un manejador correspondiente, se llamará al manejador, por lo que no existe una condición de carrera entre la finalización de una operación asíncrona y la conexión de sus manejadores.

Como los métodos `Promise.prototype.then()` y `Promise.prototype.catch()` devuelven promesas, se pueden encadenar.

![como funciona promise](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img1.jpg)

**Nota:** Varios otros lenguajes tienen mecanismos para la evaluación diferida y el aplazamiento de un cálculo, a los que también llaman "promesas", p.ej. Scheme. Las promesas en JavaScript representan procesos que ya están sucediendo, que se pueden encadenar con funciones de devolución de llamada. Si está buscando evaluar lentamente una expresión, considere usar una función sin argumentos, p.ej. `f = () => expression` para crear la expresión evaluada de forma diferida, y `f()` para evaluar la expresión inmediatamente.

**Nota**: Se dice que una promesa está _establecida_ si se cumple o se rechaza, pero no está pendiente. También escuchará el término _resuelto_ usado con promesas; esto significa que la promesa se establece o "bloquea" para que coincida con el estado de otra promesa.

## Promesas encadenadas

Los métodos `Promise.prototype.then()`, `Promise.prototype.catch()` y `Promise.prototype.finally()` se utilizan para asociar una acción posterior con una promesa que se establece.

El método `.then()` toma hasta dos argumentos; el primer argumento es una función de devolución de llamada (callback) para el caso resuelto de la promesa, y el segundo argumento es una función de devolución de llamada para el caso rechazado. Cada `.then()` devuelve un objeto de promesa recién generado, que opcionalmente se puede usar para encadenar; por ejemplo:

![El método .then()](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img2.jpg)

El procesamiento continúa hasta el siguiente eslabón de la cadena incluso cuando `.then()` carece de una función de devolución de llamada que devuelve un objeto `Promise`. Por lo tanto, una cadena puede omitir con seguridad cada función de devolución de llamada de rechazo hasta el `.catch()` final.

Manejar una promesa rechazada en cada `.then()` tiene consecuencias más adelante en la cadena de promesas. A veces no hay otra opción, porque un error debe manejarse de inmediato. En tales casos, debemos generar un error de algún tipo para mantener el estado de error en la cadena. Por otro lado, en ausencia de una necesidad inmediata, es más sencillo omitir el manejo de errores hasta una sentencia `.catch()` final. Un `.catch()` es realmente solo un `.then()` sin una ranura de argumento para una función de devolución de llamada para el caso en que se resuelva la promesa.

![El método .catch()](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img3.jpg)

Usando **Expresiones de funciones de flecha** para las funciones de devolución de llamada, una implementación de una cadena de promesa podría verse así:

![Expresiones de funciones de flecha](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img4.jpg)

La condición de terminación de una promesa determina el estado "establecido" de la próxima promesa en la cadena. Un estado "resuelto" indica una finalización exitosa de la promesa, mientras que un estado "rechazado" indica una falta de éxito. El valor de retorno de cada promesa resuelta en la cadena se pasa al siguiente `.then()`, mientras que el motivo del rechazo se pasa a la siguiente función de manejo de rechazo en la cadena.

Las promesas de una cadena se anidan como muñecas rusas, pero se lanzan como la parte superior de una pila. La primera promesa de la cadena está anidada más profundamente y es la primera en aparecer.

![Las promesas de una cadena](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img5.jpg)

Cuando `nextValue` es una promesa, el efecto es un reemplazo dinámico. `return` hace que se lance una promesa, pero la promesa `nextValue` se coloca en su lugar. Para el anidamiento que se muestra arriba, suponga que `.then()` asociado con "promise B" devuelve un `nextValue` de "promise X". El anidamiento resultante se vería así:

![anidamiento resultante](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img6.jpg)

Una promesa puede participar en más de un anidamiento. Para el siguiente código, la transición de `promiseA` a un estado "establecido" hará que se invoquen ambas instancias de `.then()`.

![promesa participa en más de un anidamiento](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img7.jpg)

Se puede asignar una acción a una promesa ya "establecida". En ese caso, la acción (si corresponde) se realizará en la primera oportunidad asíncrona. Tenga en cuenta que se garantiza que las promesas serán asincrónicas. Por lo tanto, una acción para una promesa ya "establecida" ocurrirá solo después de que la pila se haya borrado y haya pasado un ciclo de reloj. El efecto es muy parecido al de `setTimeout(action,10)`.

![acción a una promesa ya "establecida"](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img8.jpg)

## Seguimiento de objetos de configuración titular
Un objeto de configuración es un entorno que proporciona información adicional cuando se ejecuta código JavaScript. Esto incluye el mapa del campo y del módulo, así como información específica de HTML, como el origen. El objeto de configuración titular se rastrea para garantizar que el navegador sepa cuál usar para un código de usuario determinado.

Para representar mejor esto, podemos echar un vistazo más de cerca a cómo el campo podría ser un problema. Se puede pensar aproximadamente en un **campo** como el objeto global. Lo que es único acerca de los campos es que contienen toda la información necesaria para ejecutar código JavaScript. Esto incluye objetos como **Array** y **Error**. Cada objeto de configuración tiene su propia "copia" de estos y no se comparten. Eso puede causar algún comportamiento inesperado en relación con las promesas. Para evitar esto, hacemos un seguimiento de algo llamado **objeto de configuración titular**. Esto representa información específica del contexto del código de usuario responsable de una determinada llamada de función.

Para ilustrar esto un poco más, podemos echar un vistazo a cómo un `<iframe>` incrustado en un documento se comunica con su host. Dado que todas las API web conocen el objeto de configuración correspondiente, lo siguiente funcionará en todos los navegadores:

![<iframe> se comunica con su host](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img9.jpg)

El mismo concepto se aplica a las promesas. Si modificamos un poco el ejemplo anterior, obtenemos esto:

![modificado el ejemplo anterior](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img10.jpg)

Si cambiamos esto para que el `<iframe>` en el documento escuche los mensajes de publicación, podemos observar el efecto del objeto de configuración actual:

![efecto del objeto de configuración1](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img11.jpg)

![efecto del objeto de configuración2](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img12.jpg)

En el ejemplo anterior, el texto interno del `<iframe>` se actualizará solo si se realiza un seguimiento del objeto de configuración correspondiente. Esto se debe a que sin rastrear al titular, podemos terminar usando el entorno incorrecto para enviar el mensaje.

**Nota**: Actualmente, el seguimiento del campo titular está completamente implementado en Firefox y tiene implementaciones parciales en Chrome y Safari.

# Constructor
**`Promise() (en-US)`**

Crea un nuevo objeto `Promise`. El constructor se usa principalmente para envolver funciones que aún no admiten promesas.

## Métodos estáticos
**`Promise.all(iterable)`**

Espere a que se resuelvan todas las promesas, o que se rechace alguna.

Si la promesa devuelta se resuelve, se resuelve con una matriz agregada de los valores de las promesas resueltas, en el mismo orden definido en la iteración de varias promesas.

Si se echaza, se rechaza con el motivo de la primera promesa en el iterable que fue rechazada.

**`Promise.allSettled(iterable)`**

Espera hasta que todas las promesas se hayan establecido (cada una puede resolverse o rechazarse).

Devuelve una promesa que se resuelve después de que todas las promesas dadas se cumplan o se rechacen, con una matriz de objetos que describen el resultado de cada promesa.

**`Promise.any(iterable)`**

Toma un iterable de objetos `Promise` y, tan pronto como se cumple una de las promesas en el iterable, devuelve una única promesa que se resuelve con el valor de esa promesa.

**`Promise.race(iterable)`**

Espera hasta que alguna de las promesas se cumpla o se rechace.

Si la promesa devuelta se resuelve, se resuelve con el valor de la primera promesa en el iterable que resolvió.

Si se rechaza, se rechaza con la razón de la primera promesa que se rechazó.

**`Promise.reject(reason)`**

Devuelve un nuevo objeto `Promise` que se rechaza por el motivo indicado.

**`Promise.resolve(value)`**

Devuelve un nuevo objeto `Promise` que se resuelve con el valor dado. Si el valor tiene un método `then`, la promesa devuelta "seguirá" ese método, adoptando su estado eventual; de lo contrario, la promesa devuelta se cumplirá con el valor.

Generalmente, si no sabe si un valor es una promesa o no, `Promise.resolve(value)` actua en su lugar y trabaja con el valor de retorno como una promesa.

## Métodos de instancia

Consulte la guía de Microtask para obtener más información sobre cómo estos métodos utilizan la cola y los servicios de Microtask.

**`Promise.prototype.catch()`**

Agrega un _callback_ del controlador de rechazo a la promesa y devuelve una nueva promesa que se resuelve en el valor de devolución del _callback_ si se llama, o en su valor de cumplimiento original si la promesa se cumple.

**`Promise.prototype.then()`**

Agrega manejadores de cumplimiento y rechazo a la promesa, y devuelve una nueva promesa resolviendo el valor de retorno del manejador llamado, o su valor establecido original si la promesa no fue manejada (es decir, si el manejador relevante `onFulfilled` u `onRejected` no es una función).

**`Promise.prototype.finally()`**

Agrega un manejador a la promesa y devuelve una nueva promesa que se resuelve cuando se resuelve la promesa original. Se llama al manejador cuando se termina la promesa, ya sea cumplida o rechazada.

#  Ejemplos
## Ejemplo básico

![ejemplo basico](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img13.jpg)

## Ejemplo con diversas situaciones

Este ejemplo muestra diversas técnicas para usar las capacidades de `Promise` y diversas situaciones que pueden ocurrir. Para comprender esto, comience desplazándose hasta la parte inferior del bloque de código y examine la cadena de promesa. Tras la provisión de una promesa inicial, puede seguir una cadena de promesas. La cadena se compone de llamadas `.then()` y normalmente (pero no necesariamente) tiene un solo `.catch()` al final, seguido opcionalmente por `.finally()`. En este ejemplo, la cadena de promesas se inicia con un constructor `new Promise()` escrito de forma personalizada; pero en la práctica real, las cadenas de promesas suelen comenzar con una función API (escrita por otra persona) que devuelve una promesa.

La función de ejemplo `tetheredGetNumber()` muestra que un generador de promesa utilizará `reject()` al configurar una llamada asíncrona, o dentro de la devolución de llamada, o ambas. La función `promiseGetWord()` ilustra cómo una función API puede generar y devolver una promesa de forma independiente.

Tenga en cuenta que la función `troubleWithGetNumber()` termina con `throw()`. Eso es forzado porque una cadena de promesas de ES6 pasa por todas las promesas `.then()`, incluso después de un error, y sin el `throw()`, el error parecería "arreglado". Esto es una molestia, y por esta razón, es común omitir `rejectionFunc` a lo largo de la cadena de promesas `.then()`, y solo tener una sola `rejectionFunc` en el `catch()` final. La alternativa es arrojar un valor especial (en este caso, "-999", pero un tipo de error personalizado sería más apropiado).

Este código se puede ejecutar en NodeJS. La comprensión se mejora al ver que los errores realmente ocurren. Para forzar más errores, cambie los valores de `threshold`.

![ejemplo con diversas situaciones1](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img14.jpg)
![ejemplo con diversas situaciones2](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img15.jpg)
![ejemplo con diversas situaciones3](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img16.jpg)
![ejemplo con diversas situaciones4](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img17.jpg)

## Ejemplo avanzado

Este pequeño ejemplo muestra el mecanismo de un `Promise`. El método `testPromise()` se llama cada vez que se hace clic en `<button>`. Crea una promesa que se cumplirá, usando `setTimeout()`, para el conteo de promesas (número a partir de 1) cada 1-3 segundos, al azar. El constructor `Promise()` se usa para crear la promesa.

El cumplimiento de la promesa se registra mediante un conjunto de callback de cumplimiento mediante `p1.then()`. Algunos registros muestran cómo la parte sincrónica del método se desacopla de la finalización asincrónica de la promesa.

Al hacer clic en el botón varias veces en un corto período de tiempo, verá incluso cómo se cumplen las diferentes promesas una tras otra.

### HTML

![Ejemplo avanzado html](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img18.jpg)

### JavaScript

![Ejemplo avanzado JavaScript1](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img19.jpg)
![Ejemplo avanzado JavaScript2](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img20.jpg)
![Ejemplo avanzado JavaScript3](https://github.com/Dashazem/Images-for-wiki/blob/main/promise-img21.jpg)
