# 4. Operadores

Los operadores permiten calcular, comparar y combinar condiciones.

## Operadores aritméticos

| Operador | Significado | Ejemplo |
|---|---|---|
| `+` | Suma | `5 + 2` → `7` |
| `-` | Resta | `5 - 2` → `3` |
| `*` | Multiplicación | `5 * 2` → `10` |
| `/` | División real | `5 / 2` → `2.5` |
| `//` | División entera (hacia abajo) | `5 // 2` → `2` |
| `%` | Residuo | `5 % 2` → `1` |
| `**` | Potencia | `5 ** 2` → `25` |

```python
segundos = 367
minutos = segundos // 60
resto = segundos % 60
print(f"{minutos} min y {resto} s")
```

El operador `%` es útil para comprobar múltiplos, por ejemplo `numero % 2 == 0` para saber si un entero es par.

## Comparación

Los operadores de comparación producen `True` o `False`.

```python
a = 10
b = 7
print(a == b)  # Igualdad: False
print(a != b)  # Diferente: True
print(a > b)
print(a < b)
print(a >= 10)
print(b <= 7)
```

No confundas `=` (asignación) con `==` (comparación).

## Operadores lógicos

`and` requiere que ambas condiciones sean verdaderas; `or` requiere al menos una; `not` invierte el resultado.

```python
edad = 22
con_permiso = True
print(edad >= 18 and con_permiso)
print(edad < 13 or edad >= 65)
print(not con_permiso)
```

Python evalúa primero `not`, después `and` y luego `or`. Usa paréntesis para hacer explícita la intención:

```python
es_admin = False
esta_activo = True
puede_entrar = esta_activo and (es_admin or edad >= 18)
```

## Asignación combinada

```python
contador = 0
contador += 1  # contador = contador + 1
contador *= 2  # contador = contador * 2
```

También existen `-=`, `/=`, `//=`, `%=` y `**=`.

## Identidad y pertenencia

- `in` y `not in` preguntan si algo está contenido en una colección o cadena.
- `is` y `is not` preguntan si dos referencias apuntan al mismo objeto. No los uses para comparar igualdad de valores; usa `==`.

```python
print("py" in "python")  # True
print(3 in [1, 2, 3])     # True

valor = None
print(valor is None)      # Forma idiomática para comprobar None
```

## Errores comunes

1. **Usar `/` cuando necesitas un entero.** En Python 3, `/` devuelve división real; usa `//` si corresponde.
2. **Usar `is` para comparar números o cadenas.** Usa `==`; reserva `is` principalmente para identidad y comprobaciones como `x is None`.
3. **Olvidar el orden de evaluación.** Añade paréntesis si una condición compuesta puede leerse de varias maneras.
4. **Comparar números escritos como texto.** Por ejemplo, `"10" < "2"` compara caracteres, no valores numéricos.
5. **Dividir entre cero.** `/`, `//` y `%` con divisor cero producen `ZeroDivisionError`.

## Ejercicios

1. Pide un entero y determina si es par.
2. Pide dos números e imprime el mayor, o indica que son iguales.
3. Calcula cuántas horas y minutos hay en una cantidad de minutos.
