# Python desde cero — Apunte de teoría

**Autora:** Esp. Ing. Astri Edith Andrada Tivani. © 2026. Este material se puede usar y modificar **solo con permiso previo de la autora**. Ante cualquier duda, escribí a <astriandrada@gmail.com>.

## Cómo usar este apunte

Un programa es una lista de órdenes que la computadora cumple al pie de la letra. En este apunte vas a aprender a darle esas órdenes en Python, paso a paso, y al final vas a poder escribir tus propios juegos, calculadoras y conversores.

El recorrido tiene 6 unidades. Cada una usa lo que aprendiste en la anterior, así que conviene seguirlas en orden:

1. **Primeros pasos:** mostrar mensajes, guardar datos y pedirle datos al usuario.
2. **Condicionales:** hacer que el programa tome decisiones.
3. **Ciclos:** hacer que el programa repita cosas sin escribirlas mil veces.
4. **Estructuras de datos:** guardar muchos datos juntos (listas, tuplas y diccionarios).
5. **Funciones integradas:** herramientas que Python ya trae listas para usar.
6. **Funciones propias y bibliotecas:** crear tus propias herramientas y usar las de otros.

Cada unidad de teoría sigue siempre el mismo camino:

- **La pregunta:** un problema para pensar antes de ver código.
- **La idea:** el concepto explicado con una comparación de la vida real.
- **Cómo se escribe:** el código, comentado línea por línea.
- **Ojo con esto:** los errores más comunes (¡todos los cometemos!).
- **Para recordar:** lo mínimo que tenés que llevarte.

**Versión para jugar:** la misma teoría contada como una historia, con laboratorios interactivos y un nivel extra para aprender a encontrar y corregir errores: [Ludo aprende Python](https://astrinsc.github.io/python/LudoaprendePython.html).

**Un consejo antes de arrancar:** el código no se aprende leyendo, se aprende escribiéndolo. Copiá cada ejemplo en Google Colab, ejecutalo y después cambiale algo para ver qué pasa. Romper el código a propósito también es aprender.

## Unidad 1 — Primeros pasos: hablar con la computadora

**La pregunta:** si querés que una app te salude por tu nombre, ¿qué tiene que saber hacer? Tres cosas: mostrar un mensaje, recordar tu nombre y preguntártelo. Eso es exactamente lo que vas a aprender en esta unidad.

### 1.1 Tu primera línea de código: print()

`print()` muestra en pantalla lo que pongas entre los paréntesis. Si es texto, va entre comillas.

```python
print("Hola, mundo")
print("Estoy aprendiendo python!")
```

Lo que aparece en pantalla:

```text
Hola, mundo
Estoy aprendiendo python!
```

Cada `print()` escribe en una línea nueva. Python ejecuta las órdenes de arriba hacia abajo, una por una.

### 1.2 Variables: cajas con etiqueta

Una **variable** es como una caja con una etiqueta. Adentro guardás un dato, y con la etiqueta (el nombre) lo encontrás cuando lo necesitás.

```python
edad = 13          # la caja "edad" guarda el número 13
nombre = "Sofía"   # la caja "nombre" guarda el texto "Sofía"
```

El signo `=` no significa "es igual" como en matemática. Significa **"guardá esto en la caja"**. Por eso podemos cambiar lo que hay adentro:

```python
edad = 18
edad = edad + 3    # sacá lo que había (18), sumale 3 y volvé a guardarlo
print(edad)        # muestra 21
```

### 1.3 Los 4 tipos de datos básicos

No todas las cajas guardan lo mismo. Python distingue cuatro tipos básicos:

| Tipo | Qué guarda | Ejemplos de valores | Ejemplo en código |
| --- | --- | --- | --- |
| `int` (entero) | Números sin coma | 0, 99, -10 | `edad = 18`, `numero_mascotas = 3` |
| `float` (flotante) | Números con decimales | 1.0, 0.0001, -10.1 | `estatura = 1.8`, `pi = 3.1416` |
| `str` (cadena de texto) | Letras, palabras, frases | "Hola", "Cristian" | `nombre = "Cristian"`, `saludo = "Bienvenidos a Tecno 2"` |
| `bool` (booleano) | Solo dos valores: verdadero o falso | True, False | `el_cielo_es_azul = True`, `es_lunes = False` |

Detalle importante: en Python los decimales se escriben con **punto**, no con coma. Se escribe `1.8`, no `1,8`.

### 1.4 ¿Qué hay en la caja? type()

Si no sabés de qué tipo es un dato, se lo podés preguntar a Python con `type()`:

```python
print(type(edad))       # <class 'int'>
print(type(estatura))   # <class 'float'>
print(type(nombre))     # <class 'str'>
print(type(es_lunes))   # <class 'bool'>
```

### 1.5 Operadores: las cuentas y las comparaciones

Los operadores son los símbolos que hacen las operaciones. Hay tres familias:

| Familia | Símbolos | Para qué sirven | Ejemplo y resultado |
| --- | --- | --- | --- |
| Aritméticos | `+` `-` `*` `/` | Hacer cuentas (el `*` es multiplicar) | `5 * 2` da `10` |
| Comparación | `>` `>=` `<` `<=` `==` `!=` | Comparar dos valores; responden True o False | `5 > 2` da `True` |
| Lógicos | `and` `or` `not` | Unir o dar vuelta comparaciones | `edad > 12 and edad < 20` |

Ojo con dos símbolos que confunden: `==` **pregunta** si dos cosas son iguales, y `!=` pregunta si son **distintas**. El `=` solo, en cambio, **guarda**.

**Ejemplo resuelto — área de un círculo de radio 2 cm.** La fórmula es:

```math
A = \pi \cdot r^2
```

```python
radio = 2
pi = 3.1416
area = pi * (radio * radio)
print(area)   # 12.5664
```

En Colab, si la última línea de una celda es solo el nombre de una variable (`area`), también muestra su valor. Pero fuera de Colab eso no funciona: acostumbrate a usar `print()`.

### 1.6 Pedir datos: input()

`input()` hace una pregunta y espera que el usuario escriba algo. **Lo que devuelve siempre es texto** (`str`), aunque el usuario escriba un número. Por eso, si necesitás hacer cuentas, lo convertís:

- `int(input(...))` convierte la respuesta a número entero.
- `float(input(...))` convierte la respuesta a número con decimales.
- `input(...)` solo, deja la respuesta como texto.

```python
edad = int(input('Ingresá tu edad: '))
altura = float(input('Ingresá tu altura: '))
nombre = input('Ingresá tu nombre: ')
print(nombre, 'tenés', edad, 'años', 'y', 'medís', altura, 'm')
```

Si escribís Sofía, 13 y 1.55, el programa muestra: `Sofía tenés 13 años y medís 1.55 m`. Las comas dentro del `print()` separan los datos y ponen un espacio entre ellos.

### 1.7 Que el programa no se rompa: try y except

¿Qué pasa si el programa pide un número y alguien escribe "hola"? Python no puede convertir "hola" en número, muestra un error rojo (`ValueError`) y se detiene. Con `try` y `except` le decís: **"intentá esto; si sale mal, hacé esto otro en lugar de romperte"**.

```python
try:
    # Intenta convertir la entrada del usuario a un número entero
    numero = int(input("Ingresá un número: "))
    print(f"El número ingresado es: {numero}")
except ValueError:
    # Si ocurre un ValueError, se ejecuta este bloque
    print("Error: No ingresaste un número válido.")
```

La `f` antes de las comillas (`f"..."`) permite meter variables dentro del texto usando llaves `{ }`.

### Ojo con esto

- **Olvidar las comillas en un texto:** `print(Hola)` da error, porque Python busca una variable llamada Hola. Lo correcto es `print("Hola")`.
- **Sumar sin convertir:** si hacés `input()` sin `int()`, el resultado de "2" + "3" es "23" (pega los textos) y no 5.
- **Mayúsculas:** `Edad` y `edad` son dos variables distintas para Python. Lo mismo pasa con `True`: va con T mayúscula.
- **Nombres de variables:** sin espacios, sin tildes y sin empezar con número. Usá guion bajo: `numero_mascotas`.

### Para recordar

- `print()` muestra, `input()` pregunta, `=` guarda.
- Hay 4 tipos básicos: `int`, `float`, `str` y `bool`.
- `input()` siempre devuelve texto: convertilo con `int()` o `float()` para hacer cuentas.
- `try` / `except` evita que el programa se rompa cuando el usuario se equivoca.

## Unidad 2 — Condicionales: el programa toma decisiones

**La pregunta:** en un parque de diversiones hay un juego para mayores de 18. El encargado de la entrada mira tu edad y decide: pasás o no pasás. ¿Cómo le enseñamos a la computadora a hacer lo mismo?

### 2.1 La idea

Un **condicional** es una estructura de control que hace una pregunta y, según la respuesta, elige qué camino seguir. Es como un cruce de caminos: si la respuesta es SÍ (True) va por un lado; si es NO (False), va por el otro.

Python usa tres palabras:

| Palabra | Significa | Para qué se usa |
| --- | --- | --- |
| `if` | si | Hacer la primera pregunta |
| `elif` | sino, si | Volver a preguntar otra cosa, si la anterior dio NO |
| `else` | sino | La alternativa final, cuando todas las preguntas dieron NO |

### 2.2 Del pseudocódigo a Python

Antes de programar, muchas veces escribimos la idea en **pseudocódigo**: instrucciones en castellano con forma de programa. Pasar a Python es casi traducir palabra por palabra:

| Pseudocódigo | Python |
| --- | --- |
| `si edad >= 18 entonces` | `if edad >= 18:` |
| `     mostrar "Puede pasar" ` | `     print("Puede pasar") ` |
| `sino` | `else:` |
| `     mostrar "No puede pasar" ` | `     print("No puede pasar") ` |
| `fin si` | (no hace falta: lo marca la sangría) |

### 2.3 La sintaxis importa: dos puntos y sangría

Python es muy estricto con dos detalles:

- **Los dos puntos `:`** al final de cada `if`, `elif` y `else`.
- **La sangría (indentación):** las líneas que pertenecen a cada camino van corridas hacia la derecha (4 espacios o una tecla Tab). Así Python sabe qué órdenes están "adentro" de cada camino.

### 2.4 Ejemplo 1: ¿puede subir al juego? (if / else)

```python
tu_edad = int(input('Ingresá tu edad: '))

if tu_edad >= 18:
    print("Es mayor de edad")   # estas dos líneas solo se ejecutan
    print("Puede pasar")        # si la condición es True
else:
    print("No puede pasar")     # esta solo si es False
```

### 2.5 Ejemplo 2: ¿par o impar? (el operador %)

El operador `%` (módulo) da el **resto** de una división. Por ejemplo, `7 % 2` da 1, porque 7 dividido 2 es 3 y sobra 1. Un número es par cuando al dividirlo por 2 no sobra nada.

```python
num = int(input('Ingresar un número: '))

if num % 2 == 0:      # ¿el resto de dividir por 2 es cero?
    print("Es par")
else:
    print("Es impar")
```

Este truco del `%` lo vas a usar muchas veces: para saber si un número es múltiplo de otro, alcanza con preguntar si el resto es 0.

### 2.6 Ejemplo 3: varias preguntas seguidas (if / elif)

Cuando hay más de dos caminos, encadenás preguntas con `elif`. Python las revisa **en orden** y entra solo en la **primera** que dé True.

```python
tu_edad = int(input('¿Cuál es tu edad?\n '))

if tu_edad <= 0:
    print('Nadie puede tener esa edad.')
elif tu_edad < 18:
    print('Sos menor de edad.')
else:
    print('Sos mayor de edad.')
```

El `\n` dentro del texto significa "salto de línea": la respuesta se escribe en el renglón de abajo.

**Corrección respecto del apunte original:** en la versión del cuaderno, el `input` guarda el dato en `tu_edad`, pero las condiciones preguntan por `tu_edad2`. Eso da error (`NameError`), porque la caja `tu_edad2` nunca se creó. Acá usamos el mismo nombre en todo el programa. También cambiamos el último `elif tu_edad >= 18` por `else`: si no es menor ni tiene edad imposible, ya sabemos que es mayor.

### Ojo con esto

- **Confundir `=` con `==`:** `if edad = 18:` da error. Para preguntar se usa `==`.
- **Olvidar los dos puntos** al final del `if`, `elif` o `else`.
- **Sangría desprolija:** si una línea queda mal corrida, Python muestra `IndentationError`.
- **El orden de las preguntas importa:** si preguntás primero `edad < 100` y después `edad < 18`, nunca vas a llegar a la segunda.
- **`else` nunca lleva condición:** se escribe `else:` solo.

### Para recordar

- `if` pregunta, `elif` vuelve a preguntar, `else` es lo que queda.
- Siempre: dos puntos y sangría.
- `numero % 2 == 0` significa "es par".

## Unidad 3 — Ciclos: repetir sin cansarse

**La pregunta:** si tuvieras que mostrar los números del 1 al 1000, ¿escribirías 1000 veces `print()`? Nadie quiere hacer eso. Las computadoras son buenísimas repitiendo, y los ciclos son la forma de pedírselo.

### 3.1 La idea

Un **ciclo** (también llamado bucle o loop) es un bloque de código que se ejecuta una y otra vez hasta que se cumple una condición. Pensá en una playlist en modo repetir, o en dar vueltas a la cancha: cada vuelta es una **iteración**.

Python tiene dos tipos de ciclo:

| Ciclo | Cuándo usarlo | Ejemplo de la vida real |
| --- | --- | --- |
| `for` | Cuando sabés cuántas vueltas dar, o querés recorrer algo elemento por elemento | "Dale 10 vueltas a la cancha" |
| `while` | Cuando no sabés cuántas vueltas: se repite **mientras** algo sea verdad | "Corré mientras no suene el silbato" |

### 3.2 Antes de arrancar: un adelanto de las listas

Para usar ciclos conviene conocer las **listas**: contenedores que guardan varios datos juntos, entre corchetes y separados por comas. Las vas a ver a fondo en la Unidad 4.

```python
mi_list = [1, 2, 3, 4]
print(mi_list)              # [1, 2, 3, 4]
colores = ["rojo", "azul", "verde"]
print(colores)              # ['rojo', 'azul', 'verde']
```

### 3.3 El ciclo for

El `for` recorre un **iterable** (algo que se puede recorrer de a un elemento: un texto, una lista, un rango de números). En cada vuelta, la variable `i` toma el siguiente elemento.

```python
for i in iterable:
    codigo   # lo que se repite va con sangría
```

**Recorrer un texto letra por letra:**

```python
for letra in "Hola Mundo":
    print(letra)      # muestra H, o, l, a, (espacio), M, u... una por línea
```

**Recorrer una lista:**

```python
colores = ["rojo", "azul", "verde"]
for color in colores:
    print("Mi color favorito es: ", color)
```

Resultado: tres líneas, una con cada color.

### 3.4 range(): fabricar números para contar

`range()` genera una serie de números. Tiene hasta tres datos: **inicio**, **fin** y **paso** (de a cuánto salta).

| Escribo | Genera | Por qué |
| --- | --- | --- |
| `range(5)` | 0, 1, 2, 3, 4 | Empieza en 0 y **no incluye** el 5 |
| `range(1, 6)` | 1, 2, 3, 4, 5 | Del 1 hasta antes del 6 |
| `range(0, 10, 2)` | 0, 2, 4, 6, 8 | Salta de a 2 |
| `range(10, 21, 4)` | 10, 14, 18 | Del 10, de a 4, sin pasar el 20 |

```python
for i in range(5):
    print("Hola")     # se muestra 5 veces
print(i)              # al terminar, i vale 4 (el último número)
print("Fin")

for i in range(10, 21, 4):   # 10, 14, 18
    print(i)

for j in range(0, 10, 2):    # 0, 2, 4, 6, 8
    print(j)
```

### 3.5 El ciclo while

El `while` repite **mientras** la condición sea True. Antes de empezar, la variable que se pregunta tiene que existir y tener un valor: eso se llama **inicializar**.

```python
while condicion:
    codigo
```

**Ejemplo — tabla de multiplicar:**

```python
numero = 1                     # inicializamos: arrancamos en 1
a = int(input("Ingresá la tabla que querés calcular: "))
b = int(input("Ingresá hasta qué número querés calcular: "))
print("Tabla del", a)
while numero <= b:
    tab = numero * a
    print(tab)
    numero += 1                # sumamos 1 DESPUÉS de calcular
print("Fin")
```

Con tabla 5 hasta el 6 muestra: 5, 10, 15, 20, 25, 30.

**Corrección respecto del apunte original:** en el cuaderno, `numero` empieza en 0 y el `numero += 1` está **antes** del cálculo. Así, con la tabla del 5 hasta el 6, el programa da una vuelta de más y muestra del 5 al 35. Arrancando en 1 y sumando al final, muestra exactamente hasta 5 × 6 = 30.

`numero += 1` es una forma corta de escribir `numero = numero + 1`.

### 3.6 Controlar el ciclo: continue, break y while True

A veces querés saltear una vuelta o cortar el ciclo antes de tiempo:

| Instrucción | Qué hace | Comparación |
| --- | --- | --- |
| `continue` | Saltea lo que queda de **esta** vuelta y pasa a la siguiente | Saltear una canción de la playlist |
| `break` | Corta el ciclo **entero** y sigue con lo que viene después | Apagar la música |

**continue — saltear el 3:**

```python
for i in range(1, 6):
    if i == 3:
        continue      # cuando i es 3, no llega al print
    print(i)          # muestra 1, 2, 4, 5
```

**while True + break — un ciclo infinito con salida:** `while True` se repite para siempre, porque True siempre es verdadero. La única forma de salir es con `break`.

```python
i = 0
while True:
    i += 1
    print(i)
    if i == 9:
        break         # al llegar a 9, corta todo
# muestra del 1 al 9
```

Este patrón es muy útil para menús y juegos: "seguí preguntando hasta que el usuario escriba salir".

### Ojo con esto

- **El ciclo que nunca termina:** si en un `while` te olvidás de cambiar la variable (por ejemplo, el `numero += 1`), la condición nunca deja de ser True. En Colab lo frenás con el botón de stop de la celda.
- **`range()` no incluye el número final:** para llegar hasta el 100 escribí `range(1, 101)`.
- **Inicializar antes del while:** si la variable no existe, Python muestra `NameError`.
- **La sangría define qué se repite:** una línea sin sangría queda afuera del ciclo y se ejecuta una sola vez.

### Para recordar

- `for` cuando sabés cuántas vueltas o recorrés algo; `while` cuando depende de una condición.
- `range(inicio, fin, paso)`: el fin no se incluye.
- `continue` saltea una vuelta; `break` corta el ciclo.

## Unidad 4 — Estructuras de datos: guardar muchas cosas juntas

**La pregunta:** si querés guardar las notas de todo el curso, ¿crearías 30 variables (`nota1`, `nota2`, `nota3`...)? Sería un lío. Las estructuras de datos te dejan guardar muchos datos bajo un solo nombre.

Vamos a ver tres, cada una con su personalidad:

| Estructura | Se escribe con | ¿Se puede modificar? | Se parece a... |
| --- | --- | --- | --- |
| Lista | corchetes `[ ]` | Sí | Una mochila: metés, sacás y cambiás cosas |
| Tupla | paréntesis `( )` | No | Los días de la semana: están fijos |
| Diccionario | llaves `{ }` | Sí | La ficha de contacto del celular: cada dato tiene su etiqueta |

### 4.1 Listas

Una **lista** es un contenedor que guarda varios elementos en orden. Puede mezclar tipos: números, textos y hasta otras listas.

**Las posiciones empiezan en 0.** Cada elemento tiene un número de posición llamado **índice**, y el primero es el 0, no el 1:

```python
mi_lista = [3, "rojo", 5, "azul", 10, 7]
#  índice:  0    1     2    3     4   5
print(mi_lista[0])   # 3
print(mi_lista[1])   # rojo
```

**Las operaciones principales**, una tras otra sobre la misma lista:

| Operación | Qué hace | Código | La lista queda así |
| --- | --- | --- | --- |
| Modificar | Cambia el elemento de una posición | `mi_lista[2] = 8` | `[3, 'rojo', 8, 'azul', 10, 7]` |
| Insertar | Mete un valor en una posición elegida | `mi_lista.insert(1, "verde")` | `[3, 'verde', 'rojo', 8, 'azul', 10, 7]` |
| Agregar al final | Suma un valor al final | `mi_lista.append(99)` | `[3, 'verde', 'rojo', 8, 'azul', 10, 7, 99]` |
| Extender | Pega otra lista al final | `mi_lista.extend([1, 2])` | `[3, 'verde', 'rojo', 8, 'azul', 10, 7, 99, 1, 2]` |
| Eliminar por valor | Borra el primer elemento con ese valor | `mi_lista.remove("azul")` | `[3, 'verde', 'rojo', 8, 10, 7, 99, 1, 2]` |
| Eliminar por posición | Borra el elemento de esa posición | `mi_lista.pop(4)` | `[3, 'verde', 'rojo', 8, 7, 99, 1, 2]` |

Fijate la diferencia entre `.remove()` y `.pop()`: `.remove("azul")` busca **qué** borrar; `.pop(4)` borra lo que esté en el **lugar** 4.

### 4.2 Tuplas

Una **tupla** es parecida a una lista, pero **inmutable**: una vez creada, no se puede cambiar. No tiene `append`, `insert`, `remove` ni `pop`. Sirve para datos que no deberían cambiar nunca.

```python
mi_tupla = (10, 20, 30, 40)
dias = ("lunes", "miércoles", "viernes")
print(dias[0])        # lunes  (leer sí se puede)

# mi_tupla[2] = 5     # ERROR: TypeError, una tupla no se puede modificar
```

### 4.3 Diccionarios

Un **diccionario** guarda datos en pares **clave: valor**. En vez de buscar por posición (0, 1, 2...), buscás por el nombre de la clave. Es como una ficha: "nombre" → Juan, "apellido" → Pérez.

```python
persona = {
    "nombre": "Juan",
    "apellido": "Perez",
    "anio_nacimiento": 1986,
    "mes_nacimiento": 10,
    "es_casado": False
}

print(persona["nombre"])     # Juan
print(persona["apellido"])   # Perez
```

Cada valor puede ser de cualquier tipo: en este ejemplo hay textos (`str`), números (`int`) y un booleano (`bool`).

### Ojo con esto

- **El primer índice es 0:** en una lista de 5 elementos, el último está en la posición 4. Si pedís `lista[5]`, da `IndexError`.
- **No confundas los símbolos:** `[ ]` lista, `( )` tupla, `{ }` diccionario.
- **Las claves del diccionario se escriben exactas:** `persona["Nombre"]` da error (`KeyError`) si la clave es `"nombre"`.
- **`.remove()` borra solo la primera aparición** del valor, y da error si el valor no está.

### Para recordar

- Lista = mochila que cambia. Tupla = lista fija. Diccionario = ficha con etiquetas.
- Los índices empiezan en 0.
- `append` agrega al final, `insert` en una posición, `remove` borra por valor y `pop` por posición.

## Unidad 5 — Funciones integradas: herramientas que ya vienen de fábrica

**La pregunta:** sin darte cuenta, ya usaste funciones: `print()`, `input()`, `int()` y `range()`. ¿Qué tienen en común? Todas tienen un nombre, reciben algo entre paréntesis y hacen un trabajo.

### 5.1 La idea

Una **función** es un bloque de código reutilizable con un nombre. Le das datos (los **argumentos**, que van entre paréntesis) y te devuelve un resultado o hace una tarea. Es como una licuadora: le ponés fruta, apretás el botón y te da un licuado. No necesitás saber cómo funciona el motor por dentro.

Las **funciones integradas** (o predefinidas) son las que Python ya trae listas para usar.

### 5.2 Las más usadas

| Función | Qué hace | Ejemplo | Resultado |
| --- | --- | --- | --- |
| `len()` | Cuenta cuántos elementos o letras hay | `len("Feria de Ciencias")` | `17` (los espacios también cuentan) |
| `min()` | Encuentra el valor más chico | `min([10, 5, 78, 19, 20, 52])` | `5` |
| `max()` | Encuentra el valor más grande | `max([10, 5, 78, 19, 20, 52])` | `78` |
| `sum()` | Suma todos los elementos de una lista | `sum([1, 2, 3, 4, 5])` | `15` |
| `round()` | Redondea un decimal al entero más cercano | `round(1.4)` / `round(1.8)` | `1` / `2` |

```python
evento = "Feria de Ciencias"
print(len(evento))           # 17

numeros = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
print(len(numeros))           # 10

valores = [10, 5, 78, 19, 20, 52]
print(min(valores))           # 5
print(max(valores))           # 78

print(sum([1, 2, 3, 4, 5]))   # 15
```

### 5.3 Ejemplo: redondear hasta que se ingrese 0

Acá se juntan tres cosas que ya sabés: un ciclo infinito, un condicional y una función integrada.

```python
while True:
    n = float(input("Ingresá un número decimal (0 para salir): "))
    if n == 0:
        break
    print("Redondeado:", round(n))   # 1.4 da 1, 1.8 da 2
```

Dato curioso: con los números terminados justo en .5, Python redondea hacia el número **par** más cercano. Por eso `round(2.5)` da 2 y `round(3.5)` da 4.

### 5.4 Ejemplo práctico: el promedio

El programa pide números enteros hasta que se ingresa un 0, los guarda en una lista y calcula el promedio.

```python
num = ""                 # inicializamos con algo que no es 0
lista = []               # lista vacía para ir guardando
while num != 0:
    num = int(input("Ingresá un número entero: "))
    lista.append(num)    # guarda cada número... ¡incluido el 0 final!
prom = sum(lista) / (len(lista) - 1)
print("El promedio es: ", prom)
```

**¿Por qué el `- 1`?** El 0 que usamos para salir también queda guardado en la lista. En la suma no molesta (sumar 0 no cambia nada), pero sí en la cantidad: si ingresaste 4, 6 y 0, la lista tiene 3 elementos y solo 2 son datos reales. Por eso dividimos por `len(lista) - 1`.

**Pensalo:** ¿qué pasa si el primer número que se ingresa es 0? La división sería por cero y el programa se rompe (`ZeroDivisionError`). Una versión más prolija no guarda el 0 en la lista:

```python
lista = []
while True:
    num = int(input("Ingresá un número entero (0 para terminar): "))
    if num == 0:
        break
    lista.append(num)

if len(lista) > 0:
    print("El promedio es:", sum(lista) / len(lista))
else:
    print("No ingresaste ningún número.")
```

### Ojo con esto

- **`sum()`, `min()` y `max()` necesitan números:** si la lista tiene un texto mezclado, dan error.
- **`len()` cuenta todo:** en un texto, los espacios y signos también son caracteres.
- **No uses nombres de funciones como variables:** si escribís `sum = 10`, después `sum()` deja de funcionar.

### Para recordar

- Una función tiene nombre, recibe argumentos entre paréntesis y devuelve un resultado.
- `len` cuenta, `min` y `max` buscan extremos, `sum` suma, `round` redondea.
- Promedio = `sum(lista) / len(lista)`.

## Unidad 6 — Funciones propias y bibliotecas: crear tus herramientas

**La pregunta:** si en tu programa tenés que calcular un promedio en cinco lugares distintos, ¿vas a copiar y pegar el mismo código cinco veces? Y si encontrás un error, ¿lo corregís cinco veces? Mejor escribirlo **una sola vez**, ponerle nombre y llamarlo cuando lo necesites.

### 6.1 La idea

Crear una función es como escribir una **receta**. Escribís los pasos una vez, le ponés nombre ("torta de chocolate") y después, cada vez que querés una torta, solo decís el nombre. Escribir la receta no cocina nada: la función se ejecuta recién cuando la **llamás**.

### 6.2 Cómo se escribe: def

```python
def nombre_funcion():           # def = "defino", después el nombre, () y :
    print("código a ejecutar")   # el contenido va con sangría

nombre_funcion()                 # acá la llamamos y recién ahí se ejecuta
```

### 6.3 Funciones sin parámetros y con parámetros

Los **parámetros** son los ingredientes que la función necesita. Van entre los paréntesis.

```python
# Sin parámetros: siempre hace lo mismo
def saludar():
    print("¡Hola!")

# Con un parámetro: el resultado cambia según lo que le pases
def saludar_a(nombre):
    print("¡Hola,", nombre, "!")

saludar()            # ¡Hola!
saludar_a("Sofía")   # ¡Hola, Sofía !
saludar_a("Tomás")   # ¡Hola, Tomás !
```

### 6.4 return: la función te devuelve el resultado

`print()` **muestra** algo en pantalla, pero `return` **devuelve** el resultado para que lo guardes en una variable y lo sigas usando. Es la diferencia entre que el cocinero te muestre la torta o te la dé en la mano.

**Ejemplo — área de un círculo:**

```python
def area_circ(r, pi):         # dos parámetros: radio y valor de pi
    area = pi * r * r
    return area               # devuelve el resultado

a = int(input("Ingresá el radio del círculo: "))
b = float(input("Ingresá el valor de pi: "))
c = area_circ(a, b)           # el resultado queda guardado en c
print("El área del círculo es: ", c)
```

Con radio 2 y pi 3.1416, muestra `12.5664`. Fijate que la variable de afuera se llama `a` y el parámetro se llama `r`: no importa. Al llamar `area_circ(a, b)`, el valor de `a` entra en `r` y el de `b` entra en `pi`, **en ese orden**.

### 6.5 Bibliotecas: herramientas que escribió otra persona

Una **biblioteca** (o librería) es un conjunto de funciones ya programadas que podés sumar a tu programa con `import`. Es como pedir prestada una caja de herramientas. Por ejemplo, `random` sirve para generar números al azar.

```python
import random                       # traemos la biblioteca

def tira_el_dado():
    numero = random.randint(1, 33)  # número al azar entre 1 y 33 (ambos incluidos)
    print("el número es", numero)
    return numero

numero = tira_el_dado()
```

**Para pensar:** un dado común tiene 6 caras. ¿Qué número cambiarías para que simule un dado de verdad? (Respuesta: `random.randint(1, 6)`.) A diferencia de `range()`, en `randint()` el número final **sí** se incluye.

### Ojo con esto

- **Definir no es ejecutar:** si escribís la función pero nunca la llamás, no pasa nada.
- **Definí antes de llamar:** la función tiene que estar escrita más arriba que el lugar donde la usás.
- **`print` no es `return`:** si la función solo hace `print`, no podés guardar su resultado en una variable (te queda `None`).
- **El orden de los argumentos importa:** `area_circ(3.1416, 2)` mete 3.1416 como radio y 2 como pi.
- **El `import` va al principio** del programa.

### Para recordar

- `def nombre(parametros):` crea la función; `nombre(valores)` la ejecuta.
- `return` devuelve el resultado para seguir usándolo.
- `import` trae bibliotecas; `random.randint(a, b)` da un entero al azar entre a y b.

## Cierre — ¿Qué aprendiste?

Al principio te preguntamos cómo hace una app para saludarte por tu nombre. Ahora sabés eso y bastante más: tu programa puede preguntar, decidir, repetir, ordenar datos y usar herramientas propias. Esas cinco ideas están en casi cualquier programa del mundo, desde una calculadora hasta un videojuego.

**Autoevaluación:** tildá lo que ya podés hacer solo o sola. Lo que quede sin tildar es lo que conviene repasar.

- [ ] Pedir datos con `input()` y convertirlos con `int()` o `float()`.
- [ ] Explicar la diferencia entre `=` y `==`.
- [ ] Escribir un `if` / `elif` / `else` con los dos puntos y la sangría correctos.
- [ ] Saber si un número es par usando `%`.
- [ ] Elegir entre `for` y `while` según el problema.
- [ ] Usar `range()` sabiendo que el número final no se incluye.
- [ ] Cortar un ciclo con `break` y saltear una vuelta con `continue`.
- [ ] Agregar, cambiar y borrar elementos de una lista.
- [ ] Explicar en qué se diferencia una tupla de una lista.
- [ ] Leer un dato de un diccionario por su clave.
- [ ] Crear una función con `def`, pasarle parámetros y usar `return`.
- [ ] Importar una biblioteca y usar `random.randint()`.

### Glosario

| Palabra | Qué significa |
| --- | --- |
| Acumulador | Variable que va sumando valores en cada vuelta de un ciclo (por ejemplo, `suma`) |
| Argumento / parámetro | El dato que se le pasa a una función entre paréntesis |
| Biblioteca | Conjunto de funciones ya programadas que se suman con `import` |
| Ciclo (bucle, loop) | Bloque de código que se repite |
| Condicional | Estructura que elige un camino según una condición |
| Contador | Variable que suma 1 cada vez que pasa algo |
| Diccionario | Estructura que guarda pares clave: valor |
| Función | Bloque de código con nombre que se puede reutilizar |
| Índice | Posición de un elemento en una lista o texto; empieza en 0 |
| Indentación (sangría) | Espacio al principio de la línea que marca qué código está "adentro" de otro |
| Inicializar | Darle un primer valor a una variable antes de usarla |
| Inmutable | Que no se puede modificar, como una tupla |
| Iteración | Cada vuelta de un ciclo |
| Lista | Estructura ordenada y modificable que guarda varios datos |
| Pseudocódigo | Los pasos de un programa escritos en castellano |
| Tupla | Estructura ordenada que no se puede modificar |
| Variable | Nombre que guarda un dato, como una caja con etiqueta |

---

**Autora:** Esp. Ing. Astri Edith Andrada Tivani · © 2026. Este material se puede usar y modificar **solo con permiso previo de la autora**. Consultas: astriandrada@gmail.com
