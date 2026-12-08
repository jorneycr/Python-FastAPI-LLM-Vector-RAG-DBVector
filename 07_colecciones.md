# 7. Colecciones

Las colecciones guardan varios valores. Las principales son listas, tuplas, conjuntos y diccionarios.

## Listas: ordenadas y mutables

```python
frutas = ["manzana", "pera", "uva"]
print(frutas[0])
frutas.append("kiwi")
frutas[1] = "naranja"
frutas.remove("uva")
print(len(frutas))
```

`append()` agrega al final. `remove()` elimina por valor y produce `ValueError` si no está. `pop()` elimina y devuelve un elemento por índice (por defecto, el último).

### Recorridos y comprensiones

```python
for fruta in frutas:
    print(fruta)

cuadrados = [numero ** 2 for numero in range(1, 6)]
pares = [numero for numero in range(10) if numero % 2 == 0]
```

Una comprensión es útil cuando transforma o filtra de forma clara; si se vuelve difícil de leer, usa un ciclo normal.

## Copias, alias y mutabilidad

Asignar una colección a otro nombre crea un alias, no una copia:

```python
original = ["a", "b"]
alias = original
alias.append("c")
print(original)  # ['a', 'b', 'c']
```

Una copia superficial duplica el contenedor exterior, pero deja compartidos los objetos internos:

```python
original = [[1], [2]]
copia = original.copy()
copia.append([3])
copia[0].append(99)
print(original)  # [[1, 99], [2]]
```

La primera modificación interna se ve desde `original`. Para datos anidados complejos, diseña copias explícitas o estudia `copy.deepcopy()`; no lo uses automáticamente sin entender el costo y la semántica.

## Tuplas: ordenadas e inmutables

```python
coordenada = (10, 20)
x, y = coordenada
print(x, y)
```

Para una tupla de un solo elemento se necesita la coma: `(5,)`. Una tupla no permite reemplazar sus elementos, aunque un objeto mutable contenido dentro de ella sí podría cambiar.

## Conjuntos: valores únicos

Los conjuntos no conservan un orden para indexar y eliminan duplicados.

```python
etiquetas = {"python", "api", "python"}
print(etiquetas)  # Contiene cada etiqueta una vez
etiquetas.add("web")
print("api" in etiquetas)
```

Un conjunto vacío se crea con `set()`, no con `{}`; `{}` crea un diccionario.

Operaciones habituales:

```python
a = {1, 2, 3}
b = {3, 4, 5}
print(a | b)  # Unión
print(a & b)  # Intersección
print(a - b)  # Diferencia
```

## Desempaquetar y recorrer colecciones

Usa `enumerate()` para obtener índice y valor, `zip()` para recorrer secuencias en paralelo y `sorted()` para obtener una lista ordenada sin modificar la original.

```python
nombres = ["Ada", "Grace", "Linus"]
roles = ["científica", "ingeniera", "desarrollador"]

for numero, (nombre, rol) in enumerate(zip(nombres, roles), start=1):
    print(numero, nombre, rol)

print(sorted(nombres))
```

`zip()` termina al agotarse la secuencia más corta. Si las longitudes deben coincidir, compruébalo o usa una variante de `zip` que detecte longitudes distintas en una versión compatible de Python.

## Diccionarios: clave y valor

```python
usuario = {"nombre": "Nora", "edad": 31}
print(usuario["nombre"])
usuario["activo"] = True
usuario["edad"] = 32
```

Las claves deben ser únicas y de un tipo hashable (por ejemplo, cadenas o enteros). Si la clave puede faltar, `get()` permite dar un valor predeterminado:

```python
correo = usuario.get("correo", "sin correo")

for clave, valor in usuario.items():
    print(clave, valor)
```

`usuario["clave"]` produce `KeyError` si la clave no existe; `get()` devuelve `None` u otro predeterminado.

## Comprobaciones y métodos de diccionario

`setdefault()` inserta un valor predeterminado si una clave falta y luego devuelve el valor asociado. Para contar frecuencias, `collections.Counter` suele ser más directo:

```python
from collections import Counter

palabras = "python api python datos api python".split()
frecuencias = Counter(palabras)
print(frecuencias["python"])  # 3
print(frecuencias.most_common(2))
```

`dict.get()` no modifica el diccionario; `setdefault()` sí puede insertar una clave. Elige la operación que exprese la intención.

## Comprensiones

Las comprensiones crean una colección nueva a partir de un iterable. Admiten transformación y filtro:

```python
cuadrados_pares = [n ** 2 for n in range(10) if n % 2 == 0]
mapa_cuadrados = {n: n ** 2 for n in range(4)}
unicos = {letra.lower() for letra in "Python"}
```

No anides varias condiciones o ciclos si la comprensión se vuelve difícil de leer. Puedes usar un generador con paréntesis cuando el resultado se consume una sola vez y quieres evitar guardar toda la colección:

```python
suma = sum(n * n for n in range(1_000_000))
```

## Colecciones anidadas y JSON

Los objetos JSON se parecen a diccionarios y las listas JSON a listas de Python. Esta similitud es útil al construir APIs, aunque JSON tiene reglas y tipos más limitados que Python.

```python
pedido = {
    "id": 101,
    "cliente": {"nombre": "Nora"},
    "productos": ["libro", "lápiz"],
}
print(pedido["cliente"]["nombre"])
```

## Errores comunes

1. **Confundir `append()` con `extend()`.** `append(lista)` agrega esa lista como un solo elemento; `extend(lista)` agrega sus elementos.
2. **Buscar una clave inexistente con corchetes.** Usa `get()` si la ausencia es esperada o comprueba `if clave in diccionario`.
3. **Esperar un orden indexable en un conjunto.** Los conjuntos no admiten `conjunto[0]`.
4. **Crear `{}` pensando que es un conjunto vacío.** Es un diccionario vacío; usa `set()`.
5. **Modificar una lista mientras se recorre.** Considera una comprensión o crea una nueva lista.
6. **Copiar una lista con `b = a` creyendo que se duplica.** Ambas variables apuntan a la misma lista. `a.copy()` crea una copia superficial.
7. **Olvidar que una copia superficial comparte elementos anidados.** Cambiar un objeto interno mutable puede verse en ambas estructuras.
8. **Suponer que `zip()` detecta longitudes distintas.** Por defecto se detiene al agotarse la secuencia más corta.
9. **Usar una comprensión demasiado compleja.** Usa un ciclo normal si necesitas múltiples pasos, manejo de errores o depuración sencilla.
10. **Esperar que un diccionario ordene sus claves automáticamente.** Conserva orden de inserción en Python moderno, no orden alfabético; usa `sorted()` si lo necesitas.
11. **Mutar un diccionario mientras iteras sobre sus vistas.** Itera una copia de claves/ítems o construye un nuevo diccionario.

## Ejercicios

1. Crea una lista de cinco tareas, añade una, elimina otra y recórrela mostrando su número.
2. Cuenta cuántas veces aparece cada palabra en una frase usando un diccionario.
3. Dadas dos listas de etiquetas, encuentra las que tienen en común mediante conjuntos.
4. Representa un usuario con un diccionario que contenga nombre, correo y una lista de roles.
5. Predice la diferencia entre `copia = original`, `original.copy()` y una copia de una lista anidada; prueba mutar niveles distintos.
6. Usa `zip()` para combinar productos y precios, y detecta el caso en que las listas tengan longitudes distintas.
7. Cuenta palabras con `Counter` y crea una comprensión que devuelva las cinco palabras únicas ordenadas alfabéticamente.
8. Agrupa palabras por su primera letra en un diccionario usando `setdefault()` o `collections.defaultdict`.
