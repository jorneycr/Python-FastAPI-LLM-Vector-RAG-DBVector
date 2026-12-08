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

## Validación repetida de entradas

Cuando un valor es necesario y debe cumplir una regla, conviene pedirlo hasta que sea válido. La validación decide si el valor tiene la forma o el rango esperado; no debe confundirse con una garantía de que la persona ingresó información verdadera.

```python
while True:
    texto = input("Edad (0 a 120): ").strip()
    try:
        edad = int(texto)
    except ValueError:
        print("Escribe un número entero.")
        continue

    if 0 <= edad <= 120:
        break
    print("La edad debe estar entre 0 y 120.")

print(f"Edad registrada: {edad}")
```

Aquí `while True` crea un ciclo intencional; `continue` vuelve a pedir si no se pudo convertir y `break` termina solo cuando la edad pasa el rango. El ciclo también podría escribirse con una bandera `while not edad_valida:`. Elige el patrón que te resulte más claro y asegúrate de tener una ruta de salida.

## `print()` y formato de salida

`print()` convierte cada argumento a texto. Puedes elegir separador y final; `repr()` muestra una representación útil para depuración, por ejemplo para ver espacios y saltos de línea.

```python
valor = " hola\n"
print(valor)       # Se imprime el salto de línea contenido
print(repr(valor)) # Muestra los caracteres escapados
print("a", "b", sep=", ", end=".")
```

## Entrada y salida en aplicaciones web

En una aplicación de terminal usas `input()` y `print()`. En una API web, los datos llegan como solicitudes HTTP y las respuestas salen como datos (a menudo JSON). FastAPI se encargará de recibir y validar solicitudes mediante parámetros y modelos; `input()` no se usa para pedir datos a quien llama a una API.

## Errores comunes

1. **Suponer que `input()` devuelve un número.** Siempre devuelve `str`; convierte antes de calcular.
2. **Usar la coma decimal.** `float()` espera normalmente `3.5`, no `3,5`.
3. **No contemplar una entrada vacía o inválida.** Valida o captura `ValueError` cuando corresponda.
4. **Mostrar demasiados decimales.** Usa formato como `:.2f` si necesitas limitar la presentación.
5. **Usar `eval()` para convertir texto.** No lo hagas con entrada no confiable.
6. **Validar solo el tipo y no el rango.** Una edad puede ser un entero y aun así no tener sentido en el dominio del programa.
7. **Usar `while True` sin salida alcanzable.** Asegúrate de que una condición pueda producir `break` o cambia el estado del ciclo.
8. **Confundir limpiar datos con validarlos.** `strip()` quita espacios externos, pero no comprueba que un dato cumpla las reglas del negocio.

## Ejercicios

1. Pide un nombre y una ciudad, y muestra un saludo usando una f-string.
2. Pide dos números decimales y muestra su suma y su producto.
3. Pide una edad y muestra qué edad tendrá dentro de cinco años; maneja una entrada no numérica.
4. Repite la solicitud con `while not` hasta que se ingrese una edad entera entre 0 y 120.
5. Muestra una cadena que contiene espacios y saltos de línea con `print()` y `repr()`; compara las salidas.
