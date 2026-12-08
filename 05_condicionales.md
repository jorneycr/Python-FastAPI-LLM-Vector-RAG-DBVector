# 5. Sentencias condicionales

Las condiciones permiten que un programa elija qué instrucciones ejecutar según una expresión booleana.

## `if`, `elif` y `else`

```python
temperatura = 24

if temperatura >= 30:
    print("Hace calor")
elif temperatura >= 18:
    print("El clima es templado")
else:
    print("Hace frío")
```

Python evalúa las condiciones en orden y ejecuta solo el primer bloque cuya condición sea verdadera. `else` es opcional y no lleva condición. Los dos puntos (`:`) y la indentación son obligatorios.

## Combinar condiciones

```python
edad = 20
entrada = True

if edad >= 18 and entrada:
    print("Puedes pasar")
else:
    print("No puedes pasar")
```

Puedes comparar rangos de manera encadenada:

```python
nota = 8
if 0 <= nota <= 10:
    print("Nota válida")
```

## Valores truthy y falsy

Una condición no tiene que ser explícitamente `True` o `False`. Por ejemplo, una cadena vacía, cero, `None` y colecciones vacías se consideran falsy. Las cadenas no vacías y los números distintos de cero son truthy.

```python
nombre = input("Nombre: ")
if nombre.strip():
    print(f"Hola, {nombre.strip()}.")
else:
    print("No escribiste un nombre.")
```

## Condiciones por etapas y precedencia

Cuando hay reglas con prioridad, coloca primero los casos más específicos y termina con el caso general. En este ejemplo, el orden evita clasificar como aprobado un valor fuera del rango permitido:

```python
nota = 105

if not 0 <= nota <= 100:
    resultado = "nota inválida"
elif nota >= 60:
    resultado = "aprobado"
else:
    resultado = "no aprobado"

print(resultado)
```

Las condiciones de un `if` se evalúan secuencialmente; al encontrar una verdadera, las ramas siguientes se omiten. En expresiones compuestas, usa paréntesis para comunicar las reglas claramente.

## Condición en una expresión

Para una elección sencilla se puede usar una expresión condicional:

```python
edad = 17
categoria = "adulto" if edad >= 18 else "menor"
print(categoria)
```

Prefiere `if` normal cuando hay varias acciones o la expresión se vuelve difícil de leer.

## `match` (Python 3.10+)

`match` es útil cuando comparas un valor con varias alternativas explícitas.

```python
comando = "salir"

match comando:
    case "iniciar":
        print("Iniciando")
    case "salir":
        print("Cerrando")
    case _:
        print("Comando desconocido")
```

Para una condición basada en rangos, `if` suele ser más apropiado.

## Errores comunes

1. **Olvidar `:` al final de `if`, `elif` o `else`.**
2. **Indentación incorrecta o inconsistente.** Usa cuatro espacios; no mezcles tabuladores con espacios.
3. **Escribir `=` en lugar de `==` en una comparación.** La asignación no es una condición de igualdad.
4. **Ordenar mal las condiciones.** Una condición amplia al principio puede impedir llegar a una más específica.
5. **Escribir `if valor is True` sin necesidad.** Normalmente basta `if valor:`; para falsedad, `if not valor:`.
6. **Comprobar solo un rango y olvidar valores inválidos.** En notas, edades y cantidades, valida el rango antes de clasificar.
7. **Anidar demasiados `if`.** Usa retornos tempranos en funciones o combina condiciones simples cuando mejora la claridad.
8. **Usar `and` cuando bastaba una de varias opciones.** Lee la regla en lenguaje natural y traduce “ambas” a `and`, “alguna” a `or`.
9. **Usar un valor como condición sin saber su truthiness.** Cadenas vacías y colecciones vacías son falsas; cadenas con espacios son verdaderas.

## Ejercicios

1. Pide una nota del 0 al 100 y muestra una categoría según el rango que definas.
2. Pide un número e indica si es positivo, negativo o cero.
3. Simula el acceso a una API: permite continuar solo si el usuario está activo y tiene un token no vacío.
4. Clasifica una nota validando primero el rango 0–100; incluye exactamente 0, el límite de aprobado, 100 y un valor inválido.
5. Escribe una condición de descuento: aplica el descuento si la compra supera un mínimo o si el usuario pertenece a un programa de membresía. Usa paréntesis para mostrar la regla.
6. Reescribe una condición anidada como retornos tempranos dentro de una función y compara cuál se entiende mejor.
