# 2. Manejo de cadenas

Una cadena (`str`) es una secuencia de caracteres. Se escribe entre comillas simples o dobles. Usa comillas triples para texto de varias líneas.

```python
saludo = "Hola"
otro_saludo = '¡Bienvenido!'
poema = """Primera línea
Segunda línea"""
```

## Combinar y repetir

```python
nombre = "Marta"
mensaje = "Hola, " + nombre
print(mensaje)
print("ja" * 3)  # jajaja
```

Para incluir valores dentro de una cadena, normalmente conviene usar una f-string:

```python
nombre = "Marta"
edad = 25
print(f"Me llamo {nombre} y tengo {edad} años.")
print(f"El año que viene tendré {edad + 1}.")
```

## Índices y posiciones

Las posiciones empiezan en cero. Los índices negativos cuentan desde el final.

```python
lenguaje = "Python"
print(lenguaje[0])   # P
print(lenguaje[1])   # y
print(lenguaje[-1])  # n
```

Intentar acceder a un índice inexistente produce `IndexError`.

## Rebanadas (slicing)

La forma general es `texto[inicio:fin:paso]`. El inicio se incluye y el fin se excluye.

```python
palabra = "programar"
print(palabra[0:4])  # prog
print(palabra[4:])   # ramar
print(palabra[:3])   # pro
print(palabra[::2])  # pormr
print(palabra[::-1]) # ramargorp
```

## Métodos útiles

Los métodos producen un resultado nuevo; las cadenas son inmutables, así que no se modifican en el lugar.

```python
frase = "  Aprender Python es útil  "
print(frase.lower())
print(frase.upper())
print(frase.strip())
print(frase.replace("útil", "divertido"))
print("uno,dos,tres".split(","))
print("-".join(["2026", "12", "02"]))
```

Más métodos de consulta:

```python
texto = "Python para principiantes"
print(texto.startswith("Python"))  # True
print(texto.endswith("s"))         # True
print(texto.find("para"))          # Índice; -1 si no aparece
print(texto.count("i"))            # Número de apariciones
```

## Longitud y pertenencia

```python
texto = "Hola"
print(len(texto))        # 4
print("ol" in texto)     # True
print("adiós" not in texto)  # True
```

`len()` cuenta caracteres, incluidos espacios y signos.

## Errores comunes

1. **Olvidar que el índice final de un slicing no se incluye.** `texto[0:3]` devuelve tres caracteres como máximo.
2. **Intentar cambiar un carácter directamente.** `texto[0] = "P"` falla porque las cadenas son inmutables. Crea una cadena nueva con slicing o `replace()`.
3. **Concatenar tipos incompatibles.** `"Edad: " + 20` falla; usa `f"Edad: {20}"`.
4. **Olvidar guardar el resultado de un método.** `texto.upper()` no cambia `texto`; usa `texto = texto.upper()` si quieres conservar el resultado.
5. **Confundir `find()` con una excepción.** `find()` devuelve `-1` cuando no encuentra el texto; `index()` produce `ValueError`.

## Ejercicios

1. Guarda tu nombre completo y muestra sus letras en mayúsculas y minúsculas.
2. Pide o define una frase y muestra su longitud, su primera letra y las últimas tres letras.
3. Convierte `"ana,pedro,luisa"` en una lista de nombres y luego únelos con `" | "`.
