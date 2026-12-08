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

## Caracteres, Unicode y texto

Las cadenas de Python son secuencias Unicode. Un carácter visible puede estar compuesto por más de un punto de código, así que `len()` cuenta elementos de la cadena, no necesariamente símbolos visuales percibidos como uno. Para el aprendizaje inicial, los índices y `len()` sirven para texto sencillo; no uses índices para cortar nombres de personas o texto multilingüe sin entender Unicode.

Las cadenas pueden contener comillas escapadas con `\\` o usando el otro tipo de comillas:

```python
frase = "Ella dijo: 'hola'"
otra = 'El archivo se llama "datos.txt"'
salto = "primera línea\nsegunda línea"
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

## Normalización básica y limpieza

Los métodos de cadenas distinguen mayúsculas y minúsculas. Para comparar texto de manera menos sensible a mayúsculas, suele convenir `casefold()`; para quitar espacios alrededor, `strip()`.

```python
entrada = "  PYTHON  "
normalizada = entrada.strip().casefold()
print(normalizada == "python")  # True
```

`strip()` sin argumento quita espacios en blanco de los extremos, no del medio. Con argumento interpreta los caracteres dados como un conjunto de caracteres que puede quitar en los extremos, no como una subcadena literal.

```python
print("--titulo--".strip("-"))  # titulo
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
6. **Esperar que `strip("ab")` quite la subcadena `"ab"`.** Quita cualquier combinación de los caracteres `a` y `b` en ambos extremos.
7. **Asumir que `len()` siempre cuenta símbolos visibles.** En Unicode algunos símbolos se forman con varios elementos.
8. **Usar `lower()` para toda comparación internacional.** `casefold()` está diseñado para comparaciones sin distinción de mayúsculas más completas.

## Ejercicios

1. Guarda tu nombre completo y muestra sus letras en mayúsculas y minúsculas.
2. Pide o define una frase y muestra su longitud, su primera letra y las últimas tres letras.
3. Convierte `"ana,pedro,luisa"` en una lista de nombres y luego únelos con `" | "`.
4. Limpia una entrada con espacios y compara dos nombres con `casefold()`.
5. Dada una ruta de archivo de Windows, explica por qué conviene usar una cadena raw como `r"C:\\datos\\notas.txt"` o `pathlib.Path`.
6. Comprueba qué devuelve `len("😀")` y describe por qué la longitud de texto Unicode puede diferir de lo que una persona percibe como caracteres visuales.
