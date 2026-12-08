# Práctica 3 · Agentes y búsqueda

**Aprendizaje Automático (ICD-015) · Ingeniería en Ciencia de Datos · Universidad Aurora**
Unidades 3 y 4 · Agentes inteligentes y algoritmos de búsqueda

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/abxda/aprendizaje-automatico-icd015/blob/main/practica-3/S3_Cuaderno_Agentes_y_busqueda.ipynb)

| Valor | Fecha límite | Dónde se entrega | Qué se entrega |
|---|---|---|---|
| **30 puntos** | lunes 28 de diciembre de 2026 | Plataforma institucional | El cuaderno resuelto, en dos archivos: `.ipynb` y PDF |

## Instrucciones

1. **Abrir el cuaderno** con el botón «Abrir en Colab» de esta página. Se necesita una cuenta de Google; no hay que instalar ni descargar nada.
2. **Guardar una copia propia:** menú `Archivo → Guardar una copia en Drive`. Se trabaja siempre sobre esa copia.
3. **Ejecutar el cuaderno completo y en orden** (`Entorno de ejecución → Ejecutar todo`) y leer cada parte: la práctica reutiliza las funciones y los datos que ahí se definen.
4. **Resolver los ejercicios** de la sección «Práctica 3», al final del cuaderno. El código va en celdas de código y las respuestas escritas en celdas de texto (`+ Texto`), debajo de cada ejercicio.
5. **Comprobar** que el cuaderno corre de principio a fin sin errores: `Entorno de ejecución → Reiniciar sesión y ejecutar todo`.
6. **Descargar los dos archivos:** `Archivo → Descargar → Descargar .ipynb` y `Archivo → Imprimir → Guardar como PDF`.
7. **Subir ambos archivos** a la tarea «Práctica 3» de la plataforma institucional antes de la fecha límite.

Las dudas se atienden en el foro de la asignatura, dentro de la plataforma institucional.

## Ejercicios

### Ejercicio A · Un agente para un ambiente que cambia (6 puntos)

Ambiente: pasillo de **4 cuartos**, `p_ensuciar = 0.05`, 60 pasos, `costo_mov = 1`.

1. Escribir la descripción **PEAS** del problema (medida de desempeño, ambiente, actuadores, sensores) en una tabla.
2. Encontrar el valor de `paciencia` del `AgenteConModelo` que obtiene el mayor desempeño medio. Mostrar una tabla o gráfica con al menos cinco valores probados.
3. Comparar ese agente con el `AgenteReflejo` y explicar, en 80 a 120 palabras, por qué gana uno u otro **en este ambiente**.

### Ejercicio B · Comportamiento emergente (6 puntos)

1. Ejecutar el modelo de Schelling con tolerancias `0.2`, `0.4` y `0.6` (misma semilla).
2. Presentar, para cada una, el porcentaje final de vecinos iguales y el número de rondas.
3. Explicar, en 80 a 120 palabras, qué significa aquí «emergente» y dar **un** ejemplo de otro sistema —real o digital— donde reglas individuales simples produzcan un patrón colectivo.

### Reporte técnico · Tres aplicaciones de la búsqueda en ciencia de datos (12 puntos)

Para **cada una** de las tres aplicaciones se documenta: **procedimiento** (qué es un estado, qué es un vecino o un intento, cuál es la función objetivo), **resultado** obtenido con el código, y **alcances y límites** (cuándo conviene y cuándo falla).

| # | Aplicación | Experimento mínimo |
|---|---|---|
| 1 | Rutas: agente viajero con las 32 capitales | Comparar los tres métodos con 5 semillas y presentar mínimo, media y máximo en km |
| 2 | Hiperparámetros de un clasificador | Repetir rejilla y búsqueda aleatoria con 3 valores distintos de `random_state`; reportar la mejor exactitud de cada una |
| 3 | Selección de variables | Ejecutar el ascenso de colinas y comparar con el modelo de 30 variables; indicar cuántas variables se eligieron |

Cada aplicación ocupa como máximo una celda de resultados y un texto de 100 a 150 palabras.

### Conclusión (3 puntos)

En 120 a 180 palabras: ¿qué tienen en común un agente que limpia cuartos, un algoritmo que recorre un laberinto y un método que elige hiperparámetros? Usar los términos **estado**, **función objetivo** y **óptimo local**.

## Rúbrica

| Criterio | Puntos | Desempeño esperado (puntaje completo) | Desempeño insuficiente |
|---|---|---|---|
| **Ejercicio A · agentes** (contenido) | 6 | PEAS completo y correcto; al menos cinco valores de paciencia comparados; explicación que relaciona agente, ambiente y medida de desempeño | PEAS incompleto, sin comparación sistemática o sin explicación |
| **Ejercicio B · multiagente** (contenido) | 6 | Tres corridas con sus cifras; explicación correcta de emergencia y ejemplo pertinente | Cifras sin interpretación o ejemplo que no es emergente |
| **Reporte técnico** (contenido e interpretación) | 12 | Las tres aplicaciones con procedimiento, resultado y alcances y límites (4 puntos cada una); cifras que salen del código | Aplicaciones incompletas, cifras sin respaldo o límites omitidos |
| **Conclusión** (interpretación) | 3 | Integra los tres temas con los términos pedidos, sin errores conceptuales | Resumen sin integración o con errores conceptuales |
| **Cumplimiento de instrucciones y presentación** (formato) | 3 | Cuaderno ejecutado completo y sin errores, archivo `.ipynb` y PDF legibles, textos dentro de la extensión, ortografía cuidada | Celdas sin ejecutar, falta uno de los dos archivos, textos fuera de extensión |
| **Total** | **30** | | |

Cada entrega recibe retroalimentación individual en la plataforma, criterio por criterio.

---
Abel Coronado ([abxda](https://github.com/abxda))
