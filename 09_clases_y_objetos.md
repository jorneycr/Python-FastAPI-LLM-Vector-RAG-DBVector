# 9. Clases y objetos

Una clase define una estructura y comportamiento; un objeto es una instancia creada a partir de esa clase. Las clases son útiles cuando varios datos y operaciones pertenecen a una misma entidad.

## Crear una clase

```python
class Usuario:
    def __init__(self, nombre, correo):
        self.nombre = nombre
        self.correo = correo

    def presentarse(self):
        return f"Soy {self.nombre}."

usuario = Usuario("Sara", "sara@example.com")
print(usuario.nombre)
print(usuario.presentarse())
```

- `class Usuario:` define la clase.
- `__init__` se ejecuta cuando se crea una instancia.
- `self` representa la instancia actual y aparece como primer parámetro de los métodos de instancia.
- `self.nombre` y `self.correo` son atributos de esa instancia.

Cada objeto puede tener sus propios valores:

```python
primero = Usuario("Sara", "sara@example.com")
segundo = Usuario("Omar", "omar@example.com")
print(primero.nombre)
print(segundo.nombre)
```

## Métodos y estado

Un método es una función definida dentro de la clase. Puede leer o cambiar el estado del objeto.

```python
class Contador:
    def __init__(self, inicial=0):
        self.valor = inicial

    def incrementar(self):
        self.valor += 1

contador = Contador()
contador.incrementar()
print(contador.valor)  # 1
```

## Representación legible

`__repr__` puede proporcionar una representación útil del objeto para depuración.

```python
class Producto:
    def __init__(self, nombre, precio):
        self.nombre = nombre
        self.precio = precio

    def __repr__(self):
        return f"Producto(nombre={self.nombre!r}, precio={self.precio!r})"

print(Producto("Cuaderno", 4.5))
```

## `dataclass` para clases de datos

Si una clase principalmente guarda datos, `dataclass` genera métodos habituales, como el inicializador y una representación.

```python
from dataclasses import dataclass

@dataclass
class Articulo:
    nombre: str
    precio: float

articulo = Articulo("Cuaderno", 4.5)
print(articulo)
```

## Errores comunes

1. **Olvidar `self` en un método de instancia.** Python pasa la instancia automáticamente.
2. **Confundir clase con instancia.** `Usuario` es la clase; `Usuario(...)` crea un objeto.
3. **Crear por error datos compartidos en un atributo de clase mutable.** Si cada instancia necesita su propia lista, créala en `__init__`.
4. **Usar clases para todo.** Una función o un diccionario es más sencillo cuando no se necesita un objeto con estado y comportamiento asociados.
5. **Llamar `__init__` directamente.** Crea instancias como `Usuario(...)`, no llamando manualmente al inicializador.

## Ejercicios

1. Crea una clase `Libro` con título, autor y un método que muestre una descripción.
2. Crea una clase `Cuenta` con saldo, métodos para depositar y consultar el saldo.
3. Convierte una clase sencilla que solo guarda datos a una `dataclass`.
