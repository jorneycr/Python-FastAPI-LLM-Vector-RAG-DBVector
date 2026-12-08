# 14. Embeddings y vectores

## ¿Qué es un embedding?

Un embedding es una representación numérica de un elemento —por ejemplo, un texto— en un vector. Un modelo de embeddings transforma textos en listas de números que tienden a situar contenidos semánticamente relacionados cerca unos de otros. La dimensión, calidad y significado de esos números dependen del modelo.

```text
"Cómo restablecer mi contraseña" → [0.12, -0.08, 0.41, ...]
"No puedo acceder a mi cuenta" → [0.10, -0.02, 0.39, ...]
```

Los valores anteriores son ilustrativos, no embeddings reales.

## Vectores y similitud

Un vector es una secuencia ordenada de números. La similitud coseno compara la orientación de dos vectores y se define como:

`cos_sim(a, b) = (a · b) / (||a|| * ||b||)`

Un resultado más alto suele indicar que dos vectores son más similares para un modelo dado. El valor no es una probabilidad de que una respuesta sea verdadera.

## Ejemplo de similitud coseno

```python
import math

def similitud_coseno(a: list[float], b: list[float]) -> float:
    if len(a) != len(b):
        raise ValueError("Los vectores deben tener la misma dimensión")

    producto_punto = sum(x * y for x, y in zip(a, b))
    norma_a = math.sqrt(sum(x * x for x in a))
    norma_b = math.sqrt(sum(y * y for y in b))

    if norma_a == 0 or norma_b == 0:
        raise ValueError("No se puede comparar un vector de norma cero")

    return producto_punto / (norma_a * norma_b)

v1 = [1.0, 0.0]
v2 = [0.8, 0.2]
print(round(similitud_coseno(v1, v2), 3))
```

Este ejemplo enseña la matemática básica. No es una solución eficiente para millones de vectores.

## Crear embeddings en una aplicación real

El proceso depende del proveedor o modelo. La secuencia habitual es:

1. Escoger un modelo de embeddings adecuado al idioma, dominio, privacidad, licencia y costo.
2. Enviar textos al modelo con su SDK o servicio.
3. Recibir y guardar el vector junto con el texto o un identificador y metadatos.
4. Usar el mismo espacio de embeddings para consultas comparables.

No inventes embeddings convirtiendo letras o palabras arbitrariamente a números: eso no genera una representación semántica útil.

## Reglas importantes

- Si cambias el modelo de embeddings, puede ser necesario regenerar los vectores existentes.
- La dimensión del vector debe coincidir con la configuración del índice.
- Guarda el identificador del modelo y la versión del proceso para poder reproducir la indexación.
- No subas documentos confidenciales a un proveedor sin revisar privacidad, retención y permisos.
- En datos en español, comprueba el desempeño en español; no todos los modelos funcionan igual.

## Errores comunes

1. **Creer que un vector por sí solo contiene texto recuperable.** El embedding sirve para comparar; conserva también el documento o una referencia segura a él.
2. **Comparar vectores de modelos diferentes como si fueran equivalentes.** Sus espacios no necesariamente son compatibles.
3. **Interpretar similitud como verdad.** Un vecino cercano puede ser irrelevante, viejo o incorrecto.
4. **Olvidar ceros o dimensiones inconsistentes.** Valida dimensión y evita vectores de norma cero para coseno.
5. **Usar palabras clave y embeddings como si fueran lo mismo.** La búsqueda léxica y la semántica tienen fortalezas distintas; a veces conviene combinarlas.

## Ejercicios

1. Ejecuta la función de coseno con vectores idénticos, ortogonales y opuestos; observa los valores.
2. Explica por qué guardar el embedding sin texto ni identificador no basta para responder una consulta.
3. Describe qué metadata guardarías para rehacer una indexación en el futuro.
