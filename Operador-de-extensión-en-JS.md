# ¿Qué hace el operador de extensión en JS?

La sintaxis extendida o **spread syntax** permite a un elemento iterable tal como un arreglo o cadena ser expandido en lugares donde cero o más argumentos (para llamadas de función) o elementos (para Array literales) son esperados, o a un objeto ser expandido en lugares donde cero o más pares de valores clave (para literales Tipo Objeto) son esperados.

![spread syntax](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img1.jpg)

## Sintaxis
Para llamadas de funciones:

![llamadas de funciones](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img2.jpg)

Para arreglos literales o cadenas de caracteres:

![arreglos literales o cadenas de caracteres](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img3.jpg)

Para objetos literales (nuevo en ECMAScript 2018):

![objetos literales](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img4.jpg)

## Ejemplos
### Spread en llamadas de función
**Reemplaza `apply`**

Es frecuente usar `Function.prototype.apply` en casos donde quieres usar los elementos de un arreglo como argumentos de una función.

![Reemplaza "apply"](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img5.jpg)

Con la sintaxis expandida (spread syntax), el código anterior puede ser escrito como:

![Reemplaza "apply"](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img6.jpg)

Cualquier argumento en la lista de argumentos puede usar la sintáxis expandida y esto puede ser usado varias veces.

![Reemplaza "apply"](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img7.jpg)

**`Apply` para `new`**

Cuando se llama un constructor con new, no es posible usar **directamente** un arreglo y `apply` (`apply` hace un [[`Call`]] y no un [[`Construct`]]). Sin embargo, un arreglo puede ser fácilmente usado con un new gracias a la sintáxis expandida:

![usar new directamente](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img8.jpg)

Para usar `new `con un arreglo de parámetros sin la sintáxis expandida, podrías tener que hacerlo **indirectamente** a través de una aplicación parcial:

![usar new indirectamente](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img9.jpg)

### Expandir Array literales
**Un literal Array más poderoso**

Sin sintaxis expandida (spread syntax), para crear un nuevo arreglo usando un arreglo existente como parte de él,no es suficiente la sintaxis de Array literal y en su lugar se debe usar código imperativo con una combinación de `push`, `splice`, `concat`, etc. Con la sintaxis expandida, esto se vuelve mucho mas práctico:

![literal Array](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img10.jpg)

Así como para expandir listas de argumentos, `...` puede ser usado en cualquier parte dentro del Array literal, y múltiples veces.

**Copiar un arreglo**

![Copiar un arreglo](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img11.jpg)

**Nota:** La sintaxis expandida efectivamente va a un nivel de profundidad mientras copia un arreglo. Por lo tanto, esto no permite copiar arreglos multidimensionales como se muestra en los siguientes ejemplos (es lo mismo con `Object.assign()` y sintaxis spread).

![Copiar un arreglo](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img12.jpg)

**Una forma mejor para concatenar arreglos**

`Array.concat` es usada a menudo para concatenar un arreglo al final de un arreglo ya existente. Sin la sintaxis spread se realiza:

![concatenar arreglos sin spread](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img13.jpg)

Con la sintaxis spread se transforma en:

![concatenar arreglos con spread](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img14.jpg)

`Array.unshift` es a menudo usada para insertar un arreglo de valores al inicio de un arreglo existente. Sin la sintáxis spread, esto es hecho como:

![insertar un arreglo de valores al inicio de un arreglo existente](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img15.jpg)

Con la sintaxis spread se convierte en [Observa, sin embargo, que esto crea un nuevo arreglo `arr1`. Diferente a `Array.unshift`, esto no modifica el arreglo original en sitio `arr1`]:

![ejemplo con spread](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img16.jpg)

## Spread en literales tipo Objeto
La propuesta Propiedades Rest/Spread para ECMAScript (etapa 4) agrega propiedades spread a los literales Tipo Objeto (en-US). Esto copia sus propiedades enumerables desde un objeto provisto dentro de un nuevo objeto.

Shallow-cloning (excluyendo prototype) o la combinación de objetos es ahora posible usando una sintaxis más corta que `Object.assign()`.

![Shallow-cloning ](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img17.jpg)

Observa que `Object.assign()` desencadena `setters` mientras que la sintaxis spread no lo hace.

Observa que tú no puedes reemplazar o replicar la función `Object.assign()`:

![no puedes reemplazar o replicar la función](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img18.jpg)

En el ejemplo de arriba, el operador spread no trabaja como uno podría esperar: este dispersa un arreglo de argumentos en el literal Tipo Objeto, debido al parámetro rest.

### Sólo para iterables

La sintaxis Spread (otra que en el caso de las propiedades spread) puede ser aplicada sólo a los objetos iterables:

![Sólo para iterables](https://github.com/Dashazem/Images-for-wiki/blob/Dashazem-patch-1/spread-img19.jpg)

### Spread con muchos valores

Cuando se usa la sintaxis spread para llamados de funciones, tenga en cuenta la posibilidad de exceder el límite de longitud de argumentos del motor de JavaScript. Vea `apply()`.

## Sintaxis Rest (parámetros)
La sintaxis Rest luce exactamente como la sintaxis spread, pero esto es usado por la desestructuración de arreglos y objetos. De cierta forma, la sintaxis rest es la opuesta a la sintaxis spread: spread 'expande' un arreglo en sus elementos, mientras rest agrupa múltiples elementos y los 'condensa' en un único elemento. 