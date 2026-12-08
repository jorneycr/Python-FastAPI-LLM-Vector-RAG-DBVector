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

## Argumentos posicionales, nombrados y solo por palabra clave

Los parámetros pueden declararse para que algunos deban pasarse por nombre. Esto ayuda a evitar confundir opciones parecidas:

```python
def crear_usuario(nombre, correo, *, activo=True):
    return {"nombre": nombre, "correo": correo, "activo": activo}

usuario = crear_usuario("Mia", "mia@example.com", activo=False)
```

El `*` separa los parámetros posicionales de los que deben nombrarse. Python también admite parámetros solo posicionales antes de `/`, útil para APIs diseñadas con esa intención.

## Desempaquetar argumentos

`*` desempaqueta una secuencia como argumentos posicionales; `**` desempaqueta un diccionario de argumentos nombrados, si las claves coinciden con los parámetros.

```python
def sumar(a, b):
    return a + b

numeros = [3, 4]
configuracion = {"a": 5, "b": 6}
print(sumar(*numeros))
print(sumar(**configuracion))
```

## Alcance de variables

Una variable creada dentro de una función es local, salvo que se indique otra cosa. Prefiere recibir los datos como argumentos y devolver resultados, en lugar de depender de variables globales.

```python
def duplicar(numero):
    resultado = numero * 2
    return resultado

print(duplicar(4))
```

## Anotaciones más expresivas

Las anotaciones pueden describir listas, valores opcionales y diccionarios. En Python 3.10 o posterior se puede usar `|` para una unión de tipos:

```python
def buscar_usuario(usuarios: dict[int, str], usuario_id: int) -> str | None:
    return usuarios.get(usuario_id)
```

Las anotaciones ayudan a personas y herramientas; no reemplazan validación de entrada en los límites de la aplicación. En APIs, Pydantic/FastAPI valida los datos HTTP según los modelos declarados.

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
7. **Usar `print()` donde el llamador espera un valor.** Imprimir y devolver son operaciones distintas.
8. **Mutar argumentos inesperadamente.** Documenta si una función modifica una lista/diccionario o devuelve una estructura nueva.
9. **Usar un argumento mutable como predeterminado.** El valor predeterminado se crea una vez al definir la función y puede conservar estado.
10. **Tratar anotaciones como validación automática.** Python no impone los tipos anotados durante una llamada normal.
11. **Usar `*args` y `**kwargs` indiscriminadamente.** Una firma explícita es más fácil de leer y verificar.

## Ejercicios

1. Escribe una función que convierta grados Celsius a Fahrenheit.
2. Escribe una función que reciba una lista de números y devuelva el promedio; decide qué hacer si la lista está vacía.
3. Escribe una función que reciba nombre y correo, y devuelva un diccionario de usuario.
4. Define un parámetro solo por palabra clave para controlar si el usuario se crea activo.
5. Llama a una función con argumentos desempaquetados desde una lista y un diccionario.
6. Escribe dos versiones de una función: una que modifica una lista recibida y otra que devuelve una nueva; compara sus efectos.
7. Añade una anotación `str | None` a una búsqueda y prueba el caso donde no hay resultado.
