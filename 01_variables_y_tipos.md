# 1. Variables y tipos de datos

## ¿Qué es una variable?

Una variable es un nombre que permite guardar y volver a utilizar un valor. En Python se crea al asignarle un valor; no hace falta declarar el tipo por adelantado.

```python
nombre = "Lucía"
edad = 20
altura = 1.68
estudia_python = True

print(nombre)
print(edad)
```

El operador `=` asigna el valor de la derecha al nombre de la izquierda. No significa “es igual a” como en una ecuación matemática; para comparar igualdad se usa `==`.

## Nombres válidos

Un nombre puede tener letras, números y guion bajo (`_`), pero no puede empezar con un número ni contener espacios. Python distingue mayúsculas y minúsculas: `edad` y `Edad` son variables distintas.

```python
nombre_usuario = "Ana"  # Convención: snake_case
cantidad2 = 3

# No válidos:
# 2cantidad = 3
# nombre usuario = "Ana"
```

Usa nombres que expliquen el propósito: `total_compra` es más claro que `x`.

## Tipos básicos

| Tipo | Ejemplos | Uso |
|---|---|---|
| `int` | `7`, `-2` | Números enteros |
| `float` | `3.14`, `-0.5` | Números decimales |
| `str` | `"Python"` | Texto |
| `bool` | `True`, `False` | Valores lógicos |
| `NoneType` | `None` | Ausencia intencional de valor |

```python
cantidad = 7
precio = 12.50
producto = "libro"
disponible = True
resultado = None

print(type(cantidad))  # <class 'int'>
print(type(precio))    # <class 'float'>
```

`type(valor)` permite inspeccionar el tipo de un valor. `True` y `False` llevan mayúscula inicial.

## Cambiar el valor y actualizarlo

```python
puntos = 10
puntos = 15
puntos = puntos + 5
print(puntos)  # 20

puntos += 2    # Equivale a puntos = puntos + 2
print(puntos)  # 22
```

## Asignación múltiple y desempaquetado

Python permite asignar varios nombres en una instrucción. El número de valores debe coincidir con el número de nombres en el desempaquetado normal.

```python
x, y = 3, 8
x, y = y, x  # Intercambio sin variable temporal
print(x, y)  # 8 3

primero, segundo, tercero = ["a", "b", "c"]
```

Para reunir valores adicionales se puede usar `*`:

```python
primero, *resto = [10, 20, 30, 40]
print(primero)  # 10
print(resto)    # [20, 30, 40]
```

## Referencias y mutabilidad

Una variable en Python es un nombre asociado a un objeto. Al asignar una lista a otro nombre no se crea automáticamente una lista nueva:

```python
original = [1, 2]
referencia = original
referencia.append(3)
print(original)  # [1, 2, 3]
```

Ambos nombres apuntan a la misma lista. Puedes crear una copia superficial con `original.copy()` o `original[:]`; para estructuras anidadas, esas copias todavía comparten los elementos internos.

Los enteros, booleanos, flotantes y cadenas son inmutables; listas y diccionarios son mutables. La diferencia se nota especialmente al pasar objetos a funciones o al copiar colecciones.

## Conversión de tipos

Las funciones `int()`, `float()` y `str()` convierten valores cuando la conversión tiene sentido.

```python
texto = "42"
numero = int(texto)
print(numero + 8)  # 50

precio_texto = "9.99"
precio = float(precio_texto)
print(precio * 2)  # 19.98
```

Convertir texto que no representa un número produce `ValueError`:

```python
# int("hola")  # ValueError
```

`int()` acepta espacios alrededor de una cadena numérica y signo inicial, pero no separadores de miles ni un decimal escrito con punto:

```python
print(int("  -12 "))  # -12
# int("1,000")  # ValueError
# int("3.5")    # ValueError
```

Si se necesita validar tipos explícitamente, `isinstance(valor, int)` es normalmente preferible a comparar `type(valor) == int`, porque también reconoce subclases. Ten en cuenta que `bool` es una subclase de `int` en Python:

```python
print(isinstance(True, int))  # True
```

Convertir un decimal a entero descarta la parte decimal, no redondea:

```python
print(int(4.9))  # 4
```

## Errores comunes

1. **Confundir `=` y `==`.** Usa `=` para asignar y `==` para comparar.
2. **Escribir mal las mayúsculas.** `True` funciona; `true` no es el valor booleano de Python.
3. **Sumar texto y números sin convertir.** `"4" + 2` produce `TypeError`; convierte primero el texto con `int()` si representa un entero.
4. **Usar un nombre antes de asignarlo.** Esto produce `NameError`.
5. **Usar nombres confusos o que ocultan funciones integradas.** Evita llamar a una variable `list`, `str` o `sum`.
6. **Creer que `b = a` copia una lista o un diccionario.** Solo crea otro nombre para el mismo objeto.
7. **Esperar que `int(4.9)` redondee.** Trunca hacia cero; utiliza una operación de redondeo si eso es lo que necesitas.
8. **Olvidar que `bool` es subtipo de `int`.** Para validar entradas de usuario usa validación explícita, no dependas de comprobaciones de tipo ingenuas.

## Ejercicios

1. Crea variables para tu nombre, edad, ciudad y si estás aprendiendo Python. Muestra sus valores y tipos.
2. Guarda `"25"` en una variable, conviértela a entero y suma 5.
3. Guarda un precio y una cantidad en variables; calcula el costo total.
4. Desempaqueta una tupla de coordenadas `("Lima", -12.04, -77.03)` en tres variables y muestra cada una.
5. Comprueba qué ocurre al asignar una lista a dos nombres y mutarla; luego crea una copia y repite.
