# 6. Ciclos

Los ciclos repiten instrucciones. `for` recorre elementos o rangos; `while` repite mientras una condición sea verdadera.

## Ciclo `for`

```python
for nombre in ["Ana", "Luis", "Sol"]:
    print(f"Hola, {nombre}")
```

Con `range()` se genera una secuencia de enteros. El límite final no se incluye.

```python
for numero in range(1, 5):
    print(numero)  # 1, 2, 3, 4
```

Las variantes son `range(fin)`, `range(inicio, fin)` y `range(inicio, fin, paso)`.

```python
for numero in range(10, 0, -2):
    print(numero)  # 10, 8, 6, 4, 2
```

## Ciclo `while`

```python
contador = 3
while contador > 0:
    print(contador)
    contador -= 1
print("¡Fin!")
```

La condición se comprueba antes de cada iteración. Asegúrate de que algo cambie para que eventualmente sea falsa.

## Repetir hasta que se cumpla una condición: `while not`

`while` ejecuta su bloque mientras la condición sea verdadera. Por eso, `while not condicion` significa “repite mientras la condición todavía no se cumpla”. Es un patrón habitual para menús, validación de entradas y ciclos que esperan una señal de salida.

```python
confirmado = False

while not confirmado:
    respuesta = input("¿Confirmas? (s/n): ").strip().lower()
    if respuesta == "s":
        confirmado = True
    elif respuesta == "n":
        print("No se confirmó.")
        break
    else:
        print("Escribe s o n.")

if confirmado:
    print("Operación confirmada.")
```

Otro patrón usa una variable centinela:

```python
comando = ""

while comando != "salir":
    comando = input("Comando (escribe salir para terminar): ").strip().lower()
    if comando and comando != "salir":
        print(f"Recibido: {comando}")
```

Esta condición se entiende mejor como `while comando != "salir":` porque expresa directamente la regla. Usa `while not ...` cuando la condición afirmativa tenga un nombre claro, como `while not terminado:` o `while not es_valido:`.

### Validar hasta recibir un valor correcto

```python
numero_valido = False

while not numero_valido:
    texto = input("Escribe un entero positivo: ").strip()
    try:
        numero = int(texto)
    except ValueError:
        print("Eso no es un entero.")
    else:
        if numero > 0:
            numero_valido = True
        else:
            print("El número debe ser mayor que cero.")

print(f"Aceptado: {numero}")
```

El estado `numero_valido` cambia a `True` únicamente después de pasar ambas validaciones. Si hay varios estados, puede ser más claro encapsular la validación en una función.

## Ciclo controlado por centinela

Un centinela es un valor especial que indica que ya no hay más datos. Por ejemplo, una entrada vacía puede indicar el final de una lista de nombres:

```python
nombres = []
nombre = input("Nombre (Enter para terminar): ").strip()

while nombre != "":
    nombres.append(nombre)
    nombre = input("Nombre (Enter para terminar): ").strip()

print(nombres)
```

La primera lectura ocurre antes del ciclo; la lectura del final de cada iteración permite actualizar la condición. Si se olvida esa segunda lectura, el ciclo no termina si el primer valor no está vacío.

## `for` frente a `while`

- Usa `for` cuando vas a recorrer una colección o un número conocido de elementos. Es menos propenso a ciclos infinitos.
- Usa `while` cuando la cantidad de repeticiones depende de un estado que cambia, por ejemplo hasta recibir `salir` o hasta validar una respuesta.
- No conviertas un ciclo `for` en `while` solo para tener un contador manual.

## Acumuladores y contadores

Un contador registra cuántas veces ocurre algo; un acumulador combina valores.

```python
numeros = [4, 7, 2, 9]
contador_pares = 0
suma = 0

for numero in numeros:
    suma += numero
    if numero % 2 == 0:
        contador_pares += 1

print(f"Suma: {suma}; pares: {contador_pares}")
```

Inicializa los acumuladores antes del ciclo. Si usas `suma = 0.0`, el resultado inicial se presenta como decimal; elige el tipo que tenga sentido.

## Ciclos anidados

Un ciclo puede contener otro. Cada combinación de índices representa una iteración distinta, y `break` solo sale del ciclo más interno.

```python
for fila in range(1, 4):
    for columna in range(1, 3):
        print(f"({fila}, {columna})")
```

Los ciclos anidados pueden hacer crecer mucho el número de operaciones. Para tamaños `n` y `m`, el ejemplo anterior ejecuta el cuerpo `n * m` veces.

## `break` y `continue`

- `break` termina el ciclo más cercano.
- `continue` salta al comienzo de la siguiente iteración.

```python
for numero in range(1, 8):
    if numero == 5:
        break
    if numero % 2 == 0:
        continue
    print(numero)  # 1, 3
```

## `else` en los ciclos

El `else` de un ciclo se ejecuta si el ciclo termina normalmente, no si sale por `break`.

```python
objetivo = 6
for numero in range(1, 5):
    if numero == objetivo:
        print("Encontrado")
        break
else:
    print("No se encontró")
```

## Recorrer colecciones con índice

Usa `enumerate()` cuando necesites el índice y el valor a la vez:

```python
usuarios = ["Mia", "Noah", "Ivo"]
for indice, usuario in enumerate(usuarios, start=1):
    print(indice, usuario)
```

## Teoría práctica: trazado de un ciclo

Para entender un ciclo, sigue el estado de sus variables en cada vuelta. Este ejemplo usa un acumulador:

```python
suma = 0
numero = 1

while numero <= 4:
    suma += numero
    print(f"numero={numero}, suma={suma}")
    numero += 1

print("total:", suma)
```

| Vuelta | `numero` al entrar | `suma` después de sumar | `numero` al salir |
|---:|---:|---:|---:|
| 1 | 1 | 1 | 2 |
| 2 | 2 | 3 | 3 |
| 3 | 3 | 6 | 4 |
| 4 | 4 | 10 | 5 |

Al volver a comprobar la condición, `5 <= 4` es falso y el ciclo termina. Practica anotando una tabla de estado antes de ejecutar un `while` nuevo.

## Errores comunes

1. **Crear un `while` infinito accidentalmente.** Asegúrate de actualizar la variable o cambiar la condición.
2. **Creer que `range(1, 5)` incluye el 5.** El límite final se excluye.
3. **Modificar una lista mientras la recorres.** Puede hacer que se salten elementos; crea otra lista o recorre una copia cuando sea apropiado.
4. **Usar `break` pensando que termina todos los ciclos anidados.** Solo sale del ciclo más cercano.
5. **Usar `range(len(lista))` para todo.** Si no necesitas índices, recorre directamente la colección; si sí los necesitas, considera `enumerate()`.
6. **Usar `while not` sin cambiar el estado relacionado.** Comprueba qué hace que la condición pase a ser falsa.
7. **Olvidar la lectura inicial o final de un ciclo centinela.** Decide claramente dónde se obtiene el primer dato y dónde se actualiza.
8. **Esperar que `continue` termine el ciclo.** Solo salta el resto de la vuelta actual.
9. **Poner la condición incorrecta por usar `not`.** Lee en voz alta `while not terminado`: “mientras no esté terminado”.
10. **Modificar una colección durante la iteración.** Si necesitas quitar elementos, crea una colección nueva o usa una estrategia explícita que no salte datos.

## Ejercicios guiados

### A. Seguir el estado

Sin ejecutar el código, completa una tabla con los valores de `numero` y `suma` en cada vuelta. Después ejecútalo y compara.

```python
suma = 0
for numero in range(1, 5):
    suma += numero
    print(numero, suma)
```

### B. `while not`: respuesta válida

Pide una opción hasta recibir `s`, `n` o `salir`. Acepta mayúsculas y espacios alrededor. Después explica en tus palabras qué significa la condición del ciclo.

### C. Centinela

Lee números hasta que se presione Enter sin escribir nada. Muestra cuántos se introdujeron, su suma y su promedio. Si no se ingresó ninguno, no intentes dividir entre cero.

### D. Buscar y detectar ausencia

Recorre una lista buscando un nombre. Si lo encuentras, termina la búsqueda con `break`; si termina el ciclo sin encontrarlo, usa `else` para mostrar que no apareció.

### E. Menú persistente

Crea un menú con opciones `1) saludar`, `2) mostrar ayuda`, `0) salir`. Usa `while` para repetir, una condición para cada opción y muestra mensaje para una opción inválida.

## Ejercicios

1. Imprime los números del 1 al 20, indicando cuáles son pares.
2. Suma los números del 1 al 100 usando un ciclo.
3. Recorre una lista de nombres e imprime solo los que empiezan con una letra determinada.
4. Crea un menú repetitivo que termine cuando la persona escriba `salir`.
5. Reescribe el menú con `while not terminado`, cambiando el estado al seleccionar la opción de salida.
6. Lee enteros hasta que se presione Enter; muestra cantidad, suma y promedio sin dividir entre cero.
7. Busca un elemento en una lista y usa el `else` del `for` para mostrar que no se encontró.
8. Crea una tabla de multiplicar del 1 al 5 usando ciclos anidados; cuenta cuántas multiplicaciones se ejecutan.
9. Simula tres intentos de inicio de sesión y termina antes si la contraseña es correcta. Usa una condición distinta para bloqueo y éxito.
10. Quita los números negativos de una lista sin modificar la lista mientras la recorres; produce una nueva lista.
11. Predice una iteración de un `while` que nunca cambia la condición y explica cómo corregirlo.
12. Compara un ciclo `for` con `while` para recorrer una lista; justifica cuál comunica mejor la intención.
