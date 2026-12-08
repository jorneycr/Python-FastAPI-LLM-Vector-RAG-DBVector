# Prácticas 1: fundamentos de Python

Resuelve estos ejercicios en archivos `.py`. Sigue el orden: cada sección utiliza ideas de las anteriores. Intenta resolverlos antes de consultar tus notas.

## Cómo trabajar

1. Crea una carpeta `practicas` y guarda cada ejercicio en un archivo separado.
2. Ejecuta el archivo con `python nombre.py`.
3. Prueba el caso normal y al menos un caso límite.
4. Si algo falla, lee el tipo de excepción y la línea indicada.
5. Escribe en comentarios o en tus notas qué aprendiste y qué cambiarías.

---

## Práctica 1 — Variables y tipos

### A. Perfil básico

Crea variables para nombre, edad, ciudad y si estás estudiando Python. Muestra cada valor junto al resultado de `type()`.

**Comprueba:** texto es `str`, edad es `int` y el estado de estudio es `bool`.

### B. Conversión

Guarda el texto `"42"`, conviértelo a entero, suma 8 y muestra el resultado.

**Reto:** convierte `"4.75"` a decimal y multiplícalo por 2.

### C. Precio de compra

Crea variables de precio y unidades; calcula subtotal. Muestra el precio con dos decimales.

**Prueba:** cambia las unidades a 0 y piensa qué debería mostrar el programa.

---

## Práctica 2 — Cadenas

### A. Tarjeta de presentación

Con nombre y ocupación, imprime una presentación usando una f-string.

### B. Inspeccionar texto

Dada la cadena `"  Python para APIs  "`, imprime:

- longitud original;
- texto sin espacios en los extremos;
- versión en mayúsculas;
- primeras seis letras;
- si contiene `"APIs"`.

### C. Formatear nombre

Recibe o define un nombre con espacios extra y mayúsculas mezcladas. Límpialo y muéstralo en formato de título.

**Nota:** `title()` es suficiente para el ejercicio, pero no maneja correctamente todos los nombres propios del mundo real.

---

## Práctica 3 — Entrada y salida

### A. Calculadora de edad

Pide nombre y edad. Muestra un saludo y la edad dentro de cinco años.

**Comprueba:** recuerda que `input()` devuelve una cadena.

### B. Rectángulo

Pide ancho y alto decimales. Calcula área y perímetro.

### C. Entrada inválida

Pide un entero dentro de un bloque `try`/`except ValueError`. Si la entrada no se puede convertir, muestra un mensaje; si se puede, indica si es par.

---

## Práctica 4 — Operadores

### A. Par o impar

Pide un entero e indica el resultado con `%`.

### B. Conversor de segundos

Pide una cantidad de segundos y conviértela a minutos y segundos restantes con `//` y `%`.

### C. Comparador

Pide dos números y muestra cuál es mayor o si son iguales.

**Reto:** comprueba también si el primero está entre 1 y 100, inclusive.

---

## Práctica 5 — Condicionales

### A. Clasificador de temperatura

Pide una temperatura y decide una etiqueta de frío, templado o calor. Elige rangos, documenta los límites y prueba justo en cada frontera.

### B. Acceso

Pide edad y si tiene invitación. Permite acceso únicamente si cumple la regla que determines; expresa la condición claramente con `and`/`or` y paréntesis.

### C. Calculadora con menú

Pide dos números y una operación (`+`, `-`, `*`, `/`). Rechaza operadores desconocidos y evita dividir entre cero.

---

## Práctica 6 — Ciclos

### A. Tabla de multiplicar

Pide un entero e imprime su tabla del 1 al 10.

### B. Suma acumulada

Suma los números del 1 al N, donde N lo introduce la persona. Compara el resultado con la fórmula `N * (N + 1) // 2`.

### C. Adivina el número

Fija un número secreto y permite intentos hasta acertar. Da pistas de “mayor” o “menor” y cuenta intentos.

**Reto:** limita los intentos y termina con un mensaje distinto si se agotan.

---

### D. Trazar un ciclo y diseñar un centinela

Antes de ejecutar, crea una tabla de valores para un `while` que suma una secuencia. Después implementa un ciclo que lea números hasta que se presione Enter y muestre suma, cantidad y promedio.

**Casos límite:** ninguna entrada, un número, varios números, texto no numérico.

### E. Validación con `while not`

Pide una respuesta hasta que sea una opción válida de un menú. Acepta la entrada sin distinguir mayúsculas y minúsculas. Escribe una versión con `while not es_valido` y otra con `while True` más `break`; compara cuál queda más clara.

### F. Ciclos anidados y control

Genera una tabla de multiplicar del 1 al 5. Luego detén solo el ciclo interno al alcanzar un límite; explica por qué el ciclo externo continúa.

---

## Práctica 7 — Colecciones

### A. Lista de tareas

Permite agregar tres tareas a una lista, listarlas con numeración y eliminar una por valor.

### B. Inventario con diccionario

Crea un diccionario de productos y cantidades. Actualiza una cantidad, agrega un producto y muestra todos los pares clave/valor.

### C. Frecuencia de palabras

Dada una frase, conviértela a minúsculas, separa las palabras y cuenta repeticiones con un diccionario.

**Reto:** quita signos de puntuación sencillos antes de contar.

### D. Conjuntos

Dadas dos listas de intereses, muestra intereses comunes, todos los intereses únicos y los que aparecen solo en la primera.

### E. Alias y copias

Asigna una lista a dos nombres, modifica usando el segundo y explica el resultado. Repite con `copy()`. Crea también una lista anidada y observa qué comparte la copia superficial.

### F. `zip`, `enumerate` y `sorted`

Recorre productos con numeración y combina productos con precios. Prueba listas de diferente longitud y define cómo validar que el inventario esté completo.

### G. Comprensiones

Genera una lista de cuadrados de los números pares entre 1 y 20, un conjunto de iniciales únicas y un diccionario de número a cuadrado. Reescribe al menos una comprensión como un ciclo normal.

### H. Frecuencia

Cuenta palabras con `Counter`, muestra las tres más frecuentes y compara el resultado con una solución manual usando un diccionario.

---

## Práctica 8 — Funciones

### A. Conversión de temperatura

Escribe funciones `celsius_a_fahrenheit(celsius)` y `fahrenheit_a_celsius(fahrenheit)`. Prueba valores conocidos.

### B. Resumen de notas

Escribe una función que reciba una lista de notas y devuelva el promedio. Decide explícitamente qué hacer si recibe una lista vacía.

### C. Validador

Escribe una función que reciba un nombre y devuelva `True` solo si, después de quitar espacios, no está vacío.

**Reto:** añade anotaciones de tipos y un docstring de una línea.

### D. Parámetros y valores predeterminados

Escribe `crear_perfil(nombre, correo, *, activo=True)` para devolver un diccionario. El parámetro `activo` debe pasarse por nombre. Prueba valores predeterminados y argumentos nombrados.

### E. Colección mutable como argumento

Escribe una función que agregue una tarea a una lista existente. Luego escribe otra que devuelva una lista nueva. Llama ambas y observa si la lista original cambia.

### F. Desempaquetado

Crea una función que reciba coordenadas `x` e `y`; llámala desempaquetando una tupla. Después repite pasando parámetros nombrados desde un diccionario.

---

## Práctica 9 — Clases y objetos

### A. Libro

Crea una clase `Libro` con título, autor y año. Añade un método que devuelva una descripción.

### B. Cuenta bancaria

Crea una clase `Cuenta` con titular y saldo. Añade `depositar()` y `retirar()`; rechaza cantidades no positivas y retiros mayores que el saldo.

### C. Artículo con dataclass

Representa un artículo con nombre, precio y cantidad usando `dataclass`. Añade una propiedad o método que calcule el subtotal.

### D. Atributos de clase e instancia

Crea una clase con una constante compartida y una lista propia por instancia. Crea dos objetos y demuestra que cambiar los datos de uno no altera el otro.

### E. Constructor alternativo

Crea una clase `Usuario` con un `@classmethod` que reciba un nombre completo y devuelva una instancia correctamente inicializada. Define cuándo sería más simple una función independiente.

### F. Anotaciones no validan

Pasa un tipo inesperado al constructor de una `dataclass` con anotaciones. Registra qué pasa y añade validación explícita si el dominio la necesita.

---

## Práctica 10 — POO aplicada

### A. Notificadores

Crea `NotificadorConsola` y `NotificadorArchivo`, ambos con `enviar(mensaje)`. Escribe una función que trabaje con ambos sin comprobar su clase concreta.

### B. Composición

Crea una clase `Biblioteca` que contenga una lista de libros. Implementa agregar y buscar por título.

### C. Errores de dominio

Haz que retirar dinero de una cuenta con saldo insuficiente produzca un error claro. Decide dónde se captura la excepción: en la lógica o en el punto de entrada del programa.

### D. Protocolo de objetos

Crea una clase `Bolsa` con `__len__` y `__repr__`. Usa `len(bolsa)` y `print(bolsa)`; no llames manualmente `bolsa.__len__()`.

### E. Sustituibilidad

Escribe una función `enviar_aviso(canal, mensaje)` que dependa de un método `enviar`. Pruébala con dos implementaciones distintas sin usar `isinstance` ni comprobar el nombre de la clase.

---

## Mini proyecto — Agenda de contactos

Amplía el ejemplo de [proyecto integrador](11_proyecto_integrador.md):

1. Agrega, lista, busca, actualiza y elimina contactos.
2. Normaliza la clave de búsqueda para que no dependa de mayúsculas.
3. Separa cada operación en una función.
4. Maneja entradas vacías y opciones inválidas.
5. Guarda y carga la agenda desde JSON.
6. Añade una opción para salir y prueba iniciar el programa sin archivo previo.

**Entrega mínima:** código que se puede ejecutar, un archivo JSON de ejemplo y una lista manual de cinco casos de prueba.

## Autoevaluación

Para cada ejercicio, marca: `lo resolví sin notas`, `lo resolví consultando` o `necesito practicar`. Repite los de la última categoría después de unos días, sin copiar la solución anterior.
