# 8. Funciones

Una función agrupa instrucciones con un nombre para poder reutilizarlas. Puede recibir datos (parámetros) y devolver un resultado.

## Definir y llamar una función

```python
def saludar(nombre):
    return f"Hola, {nombre}."

mensaje = saludar("Alex")
print(mensaje)
```

`def` define la función. El código indentado es su cuerpo. La llamada `saludar("Alex")` pasa un argumento al parámetro `nombre`. `return` devuelve un valor y termina la función. Si no hay `return`, se devuelve `None`.

## Parámetros y valores predeterminados

```python
def calcular_total(precio, cantidad=1):
    return precio * cantidad

print(calcular_total(12.5, 3))
print(calcular_total(8))
print(calcular_total(precio=10, cantidad=2))
```

Los parámetros requeridos van antes de los parámetros con valor predeterminado. Los argumentos nombrados hacen explícito a qué parámetro corresponde cada valor.

Evita usar una lista o diccionario mutable como valor predeterminado:

```python
# Evitar: la misma lista se compartiría entre llamadas.
# def agregar(item, elementos=[]): ...

def agregar(item, elementos=None):
    if elementos is None:
        elementos = []
    elementos.append(item)
    return elementos
```

## Alcance de variables

Una variable creada dentro de una función es local, salvo que se indique otra cosa. Prefiere recibir los datos como argumentos y devolver resultados, en lugar de depender de variables globales.

```python
def duplicar(numero):
    resultado = numero * 2
    return resultado

print(duplicar(4))
```

## Argumentos variables

`*args` recoge argumentos posicionales adicionales en una tupla y `**kwargs` recoge argumentos nombrados adicionales en un diccionario.

```python
def resumir(*valores):
    return sum(valores) / len(valores)

print(resumir(7, 8, 9))
```

Son útiles en ciertas interfaces, pero no hacen falta para la mayoría de las funciones iniciales.

## Anotaciones de tipos

Las anotaciones documentan los tipos esperados, ayudan a herramientas y editores, pero Python no las impone automáticamente en tiempo de ejecución.

```python
def sumar(a: int, b: int) -> int:
    return a + b
```

En una API, FastAPI puede usar tipos y modelos para validar datos de las solicitudes.

## Docstrings

Una docstring describe brevemente el propósito de una función y se coloca justo después de `def`.

```python
def es_par(numero: int) -> bool:
    """Indica si un entero es par."""
    return numero % 2 == 0
```

## Errores comunes

1. **Olvidar llamar la función.** `saludar` es el objeto función; `saludar("Ana")` la ejecuta.
2. **Esperar un resultado sin usar `return`.** `print()` muestra un valor, pero no lo devuelve desde la función.
3. **Poner código que no está indentado en el cuerpo.** La indentación define qué instrucciones pertenecen a la función.
4. **Usar argumentos en orden incorrecto.** Usa argumentos nombrados cuando la llamada no sea clara.
5. **Usar valores mutables predeterminados.** Pueden conservar cambios entre llamadas.
6. **Hacer una función demasiado grande.** Divide tareas distintas en funciones pequeñas con nombres descriptivos.

## Ejercicios

1. Escribe una función que convierta grados Celsius a Fahrenheit.
2. Escribe una función que reciba una lista de números y devuelva el promedio; decide qué hacer si la lista está vacía.
3. Escribe una función que reciba nombre y correo, y devuelva un diccionario de usuario.
