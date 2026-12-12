---
titulo: "Continuaciones, control y concurrencia en el lenguaje"
curso: "Lenguajes de programación"
posicion: "Capítulo 13 de 14"
url: https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Continuaciones, control y concurrencia en el lenguaje

*Cada vez que un programa está a mitad de un cálculo, hay algo que «falta por hacer» con el resultado: sumarlo, devolverlo, pasarlo a la siguiente línea. Ese resto del cómputo es una **continuación**, y la máquina de control, entorno y continuación (CEK, por *control, environment, kontinuation*) del capítulo 7 ya la tenía, escondida en su pila de marcos. Este capítulo la saca a la luz y la trata como un valor: se puede pasar a una función (CPS, por *continuation-passing style*), guardar (`callcc`), reanudar más tarde (generadores) o repartir entre procesos (actores, *actors*, y canales, *channels*). Con una sola idea se explican excepciones, generadores, `async` y `await`, y los procesos de Erlang y de Go. Ceiba sube a la versión 0.9.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html.

El material de Computación está en proceso de curado: puede tener errores.

## La continuación: lo que falta por hacer

> **Imagínalo así.** Estás leyendo un libro y suena el teléfono. Antes de contestar pones un señalador en la página y una nota: «iba a subrayar este párrafo y luego pasar al capítulo siguiente». Esa nota es el **resto de tu tarea**. Cuando cuelgas, la lees y sigues exactamente donde ibas. Ahora imagina que pudieras fotocopiar la nota, entregarla a otra persona, guardarla en un cajón o usarla dos veces. Eso es una continuación: la nota de «lo que falta» convertida en un objeto que el programa puede manejar.

En `1 + 2 * 3`, cuando la máquina está calculando `2 * 3`, falta algo: sumarle 1 al resultado y entregarlo. Ese «falta» se escribe, con la notación de contextos del [capítulo 7](https://aaramirez.github.io/lenguajes-de-programacion/07-semantica-formal.html), como $1 + [\ ]$, donde $[\ ]$ es el hueco en el que llegará el valor.

**Definición 13.1** (continuación). La **continuación** (*continuation*) de una subexpresión $e$ dentro del programa $E[e]$ es la función $\lambda v.\,E[v]$: lo que el programa hace con el valor de $e$ hasta terminar. En la máquina CEK es la pila de marcos $\kappa$ que termina en $\textsf{mt}$, la continuación vacía.

La CEK ya construía continuaciones sin darles ese nombre: cada marco (`arg`, `fun`, `if`, `op-izq`, `op-der`, `let`) recuerda un trozo de «lo que falta», y el marco $\textsf{mt}$ dice «no falta nada: entrega el resultado». Lo nuevo de este capítulo es **mirar** esa pila y, después, **tocarla**.

*Diagrama: **El foco y lo que falta.** A la izquierda, en `1 + 2 * 3` el foco es `2 * 3`; lo que falta es sumarle el 1 ya calculado, y la pila CEK lo guarda en un marco `op-der(+, 1)` sobre `mt`. A la derecha, en un `fact 3` recursivo, la pila en el punto más profundo (`fact 0`) tiene tres marcos `op-der(*, ·)`: multiplicar por 1, por 2 y por 3. La continuación de `fact 0` es esa pila entera, y vaciarla es lo que hace el programa al volver de la recursión.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-1))

Tres ideas salen de aquí.

**La pila de llamadas es una continuación.** Cuando un programa llama una función recursiva, cada llamada pendiente deja un marco que dice «cuando vuelvas, multiplícame por $n$». No hay nada especial en la pila del procesador: es la continuación del programa, guardada con la disciplina de una pila porque casi siempre se usa una vez y en orden inverso.

**Una continuación se puede copiar sin costo.** En la CEK los marcos son inmutables y cada uno apunta al siguiente. «Guardar la continuación» es guardar **un puntero** al marco de arriba; los demás se comparten. Capturarla cuesta $O(1)$, y es lo que hace razonable todo lo que sigue.

**Quien tiene la continuación controla el flujo.** Si en lugar de «devolver» al marco de arriba un programa puede **elegir** qué continuación usar (la actual, una guardada, ninguna), tiene en las manos el `goto` del que hablaba Dijkstra, pero con las variables de cada punto de retorno intactas. Las excepciones, los generadores, `async` y los procesos cooperativos son esa elección con distintos nombres.

El capítulo recorre el camino en tres etapas, cada una más explícita que la anterior: pasar la continuación como argumento (CPS), capturarla (`callcc`), y repartirla entre varios procesos con un planificador (*scheduler*).

## Estilo de paso de continuaciones (CPS) y la transformación CPS

Un programa está en **estilo de paso de continuaciones** (*continuation-passing style*, CPS) si ninguna función **devuelve**: cada función recibe un parámetro más, la continuación $k$, y en lugar de retornar un valor $v$ llama a $k\ v$. Es lo que hace un mensajero que, en vez de volver a tu oficina con la respuesta, la lleva directamente a la persona que la necesita porque tú le dejaste su dirección.

El factorial, en directo y en CPS:

```
-- directo
let rec fact n = if n == 0 then 1 else n * fact (n - 1)
fact 3

-- en CPS (la salida del laboratorio de abajo)
let rec fact n k =
  if n == 0 then k 1 else fact (n - 1) (fun r -> k (n * r))

fact 3 (fun r1 -> r1)
```

Fíjate en qué pasó con la multiplicación pendiente. En el programa directo, `n * fact (n - 1)` deja un marco `op-der(*, n)` en la pila. En CPS, esa multiplicación es el cuerpo de la función `fun r -> k (n * r)`: «cuando llegue el resultado `r` de la llamada, multiplícalo por `n` y entrégaselo a `k`». El marco se convirtió en una **clausura** del capítulo 5, que vive en el montículo.

La transformación se define sobre el programa completo, una vez, y deja un programa equivalente. Sobre el cálculo lambda, con $[\![e]\!]\,k$ para «el código que calcula $e$ y entrega el valor a $k$», es (Plotkin, 1975):

$$
[\![x]\!]\,k = k\ x \qquad [\![\lambda x.\,e]\!]\,k = k\ (\lambda x.\,\lambda k'.\,[\![e]\!]\,k')
$$

$$
[\![e_1\ e_2]\!]\,k = [\![e_1]\!]\,(\lambda f.\,[\![e_2]\!]\,(\lambda v.\,f\ v\ k))
$$

Se lee así. Un valor se entrega a $k$ de una vez. Una función gana el parámetro $k'$ y su cuerpo se transforma con $k'$. En una aplicación hay que fijar un **orden de evaluación**: primero $e_1$, cuyo valor $f$ se pasa a la continuación que evalúa $e_2$, cuyo valor $v$ se pasa a la continuación que llama $f\ v\ k$. El orden quedó escrito en el programa; ya no depende de la estrategia del intérprete. Esa es una de las razones de que el CPS sea una herramienta de **semántica**: Reynolds (1972, 1993) lo usó para definir un lenguaje de orden superior con otro de primer orden, y Plotkin (1975) demostró que el CPS por valor simula la evaluación por valor y que el por nombre hace lo propio con la evaluación por nombre.

El `cpsPrograma` del laboratorio usa la variante «de una pasada» de Danvy y Filinski (1992, «Representing control»): no genera las clausuras administrativas (`fun x -> k x`), reparte los nombres `r`, `r1`, … para los resultados intermedios y, en un `if` con continuación grande, crea una función auxiliar para no duplicar el código de $k$ en las dos ramas.

*Diagrama: **La pila y la cadena de clausuras.** A la izquierda, el `fact 3` directo, con la pila de la CEK al llegar a `fact 0`: tres marcos `op-der(*, ·)` y `mt`. A la derecha, el mismo `fact 3` en CPS: ninguna llamada espera un resultado, así que no hay marcos. Las multiplicaciones pendientes están en cuatro clausuras en el montículo, `k0` a `k3`, cada una recordando a la anterior. Al llegar al caso base se llama `k3 1`, que llama `k2 (1 * 1)`, `k1 (2 * 1)` y `k0 (3 * 2)`, y entrega 6. Es la misma información con otro nombre.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-2))

La figura anticipa un resultado preciso. En un programa en CPS, **toda llamada de función está en posición de cola** (*tail position*): es lo último que hace la función que la contiene, porque lo que falta por hacer ya viajó dentro de $k$.

**Teorema 13.2** (el CPS no apila marcos). Sea $P$ el resultado de la transformación CPS de un programa de Ceiba. Entonces en cualquier ejecución de $P$ en la máquina CEK, la pila $\kappa$ tiene como máximo $c_P$ marcos, donde $c_P$ depende solo del **texto** de $P$ (de la profundidad de sus expresiones), no de la entrada ni del número de llamadas.

**Demostración · [Teorema 13.2](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#c13-prop-cola).** En $P$, el cuerpo de cada función y cada rama de un `if` es una **llamada** `f a k`, una aplicación de la continuación `k v`, o un `if`; los argumentos son **átomos**: variables, literales, funciones `fun …`, u operaciones entre átomos como `n - 1` y `n * r`. Sea $a$ la profundidad máxima de anidamiento de operaciones en un átomo de $P$. Evaluar un átomo empuja a lo más $a$ marcos (de operaciones o de llamadas a primitivas, como `op-izq` o `arg`) y los saca todos antes de seguir: no queda ninguno cuando llega el valor. Evaluar `f a k`, con `f` currificada (*curried*: recibe sus argumentos de uno en uno), mantiene a lo más 2 marcos (`arg` y `fun`) mientras se evalúa un átomo, hasta llegar a la regla `Beta`, que saca el último y entra al cuerpo con la **misma** $\kappa$ con la que empezó la llamada (por eso se llama llamada de cola: no deja nada atrás). El `if` empuja un marco que su regla `IfV` saca antes de entrar a la rama. Por inducción en los pasos, antes de cada llamada la pila es la misma con que empezó el programa, $\textsf{mt}$, y durante cada paso crece como máximo $a + 2$ marcos sobre ella. Entonces $c_P = a + 3$, contando $\textsf{mt}$. $\blacksquare$

∎

Con `fact 1000`, el programa directo alcanza una pila de 1002 marcos en la CEK del laboratorio y el CPS se queda en 3 (el valor desborda, porque los números de JavaScript son exactos solo hasta $2^{53}$, pero las pilas no dependen del valor). **Lo que no se ahorró** es la memoria: las 1000 clausuras `fun r -> k (n * r)` existen todas a la vez en el montículo, como se ve en la tercera curva del laboratorio. CPS no hace más barata la recursión: la **muda** de la pila al montículo, donde puede crecer hasta agotar la memoria en lugar de desbordar un límite fijo de la pila del lenguaje. Es el mismo argumento por el que los lenguajes con recursión de cola eliminada (Scheme lo exige en su estándar) no se desbordan con un bucle recursivo.

> **Laboratorio interactivo: Escribe una función de Ceiba y mira su versión con continuaciones explícitas**
>
> Elige un ejemplo o escribe el tuyo. A la izquierda queda el programa directo; a la derecha, su transformación CPS. Debajo, una figura con la altura de la pila de la CEK en cada paso: la pila del programa directo (azul), la del CPS (verde) y cuántas clausuras de continuación están vivas (naranja). Con `fact` la curva azul sube hasta $n$ y vuelve a bajar; la verde se queda en 3; y la naranja reproduce la azul. Con `cuenta` (recursión de cola) las tres son planas. La lectura de abajo confirma que los dos programas dan el mismo valor y cuenta los pasos y las clausuras creadas.
>
> Cada función recibe un parámetro más, la continuación (`k`, `k1`, …), y en lugar de devolver llama a `k`. Las variables `r`, `r1`, … son los resultados intermedios: cada `fun r -> …` es el trozo «lo que falta» de una llamada que dejó de estar en la pila. En la figura, la línea azul es la pila de marcos de la máquina CEK del programa directo; la verde, la del programa en CPS (siempre baja); la naranja, las clausuras de continuación vivas en el montículo, que reproducen la curva azul. Los números son los de JavaScript, exactos solo hasta 2^53: con `fact` de un *n* grande el valor sale `Infinity`, pero las pilas son las mismas.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-lab-1

## `call/cc` en Scheme y las continuaciones delimitadas

El CPS es una transformación que **tú** haces, o que hace un compilador. Scheme (Sussman y Steele, 1975) ofrece otra cosa: una función primitiva que **entrega la continuación actual** a un programa que no está en CPS. Se llama `call-with-current-continuation`, abreviada `call/cc`. En Ceiba 0.9 es `callcc`.

**Definición 13.3** (callcc)

`callcc f` llama a `f` con un argumento $k$, la **continuación actual** del `callcc`, empaquetada como una función de un argumento. Si $f$ devuelve un valor $v$ sin llamar a $k$, `callcc f` vale $v$. Si en algún momento se llama $k\ w$, la computación en curso **se abandona** y el programa sigue como si `callcc f` hubiera valido $w$.

En la CEK es casi gratuito. Con $\langle\kappa\rangle$ para el valor «continuación capturada» que guarda un puntero a una pila, las dos reglas nuevas son:

$$
\langle \texttt{callcc}\ f,\ \rho,\ \kappa \rangle \;\to\; \langle f\ \langle\kappa\rangle,\ \rho,\ \kappa \rangle \qquad\textsf{CallCC}
$$

$$
\langle w,\ \rho,\ \textsf{fun}(\langle\kappa'\rangle,\ \kappa) \rangle \;\to\; \langle w,\ \rho,\ \kappa' \rangle \qquad\textsf{Salta}
$$

`CallCC` toma la $\kappa$ actual **sin copiarla** (el puntero basta, porque los marcos son inmutables) y se la entrega a $f$ envuelta como valor. `Salta` es la regla de aplicar ese valor: **tira** la pila actual $\kappa$, con todo lo que estaba pendiente, e instala $\kappa'$. El valor $w$ llega a $\kappa'$ como si hubiera sido la respuesta del `callcc`.

*Diagrama: **`1 + callcc (fun k -> 10 + k 5)`, en tres paneles de la pila CEK.** ① Al llegar a `callcc`, la pila es `op-der(+, 1)` sobre `mt`; `callcc` guarda esa pila como $\kappa$ y se la pasa a la función como `k`. ② Dentro de la función hay un marco más, `op-der(+, 10)`, esperando el resultado de `k 5`. ③ Al llamar `k 5`, la máquina descarta la pila de ② (con su `op-der(+, 10)`) e instala $\kappa$: el 5 llega al `op-der(+, 1)` y el resultado es 6, no 16. El 10 nunca se suma. Sin la llamada a `k`, la función devolvería 10 y el resultado sería 11.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-3))

Dos usos clásicos, ambos en el laboratorio de la sección siguiente.

**Salida anticipada.** `suma_hasta_negativo` recorre una lista sumando; si ve un número negativo, quiere salir de **toda** la recursión, no solo de la llamada actual:

```
let rec suma_hasta_negativo xs salir =
  if es_vacia xs then 0
  else if cabeza xs < 0 then salir (-1)
  else cabeza xs + suma_hasta_negativo (cola xs) salir

callcc (fun salir -> suma_hasta_negativo [3, 4, -5, 6] salir)
```

El resultado es `-1`. Al llamar `salir (-1)`, la pila tenía dos marcos `op-der(+, ·)` (los de las sumas `3 + …` y `4 + …`); `Salta` los tira y entrega el `-1` directamente a la continuación del `callcc`. Sin `callcc`, habría que propagar un valor especial por cada nivel.

**Volver a entrar.** Como la continuación es un valor, se puede guardar y llamar **después** de que el `callcc` ya terminó. Un `let guardada = ref (fun x -> x)` y un `callcc (fun c -> (guardada := c; 1))` permiten que `!guardada 100` vuelva a ejecutar «lo que había después del `callcc`» con otro valor. En el laboratorio, `10 + callcc (…)` se evalúa con 1, luego 100, luego 200, y el programa termina con 210. Una continuación así se puede **reanudar muchas veces**, una propiedad que OCaml 5 sacrifica por rendimiento (el [capítulo 12](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html) lo mencionó).

Hay una trampa. La continuación captura **dónde** va el programa, no **qué valía** el almacén. Lo que se escribió con `:=` antes de llamar a $k$ **sigue escrito** al volver. Es lo que hace útil el ejemplo de re-entrada, que cuenta las veces con una `ref`, y la fuente de errores sutiles cuando se mezclan continuaciones reanudables con estado.

### Continuaciones delimitadas

`callcc` captura **todo** lo que falta, hasta el `mt` final. Por eso, llamar a $k$ nunca «regresa»: abandona la computación. Es poderoso y difícil de componer, porque una función que usa `callcc` por dentro puede cambiar el flujo de **todo** el programa que la llama.

Una **continuación delimitada** (*delimited continuation*) captura solo hasta un **delimitador** que tú pones. Felleisen (1988) propuso `prompt` y `control`; Danvy y Filinski (1990), `reset` y `shift`. `reset e` marca el límite, `shift k. e'` captura lo que falta hasta el `reset` más cercano y, a diferencia de $k$ de `callcc`, la continuación capturada se comporta **como una función** que devuelve su resultado y se puede componer.

Ya tienes un delimitador: el `handle` del capítulo 12. `perform Op v` captura los marcos desde el `perform` hasta el `handle` más cercano, y esa es la `k` de la cláusula. Es una continuación delimitada: llamar `k w` **vuelve** con el valor final del trozo reanudado, y por eso un manejador puede escribir `x + k ()` (suma el valor cedido más el resto). Los efectos algebraicos con manejadores profundos son, en este sentido, `shift` y `reset` con una interfaz tipada.

> **Laboratorio interactivo: Dos continuaciones a la vista: un generador que se pausa y un `callcc` que salta**
>
> Elige uno de los seis ejemplos. A la izquierda se ve la pila de marcos de la CEK, de arriba (lo próximo que se hará con el valor) hacia abajo. A la derecha, la continuación que acaba de capturar un `perform` o un `callcc`. En el primer ejemplo, el laboratorio hace de consumidor de un generador de primos: cada `perform Yield` sin manejador pausa la máquina, y «Seguir hasta el próximo Yield» reinstala la continuación guardada. Prueba «callcc: salir de una recursión» y mira cómo desaparecen los dos marcos `op-der`. Con «callcc: volver a una continuación» el programa vuelve a pasar por el mismo punto.
>
> A la izquierda, la pila de marcos de la máquina CEK, de arriba (lo próximo que se hará con el valor) hacia abajo. A la derecha, la continuación que `perform` o `callcc` acaba de capturar, tal como quedó: el generador la usa para seguir donde se detuvo. En el primer ejemplo el laboratorio hace de consumidor: cada `perform Yield` sin manejador pausa la máquina. En los demás, el propio programa trae el `handle`.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-lab-2

## Excepciones, generadores y corrutinas construidos con continuaciones

Con la continuación como valor, tres mecanismos que parecen distintos son el mismo.

**Excepciones.** `try e with h` es un `callcc` que guarda la continuación del `try`, y `raise v` es llamar a esa continuación con el manejador aplicado a $v$. El ejemplo de la salida anticipada ya es una excepción. Con una función auxiliar queda como un `try` normal:

```
let intentar cuerpo manejador =
  callcc (fun salir -> cuerpo (fun e -> salir (manejador e)))

intentar (fun lanzar -> 1 + lanzar 7) (fun e -> e * 2)     -- da 14
intentar (fun lanzar -> 1 + 2)        (fun e -> e * 2)     -- da 3
```

Si el cuerpo nunca llama a `lanzar`, vale lo que devuelva; si la llama con 7, se tira la suma pendiente `1 + …` y el resultado es `manejador 7`, o sea 14. La diferencia con las excepciones del [capítulo 12](https://aaramirez.github.io/lenguajes-de-programacion/12-estado-y-efectos.html) es que ahí el manejador **no** reanudaba el cuerpo; con efectos, puede hacerlo.

**Generadores.** Un generador es una función que **produce una sucesión de valores** y se detiene entre uno y otro, esperando que le pidan el siguiente. Python lo escribe con `yield`; en Ceiba 0.9 es el efecto `Yield` del capítulo 12:

```
effect Yield : int -> unit

let rec primos_desde n limite =
  if n > limite then ()
  else ((if es_primo n then perform Yield n else ()); primos_desde (n + 1) limite)
```

`primos_desde 2 30` sin manejador no produce una lista: cada vez que encuentra un primo hace `perform Yield n`, que **suspende** la función. Un manejador decide qué hacer con cada valor. Para recoger todos, `handle … with | return x -> 0 | Yield x k -> x + k ()` suma los primos hasta 30 y da 129. Para quedarse con el primero que pase de 20, `Yield x k -> if x > 20 then x else k ()` da 23: al no llamar a `k` se **abandona** el generador.

Lo más interesante es el estilo «dame el siguiente» (*pull*). El manejador guarda `k` en una `ref` y devuelve el valor **sin** reanudar; la siguiente vez que se le pide, reanuda con la `k` guardada:

```
let pendiente = ref (fun () -> (primos_desde 2 30; 0 - 1))

let siguiente () =
  handle !pendiente () with
  | return v -> v
  | Yield x k -> (pendiente := (fun () -> k ()); x)

let a = siguiente () in
  let b = siguiente () in
  let c = siguiente () in
  a + b * 10 + c * 100
```

Da 532: los tres primeros primos, 2, 3 y 5, con `a = 2`, `b = 3` y `c = 5`. Para que tipe, `siguiente ()` devuelve siempre un `int`: por eso el generador termina con `0 - 1`, una marca de «no hay más» (como `StopIteration` en Python). Cada `siguiente ()` instala un `handle` nuevo, llama a la continuación pendiente, que vuelve a poner los marcos del generador **dentro** de ese `handle`, y corre hasta el siguiente `Yield`. Como el `handle` es profundo, el valor que sale de una cláusula pasa también por el `return` de los `handle` anteriores; por eso es la identidad. Todo el «estado» del generador (en qué `n` va, qué falta hacer) es la continuación $k$.

*Diagrama: **Dos llamadas a `siguiente ()`, en un diagrama de secuencia.** Tres participantes: el consumidor, el `handle` (que vive dentro de `siguiente`) y el generador `primos_desde`. ① El consumidor llama a `siguiente ()`. ② El `handle` se instala y corre el generador. ③ El generador llega a `perform Yield 2`: la máquina captura los marcos hasta el `handle` y la cláusula guarda `k` en `pendiente`. ④ Se devuelve 2 al consumidor; el generador queda congelado, y su estado completo es `k`. ⑤ La segunda llamada instala otro `handle`. ⑥ Llama a `k ()`: vuelven los marcos y el generador sigue con `n = 3` (primo), 4 (no) y 5 (primo). ⑦ Llega a `perform Yield 5`, que se captura igual. ⑧ Se devuelve 5.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-4))

**Corrutinas.** Si dos funciones se ceden el control una a la otra, cada una guarda en una `ref` la continuación de la otra y la llama para pasar el turno, se tiene un par de **corrutinas** (*coroutines*), la forma simétrica de lo mismo. Es lo que ofrecen `yield` y `send` de Python, las funciones `function*` de JavaScript, las *fibers* de Ruby y las corrutinas de Kotlin. Un generador es una corrutina que solo cede hacia quien la llamó.

La proposición del capítulo, expresada en lo que acabas de ver: **excepciones, generadores y corrutinas son tres usos de capturar una continuación y llamarla (o no) más tarde**. Una excepción la llama una vez hacia afuera. Un generador la guarda y la llama una vez cuando se le pide. Una corrutina simétrica la llama cada una hacia la otra.

### Práctica (en la terminal): Un generador que se detiene y recuerda dónde iba

Vas a ver con Python que un generador **no** calcula todo de una vez: se detiene en cada `yield` y, cuando se le pide el siguiente, sigue exactamente donde iba. Se necesita Python 3.

Guarda este archivo como `gen.py`:

```
def primos(limite):
    for n in range(2, limite + 1):
        if all(n % d for d in range(2, int(n ** 0.5) + 1)):
            print("  genera", n)
            yield n

g = primos(30)
print("pido el primero")
print("recibí", next(g))
print("el consumidor hace otra cosa")
print("pido el segundo")
print("recibí", next(g))
```

Ejecútalo:

```
# Windows (PowerShell)
python gen.py

# macOS y Linux
python3 gen.py
```

1. Anota en qué orden aparecen «genera» y «recibí».
2. Agrega al final `print(list(g))` y ejecuta de nuevo.

**Qué observar:** ` genera 2` sale antes de `recibí 2`, y ` genera 3` solo aparece después de «pido el segundo»: entre las dos peticiones el generador no corrió, estaba congelado con su estado (el valor de `n` y el punto del bucle donde iba) guardado, lo mismo que el `k` guardado en `pendiente` de Ceiba. Con `print(list(g))` salen los primos que faltan, de 5 en adelante, porque el generador **siguió** en el 3 y no empezó de cero.

## `async` y `await` como transformación del lenguaje

Una operación lenta (leer un archivo, esperar la respuesta de un servidor) no debería detener todo el programa mientras tarda. La solución de JavaScript, de C#, de Python y de Rust es una **promesa** (*promise*, *future* o *task*): un valor que representa «un resultado que llegará» y que guarda la lista de continuaciones a ejecutar cuando llegue. Con promesas, la espera se escribe encadenando continuaciones:

```
function suma(): Promise<number> {
  return leer(1).then((a) =>
    leer(2).then((b) => a + b));
}
```

Cada `.then(k)` es CPS: «cuando la promesa tenga su valor, llama a `k`». Funciona, pero el programa se lee de adentro hacia afuera. `async` y `await` dejan escribirlo en estilo directo:

```
async function suma(): Promise<number> {
  const a = await leer(1);
  const b = await leer(2);
  return a + b;
}
```

**Definición 13.4** (await como transformación). El compilador reescribe cada función `async` a CPS sobre promesas: en un bloque, `await e; resto` se traduce a `e.then(v => resto)`, con `v` ligada a donde se usaba el valor de `await e`, y el resto de la función se mueve dentro de la continuación. El valor de la función es la promesa que resulta de toda la cadena.

*Diagrama: **De `async`/`await` a promesas y a una máquina de estados.** A la izquierda, la función con dos `await`. A la derecha, su traducción a `then` encadenados: cada `await` abre una continuación con el resto de la función, y `a` es una variable libre de la segunda. Abajo, los cuatro estados de la función: empieza y pide `leer(1)`, queda suspendida, se reanuda cuando la promesa 1 se cumple, se suspende de nuevo y termina con `a + b`. Lo que cada suspensión guarda es la continuación, como clausura con las variables locales.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-5))

La transformación es la misma que en CPS, con una ganancia práctica y una restricción. La ganancia: mientras `suma` espera, no hay ningún hilo bloqueado, y el bucle de eventos (*event loop*: el ciclo que atiende los resultados que van llegando) atiende otras cosas. La restricción: `await` solo puede aparecer dentro de una función `async`, porque solo ellas se compilan a CPS, y por eso la «contagia»: la función que llama a una `async` y quiere esperar su resultado debe ser, a su vez, `async`.

Un programa de TypeScript de 25 líneas muestra las dos versiones corriendo y **el orden** en que ocurren las cosas. Con `espera(ms, v)` que devuelve una promesa que se cumple con `v` tras `ms` milisegundos:

```
console.log("antes");
suma().then((r) => console.log("suma dio", r));
console.log("después");
```

imprime `antes`, luego `suma: empieza`, luego `después`: la función `async` corre **sincrónicamente hasta su primer `await`** y solo entonces devuelve el control. El resto (`suma: reanuda con a = 1`) llega más tarde, cuando se cumple la promesa. Es la continuación guardada y reanudada, como el `siguiente ()` de la sección anterior, con el bucle de eventos haciendo de manejador.

### Práctica (en la terminal): `await` y su traducción a promesas

Vas a correr una función `async` y su traducción a mano con `then`, y ver que hacen lo mismo y en el mismo orden. Necesitas Node.js 23.6 o posterior (en 22.6 a 23.5 agrega `--experimental-strip-types`; en versiones anteriores, pega el programa en el *playground* de TypeScript).

Guarda este archivo como `async_demo.ts`:

```
const espera = (ms: number, v: number): Promise<number> =>
  new Promise((res) => setTimeout(() => res(v), ms));

async function suma(): Promise<number> {
  console.log("  suma: empieza");
  const a = await espera(20, 1);
  console.log("  suma: reanuda con a =", a);
  const b = await espera(10, 2);
  console.log("  suma: reanuda con b =", b);
  return a + b;
}

function sumaCPS(): Promise<number> {
  console.log("  sumaCPS: empieza");
  return espera(20, 1).then((a) => {
    console.log("  sumaCPS: reanuda con a =", a);
    return espera(10, 2).then((b) => {
      console.log("  sumaCPS: reanuda con b =", b);
      return a + b;
    });
  });
}

console.log("antes");
suma().then((r) => console.log("suma dio", r));
console.log("después");
sumaCPS().then((r) => console.log("sumaCPS dio", r));
```

Ejecútalo:

```
# Windows (PowerShell), macOS y Linux
node async_demo.ts
```

1. Anota el orden de las primeras cuatro líneas.
2. En `sumaCPS`, cambia `espera(20, 1)` por `espera(5, 1)` y ejecuta de nuevo.

**Qué observar:** las primeras líneas son `antes`, ` suma: empieza`, `después` y ` sumaCPS: empieza`: cada función corre hasta su primera espera y devuelve el control, y recién entonces sigue el programa principal. Las dos versiones producen el mismo valor, 3, y las mismas líneas de «reanuda», porque son la misma continuación escrita de dos maneras. Con `espera(5, 1)`, `sumaCPS` termina antes que `suma` aunque empezó después, porque su primera promesa se cumple antes: el orden de los finales lo decide el bucle de eventos, no el orden en que se escribió.

## Concurrencia como característica del lenguaje: hilos, actores (Erlang) y canales (CSP, Go)

Todo lo anterior ocurre con **un solo** hilo de control. Muchos programas necesitan varios a la vez: atender mil conexiones, calcular mientras se espera un disco. Hay tres respuestas, y la tercera sale de la continuación.

**Hilos con memoria compartida** (*threads*). Varios flujos de ejecución leen y escriben las **mismas** celdas, y el sistema operativo los interrumpe cuando quiere. Es el modelo de C, Java y los hilos del [capítulo 4 de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/04-hilos.html). Su problema es el del capítulo 12 multiplicado: dos hilos que hacen `c := !c + 1` pueden perder una cuenta, y se resuelve con candados (*locks*, [capítulo 6 de Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/06-sincronizacion.html)), que a su vez producen interbloqueos.

**Actores** (Hewitt, 1973). Cada proceso tiene su **propio estado, que nadie más toca**, y se comunica solo enviando mensajes a un **buzón** (una cola). No hay celdas compartidas, y por eso no hay carreras de datos (*data races*: dos procesos que tocan la misma celda sin orden). Es el modelo de Erlang (Armstrong), que sostiene centrales telefónicas con procesos de unos cientos de bytes, y de Akka y Elixir.

**Canales** (CSP, *Communicating Sequential Processes*; Hoare, 1978). Los procesos se comunican por **canales** nombrados: `enviar c v` y `recibir c`. Si el canal **no tiene cola**, enviar y recibir se **encuentran** (*rendezvous*): el que llega primero espera al otro. Es el modelo de Go (`ch <- v` y `<-ch`), de Clojure `core.async` y de Rust con `std::sync::mpsc::sync_channel(0)`; el `channel` común de Rust es el otro modelo, asíncrono y con cola.

Ceiba 0.9 tiene las piezas de los dos últimos, con cuatro primitivas:

| Forma | Qué hace |
|---|---|
| `spawn f` | crea un **proceso** nuevo que ejecuta `f ()`, y sigue sin esperarlo |
| `canal ()` | crea un canal nuevo |
| `enviar c v` | pone `v` en el canal `c` (si el canal no tiene cola, espera a que alguien reciba) |
| `recibir c` | saca un valor de `c`; si no hay, el proceso se **bloquea** hasta que llegue uno |

Cada proceso es una **máquina CEK completa**: su control, su entorno, **su propia continuación**. `spawn` crea otra CEK que comparte el almacén. Un **planificador** guarda una cola de procesos listos; elige uno, le da un **turno** de $q$ pasos de máquina y lo devuelve al final de la cola, o lo aparta si pidió `recibir` en un canal vacío. Cuando alguien envía a ese canal, el proceso bloqueado vuelve a la cola de listos con el valor ya entregado. Y si todos están bloqueados y ninguno puede avanzar, la máquina informa **interbloqueo** (*deadlock*).

Aquí está la conexión con el resto del capítulo: **un proceso bloqueado es una continuación guardada**, igual que un generador suspendido. El planificador es el manejador de un efecto «cede el control».

*Diagrama: **Dos modelos de canal.** A la izquierda, el canal con cola (actores): el productor envía 1, 2 y 3 sin esperar; los mensajes quedan en el canal como `[1, 2, 3]`; el consumidor, cuando llega a `recibir`, los saca en ese orden. A la derecha, el canal sin cola (CSP, Go): `enviar 1` bloquea al productor, con su continuación guardada en el canal, hasta que el consumidor llega a `recibir`; entonces los dos siguen. Nada se acumula. Abajo, el planificador reparte turnos de pasos de máquina entre los procesos; el interbloqueo nace cuando un proceso espera algo que nadie va a hacer.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-6))

Un productor y un consumidor en Ceiba 0.9:

```
let c = canal ()

let productor = spawn (fun () ->
  let rec ir n =
    if n > 12 then enviar c 0
    else ((if es_primo n then enviar c n else ()); ir (n + 1))
  in ir 2)

let rec consumir suma =
  let x = recibir c in
  if x == 0 then suma else consumir (suma + x)

consumir 0
```

El productor envía los primos de 2 a 12 y un 0 de cierre; el consumidor suma lo que llega y devuelve 28 (2 + 3 + 5 + 7 + 11). La figura siguiente sigue, con un canal sin cola, un `spawn`, dos `enviar` y dos `recibir`.

*Diagrama: **El canal sin cola, en un diagrama de secuencia.** Participantes: el consumidor (`main`), el canal `c` y el productor creado con `spawn`. ① `spawn` crea al productor, que corre aparte. ② El consumidor hace `recibir c` y, como el canal está vacío, se bloquea: su continuación queda guardada en el canal. ③ El productor hace `enviar c 2`: ④ el canal entrega el 2 al consumidor y lo despierta. ⑤ El productor hace `enviar c 3` y nadie espera: se bloquea. ⑥ El consumidor hace `recibir c`, ⑦ recibe el 3 y ⑧ el canal despierta al productor. Quien llega primero espera al otro (*rendezvous*); con cola, el ⑤ no bloquearía.* ([ver el diagrama](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-diagrama-7))

**Con cualquier turno** $q$ y con cualquiera de los dos tipos de canal el resultado es 28. Lo que cambia es **cuándo** se bloquea cada uno: con $q = 1$ los procesos se alternan en cada paso y el laboratorio muestra 274 eventos, con $q = 40$ solo 26.

Con dos productores sobre el mismo canal, la cosa cambia:

```
let p1 = spawn (fun () -> (enviar c 1; enviar c 2; enviar c 3))
let p2 = spawn (fun () -> (enviar c 10; enviar c 20; enviar c 30))
```

Con canal con cola y $q = 1$, el consumidor recibe `1, 10, 2, 20, 3, 30`; con $q = 40$, `1, 2, 3, 10, 20, 30`. Dos órdenes distintos con el mismo programa: la mezcla depende del planificador (y del tipo de canal: sin cola y con $q = 40$, el laboratorio da `1, 2, 10, 3, 20, 30`). Lo que **no** cambia es el orden dentro de cada productor: en ambos casos 1 llega antes que 2, y 2 antes que 3. Eso es una propiedad del canal, no una casualidad.

**Teorema 13.5** (orden por emisor). En un canal con cola, si un mismo proceso ejecuta `enviar c a` y más tarde `enviar c b`, entonces cualquier proceso que reciba ambos valores recibe $a$ **antes** que $b$, sea cual sea el planificador y cuántos otros procesos envíen o reciban en $c$.

**Demostración · [Teorema 13.5](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#c13-prop-fifo).** El canal es una cola: `enviar` agrega al **final** y `recibir` quita del **principio**, y las dos operaciones se hacen en un solo paso de máquina, sin que ningún otro proceso pueda intercalarse dentro de él. Un mismo proceso ejecuta sus pasos en el orden de su continuación, así que `enviar c a` ocurre antes que `enviar c b`: $a$ entra a la cola antes que $b$. Como los elementos salen en el orden en que entraron, y otros emisores solo agregan valores **detrás** de los que ya estaban, $a$ sale antes que $b$. $\blacksquare$

∎

El interbloqueo también se ve:

```
let a = canal ()
let b = canal ()

let p = spawn (fun () -> enviar b (recibir a))

recibir b
```

`main` espera algo en `b`; el proceso `p` espera algo en `a` antes de enviar a `b`. Nadie va a enviar nunca a `a`. En cuanto los dos están bloqueados, el planificador ve que la cola de listos está vacía y termina con «interbloqueo». Es el mismo problema que los candados cruzados del capítulo 6 de Sistemas operativos, visible aquí como una espera circular entre canales.

> **Laboratorio interactivo: Dos procesos de Ceiba que se pasan mensajes por un canal: avanza el planificador paso a paso**
>
> Elige un ejemplo y el tipo de canal (con cola o sin cola). El diagrama de secuencia dibuja cada `spawn`, `enviar`, `recibir`, bloqueo y despertar, en el orden en que ocurren. «Un paso del planificador» avanza un turno; «Hasta el próximo evento» salta al siguiente mensaje. Con el productor y el consumidor prueba $q = 1$ y $q = 40$: el 28 no cambia, el número de turnos sí. Con «dos productores» observa cómo cambia el orden de los mensajes con el turno y con el tipo de canal. Con el ejemplo del interbloqueo, mira cómo termina.
>
> Cada proceso es una máquina CEK con su propia pila de marcos, es decir, su propia continuación. El planificador elige quién corre, le da un número de pasos (el turno) y, si el proceso espera en `recibir` o en `enviar`, guarda su continuación y pasa a otro. Cambia los pasos por turno y el tipo de canal, y mira cómo cambia el orden de los mensajes y los momentos en que los procesos esperan. Termina todo cuando termina `main`.
>
> Se usa en la página: https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#13-lab-3

## Los modelos de concurrencia en un servidor están en Backend y APIs

El capítulo describió la concurrencia **dentro del lenguaje**: qué primitivas tiene y qué significan en la máquina. Un servidor real elige entre ellas con otras preguntas: ¿cuántos procesos?, ¿se comparte un hilo por conexión o un bucle de eventos para todas?, ¿qué pasa cuando se cae una de las partes? Eso pertenece a otro curso.

- **[Backend y APIs, capítulo 3: concurrencia](https://aaramirez.github.io/backend/03-concurrencia.html).** Hilos por petición, bucle de eventos (el de `async`/`await` de arriba), actores y colas, con sus costos en un servidor.
- **[Sistemas operativos, capítulo 4: hilos](https://aaramirez.github.io/sistemas-operativos/04-hilos.html).** Qué es un hilo para el sistema operativo, qué cuesta cambiar de uno a otro y en qué se parece al planificador de Ceiba.

> **Un caso real.** Un equipo de una aplicación de reservas de la región confirmaba cada reserva consultando, una tras otra, la disponibilidad, la tarifa y el medio de pago. Con llamadas bloqueantes, cada confirmación retenía un hilo mientras esperaba, y en las horas pico el servicio se quedaba sin hilos. La reescritura con `async` y `await` no cambió el orden de las consultas ni lo que tardaba cada una: cambió que, mientras una esperaba, el hilo atendía otra reserva. El equipo notó además que el error de una consulta aparecía lejos de la función que había empezado la operación, porque la pila de llamadas ya no la contenía: la continuación estaba en el montículo y no en la pila.

> **En la práctica.** **Dónde vive esto.** El CPS es la forma intermedia de varios compiladores de lenguajes funcionales (Appel lo usó en *Standard ML of New Jersey*, SML/NJ) y la técnica con que se implementan los `then` de las promesas. `async` y `await` en C#, JavaScript, Rust y Python se compilan a una máquina de estados que guarda las variables locales entre las esperas. Las `function*` y el `yield` de Python y JavaScript son generadores del mismo tipo. Los actores son el modelo de Erlang y de Elixir, base de sistemas de mensajería y de telefonía con millones de procesos ligeros, y los canales son el núcleo de la concurrencia de Go. En el nivel de las bibliotecas, la mayoría de los marcos de aplicaciones web de hoy mezclan los tres modelos: un bucle de eventos, tareas asíncronas y colas de mensajes.

## Ejercicios

**Ejercicio 13.1** ★☆☆. Transforma a CPS, a mano, el programa `let h x = x * 2`, `let g x = x + 1` y `h (g 4)`. ¿Qué continuación recibe `g`, y qué valor entrega al final?

**Pista.** Una función en CPS recibe un parámetro más, `k`, y en lugar de devolver `v` llama a `k v`. La llamada `h (g 4)` se hace en dos pasos: primero `g 4`, y su continuación llama a `h` con el resultado.

**Solución**

`let h x k = k (x * 2)` y `let g x k1 = k1 (x + 1)`. El programa principal es `g 4 (fun r -> h r (fun r1 -> r1))`. La continuación que recibe `g` es `fun r -> h r (fun r1 -> r1)`: «con el resultado de `g`, llama a `h` y entrega su resultado a la continuación final». La evaluación da `g 4 → 5`, luego `h 5 → 10`, y el valor entregado al final es 10, igual que el programa directo. Es exactamente lo que imprime el laboratorio.

**Ejercicio 13.2** ★☆☆. Evalúa `callcc (fun k -> 1 + k 2) * 10`. Escribe la continuación que captura `callcc` y di qué pasa con el `1 + …`.

**Pista.** El `callcc` está a la izquierda de `* 10`. ¿Qué marco de la CEK queda esperando el valor del `callcc`?

**Solución.** La continuación capturada es `op-izq(*, 10)` sobre `mt`, o sea «multiplicar por 10 y entregar». La función evalúa `1 + k 2`: primero necesita `k 2`, y al llamarlo la regla `Salta` tira el marco pendiente `op-der(+, 1)` e instala la continuación capturada con el 2: `2 * 10 = 20`. El `1 + …` nunca se hace. Por eso el resultado es 20 y no 30.

**Ejercicio 13.3** ★★☆. Traduce a mano a promesas con `then` la función `async function f() { const a = await g(); const b = await h(a); return a + b; }`. ¿Qué variable es libre en la segunda continuación?

**Pista.** Cada `await e; resto` es `e.then(v => resto)`. El `resto` del primer `await` contiene al segundo.

**Solución**

`function f() { return g().then((a) => h(a).then((b) => a + b)); }`. En la primera continuación, `(a) => …`, `a` es el parámetro. En la **segunda**, `(b) => a + b`, la `a` es una variable libre: viene de la continuación de afuera, y la clausura tiene que guardarla. Eso es lo que «recuerda» una función `async` suspendida en una máquina de estados.

**Ejercicio 13.4** ★★☆. Escribe en Ceiba 0.9 un `main` y un proceso creado con `spawn` que se interbloqueen con dos canales, porque cada uno **recibe primero** lo que el otro iba a enviar. Después arréglalo cambiando solo el orden de dos líneas del proceso, sin tocar su contenido.

**Pista.** Si `main` hace `recibir a` y después `enviar b`, y `p` hace `recibir b` y después `enviar a`, ¿quién envía primero?

**Solución**

```
let a = canal ()
let b = canal ()
let p = spawn (fun () ->
  recibir b;
  enviar a 1;
  ())
let x = recibir a in (enviar b 2; x)
```

El proceso `p` espera algo en `b` y `main` espera algo en `a`, y ninguno ha enviado todavía: el planificador informa interbloqueo. Para arreglarlo, que `p` envíe antes de recibir: se intercambian las líneas `recibir b;` y `enviar a 1;` (el `; ()` final hace que el cuerpo devuelva `unit`, como pide `spawn`). Ahora `main` recibe el 1 de `a`, envía 2 a `b`, `p` lo recibe y el programa termina con 1: se rompió la espera circular. La regla general es la de los candados: si todos esperan en el mismo orden no hay ciclo, y alguien tiene que romperlo enviando primero.

**Ejercicio 13.5** ★★★. Demuestra que, para **un** emisor y **un** receptor, el canal con cola y el canal sin cola entregan los mismos valores en el mismo orden, aunque los procesos se bloqueen en momentos distintos.

**Pista.** Usa la proposición [Teorema 13.5](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#c13-prop-fifo) y piensa qué cambia, y qué no, cuando `enviar` espera a un receptor.

**Solución.** Con un solo emisor, la secuencia de valores enviados $v_1, v_2, \dots$ queda fijada por el programa del emisor, y no depende del planificador ni del tipo de canal. Con cola, la proposición [Teorema 13.5](https://aaramirez.github.io/lenguajes-de-programacion/13-continuaciones-y-concurrencia.html#c13-prop-fifo) asegura que el receptor los saca en ese orden. Sin cola, el envío de $v_i$ solo termina cuando el receptor hace su $i$-ésimo `recibir`, y entrega justamente $v_i$, porque el emisor no puede empezar el envío de $v_{i+1}$ antes de terminar el de $v_i$. En ambos casos el receptor ve $v_1, v_2, \dots$. Cambian los **momentos** en que cada uno espera (con cola, el emisor puede adelantarse), no la sucesión de valores.

**Ejercicio 13.6** ★★★. Usa `intentar`, definido con `callcc`, para escribir `dividir_o` que devuelva `-1` cuando el divisor es 0, sin preguntar por 0 antes de dividir en el llamador. ¿Qué diferencia hay con una excepción de Java o de Python, y qué pasaría si se llamara a `lanzar` **después** de que `intentar` terminó?

**Pista.** La continuación se captura al entrar a `intentar` y vale mientras se guarde. ¿Qué pasa con el cuerpo si se vuelve a entrar con ella más tarde?

**Solución**

`let dividir_o a b = intentar (fun lanzar -> if b == 0 then lanzar 0 else a / b) (fun e -> -1)` devuelve `a / b` si `b` no es 0 y `-1` en otro caso (`dividir_o 10 2 + dividir_o 7 0 * 100` da $5 + (-1)(100) = -95$). Una excepción de Java o de Python es una continuación de **un solo uso**, hacia afuera y válida solo mientras el `try` esté activo. Con `callcc`, la `lanzar` es un valor que puede sobrevivir al `intentar`: si se guarda y se llama después, **vuelve a entrar** al punto donde se llamó a `intentar` y su resultado se calcula otra vez, con un valor nuevo. Es la diferencia entre una salida y un salto. La mayoría de los lenguajes recortó el poder del `callcc` a la salida, que es lo que se puede razonar.

## La idea clave

La **continuación** de una subexpresión es «lo que falta por hacer con su valor», y en la máquina CEK es la pila de marcos. Si se trata como un valor, un mismo mecanismo explica lo que parecen herramientas separadas. Pasada como argumento es el **CPS**: ninguna función devuelve, todas las llamadas son de cola y la pila queda acotada por el texto del programa, porque los marcos se mudan a clausuras en el montículo. Capturada con `callcc` es una copia de un puntero, y llamarla tira la pila actual y reinstala la guardada: excepciones, salidas anticipadas y vueltas a un punto. Capturada hasta un `handle` es una continuación delimitada: con ella un generador se congela en cada `perform Yield` y se reanuda con el `k` guardado, y `await` es lo mismo con un bucle de eventos de manejador. Y varios procesos son varias CEK con su propia continuación y un planificador que los turna; un proceso bloqueado en un canal es una continuación guardada, y los mensajes de un mismo emisor llegan en orden. Los modelos de hilos, de actores y de canales difieren en qué se comparte, no en esa mecánica.

## Pruébate

### Pruébate

- **¿Qué es la continuación de una subexpresión?**
  Respuesta: Lo que falta por hacer con su valor hasta que termina el programa: una función $\lambda v.\,E[v]$ del hueco al resultado. En la máquina CEK es la pila de marcos, que termina en la continuación vacía `mt`.
- **¿Por qué un programa en CPS no desborda la pila aunque la recursión sea profunda?**
  Respuesta: Porque todas sus llamadas están en posición de cola y lo que falta por hacer viaja en el argumento `k`, no en marcos. La pila de la CEK queda acotada por el texto del programa. La memoria no desaparece: pasa a las clausuras `k` del montículo.
- **¿Qué hace `callcc` y por qué es barato en la CEK?**
  Respuesta: Entrega al programa la continuación actual como una función. Es barato porque los marcos son inmutables y están compartidos: capturar es guardar un puntero. Llamar a esa función tira la pila actual y reinstala la guardada.
- **¿En qué se parecen y en qué se diferencian `callcc` y `handle`/`perform`?**
  Respuesta: Ambos capturan la continuación. `callcc` la captura entera, hasta `mt`, así que llamarla nunca regresa. `perform` la captura hasta el `handle` más cercano (delimitada), y llamar a `k` vuelve con el resultado del trozo reanudado.
- **¿Qué guarda una función `async` cuando se suspende en un `await`?**
  Respuesta: La continuación: el código que sigue al `await` y las variables locales que usa, como una clausura. El compilador la traduce a una cadena de `then` o a una máquina de estados; el bucle de eventos la llama cuando la promesa se cumple.
- **¿Qué garantiza un canal con cola sobre el orden de los mensajes?**
  Respuesta: Que los mensajes de un mismo emisor llegan en el orden en que los envió, sea cual sea el planificador. El orden **entre** emisores distintos no está garantizado y depende del turno de cada proceso.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo implementan OCaml 5, Racket o Scala las continuaciones delimitadas, y qué cuesta copiar o reanudar la pila al capturar?
   Pista: busca «OCaml 5 effects fibers implementation» o «Racket continuations implementation».
2. ¿Qué es la conversión CPS en un compilador y por qué la usó SML/NJ en lugar de una pila?
   Pista: busca «Compiling with Continuations Appel».
3. ¿Qué diferencia hay entre «hilos verdes», corrutinas con pila (*stackful*) y corrutinas sin pila (*stackless*), como las `async` de Rust?
   Pista: busca «stackful vs stackless coroutines».
4. ¿Qué problema tiene el modelo de actores con un buzón sin límite, y cómo lo resuelve Erlang?
   Pista: busca «Erlang mailbox backpressure supervisor».
5. ¿Qué es un interbloqueo en Go y cómo lo detecta el *runtime*?
   Pista: busca «all goroutines are asleep deadlock Go».

## Para saber más

### Para saber más

- [Continuation-passing style en Wikipedia](https://en.wikipedia.org/wiki/Continuation-passing_style) · la transformación CPS, con ejemplos en Scheme y Haskell, en inglés
- [Continuation en Wikipedia](https://en.wikipedia.org/wiki/Continuation) · call/cc, continuaciones delimitadas y generadores, en inglés
- [Communicating sequential processes en Wikipedia](https://en.wikipedia.org/wiki/Communicating_sequential_processes) · el modelo de Hoare (1978) que inspira los canales de Go, en inglés
- [La declaración async function](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/async_function) · async, await y su relación con las promesas en JavaScript, en español
- [Concurrent Programming in Erlang](https://www.erlang.org/doc/system/conc_prog.html) · procesos, mensajes y buzones en la documentación de Erlang, en inglés
