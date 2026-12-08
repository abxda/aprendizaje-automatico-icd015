# Práctica 2 · Optimización con Python

**Aprendizaje Automático (ICD-015) · Ingeniería en Ciencia de Datos · Universidad Aurora**
Unidad 2 · Problemas de optimización

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/abxda/aprendizaje-automatico-icd015/blob/main/practica-2/S2_Cuaderno_Optimizacion_con_Python.ipynb)

| Valor | Fecha límite | Dónde se entrega | Qué se entrega |
|---|---|---|---|
| **20 puntos** | lunes 21 de diciembre de 2026 | Plataforma institucional | El cuaderno resuelto, en dos archivos: `.ipynb` y PDF |

## Instrucciones

1. **Abrir el cuaderno** con el botón «Abrir en Colab» de esta página. Se necesita una cuenta de Google; no hay que instalar ni descargar nada.
2. **Guardar una copia propia:** menú `Archivo → Guardar una copia en Drive`. Se trabaja siempre sobre esa copia.
3. **Ejecutar el cuaderno completo y en orden** (`Entorno de ejecución → Ejecutar todo`) y leer cada parte: la práctica reutiliza las funciones y los datos que ahí se definen.
4. **Resolver los ejercicios** de la sección «Práctica 2», al final del cuaderno. El código va en celdas de código y las respuestas escritas en celdas de texto (`+ Texto`), debajo de cada ejercicio.
5. **Comprobar** que el cuaderno corre de principio a fin sin errores: `Entorno de ejecución → Reiniciar sesión y ejecutar todo`.
6. **Descargar los dos archivos:** `Archivo → Descargar → Descargar .ipynb` y `Archivo → Imprimir → Guardar como PDF`.
7. **Subir ambos archivos** a la tarea «Práctica 2» de la plataforma institucional antes de la fecha límite.

Las dudas se atienden en el foro de la asignatura, dentro de la plataforma institucional.

## Ejercicios

**E1 · Función objetivo (3 puntos).** En la Parte 1, sustituir el error cuadrático medio por el **error absoluto medio**, `np.mean(np.abs(tiempo - y_hat))`. Dibujar la nueva curva $J(w)$, localizar su mínimo con la rejilla y comparar con el resultado original. Explicar en 3 a 5 líneas en qué se parecen y en qué difieren las dos curvas.

**E2 · Tasa de aprendizaje (4 puntos).** Con el descenso de gradiente de la Parte 2, encontrar por experimentación: (a) una $\eta$ con la que 25 pasos no alcancen para llegar a menos de 0.1 del mínimo; (b) la $\eta$ más grande que todavía converge (con dos decimales); (c) una $\eta$ que diverja. Incluir la gráfica de los tres casos y explicar cada comportamiento.

**E3 · Óptimo local y global (3 puntos).** Para la función `f` de la Parte 3, lanzar 5, 20 y 100 inicios al azar y registrar en una tabla qué proporción llega al óptimo global. Comparar con `dual_annealing` y responder: ¿cuántos reinicios harían falta para confiar en el resultado?, ¿qué cuesta cada alternativa?

**E4 · Restricciones (3 puntos).** Al taller de la Parte 4 se le añade una restricción: cada alebrije chico usa 1 kg de madera de copal y cada grande 2 kg, y solo hay 36 kg por semana. Plantear la nueva restricción, resolver con `linprog`, dibujar la nueva región factible e interpretar qué restricciones quedan activas y cuánto cambia la utilidad.

**E5 · Agente viajero (3 puntos).** Elegir 12 capitales que incluyan la de la entidad de residencia. Aplicar vecino más cercano desde tres salidas distintas y 2-opt a cada resultado. Reportar los kilómetros en una tabla, dibujar la mejor ruta y explicar por qué no puede asegurarse que sea la óptima.

**E6 · Coloreo (2 puntos).** Plantear un problema de horarios con al menos 7 materias y sus conflictos (materias que comparten estudiantes), representarlo como grafo y obtener con `colorear_con` el mínimo número de horarios necesario.

**E7 · Presentación (2 puntos).** Cuaderno ejecutado de principio a fin sin errores, respuestas ordenadas, redacción y ortografía cuidadas.

## Rúbrica

| Criterio | Puntos | Desempeño esperado (puntaje completo) | Desempeño parcial (la mitad) |
|---|---|---|---|
| E1 · Función objetivo | 3 | Curva correcta, mínimo localizado y comparación argumentada | Curva sin comparación |
| E2 · Tasa de aprendizaje | 4 | Los tres casos encontrados, con gráfica e interpretación correcta del papel de η | Casos sin interpretación, o solo dos |
| E3 · Local y global | 3 | Tabla completa, comparación con el método global y respuesta razonada sobre el costo | Tabla sin análisis |
| E4 · Restricciones | 3 | Restricción bien planteada, solución, gráfica e interpretación de las restricciones activas | Solución numérica sin interpretación |
| E5 · Agente viajero | 3 | Tabla de tres salidas, mejor ruta dibujada y explicación del óptimo local | Rutas sin tabla o sin explicación |
| E6 · Coloreo | 2 | Grafo bien construido y mínimo de horarios justificado | Grafo sin resolver o sin justificar |
| E7 · Presentación | 2 | Ejecución completa en orden, formato cuidado, sin faltas de ortografía | Celdas con error o desorden que dificulta la lectura |
| **Total** | **20** | | |

Cada entrega recibe retroalimentación individual con los avances, las áreas de mejora y los logros alcanzados.

---
Abel Coronado ([abxda](https://github.com/abxda))
