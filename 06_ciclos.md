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

## Errores comunes

1. **Crear un `while` infinito accidentalmente.** Asegúrate de actualizar la variable o cambiar la condición.
2. **Creer que `range(1, 5)` incluye el 5.** El límite final se excluye.
3. **Modificar una lista mientras la recorres.** Puede hacer que se salten elementos; crea otra lista o recorre una copia cuando sea apropiado.
4. **Usar `break` pensando que termina todos los ciclos anidados.** Solo sale del ciclo más cercano.
5. **Usar `range(len(lista))` para todo.** Si no necesitas índices, recorre directamente la colección; si sí los necesitas, considera `enumerate()`.

## Ejercicios

1. Imprime los números del 1 al 20, indicando cuáles son pares.
2. Suma los números del 1 al 100 usando un ciclo.
3. Recorre una lista de nombres e imprime solo los que empiezan con una letra determinada.
4. Crea un menú repetitivo que termine cuando la persona escriba `salir`.
