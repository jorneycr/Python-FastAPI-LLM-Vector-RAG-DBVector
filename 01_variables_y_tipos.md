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

## Ejercicios

1. Crea variables para tu nombre, edad, ciudad y si estás aprendiendo Python. Muestra sus valores y tipos.
2. Guarda `"25"` en una variable, conviértela a entero y suma 5.
3. Guarda un precio y una cantidad en variables; calcula el costo total.
