# Práctica 1 · De las reglas al aprendizaje

**Aprendizaje Automático (ICD-015) · Ingeniería en Ciencia de Datos · Universidad Aurora**
Unidad 1 · Inicios de la inteligencia artificial

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/abxda/aprendizaje-automatico-icd015/blob/main/practica-1/S1_Cuaderno_De_las_reglas_al_aprendizaje.ipynb)

| Valor | Fecha límite | Dónde se entrega | Qué se entrega |
|---|---|---|---|
| **20 puntos** | lunes 14 de diciembre de 2026 | Plataforma institucional | El cuaderno resuelto, en dos archivos: `.ipynb` y PDF |

## Instrucciones

1. **Abrir el cuaderno** con el botón «Abrir en Colab» de esta página. Se necesita una cuenta de Google; no hay que instalar ni descargar nada.
2. **Guardar una copia propia:** menú `Archivo → Guardar una copia en Drive`. Se trabaja siempre sobre esa copia.
3. **Ejecutar el cuaderno completo y en orden** (`Entorno de ejecución → Ejecutar todo`) y leer cada parte: la práctica reutiliza las funciones y los datos que ahí se definen.
4. **Resolver los ejercicios** de la sección «Práctica 1», al final del cuaderno. El código va en celdas de código y las respuestas escritas en celdas de texto (`+ Texto`), debajo de cada ejercicio.
5. **Comprobar** que el cuaderno corre de principio a fin sin errores: `Entorno de ejecución → Reiniciar sesión y ejecutar todo`.
6. **Descargar los dos archivos:** `Archivo → Descargar → Descargar .ipynb` y `Archivo → Imprimir → Guardar como PDF`.
7. **Subir ambos archivos** a la tarea «Práctica 1» de la plataforma institucional antes de la fecha límite.

Las dudas se atienden en el foro de la asignatura, dentro de la plataforma institucional.

## Ejercicios

**E1 · Una regla propia (3 puntos).** Elegir **dos dígitos distintos de 0 y 1** (por ejemplo 3 y 8). Diseñar una regla manual de una o dos condiciones para distinguirlos, calcular su exactitud y compararla con la de `LogisticRegression` entrenada solo con esos dos dígitos. Explicar en 3 a 5 líneas qué resultó más difícil.

**E2 · Tres experimentos con el perceptrón (5 puntos).** Con los datos de la sección 2.1: (a) `ETA = 0.001`; (b) `ETA = 1.0`; (c) aumentar el traslape entre grupos cambiando las dispersiones `[1.0, 1.0]` por `[2.5, 2.5]`. Para cada caso, incluir la gráfica y explicar en 3 a 5 líneas qué cambió y por qué.

**E3 · Mini-ELIZA (2 puntos).** Añadir tres reglas nuevas y mostrar una conversación de al menos ocho turnos. Señalar el turno en el que se delata que el programa no entiende y explicar por qué.

**E4 · Medir la equidad (4 puntos).** Ejecutar la Parte 4 con `SESGO = 0`, `1.5` y `3`. Construir una tabla con la razón B/A de ambos modelos en los tres casos e interpretar: ¿cuándo falla la regla de los cuatro quintos?, ¿qué papel juega la zona?

**E5 · Ensayo breve (4 puntos).** En 300 a 400 palabras: describir un avance reciente de la inteligencia artificial y un dilema ético asociado, fijar una postura y sostenerla con argumentos. Citar al menos **tres fuentes** (una debe ser un artículo académico o un informe institucional).

**E6 · Presentación (2 puntos).** Cuaderno ejecutado de principio a fin sin errores, respuestas ordenadas, redacción y ortografía cuidadas.

## Rúbrica

| Criterio | Puntos | Desempeño esperado (puntaje completo) | Desempeño parcial (la mitad) |
|---|---|---|---|
| E1 · Regla propia | 3 | Regla funcional, exactitud calculada, comparación con el modelo y explicación clara | Regla sin comparación o sin explicación |
| E2 · Experimentos | 5 | Tres experimentos con gráfica e interpretación correcta del papel de η y del traslape | Experimentos ejecutados sin interpretación, o solo dos |
| E3 · Mini-ELIZA | 2 | Tres reglas nuevas que funcionan, conversación completa y análisis del fallo | Reglas añadidas sin análisis |
| E4 · Equidad | 4 | Tabla completa de los tres niveles e interpretación correcta de la variable indirecta | Tabla sin interpretación, o interpretación sin datos |
| E5 · Ensayo | 4 | Postura clara, argumentos sustentados, tres fuentes citadas, extensión solicitada | Opinión sin fuentes o descripción sin postura |
| E6 · Presentación | 2 | Ejecución completa en orden, formato cuidado, sin faltas de ortografía | Celdas con error o desorden que dificulta la lectura |
| **Total** | **20** | | |

Cada entrega recibe retroalimentación individual con los avances, las áreas de mejora y los logros alcanzados.

---
Abel Coronado ([abxda](https://github.com/abxda))
