# 3. Entrada y salida de datos

La salida muestra información; la entrada permite recibir datos de una persona o de otro sistema.

## Mostrar resultados con `print()`

```python
nombre = "Leo"
edad = 28
print("Nombre:", nombre)
print(f"{nombre} tiene {edad} años.")
```

`print()` acepta varios argumentos separados por comas. Por defecto los separa con espacios y termina con un salto de línea.

```python
print("rojo", "verde", "azul", sep=" | ")
print("Hola", end=" ")
print("otra vez")
```

## Leer datos con `input()`

`input()` muestra un mensaje opcional, espera que se escriba una línea y devuelve siempre una cadena (`str`).

```python
nombre = input("¿Cómo te llamas? ")
print(f"¡Hola, {nombre}!")
```

Para hacer cálculos, convierte la entrada al tipo adecuado:

```python
edad_texto = input("¿Qué edad tienes? ")
edad = int(edad_texto)
print(f"El próximo año tendrás {edad + 1}.")
```

Una versión más breve:

```python
altura = float(input("Tu altura en metros: "))
print(f"Altura registrada: {altura:.2f} m")
```

`:.2f` muestra dos cifras decimales en una f-string.

## Conversión y validación inicial

Si quien usa el programa escribe texto donde se esperaba un número, `int()` o `float()` puede lanzar `ValueError`. Más adelante aprenderás a manejarlo con `try` y `except`.

```python
texto = input("Escribe un número entero: ")
try:
    numero = int(texto)
except ValueError:
    print("Eso no era un número entero válido.")
else:
    print(f"El doble es {numero * 2}.")
```

No uses `eval(input(...))` para convertir entradas: puede ejecutar código arbitrario. Convierte con `int()`, `float()` u otra función específica.

## Entrada y salida en aplicaciones web

En una aplicación de terminal usas `input()` y `print()`. En una API web, los datos llegan como solicitudes HTTP y las respuestas salen como datos (a menudo JSON). FastAPI se encargará de recibir y validar solicitudes mediante parámetros y modelos; `input()` no se usa para pedir datos a quien llama a una API.

## Errores comunes

1. **Suponer que `input()` devuelve un número.** Siempre devuelve `str`; convierte antes de calcular.
2. **Usar la coma decimal.** `float()` espera normalmente `3.5`, no `3,5`.
3. **No contemplar una entrada vacía o inválida.** Valida o captura `ValueError` cuando corresponda.
4. **Mostrar demasiados decimales.** Usa formato como `:.2f` si necesitas limitar la presentación.
5. **Usar `eval()` para convertir texto.** No lo hagas con entrada no confiable.

## Ejercicios

1. Pide un nombre y una ciudad, y muestra un saludo usando una f-string.
2. Pide dos números decimales y muestra su suma y su producto.
3. Pide una edad y muestra qué edad tendrá dentro de cinco años; maneja una entrada no numérica.
