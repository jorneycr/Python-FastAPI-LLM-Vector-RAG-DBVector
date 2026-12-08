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

## Ejercicios

1. Crea una lista de cinco tareas, añade una, elimina otra y recórrela mostrando su número.
2. Cuenta cuántas veces aparece cada palabra en una frase usando un diccionario.
3. Dadas dos listas de etiquetas, encuentra las que tienen en común mediante conjuntos.
4. Representa un usuario con un diccionario que contenga nombre, correo y una lista de roles.
