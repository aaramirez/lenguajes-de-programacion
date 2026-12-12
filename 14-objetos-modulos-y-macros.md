---
titulo: "Objetos, módulos y macros: Ceiba completo"
curso: "Lenguajes de programación"
posicion: "Capítulo 14 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Objetos, módulos y macros: Ceiba completo

*Una clausura con estado es un objeto, un módulo con interfaz es un tipo abstracto y una macro es una función que corre antes que el programa, sobre su árbol. Este capítulo construye las tres cosas en Ceiba, explica por qué las clases, los prototipos, los tipos abstractos y la higiene son maneras de esconder un detalle detrás de algo que no cambia, y cierra con la especificación completa de Ceiba 1.0: gramática, tipos, semántica y lista de lo que se compila en Compiladores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html.

El material de Computación está en proceso de curado: puede tener errores.

## Objetos como clausuras con estado: el despacho de mensajes

Piensa en la ventanilla de un banco. No ves la bóveda: entregas una solicitud («depositar 50») y alguien detrás del vidrio decide qué hacer. Mientras responda a las mismas solicitudes, el banco puede cambiar cómo guarda el dinero. Un **objeto** (*object*) es eso: un valor con estado privado que solo se toca mediante un conjunto fijo de operaciones.

Ceiba no necesita una construcción nueva: basta la clausura que recuerda su entorno ([capítulo 5](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html)) y la referencia mutable ([capítulo 12](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html)).

```
type contador = { subir : unit -> unit, leer : unit -> int, reiniciar : unit -> unit }

let crear () =
  let n = ref 0 in
  { subir = fun () -> n := !n + 1,
    leer = fun () -> !n,
    reiniciar = fun () -> n := 0 }
```

Cada `crear ()` construye un entorno nuevo con su propio `n` y un registro de tres clausuras que lo comparten. Nadie fuera del registro alcanza `n`: el estado queda **encapsulado** (*encapsulated*).

**Definición 14.1** (objeto (como registro de clausuras)). Un **objeto** es un registro cuyos campos son funciones que comparten un entorno con estado mutable, creado por una función constructora. Enviarle un **mensaje** (*message*) es seleccionar un campo y aplicarlo: `a.subir ()`. El **despacho** (*dispatch*) es la decisión de qué código corre ante un mensaje: aquí es la búsqueda del campo.

*Diagrama: **Dos objetos nacidos de la misma función.** `a` y `b` son registros con tres clausuras cada uno. Las tres de `a` comparten el entorno de la primera llamada a `crear ()`, donde `n` vale 2; las de `b` comparten el de la segunda, donde `n` vale 0. El cliente solo ve el registro.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-1))

El mismo objeto admite otra forma, la que usó Smalltalk (donde todo es un mensaje): una **única función** que recibe el mensaje como dato y lo examina con `match` ([capítulo 11](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html)).

```
type mensaje = Subir | Leer | Reiniciar

let crear () =
  let n = ref 0 in
  fun m ->
    match m with
    | Subir -> n := !n + 1; !n
    | Leer -> !n
    | Reiniciar -> n := 0; 0
```

Con `let a = crear ()`, la expresión `a Subir` ejecuta el caso `Subir`. Las dos formas son equivalentes en poder: del registro se obtiene la función con un `match` sobre el nombre del campo, y de la función el registro, aplicándola a cada mensaje. Cambia lo que comprueba el verificador: un campo inexistente (`a.saltar ()`) o un constructor inexistente (`a Saltar`) son errores de tipo, pero un `match` que olvida un caso solo falla en ejecución.

*Diagrama: **El despacho de `a.subir ()` y de `a Subir`.** Arriba, con registro: el cliente pide el campo (1 y 2), aplica la clausura devuelta (3), esta modifica `n` (4) y devuelve la unidad (5). Abajo, con función: el cliente envía el mensaje (1), la clausura lo examina con `match` (2), modifica `n` (3) y devuelve el nuevo valor (4).* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-2))

> **Laboratorio interactivo: Un objeto hecho con una clausura: envíale mensajes y mira el despacho**
>
> Elige un objeto (el contador, la cuenta con el saldo protegido, el despacho por mensaje o la herencia por delegación) y envíale mensajes con los botones. El diagrama muestra los objetos con sus clausuras y el entorno que comparten, y en cada envío resalta el campo que se despacha y el valor de `n` antes y después. Crea dos objetos con la misma función y comprueba que sus entornos no se comparten. Deshaz el último mensaje o reinicia para empezar de nuevo.
>
> El objeto es un registro de clausuras: cada campo es un método y todos comparten el entorno que creó la función constructora, donde vive el estado (verde). Envía mensajes con los botones o escribe uno propio: la flecha naranja marca el método que se despachó y el recuadro verde muestra el estado después de todos los mensajes. Crea dos objetos y compara sus estados: no comparten nada. En «Despacho por mensaje» el objeto es una sola función que mira el mensaje con match; en «Herencia por delegación» el objeto nuevo reenvía a uno que ya existe. Edita el código para agregar un método y envíale un mensaje nuevo.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-lab-1

Ya aparecen dos de las tres ideas de la programación orientada a objetos (*object-oriented programming*): el **encapsulamiento** (el entorno inaccesible) y el **polimorfismo por interfaz común** (dos objetos con los mismos campos son intercambiables). Falta la herencia, tema de las dos secciones siguientes.

## Clases, prototipos y herencia: Smalltalk, Self y JavaScript

Cuando hay muchos tipos de objeto parecidos, los lenguajes resolvieron el parecido de dos maneras.

La primera son las **clases** (*classes*). Una clase es una plantilla que describe cómo son los objetos de un tipo: sus campos y sus métodos. Los objetos son **instancias** de una clase, y una clase puede **heredar** (*inherit*) de otra: lo que no define, lo busca en su superclase. Simula las introdujo y Smalltalk (Kay, Ingalls y Goldberg, en Xerox PARC) las llevó al extremo: hasta las clases son objetos. Java, C++ y Python siguen esta línea.

La segunda son los **prototipos** (*prototypes*). Self (David Ungar y Randall Smith, 1987) se preguntó si hacían falta las clases: un objeto nuevo puede nacer **copiando** otro o **delegando** en él, es decir, pasando a su **prototipo** el mensaje que no sabe responder. Todo eslabón de la cadena es un objeto y se puede cambiar mientras el programa corre. JavaScript (Brendan Eich, 1995) heredó la idea, y su `class` (desde ECMAScript 2015) es azúcar sobre la cadena de prototipos.

*Diagrama: **La misma búsqueda de `comer` con clases y con prototipos.** Con clases (izquierda), `rex` es instancia de `Perro`, que hereda de `Animal`, que hereda de `Object`; `comer` no está en `rex` ni en `Perro` y se encuentra en `Animal`. Con prototipos (derecha), `rex` delega en `perro`, este en `animal` y este en `Object.prototype`: la búsqueda recorre la misma cadena, pero todos los eslabones son objetos.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-3))

En Ceiba la delegación se escribe sin ningún mecanismo nuevo: un objeto guarda a otro y reenvía los campos que no redefine.

```
let crear_doble () =
  let padre = crear () in
  { subir = fun () -> padre.subir (); padre.subir (),
    leer = padre.leer,
    reiniciar = padre.reiniciar }
```

`crear_doble` redefine `subir` (sube dos veces) y **hereda** `leer` y `reiniciar` reenviándolos a `padre`: herencia por delegación, que el laboratorio anterior muestra en su último ejemplo.

### Práctica (en la terminal): La cadena de prototipos en JavaScript

Vas a construir una cadena de tres objetos con `Object.create`, ver que el método se busca hacia arriba, cambiar el prototipo en marcha y comprobar que una clausura protege su estado. Necesitas Node 18 o más reciente.

1. Guarda este programa como `proto.js`:

```
const animal = { comer() { return "como"; } };
const perro = Object.create(animal);
perro.ladrar = function () { return "guau"; };
const rex = Object.create(perro);
rex.nombre = "Rex";

console.log(rex.comer(), rex.ladrar());
console.log(Object.getPrototypeOf(rex) === perro);
console.log(Object.hasOwn(rex, "comer"), "comer" in rex);

animal.comer = function () { return "como distinto"; };
console.log(rex.comer());

function crearContador() {
  let n = 0;
  return { subir() { n += 1; }, leer() { return n; } };
}
const c = crearContador();
c.subir(); c.subir();
console.log(c.leer(), c.n, Object.keys(c));
```

2. Ejecútalo:

```
node proto.js
```

3. Agrega `perro.comer = function () { return "como croquetas"; };` justo después de definir `perro.ladrar` y vuelve a ejecutar.

**Qué observar:** la primera línea imprime `como guau`: `rex` no tiene `comer` ni `ladrar` y los encuentra subiendo por la cadena. La tercera imprime `false true`: `Object.hasOwn` mira solo el propio objeto, y `in` recorre la cadena. Al cambiar `animal.comer`, `rex.comer()` cambia sin tocar a `rex`: delega, no copió. La última imprime `2 undefined [ 'subir', 'leer' ]`: `n` vive en el entorno de las clausuras, igual que en Ceiba. Con el paso 3 la primera línea es `como croquetas guau`: `perro.comer` oculta al de `animal`, y la búsqueda se detiene en `perro`.

## Despacho dinámico, `self` y el problema de la expresión

El **despacho dinámico** (*dynamic dispatch*) elige el código según el **objeto que recibe** el mensaje al ejecutar, no según el tipo declarado. Dentro de un método, `self` (o `this`) es el objeto que lo recibió, aunque el método esté definido en un ancestro: es la **recursión abierta** (*open recursion*). Un método de `base` que llama `self.nombre ()` ejecuta el `nombre` de quien herede.

En Ceiba, `self` se vuelve explícito: el «molde» de un objeto es una función que recibe `self` y devuelve el registro. La herencia consiste en reusar campos de otro molde pasándole **el mismo** `self`.

```
type animal = { nombre : unit -> string, saludar : unit -> string }

let base self =
  { nombre = fun () -> "animal",
    saludar = fun () -> "soy un " ^ (self ()).nombre () }

let perro self =
  { nombre = fun () -> "perro",
    saludar = (base self).saludar }

let crear gen =
  let rec self = fun () -> gen self in
  self ()
```

`(crear base).saludar ()` da `"soy un animal"` y `(crear perro).saludar ()` da `"soy un perro"`, aunque `perro` no escribió `saludar`: lo tomó de `base`, y `base` llama `nombre` a través de `self`. La función `crear` cierra el nudo: construye un `self` que, al pedirlo, vuelve a ejecutar el molde. Es el punto fijo del [capítulo 7](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html) aplicado a objetos y, según Cook y Palsberg (1989), la esencia de la herencia.

Hay dos maneras de organizar un programa, y de ahí sale un problema clásico. Con formas (círculos y rectángulos) y operaciones (área y perímetro) hay dos organizaciones.

Con **datos algebraicos y `match`** ([capítulo 11](https://aaramirez.github.io/lenguajes-de-programacion/11-tipos-algebraicos-y-subtipos.html)), cada operación es una función que recorre todas las formas:

```
type forma = Circulo of int | Rect of int * int

let area f =
  match f with
  | Circulo r -> 3 * r * r
  | Rect (a, b) -> a * b
```

Con **objetos**, cada forma es un objeto que sabe contestar todas las operaciones:

```
type forma_obj = { area : unit -> int, perimetro : unit -> int }

let circulo r = { area = fun () -> 3 * r * r, perimetro = fun () -> 6 * r }
let rect a b = { area = fun () -> a * b, perimetro = fun () -> 2 * (a + b) }
```

Con la primera, agregar una operación (`escalar`) es una función nueva, pero agregar una forma obliga a editar cada función. Con la segunda, agregar una forma (`triangulo`) es un objeto nuevo, pero agregar una operación obliga a editar cada objeto: una tabla de formas por operaciones, donde cada estilo agranda con facilidad un solo eje.

*Diagrama: **El problema de la expresión.** Izquierda: con `match`, cada fila es una función; una operación nueva es una fila nueva, y una forma nueva exige editar todas las filas. Derecha: con objetos, cada columna es un objeto; una forma nueva es una columna nueva, y una operación nueva exige editar todas las columnas.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-4))

**Definición 14.2** (el problema de la expresión). El **problema de la expresión** (*expression problem*), nombrado por Philip Wadler en 1998, pide extender a la vez los casos de un tipo de datos y las operaciones sobre él, **sin recompilar** el código existente y **sin perder** la comprobación estática de tipos.

Ningún estilo lo resuelve solo; hay respuestas parciales: el patrón **visitante** (*visitor*), las **clases de tipos** (*type classes*) de Haskell y los **métodos múltiples** (*multimethods*) de Clojure y Julia. Cook (2009) lo formuló como la diferencia entre un **tipo abstracto de datos** (sección 4), que esconde su representación, y un **objeto**, que solo expone comportamiento. La elección depende de qué crecerá: operaciones fijas y formas que crecen, objetos; formas fijas y operaciones que crecen (un compilador con muchos recorridos del árbol), datos y `match`.

## Módulos, interfaces y tipos abstractos: los funtores de ML

En 1972, David Parnas propuso dividir un programa en módulos por **lo que cada uno oculta**: una decisión de diseño que podría cambiar. Es la idea de la ventanilla a escala de biblioteca. Un **módulo** (*module*) agrupa tipos y valores bajo un nombre; una **interfaz** (*signature*) dice qué parte es visible.

En Ceiba 1.0 se escriben con `module type … = sig … end` y `module M : I = struct … end`:

```
module type PILA = sig
  type 'a t
  val vacia : 'a t
  val apilar : 'a -> 'a t -> 'a t
  val cima : 'a t -> 'a
end

module Pila : PILA = struct
  type 'a t = 'a list
  let vacia = []
  let apilar x p = x :: p
  let cima p = cabeza p
end
```

La interfaz declara `type 'a t` sin dar su definición: es un **tipo abstracto** (*abstract type*). Dentro de `struct`, `'a t` es una lista; **fuera**, la sigla `Pila.t` es un tipo nuevo que no se parece a ninguno. `Pila.cima (Pila.apilar 3 Pila.vacia)` da `3`, pero `cabeza (Pila.apilar 3 Pila.vacia)` es un error de tipo: una pila ya no es una lista. El verificador asigna a `Pila.t` un nombre que solo el módulo conoce. Es dual a la variable de tipo del [capítulo 10](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html): allá quien implementa no sabe qué tipo recibe; aquí el cliente no sabe qué tipo implementa el módulo.

*Diagrama: **Un módulo con interfaz.** El cliente 1 usa `Pila` solo a través de `PILA` y obtiene 3. El cliente 2 intenta usar `cabeza` sobre una pila y el verificador lo rechaza. A la derecha, otro módulo con la misma interfaz y otra representación (un arreglo y un contador) es intercambiable.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-5))

### Práctica (en el navegador): Un tipo abstracto rechaza a quien rompe la interfaz, en OCaml

Vas a ver el error de un tipo abstracto en el *playground* de OCaml, el lenguaje del que Ceiba toma la sintaxis de módulos. No hace falta registrarse.

1. Abre [ocaml.org/play](https://ocaml.org/play).
2. Pega este programa:

```
module type PILA = sig
  type 'a t
  val vacia : 'a t
  val apilar : 'a -> 'a t -> 'a t
  val cima : 'a t -> 'a
end

module Pila : PILA = struct
  type 'a t = 'a list
  let vacia = []
  let apilar x p = x :: p
  let cima p = List.hd p
end

let _ = Pila.cima (Pila.apilar 3 Pila.vacia)
let _ = List.hd (Pila.apilar 3 Pila.vacia)
```

3. Ejecútalo. Después comenta la última línea y cambia en `struct` la definición de `t` por `type 'a t = { items : 'a list }`, ajustando `vacia`, `apilar` y `cima`.

**Qué observar:** la penúltima línea compila y la última no: OCaml dice algo como «This expression has type int Pila.t but an expression was expected of type 'a list». `int Pila.t` ya no es una lista, aunque dentro del módulo lo sea. Con el cambio del paso 3, el cliente que usa solo `Pila.cima` y `Pila.apilar` sigue compilando sin tocar una línea: es la promesa de la abstracción.

Esa promesa se puede demostrar. Sea una interfaz de contador con tipo abstracto `t` y dos implementaciones: `t = int` y `t = unit list` (una lista de marcas, cuya longitud es el conteo).

```
module type CONTADOR = sig
  type t
  val crear : unit -> t
  val subir : t -> t
  val leer : t -> int
end
```

**Teorema 14.3** (independencia de la representación). Sean `PorEntero` (con `t = int`, `crear () = 0`, `subir n = n + 1`, `leer n = n`) y `PorLista` (con `t = unit list`, `crear () = []`, `subir l = () :: l`, `leer l = longitud l`, con `longitud` la función recursiva usual: `let rec longitud l = if es_vacia l then 0 else 1 + longitud (cola l)`) dos módulos con la interfaz `CONTADOR`. Para todo programa cliente $C$ **de primer orden** (que use solo `crear`, `subir` y `leer`, enteros, booleanos y operadores, y `let` para nombrar valores, sin funciones ni estructuras que contengan valores de tipo `t`), el valor de $C$ con `PorEntero` es igual al valor de $C$ con `PorLista`.

**Demostración · [Teorema 14.3](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#c14-teo-independencia).** Se define una relación $R$ entre valores de las dos representaciones: $n \mathrel{R} l$ si y solo si $n = |l|$, la longitud de $l$. Se comprueba que cada operación **conserva** $R$.

- `crear`: $0 \mathrel{R} [\,]$, porque $|[\,]| = 0$.
- `subir`: si $n \mathrel{R} l$, es decir $n = |l|$, entonces $n + 1 = |(\,) :: l|$, luego $(n + 1) \mathrel{R} ((\,) :: l)$.
- `leer`: si $n \mathrel{R} l$, entonces `leer n` $= n = |l| =$ `leer l`; los resultados, de tipo `int`, son **iguales**, no solo relacionados.

Ahora, por inducción estructural sobre el cliente $C$ (de primer orden, así que todo subtérmino y toda variable ligada con `let` tiene tipo `t`, `int` o `bool`): cada subtérmino de tipo `t` evalúa, en las dos implementaciones, a valores $x \mathrel{R} y$; cada subtérmino de tipo `int` o `bool` evalúa al mismo valor. Las constantes y los operadores sobre enteros dan lo mismo en ambos lados. Un `crear ()` da valores relacionados por el primer punto; un `subir c` toma, por hipótesis inductiva, $c_1 \mathrel{R} c_2$ y da valores relacionados por el segundo; un `leer c` da enteros iguales por el tercero. Como el cliente no puede mirar dentro de `t` (la interfaz no lo permite), no hay otra manera de construir o consumir un `t`. El valor final de $C$, de tipo `int`, es igual en ambos. $\blacksquare$

∎

La demostración es una instancia pequeña de la **independencia de la representación** (*representation independence*), de John Reynolds (1983): un tipo abstracto es un **tipo existencial** (Mitchell y Plotkin, 1988), y dos implementaciones son indistinguibles si una relación (una **simulación**) es conservada por sus operaciones. Para clientes con funciones o estructuras que contienen un `t` (una lista de contadores, una función `t -> int`) la inducción por subtérminos no alcanza: hay que extender $R$ a esos tipos con **relaciones lógicas**, y eso es el teorema de abstracción de Reynolds, que justifica también el polimorfismo del [capítulo 10](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html).

Ceiba **no** tiene los **funtores** (*functors*) de ML: funciones de módulos a módulos. En OCaml, `module Conjunto (E : ORDEN) = struct … end` construye un conjunto ordenado para cualquier tipo de elemento que traiga su comparación: la abstracción de `fun x -> e`, pero sobre módulos, y demasiado pesada de verificar para un lenguaje de juguete.

## Macros: de la sustitución de texto de C a las macros higiénicas de Scheme y Rust

Una función corre cuando el programa corre. Una **macro** (*macro*) corre **antes**: transforma un fragmento de programa en otro y entrega el resultado al resto del lenguaje. Es como un molde de tipografía: lo que sale ya no necesita el molde. Agrega azúcar sintáctica ([capítulo 1](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html)) sin cambiar el núcleo.

La macro más antigua y más usada es la del preprocesador de C, que sustituye **texto**:

```
#define POR_DOS(e) 2 * e
```

Así, `POR_DOS(n + 1)` se convierte en `2 * n + 1`, que vale otra cosa: se manipula la cadena, no la estructura. Se parchea con paréntesis en todo (`((e) * 2)`). Las macros de Lisp (Hart, 1963) transforman el **árbol**, porque el programa es una lista: no hay ambigüedad de agrupación.

Queda un problema más sutil, la **captura de variables** (*variable capture*). Sea esta macro de Ceiba:

```
macro por_dos e = let n = 2 in n * e
```

Un programa que ya tiene su propia `n` y escribe `por_dos (n + 1)` queda:

```
let n = 10 in
let n = 2 in n * (n + 1)
```

El `n` del programa, dentro de los paréntesis, queda ligado al `n = 2` de la plantilla, y el resultado es 6 y no 22. La macro **capturó** la variable del usuario. Con `let k = 2` en la plantilla habría funcionado: el resultado dependía de un nombre.

*Diagrama: **Una expansión sin higiene y otra higiénica.** Sin higiene (izquierda), el `n` del programa dentro del paréntesis queda ligado al `n = 2` de la plantilla y el resultado es 6. Con higiene (derecha), la plantilla liga un nombre fresco, `n#1`, y el `n` del programa sigue ligado a `n = 10`: el resultado es 22.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-diagrama-6))

Kohlbecker, Friedman, Felleisen y Duba resolvieron el problema en 1986 con la **expansión higiénica** (*hygienic macro expansion*): los nombres que **introduce la plantilla** y los que **escribe el usuario** viven en espacios distintos, aunque se escriban igual. Scheme la incorporó en `syntax-rules`, Racket la refinó y Rust la tiene en `macro_rules!` para las variables locales. Ceiba usa la técnica más simple, **renombrar**: cada variable que la plantilla **liga** se reemplaza por un nombre fresco que nadie puede escribir (`n#1`), y los nombres del programa no se tocan.

```
macro intercambiar a b = let tmp = !a in a := !b; b := tmp
```

Con higiene, `intercambiar tmp y` funciona aunque el usuario tenga su propia `tmp`, porque la de la plantilla se expande como `tmp#1`. Sin higiene, `tmp` pasa a ser un entero y `a := !b` se vuelve `tmp := !y`, que el verificador rechaza. Ceiba tiene **higiene parcial**: protege al programa de los ligadores de la plantilla, pero no a la plantilla de los ligadores del programa. Con `let k = 1` arriba y `macro suma_k e = e + k`, el uso `let k = 100 in suma_k 5` da 105 y no 6: el `k` libre de la plantilla quedó ligado al del usuario. La higiene completa también resuelve los nombres libres de la plantilla en el lugar donde se definió la macro, lo que en Racket hacen los conjuntos de ámbitos (*sets of scopes*). En Ceiba las macros se declaran con `macro nombre p1 … pk = cuerpo`, se aplican a exactamente $k$ argumentos atómicos (un nombre, un literal o una expresión entre paréntesis) y se expanden **mientras se analiza el programa**, antes de verificar tipos.

**Proposición 14.4** (la higiene respeta la equivalencia alfa). Sea `macro m x = c` una macro y $e$ un programa que la usa. Con expansión higiénica, si se renombra una variable ligada **del programa** $e$ (de modo que $e =_\alpha e'$), las expansiones de $e$ y de $e'$ son $\alpha$-equivalentes, y por tanto tienen el mismo valor. Sin higiene, esto es falso.

**Demostración · [Proposición 14.4](https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#c14-prop-higiene).** Con higiene, cada ligador de la plantilla $c$ se renombra a un nombre fresco, es decir, que no ocurre en el programa ni en la macro; por tanto ningún nombre libre de los argumentos queda ligado por la plantilla, y la expansión $c[x := a]$ es una sustitución que evita captura. La sustitución que evita captura respeta $=_\alpha$ (es la propiedad de la sustitución del [capítulo 4](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html), por inducción sobre $c$): si $a =_\alpha a'$, entonces $c[x := a] =_\alpha c[x := a']$. El renombre de un ligador del programa fuera de la macro no toca la plantilla. Se concluye por la congruencia de $=_\alpha$ con los contextos.

Sin higiene basta un contraejemplo: con `macro por_dos e = let n = 2 in n * e`, el programa `let n = 10 in por_dos (n + 1)` se expande a `let n = 10 in let n = 2 in n * (n + 1)`, que vale 6; el programa `let k = 10 in por_dos (k + 1)`, que es el mismo salvo el nombre `k`, vale 22. Son $\alpha$-equivalentes y tienen valores distintos. $\blacksquare$

∎

> **Laboratorio interactivo: Una macro sin higiene y una higiénica: el mismo uso, la variable capturada en una y no en la otra**
>
> Elige una macro (`por_dos`, `intercambiar` con una variable `tmp` del usuario, `intercambiar` sin choque, o `copia_dos`) y pulsa «Expandir y evaluar». La pantalla muestra, en dos columnas, la expansión sin higiene y la higiénica: el texto expandido con los nombres de la plantilla en un color y los del programa en otro, el árbol, el tipo y el valor. En `por_dos` la columna sin higiene da 6 y la otra 22. Cambia el nombre `n` del programa por `k` y mira cómo la primera columna también da 22: el resultado dependía del nombre.
>
> Cada ejemplo trae una macro y su uso. A la izquierda, la expansión por simple sustitución: el nombre que la plantilla liga puede chocar con uno del usuario, y el árbol muestra un solo «Let» y dos «Var» que apuntan al mismo nombre. A la derecha, la macro higiénica renombra lo que la plantilla liga (los nombres con «#», como n#1) y el choque desaparece. Edita la macro: cambia el nombre que liga la plantilla o el que usa el programa y mira cuándo coinciden los resultados. El ejemplo de copia_dos muestra algo que la higiene no arregla: la macro copia la expresión, y la copia se evalúa dos veces.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-lab-2

Las macros de **Rust** generan código a partir de patrones sobre fichas (*tokens*); las de **Racket** transforman objetos de sintaxis con información de ámbito. Todas pagan lo mismo: un error dentro de una expansión se reporta sobre código que el usuario no escribió.

Otra diferencia con una función es el argumento. La macro de C `#define DOS_VECES(e) ((e) + (e))` **copia** la expresión y la evalúa dos veces: si `e` es `paso ()`, que incrementa un contador, el efecto ocurre dos veces. Lo mismo hace `macro copia_dos e = e + e` en Ceiba (el laboratorio da 3). La macro `macro dos_veces e = let r = e in r + r` la evalúa una vez, porque la plantilla la liga a `r`, y da 2.

## Ceiba 1.0: la especificación completa que se compila en Compiladores

Con módulos y macros, Ceiba 1.0 está completo. Esta sección es su **especificación**, en el sentido del [capítulo 1](https://aaramirez.github.io/lenguajes-de-programacion/01-un-lenguaje-es-un-acuerdo.html). El REPL de abajo es una implementación; el compilador de [Compiladores](https://aaramirez.github.io/compiladores/temario.html) será otra, y ambas deben dar el mismo valor y los mismos errores.

> **Laboratorio interactivo: El REPL de Ceiba 1.0: todo lo construido en el curso en un solo intérprete**
>
> Escribe un programa o elige uno de los ejemplos (el programa completo con macro, módulo y efecto, `primos.ceiba`, el objeto, el módulo roto, `callcc`, los dos procesos con un canal). Para cada programa ves el árbol, el tipo inferido, el valor y la salida de `imprimir`; con el interruptor de higiene se activa o no el renombre de las macros. Lo que no está en este REPL: el modo perezoso del capítulo 8, los funtores, y la concurrencia es cooperativa (los procesos pendientes al terminar el programa no corren).
>
> Aquí corre todo Ceiba 1.0 en un solo intérprete: objetos como registros de clausuras, módulos con interfaz, macros que se expanden antes de tipar, efectos con handle, callcc y procesos con canales. Empieza por «Ceiba 1.0 de punta a punta», apaga la casilla de higiene en «Macro higiénica: por_dos» y mira cómo cambia el valor, y rompe un módulo a propósito para ver el tipo abstracto. Límites: no hay modo perezoso (capítulo 8), no hay funtores, la concurrencia es cooperativa (un proceso corre hasta que espera en un canal) y los procesos pendientes al terminar el programa no llegan a correr.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/14-objetos-modulos-y-macros.html#14-lab-3

### Léxico

Un programa es un texto en Unicode. Los espacios y saltos de línea separan fichas; una declaración de nivel superior empieza en la columna 0. Un **comentario** va de `--` al fin de la línea. Las fichas son:

- Enteros: cifras decimales (`42`). El signo menos es un operador.
- Cadenas: entre comillas dobles, con los escapes `\n`, `\t`, `\"` y `\\`.
- Nombres de valores y de tipos: letra minúscula o `_` seguida de letras, cifras, `_` o `'` (`es_primo`); un `_` solo es el comodín de los patrones.
- Nombres de constructores, módulos y efectos: empiezan con mayúscula (`Circulo`, `Pila`, `Yield`).
- Variables de tipo: una comilla y un nombre: `'a`.
- Palabras reservadas: `let rec in fun if then else match with type of true false not ref effect perform handle return module struct end sig val macro`.
- Operadores y signos: `+ - * / % ^ == != < <= > >= && || :: := ! ; , . : -> | = ( ) [ ] { }`.

### Gramática

La gramática usa la notación **EBNF** (BNF extendida: `{ x }` es cero o más veces, `[ x ]` es opcional, `|` es alternativa, las comillas encierran fichas). Cada nivel de la sección de expresiones es un nivel de la tabla de precedencia.

```
programa     = { declaracion } , [ expr ] ;

declaracion  = "let" , [ "rec" ] , ligadura
             | "type" , [ params_tipo ] , id , [ "=" , def_tipo ]
             | "effect" , Id , ":" , tipo_tupla , "->" , tipo
             | "macro" , id , { id } , "=" , expr
             | "module" , "type" , Id , "=" , "sig" , { especif } , "end"
             | "module" , Id , [ ":" , Id ] , "=" , "struct" , { declaracion } , "end" ;

ligadura     = id , { param } , [ ":" , tipo ] , "=" , expr
             | patron , "=" , expr ;
param        = id | "(" , id , ":" , tipo , ")" | "(" , ")" | patron_atomo ;
params_tipo  = tv | "(" , tv , { "," , tv } , ")" ;
def_tipo     = "{" , id , ":" , tipo , { "," , id , ":" , tipo } , "}"
             | [ "|" ] , constructor , { "|" , constructor }
             | tipo ;
constructor  = Id , [ "of" , tipo ] ;
especif      = "type" , [ params_tipo ] , id | "val" , id , ":" , tipo ;

expr         = voraz | secuencia ;
secuencia    = asig , [ ";" , expr ] ;
asig         = disy , [ ":=" , disy ] ;
disy         = conj , [ "||" , disy ] ;
conj         = comp , [ "&&" , conj ] ;
comp         = cons , [ ( "==" | "!=" | "<" | "<=" | ">" | ">=" ) , cons ] ;
cons         = suma , [ "::" , cons ] ;
suma         = prod , { ( "+" | "-" | "^" ) , prod } ;
prod         = unario , { ( "*" | "/" | "%" ) , unario } ;
unario       = "not" , unario | "-" , unario | aplic ;
voraz        = "let" , [ "rec" ] , ligadura , "in" , expr
             | "fun" , param , { param } , "->" , expr
             | "if" , expr , "then" , expr , "else" , expr
             | "match" , expr , "with" , [ "|" ] , caso , { "|" , caso }
             | "handle" , expr , "with" , [ "|" ] , manejador , { "|" , manejador } ;
caso         = patron , "->" , expr ;
manejador    = "return" , id , "->" , expr
             | Id , ( id | "(" , ")" ) , id , "->" , expr ;
aplic        = ( post | "ref" , post | "perform" , Id , [ post ] ) , { post } ;
post         = atomo , { "." , id } ;
atomo        = entero | cadena | "true" | "false" | id | Id | Id , "." , id
             | "!" , post
             | "(" , ")" | "(" , expr , [ ":" , tipo ] , ")"
             | "(" , expr , "," , expr , { "," , expr } , ")"
             | "[" , [ expr , { "," , expr } ] , "]"
             | "{" , id , "=" , expr , { "," , id , "=" , expr } , "}" ;

patron       = patron_app , [ "::" , patron ] ;
patron_app   = Id , [ patron_atomo ] | patron_atomo ;
patron_atomo = entero | "-" , entero | cadena | "true" | "false" | id | "_"
             | "(" , ")" | "(" , patron , [ ":" , tipo ] , ")"
             | "(" , patron , "," , patron , { "," , patron } , ")"
             | "[" , [ patron , { "," , patron } ] , "]" ;

tipo         = tipo_tupla , [ "->" , tipo ] ;
tipo_tupla   = tipo_post , { "*" , tipo_post } ;
tipo_post    = ( tv | "(" , tipo , { "," , tipo } , ")" , nombre | nombre ) , { nombre } ;
nombre       = id | "ref" | Id , "." , id ;
```

Notas. `let`, `fun`, `if`, `match` y `handle` (las formas «voraces») solo pueden **empezar** una expresión: al inicio del programa o tras `then`, `else`, `in`, `=`, `->`, `;`, el `|` de un `match` o `handle`, o un paréntesis. Como operando de un operador o argumento de una aplicación van entre paréntesis: `1 + (if c then 2 else 3)`. Un `let` sin `in` es una declaración de nivel superior; con `in`, empieza la expresión final. Una macro se aplica a tantos argumentos como parámetros tiene, cada uno un `post`. `perform E` sin argumento equivale a `perform E ()`. En un `handle`, `return x -> e` es el caso del valor final y `E x k -> e` el de un efecto, con `k` la continuación.

### Precedencia y asociatividad

La tabla va de menor a mayor, y es la misma que fijó el [capítulo 2](https://aaramirez.github.io/lenguajes-de-programacion/02-sintaxis-concreta-y-abstracta.html).

| Nivel | Operadores | Asociatividad |  |  |
|---|---|---|---|---|
| 1 | `let`, `fun`, `if`, `match`, `handle` | se extienden a la derecha todo lo posible |  |  |
| 2 | `;` | a la derecha |  |  |
| 3 | `:=` | no asociativo |  |  |
| 4 y 5 | `\ | \ | ` y `&&` | a la derecha |
| 6 | `==` `!=` `<` `<=` `>` `>=` | no asociativos |  |  |
| 7 | `::` | a la derecha |  |  |
| 8 | `+` `-` `^` | a la izquierda |  |  |
| 9 | `*` `/` `%` | a la izquierda |  |  |
| 10 | `not` y `-` unario | prefijos |  |  |
| 11 | aplicación `f x y` (`ref e` y `perform E e` van aquí: son como funciones) | a la izquierda |  |  |
| 12 | `!e`, `e.campo`, átomos | postfijo |  |  |

### Tipos

Los tipos son `int`, `bool`, `unit`, `string`, `'a`, `t list`, `t ref`, `t1 -> t2`, `t1 * t2`, los introducidos por `type` (`'a opcion`) y los abstractos de los módulos (`Pila.t`). Las primitivas:

| Primitiva | Tipo |
|---|---|
| `cabeza`, `cola`, `es_vacia` | `'a list -> 'a`, `'a list -> 'a list`, `'a list -> bool` |
| `imprimir`, `cadena_de_int` | `string -> unit`, `int -> string` |
| `callcc` | `(('a -> 'b) -> 'a) -> 'a` |
| `spawn`, `canal`, `enviar`, `recibir` | `(unit -> unit) -> unit`, `unit -> 'a canal`, `'a canal -> 'a -> unit`, `'a canal -> 'a` |

Las reglas de tipado extienden las de [Hindley-Milner](https://aaramirez.github.io/lenguajes-de-programacion/10-polimorfismo-e-inferencia.html). Las del núcleo (`T-Num` a `T-App`) no cambian; el `let` generaliza **solo** si el valor ligado no es expansivo (restricción de valores). Las demás:

$$
\dfrac{\Gamma \vdash e_i : \tau_i \quad (i = 1 \ldots n)}{\Gamma \vdash \{ c_1 = e_1, \ldots, c_n = e_n \} : R} \;\textsf{T-Rec}
$$

(con $R$ el único registro declarado con esos campos y tipos $\tau_i$)

$$
\dfrac{\Gamma \vdash e : R \quad R \text{ tiene el campo } c : \tau}{\Gamma \vdash e.c : \tau} \;\textsf{T-Campo}
$$

$$
\dfrac{\Gamma \vdash e : \tau}{\Gamma \vdash \texttt{ref}\ e : \tau\ \texttt{ref}} \;\textsf{T-Ref} \qquad \dfrac{\Gamma \vdash e : \tau\ \texttt{ref}}{\Gamma \vdash {!}e : \tau} \;\textsf{T-Deref}
$$

$$
\dfrac{\Gamma \vdash e_1 : \tau\ \texttt{ref} \quad \Gamma \vdash e_2 : \tau}{\Gamma \vdash e_1 := e_2 : \texttt{unit}} \;\textsf{T-Asig} \qquad \dfrac{\Gamma \vdash e_1 : \tau_1 \quad \Gamma \vdash e_2 : \tau_2}{\Gamma \vdash e_1 ; e_2 : \tau_2} \;\textsf{T-Seq}
$$

$$
\dfrac{\Gamma \vdash e : \tau \quad \Gamma \vdash p_i : \tau \Rightarrow \Gamma_i \quad \Gamma, \Gamma_i \vdash e_i : \sigma \quad (i = 1 \ldots n)}{\Gamma \vdash \texttt{match}\ e\ \texttt{with}\ p_1 \to e_1 \mid \ldots \mid p_n \to e_n : \sigma} \;\textsf{T-Match}
$$

$$
\dfrac{\texttt{effect}\ E : \alpha \to \beta \quad \Gamma \vdash e : \alpha}{\Gamma \vdash \texttt{perform}\ E\ e : \beta} \;\textsf{T-Perform}
$$

$$
\dfrac{\Gamma \vdash e : \tau \quad \Gamma, x : \tau \vdash e_r : \sigma \quad \texttt{effect}\ E_j : \alpha_j \to \beta_j \quad \Gamma, x_j : \alpha_j,\, k_j : \beta_j \to \sigma \vdash e_j : \sigma}{\Gamma \vdash \texttt{handle}\ e\ \texttt{with return}\ x \to e_r \mid E_j\ x_j\ k_j \to e_j : \sigma} \;\textsf{T-Handle}
$$

Sin cláusula `return`, el valor del cuerpo pasa tal cual y $\sigma = \tau$. Los efectos **no** se registran en los tipos, y un efecto sin manejador es un error de ejecución. Para los módulos, la regla de **opacidad**: si `module M : I = struct … end` cumple `I`, cada `type t` de `I` sin definición se vuelve en el exterior el tipo `M.t`, distinto de cualquier otro, y solo los `val` de `I` son visibles. Un módulo que no cumple su interfaz se rechaza al declararlo.

### Semántica

La evaluación es **estricta** y de izquierda a derecha: en `f x` se evalúa `f` y luego `x`, y los elementos de una tupla, registro o lista, en el orden en que se escriben. `&&` y `||` hacen cortocircuito. La semántica operacional es la de la **máquina CEK** del [capítulo 7](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html) con un almacén, ampliada con marcos para `match`, `handle` y campos; las **continuaciones** son listas de marcos, y por eso `callcc` y los efectos las capturan ([capítulo 13](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html)). El `handle` es **profundo**: el manejador sigue instalado al reanudar con `k`. Las macros se expanden al analizar y no existen en ejecución. La división entera trunca hacia cero. Los enteros son de 63 bits con aritmética modular, como en OCaml; el REPL usa números de JavaScript y difiere más allá de $2^{53}$.

### Errores

| Etapa | Mensaje |
|---|---|
| Sintaxis | `Error de sintaxis: se esperaba … y llegó … (línea N)`; «en Ceiba el `if` siempre lleva `else`»; «`if` no puede ser un operando suelto: ponlo entre paréntesis» |
| Tipos | `Error de tipo: se esperaba int y llegó bool`; `no se puede unificar int con bool`; `tipo infinito 'a = 'a list` |
| Ejecución | `Error: división por cero`; `Error: variable no ligada: x`; `Error: cabeza de la lista vacía`; `Error: ningún caso del match acepta el valor …`; `Error: efecto sin manejador: E`; `Error: interbloqueo: todos los procesos esperan un mensaje` |

### Versiones

| Versión | Cap. | Agrega |
|---|---|---|
| 0.1 | 3 | enteros, booleanos, operadores, `if` |
| 0.2 | 4 | `let`, variables |
| 0.3 | 5 | `fun`, aplicación, `let rec`, listas, declaraciones |
| 0.4 | 8 | modo perezoso |
| 0.5 | 9 | tipos simples con anotaciones |
| 0.6 | 10 | inferencia de Hindley-Milner |
| 0.7 | 11 | `type`, `match`, tuplas, registros |
| 0.8 | 12 | `unit`, `ref`, `:=`, `;`, cadenas, `effect`, `perform`, `handle` |
| 0.9 | 13 | `callcc`, `spawn`, canales |
| 1.0 | 14 | objetos como registros de clausuras, `module`, `module type`, `macro` |

### Lo que Compiladores toma de aquí

Esta especificación es la entrada de [Compiladores](https://aaramirez.github.io/compiladores/temario.html): el analizador léxico y el sintáctico (descenso recursivo, una función por nivel de precedencia), la expansión de macros antes de tipar, la inferencia de Hindley-Milner con niveles, la restricción de valores y los tipos abstractos, el desazucarado, la conversión de clausuras, una máquina con continuaciones explícitas (para `callcc`, los efectos y los procesos), la recolección de basura y las pruebas de conformidad con los programas del curso (`primos.ceiba` y sus 55 llamadas a `sin_divisor`) y con los mensajes de error exactos.

> **Un caso real.** Un equipo de una tienda en línea de la región guardaba el carrito de compras como una lista y, con el tiempo, necesitó un mapa para buscar productos con rapidez. Como el resto del sistema usaba el carrito solo a través de un módulo con interfaz (`agregar`, `quitar`, `total`) y tipo oculto, cambiaron la representación en un solo archivo. En cambio, una pantalla que había leído la lista directamente obligó a tocar muchos archivos: la diferencia entre un detalle escondido y uno expuesto.

## Ejercicios

**Ejercicio 14.1** ★☆☆. Escribe en Ceiba una función `abrir inicial` que devuelva un objeto cuenta con los campos `depositar : int -> unit`, `retirar : int -> bool` (que rechaza el retiro si supera el saldo) y `saldo : unit -> int`. ¿Qué devuelve `(ok1, ok2, c.saldo ())` si se abre con 100, se depositan 50 y se intenta retirar 120 dos veces?

**Pista.** El saldo es una `ref` creada dentro de `abrir`. `retirar` compara antes de restar y devuelve `true` o `false`.

**Solución**

```
type cuenta = { depositar : int -> unit, retirar : int -> bool, saldo : unit -> int }

let abrir inicial =
  let s = ref inicial in
  { depositar = fun m -> s := !s + m,
    retirar = fun m -> if m > !s then false else (s := !s - m; true),
    saldo = fun () -> !s }
```

Tras depositar 50, el saldo es 150. El primer retiro de 120 se acepta y deja 30; el segundo se rechaza. El resultado es `(true, false, 30)`.

**Ejercicio 14.2** ★☆☆. La macro de C `#define DOS_VECES(e) ((e) + (e))` y la de Ceiba `macro dos_veces e = let r = e in r + r` se usan con `paso ()`, una función que incrementa un contador y lo devuelve. Con el contador en 0, ¿qué valor da cada una y cuánto vale el contador después?

**Pista.** La macro de C copia la expresión; la de Ceiba la liga a `r` y la evalúa una vez.

**Solución.** En C, `paso ()` se evalúa dos veces: da 1 y luego 2, la suma es 3 y el contador queda en 2. En Ceiba, `paso ()` se evalúa una vez: `r` vale 1, la suma es 2 y el contador queda en 1. La de Ceiba se comporta como una función; la de C, como una sustitución de texto.

**Ejercicio 14.3** ★★☆. Para cada caso, decide si conviene organizar el programa con datos algebraicos y `match` o con objetos, y justifica con el problema de la expresión. (a) Un compilador con 30 formas de nodo y cada semana una pasada nueva (optimizar, imprimir, medir). (b) Un sistema de reportes en el que terceros agregan tipos de reporte nuevos y hay tres operaciones fijas: generar, exportar y archivar.

**Pista.** Pregunta qué eje crece: las operaciones o las formas.

**Solución.** (a) Datos algebraicos y `match`: las formas son casi fijas y las operaciones crecen, y cada pasada nueva es una función nueva que no toca las demás. (b) Objetos: las operaciones son fijas y los tipos de reporte crecen, y cada tercero entrega un objeto nuevo. Un `match` obligaría a editar tres funciones con cada tipo nuevo.

**Ejercicio 14.4** ★★☆. Define en Ceiba un módulo `Cola` con la interfaz `COLA` (tipo abstracto `'a t`, `vacia`, `encolar`, `sacar`), implementado con **dos listas**, de modo que `encolar` y `sacar` sean casi siempre de tiempo constante. Define antes `type 'a opcion = Nada | Algo of 'a` para que `sacar` devuelva `Nada` si está vacía o `Algo (x, resto)`. Comprueba que `cabeza (Cola.vacia)` no se acepta fuera del módulo.

**Pista.** Una lista recibe las entradas por la cabeza y la otra entrega las salidas; cuando la de salida se acaba, se invierte la de entrada.

**Solución**

```
type 'a opcion = Nada | Algo of 'a

module type COLA = sig
  type 'a t
  val vacia : 'a t
  val encolar : 'a -> 'a t -> 'a t
  val sacar : 'a t -> ('a * 'a t) opcion
end

module Cola : COLA = struct
  type 'a t = 'a list * 'a list
  let vacia = ([], [])
  let encolar x q = (match q with | (e, s) -> (x :: e, s))
  let rec reversa xs acc = match xs with | [] -> acc | y :: r -> reversa r (y :: acc)
  let sacar q =
    match q with
    | (e, y :: s) -> Algo (y, (e, s))
    | (e, []) ->
      (match reversa e [] with
       | [] -> Nada
       | y :: s -> Algo (y, ([], s)))
end
```

Con tres `encolar` (1, 2, 3), `sacar` da `Algo (1, …)`: sale primero lo que entró primero. Fuera del módulo, `cabeza Cola.vacia` es un error de tipo porque `Cola.t` es abstracto.

**Ejercicio 14.5** ★★☆. Con los moldes `base` y `perro` de la sección 3, escribe `gato` que **redefina** `nombre` y que, en `saludar`, llame el saludo del padre y agregue « y maullo». ¿Qué da `(crear gato).saludar ()`?

**Pista**

`saludar` puede llamar `(base self).saludar ()`: ese `self` es el del gato, y por la recursión abierta el nombre será `"gato"`.

**Solución**

```
let gato self =
  { nombre = fun () -> "gato",
    saludar = fun () -> (base self).saludar () ^ " y maullo" }
```

El resultado es `"soy un gato y maullo"`: el saludo de `base` pide `nombre` por `self`, que es el gato, y devuelve `"gato"`.

**Ejercicio 14.6** ★★★. Sea `PorNegativo`, un módulo con la interfaz `CONTADOR` de la sección 4 y `t = int`, donde `crear () = 0`, `subir n = n - 1` y `leer n = 0 - n`. Demuestra que ningún cliente de primer orden distingue `PorNegativo` de `PorEntero`.

**Pista.** Define la relación $n \mathrel{R} m$ como $m = -n$ y comprueba las tres operaciones, como en el teorema.

**Solución.** Sea $n \mathrel{R} m$ si y solo si $m = -n$. Las tres operaciones conservan $R$: `crear`: $0 \mathrel{R} 0$ porque $0 = -0$. `subir`: si $m = -n$, entonces $m - 1 = -(n + 1)$, luego $(n + 1) \mathrel{R} (m - 1)$. `leer`: si $m = -n$, entonces $0 - m = n$, y los dos `leer` dan el mismo entero. Por inducción estructural sobre el cliente de primer orden, como en la demostración del teorema, los valores de tipo `t` quedan relacionados y los de tipo `int` quedan iguales. $\blacksquare$

## La idea clave

Un objeto es un registro de clausuras que comparten un entorno con estado, y su despacho es una búsqueda de campo. Las clases y los prototipos son dos maneras de reusar ese molde; la herencia es reusar campos pasando el mismo `self`, y la recursión abierta hace dinámico el despacho. Datos con `match` y objetos extienden un eje con facilidad y el otro con esfuerzo: es el problema de la expresión. Un módulo con interfaz esconde la representación con un tipo abstracto, y dos implementaciones relacionadas por una simulación son indistinguibles para el cliente. Una macro transforma el árbol antes de tipar, y es higiénica si renombra los ligadores de su plantilla. Los tres esconden un detalle detrás de una interfaz que no cambia. Con ellos Ceiba 1.0 está completo: su gramática, su tipado y su semántica son la entrada de Compiladores.

## Pruébate

### Pruébate

- **¿Qué es un objeto en Ceiba y por qué su estado está encapsulado?**
  Respuesta: Un registro de clausuras que comparten un entorno con una referencia; el estado vive en el entorno, que no se puede nombrar desde fuera.
- **¿En qué se parecen y en qué se distinguen las clases y los prototipos?**
  Respuesta: Ambos reusan comportamiento por una cadena de búsqueda; con clases hay un nivel aparte y con prototipos todo eslabón es un objeto que se puede cambiar en marcha.
- **¿Qué es la recursión abierta?**
  Respuesta: Que un método heredado que llama a otro mediante `self` ejecuta el del objeto que recibió el mensaje, no el de la clase donde está escrito.
- **¿Qué pide el problema de la expresión?**
  Respuesta: Extender los casos de un tipo y las operaciones sobre él sin recompilar lo existente y sin perder la comprobación de tipos.
- **¿Qué es la captura de variables en una macro y cómo la evita la higiene?**
  Respuesta: Que un nombre de la plantilla liga uno del programa; la higiene renombra los ligadores de la plantilla.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre herencia de implementación y subtipado, y por qué algunos lenguajes los separan?
   Pista: busca «inheritance is not subtyping Cook Hill Canning».
2. ¿Qué son las clases de tipos de Haskell y cómo responden al problema de la expresión?
   Pista: busca «type classes expression problem Haskell».
3. ¿Cómo funcionan los funtores de OCaml y para qué se usan en la biblioteca estándar (`Map.Make`)?
   Pista: busca «OCaml functors Map.Make Set.Make».
4. ¿Qué problema resuelve el modelo de «conjuntos de ámbitos» de Racket para las macros?
   Pista: busca «Racket binding as sets of scopes Flatt».

## Para saber más

### Para saber más

- [Herencia y la cadena de prototipos](https://developer.mozilla.org/es/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) · la documentación de MDN, en castellano
- [On Understanding Data Abstraction, Revisited](https://www.cs.utexas.edu/~wcook/Drafts/2009/essay.pdf) · el artículo de Cook (2009) sobre objetos y tipos abstractos, en inglés
- [The Expression Problem](https://homepages.inf.ed.ac.uk/wadler/papers/expression/expression.txt) · el texto de Wadler (1998), en inglés
- [Modules](https://ocaml.org/docs/modules) · el tutorial de módulos de OCaml, en inglés
- [Functors, en Real World OCaml](https://dev.realworldocaml.org/functors.html) · los funtores explicados con ejemplos, en inglés
- [Macros, en la guía de Racket](https://docs.racket-lang.org/guide/macros.html) · macros higiénicas en un lenguaje de la familia Scheme, en inglés
