---
titulo: "Tabla de contenido"
curso: "Lenguajes de programación"
url: https://aaramirez.github.io/lenguajes-de-programacion/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 14 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/lenguajes-de-programacion/temario.html.

El material de Computación está en proceso de curado: puede tener errores.

## Parte 1 · Qué es un lenguaje

Un lenguaje es una sintaxis más un significado. Aquí nace Ceiba como una calculadora con árbol sintáctico y su primer intérprete.

### 01. Un lenguaje es un acuerdo: sintaxis, semántica y pragmática

Qué define a un lenguaje, por qué hay tantos y el plan para diseñar Ceiba desde cero.

- Sintaxis, semántica y pragmática: qué se escribe, qué significa y cómo se usa
- Especificación e implementación: el lenguaje no es su intérprete
- Historia en ideas: Fortran, Lisp, ALGOL 60, Simula, ML, Smalltalk, Haskell y Rust
- «The Next 700 Programming Languages» (Landin, 1966): pocas ideas, muchas combinaciones
- Panorama de paradigmas y tipado: qué resuelve cada uno, antes de definirlos con precisión
- Ceiba: el lenguaje que se diseña en este curso y se compila en Compiladores
- `primos.ceiba`: el programa que acompaña al curso

**Laboratorios**

- El REPL de Ceiba terminado: escribe expresiones y mira el árbol, el tipo y el valor, para ver a dónde se llega
- El mismo programa en cinco lenguajes y en Ceiba: marca qué decisión de diseño cambia en cada uno

**La idea clave:** Un lenguaje se define por su sintaxis y su semántica; el intérprete y el compilador son solo implementaciones.

### 02. Sintaxis concreta y abstracta

Gramáticas en BNF, ambigüedad, precedencia y el árbol de sintaxis abstracta que usa todo el curso.

- Del texto al árbol: la sintaxis concreta y la abstracta
- BNF y EBNF: escribir la gramática de Ceiba
- Ambigüedad: `1 - 2 - 3` y el `else` colgante
- Precedencia y asociatividad
- El árbol de sintaxis abstracta como tipo de datos algebraico
- Azúcar sintáctica: lo que se traduce antes de interpretar
- Las gramáticas libres de contexto están en Teoría de la computación; cómo se construye un analizador, en Compiladores

**Laboratorios**

- Escribe una expresión de Ceiba y mira su árbol sintáctico abstracto dibujado al lado
- Cambia la asociatividad y la precedencia de los operadores en la gramática y mira cómo cambia el árbol de `1 - 2 * 3 - 4`

**La idea clave:** Se razona sobre árboles, no sobre texto: la sintaxis abstracta es el objeto de estudio de todo lo que sigue.

### 03. El primer intérprete: evaluar por recursión estructural

Ceiba como calculadora: valores, un evaluador recursivo y la semántica de paso grande escrita como reglas.

- Valores y expresiones: lo que se calcula y lo que ya está calculado
- Un evaluador por recursión estructural sobre el árbol
- Booleanos, condicionales y errores en tiempo de ejecución
- Reglas de inferencia: la semántica de paso grande (natural)
- Derivaciones: la evaluación como un árbol de pruebas
- Demostrar por inducción estructural que la evaluación es determinista

**Laboratorios**

- Evalúa una expresión de Ceiba paso a paso y mira el árbol de derivación que se construye regla por regla
- Agrega un operador nuevo a Ceiba (su regla y su caso en el intérprete) y pruébalo en vivo

**La idea clave:** Un intérprete es una función recursiva sobre el árbol, y cada caso es una regla de la semántica.

## Parte 2 · Nombres, funciones y significado

Ceiba gana variables, funciones y recursión. Con eso aparecen las preguntas centrales: qué significa un nombre, qué es una función y en qué orden se evalúa.

### 04. Ligaduras, entornos y alcance

`let`, variables libres y ligadas, sustitución y entornos, y la diferencia entre alcance estático y dinámico.

- `let` en Ceiba: ligar un nombre a un valor
- Variables libres y ligadas
- Sustitución y la captura de variables
- Entornos: sustituir de manera perezosa
- Alcance estático (léxico) y alcance dinámico: Lisp antiguo, Emacs Lisp y Perl
- Ocultamiento de nombres e índices de De Bruijn

**Laboratorios**

- Diagrama de entornos: ejecuta un programa de Ceiba y mira cómo se apilan y encadenan los marcos
- Un interruptor entre alcance estático y dinámico: el mismo programa da dos resultados distintos

**La idea clave:** El alcance estático permite saber a qué se refiere un nombre leyendo el código, sin ejecutarlo.

### 05. Funciones de primera clase y clausuras

Funciones como valores, clausuras que recuerdan su entorno, recursión y funciones de orden superior.

- Funciones como valores: pasarlas, devolverlas y guardarlas
- La clausura: código más el entorno donde nació
- Recursión: `letrec` y el entorno circular
- Funciones de orden superior: `map`, `filter` y `fold` escritas en Ceiba
- `primos.ceiba` con `filter` y una clausura
- El problema de los *funarg*: por qué las clausuras obligan a guardar entornos en el montículo

**Laboratorios**

- Crea un contador con una clausura y mira el entorno que captura, vivo después de que la función terminó
- `primos.ceiba` en el intérprete: sigue cada llamada a `filter` y la clausura que recibe

**La idea clave:** Una clausura es código más entorno: así una función lleva consigo los nombres que usaba.

### 06. El cálculo lambda

Tres reglas que bastan para computar todo: reducción β, codificaciones de Church y el teorema de Church-Rosser.

- Alonzo Church (1936): variables, abstracción y aplicación
- Conversión α y reducción β
- Formas normales y términos que no terminan: Ω
- Codificaciones de Church: booleanos, números y pares hechos con funciones
- Recursión sin nombres: el combinador Y
- El teorema de Church-Rosser: la confluencia, con la demostración por reducción paralela
- Ceiba como cálculo lambda con azúcar

**Laboratorios**

- Un reductor de cálculo lambda: elige qué redex reducir y mira cómo el término cambia paso a paso
- Aritmética de Church: suma y multiplica números escritos como funciones y mira la reducción completa

**La idea clave:** Todo lenguaje funcional es cálculo lambda más azúcar: las tres reglas bastan para computar.

### 07. Semántica formal: operacional, denotacional y axiomática

Tres maneras de decir con precisión qué significa un programa, y cuándo conviene cada una.

- Semántica de paso pequeño (estructural, Plotkin 1981) frente a la de paso grande
- Máquinas abstractas: la máquina CEK que ejecuta Ceiba
- Semántica denotacional (Scott y Strachey): el significado como función matemática
- Recursión como punto fijo: el teorema de Kleene y las aproximaciones sucesivas
- Semántica axiomática: tripletas de Hoare en una línea (la verificación está en Lógica simbólica)
- Equivalencia de programas y equivalencia observacional

**Laboratorios**

- La máquina CEK: ejecuta `primos.ceiba` y mira el control, el entorno y la continuación en cada paso
- El factorial como punto fijo: mira cómo cada aproximación define un valor más del factorial

**La idea clave:** Dar semántica formal es la forma de saber si dos implementaciones del mismo lenguaje son correctas.

### 08. Estrategias de evaluación: estricta y perezosa

Paso por valor, por nombre y por necesidad, *thunks* y listas infinitas.

- Cuándo se evalúa un argumento: paso por valor, por nombre y por necesidad
- Orden aplicativo y orden normal en el cálculo lambda
- *Thunks* y memorización: cómo se implementa la pereza
- Estructuras infinitas: la lista de todos los primos en Ceiba perezoso
- El costo de la pereza: fugas de espacio y efectos que no se sabe cuándo ocurren
- Lenguajes estrictos con pereza opcional y lenguajes perezosos (Haskell)

**Laboratorios**

- Cambia la estrategia del intérprete de Ceiba y cuenta cuántas veces se evalúa cada argumento
- Pide los primeros *n* primos de una lista infinita y mira qué *thunks* se fuerzan y cuáles quedan sin evaluar

**La idea clave:** La estrategia de evaluación cambia qué programas terminan, no lo que calculan los que terminan.

## Parte 3 · Tipos

Un sistema de tipos es una demostración ligera que acompaña al programa. Ceiba gana un verificador de tipos, polimorfismo e inferencia.

### 09. Sistemas de tipos: reglas y seguridad

Reglas de tipado, el cálculo lambda simplemente tipado y la demostración de que los programas bien tipados no se atascan.

- Qué es un error de tipo: el programa que se atasca
- Juicios y reglas de tipado
- El cálculo lambda simplemente tipado y su verificador para Ceiba
- Seguridad de tipos: progreso y preservación, con la demostración completa
- Lo que se gana y lo que se pierde: programas correctos que el verificador rechaza
- Normalización fuerte y la correspondencia de Curry-Howard: tipos como proposiciones

**Laboratorios**

- Escribe un programa de Ceiba y mira el árbol de derivación de tipos; en el que no tipa, mira en qué regla falla
- Ejecuta un programa mal tipado sin el verificador y mira en qué paso se atasca

**La idea clave:** Bien tipado no se atasca: progreso y preservación son el contrato de cualquier sistema de tipos.

### 10. Polimorfismo e inferencia de Hindley-Milner

Tipos genéricos sin anotaciones: unificación, el algoritmo W y el polimorfismo de `let`.

- Polimorfismo paramétrico: un `map` para todos los tipos
- Sistema F en una sección: polimorfismo explícito
- Variables de tipo y restricciones
- Unificación (Robinson, 1965) y la comprobación de ocurrencia
- El algoritmo W de Damas y Milner y el tipo principal
- Polimorfismo de `let` y la generalización
- Dónde se usa: ML, OCaml, Haskell, Rust y la inferencia local de TypeScript

**Laboratorios**

- Unificación paso a paso: dos tipos con variables y la sustitución que se va armando
- Inferencia en vivo: escribe `primos.ceiba` sin anotaciones y mira el tipo que se infiere para cada nombre

**Prácticas**

- En el *playground* público de OCaml (ocaml.org/play), escribe `let componer f g x = f (g x)` y `let par = (componer, componer)` sin anotar nada. Qué observar: el tipo más general que infiere el algoritmo W, con sus variables `'a`, `'b` y `'c`, es el mismo que calcula el laboratorio.

**La idea clave:** Los tipos se pueden calcular: unificar restricciones da el tipo más general sin que el programador lo escriba.

### 11. Tipos algebraicos, coincidencia de patrones y subtipos

Productos, sumas, registros, exhaustividad de los patrones, subtipos y varianza.

- Productos y sumas: por qué se llaman algebraicos
- Coincidencia de patrones y la verificación de exhaustividad
- Tipos recursivos: listas y árboles en Ceiba
- Registros y subtipos por anchura y por profundidad
- Varianza: covarianza, contravarianza y el problema de los arreglos de Java
- Nominal o estructural, en teoría (la práctica está en TypeScript)
- Tipos abstractos y existenciales

**Laboratorios**

- Agrega un caso a un tipo suma de Ceiba y mira qué `match` el verificador marca como incompletos
- El juego de la varianza: decide si un tipo de función es subtipo de otro y comprueba la respuesta con un contraejemplo

**La idea clave:** Modelar los datos como sumas y productos deja que el verificador pruebe que se cubrieron todos los casos.

## Parte 4 · Efectos, control y estructura

Los programas reales mutan estado, saltan, esperan y se organizan en módulos. Ceiba gana referencias, continuaciones, objetos, módulos y macros.

### 12. Estado mutable y efectos

Referencias, el almacén en la semántica, el aliasing y los efectos algebraicos con sus manejadores.

- Referencias y asignación: el almacén en las reglas de la semántica
- Aliasing: dos nombres para la misma celda
- Paso por referencia, por valor y por compartición
- Referencias y polimorfismo: la restricción de valores de ML
- Efectos como tipos: mónadas en una sección
- Efectos algebraicos y manejadores: excepciones, estado y generadores con una sola idea
- La propiedad y los préstamos de Rust como respuesta al aliasing (a fondo en Rust)

**Laboratorios**

- El almacén a la vista: ejecuta un programa con referencias y mira las celdas y los nombres que apuntan a cada una
- Un manejador de efectos en Ceiba: el mismo código produce un registro, un estado o una excepción según el manejador

**La idea clave:** Hacer explícito el estado en la semántica es lo que permite razonar sobre programas con efectos.

### 13. Continuaciones, control y concurrencia en el lenguaje

El resto del cómputo como valor: CPS, `call/cc`, excepciones, generadores, `async` y procesos.

- La continuación: lo que falta por hacer
- Estilo de paso de continuaciones (CPS) y la transformación CPS
- `call/cc` en Scheme y las continuaciones delimitadas
- Excepciones, generadores y corrutinas construidos con continuaciones
- `async` y `await` como transformación del lenguaje
- Concurrencia como característica del lenguaje: hilos, actores (Erlang) y canales (CSP, Go)
- Los modelos de concurrencia en un servidor están en Backend y APIs

**Laboratorios**

- La transformación CPS: escribe una función de Ceiba y mira su versión con continuaciones explícitas
- Generadores en Ceiba: un generador de primos que se pausa y se reanuda, con la continuación guardada a la vista
- Dos procesos de Ceiba que se pasan mensajes por un canal: avanza el planificador paso a paso

**La idea clave:** Si la continuación es un valor, excepciones, generadores y `async` son la misma idea.

### 14. Objetos, módulos y macros: Ceiba completo

Objetos como clausuras, despacho dinámico, módulos con tipos abstractos y macros higiénicas, y la especificación de Ceiba para Compiladores.

- Objetos como clausuras con estado: el despacho de mensajes
- Clases, prototipos y herencia: Smalltalk, Self y JavaScript
- Despacho dinámico, `self` y el problema de la expresión
- Módulos, interfaces y tipos abstractos: los funtores de ML
- Macros: de la sustitución de texto de C a las macros higiénicas de Scheme y Rust
- Ceiba 1.0: la especificación completa que se compila en Compiladores

**Laboratorios**

- Un objeto hecho con una clausura: envíale mensajes y mira el despacho
- Una macro sin higiene y una higiénica: el mismo uso, la variable capturada en una y no en la otra
- El REPL de Ceiba 1.0: todo lo construido en el curso en un solo intérprete

**La idea clave:** Objetos, módulos y macros son formas de abstraer: esconder un detalle detrás de una interfaz que no cambia.
