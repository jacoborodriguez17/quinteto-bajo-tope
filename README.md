# Quinteto de todas las épocas bajo tope salarial

**ICC390 · Cómputo Evolutivo · CETYS Universidad**
**Equipo:** Jesús Olivas Martínez · Jacobo Rodríguez · Hairen Yu
**Profesor:** Emmanuelle Ruelas Gómez

Un algoritmo genético que elige **cinco jugadores de la NBA**, actuales o retirados, para formar el quinteto más fuerte posible **sin pasar un presupuesto de salarios** y con al menos una base, un alero y un pívot.

---

## El problema

- **Qué se decide:** quiénes son los 5 jugadores del quinteto.
- **Jugadores:** actuales con su temporada 2025-26, o retirados con su mejor temporada desde 1985-86.
- **Restricciones:**
  - La suma de salarios no puede pasar el **100% del tope salarial**. Cada salario se mide como porcentaje del tope de su temporada, para poder comparar épocas.
  - Al menos **una base, un alero y un pívot**.
  - **5 jugadores distintos**.
- **Espacio de búsqueda:** con 1,247 jugadores hay C(1,247; 5) ≈ **2.49 × 10¹³** quintetos posibles. No se pueden revisar todos.

### Función de aptitud

```
F = d · Σ OBPM + Σ DBPM + E − R

aptitud = F − 0.5 × (puntos de % del tope arriba del presupuesto) − 5 × (posiciones faltantes)
```

| Término | Fórmula | Qué representa |
|---|---|---|
| d | min(1, 100 / Σ USG%) | Solo hay un balón: si el uso de los cinco pasa de 100%, la ofensiva se diluye. |
| E | 3 · (1 − e^(−t/2)) | Espaciado; t = tiradores (≥ 36% en triples y ≥ 5 triples intentados por 100 posesiones). |
| R | 0.2 · max(0, 60 − Σ TRB%) | Castigo si el quinteto no rebotea. |

F **no es una suma** de valores individuales: el valor de un jugador depende de los otros cuatro. Por eso la programación lineal entera no garantiza el óptimo y usamos un algoritmo genético.

### Algoritmo genético

| Pieza | Decisión | Por qué |
|---|---|---|
| Individuo | 5 enteros: el índice de cada jugador en el catálogo | Con bits habría códigos sin jugador. |
| Población | 100 quintetos | — |
| Selección | Torneo, k = 3 | La aptitud puede ser negativa; la ruleta no lo permite. |
| Cruce | De conjuntos, probabilidad 0.9 | Los hijos nunca repiten jugadores. |
| Mutación | Sustituir un jugador, probabilidad 0.2 por gen | Es el cambio más pequeño posible. |
| Reemplazo | Generacional con 2 élites | No perder el mejor quinteto. |
| Presupuesto | 10,000 evaluaciones por corrida | El mismo para todos los métodos. |

**Líneas base:**
1. **Azar:** 10,000 quintetos al azar por corrida, 30 corridas.
2. **Programación lineal entera** (`scipy.optimize.milp`): maximiza la suma de BPM con el presupuesto y las posiciones. Da el óptimo de la suma, no de F.

**Criterio de éxito** (fijado antes de correr): la mediana de la aptitud del algoritmo genético en 30 corridas supera a la programación lineal entera.

---

## Contenido del repositorio

| Archivo | Qué es |
|---|---|
| `ICC390_catalogo_jugadores_(2).ipynb` | Descarga y limpia los datos, y construye el catálogo de jugadores. |
| `ICC390_aptitud_(2).ipynb` | Función de aptitud, líneas base, algoritmo genético y barrido de parámetros. |
| `catalogo_jugadores.csv` | Catálogo ya construido (1,247 jugadores). Permite correr el algoritmo sin Kaggle. |
| `README.md` | Este archivo. |

---

## Cómo ejecutarlo

Los notebooks están hechos para **Google Colab**. Solo se necesita una cuenta de Google y un navegador.

### Opción rápida: solo el algoritmo (recomendada)

Usa el catálogo que ya está en el repositorio. No necesita Kaggle.

1. Descarga `catalogo_jugadores.csv` de este repositorio.
2. Abre `ICC390_aptitud_(2).ipynb` en Colab:
   [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jacoborodriguez17/quinteto-bajo-tope/blob/main/ICC390_aptitud_%282%29.ipynb)
3. En la celda 1, elige en el menú desplegable `MODO_JUGADORES`: `todos`, `actuales` o `retirados`. Los resultados del proyecto usan `todos`.
4. Menú **Entorno de ejecución → Ejecutar todas**.
5. En la celda 2 aparece el botón **"Elegir archivos"**: sube `catalogo_jugadores.csv`.

Para cambiar de modo, elige otro valor en la celda 1 y corre desde esa celda hacia abajo (**Entorno de ejecución → Ejecutar celda seleccionada y siguientes**). No hace falta subir el archivo otra vez.

**Tiempos aproximados:** las 30 corridas del algoritmo tardan unos 30 segundos; el barrido de parámetros (paso 14, 810 corridas) tarda unos 15 minutos.

### Opción completa: construir el catálogo desde cero

Solo es necesaria si quieres volver a generar `catalogo_jugadores.csv`.

1. **Token de Kaggle (una sola vez):**
   1. En kaggle.com: foto de perfil → **Settings** → sección **API** → crea un token nuevo y **cópialo** (Kaggle solo lo muestra una vez).
   2. En Colab, abre el panel de **Secretos** (icono de llave a la izquierda) y crea un secreto llamado `KAGGLE_API_TOKEN` con el token como valor.
   3. Activa el interruptor **Acceso del notebook** en ese secreto.
2. Abre `ICC390_catalogo_jugadores_(2).ipynb` en Colab:
   [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jacoborodriguez17/quinteto-bajo-tope/blob/main/ICC390_catalogo_jugadores_%282%29.ipynb)
3. Menú **Entorno de ejecución → Ejecutar todas**.
4. Al terminar, descarga `catalogo_jugadores.csv` desde el panel de archivos (icono de carpeta). Colab borra los archivos al cerrar la sesión.
5. Sigue la opción rápida con ese archivo.

No compartas tu token de Kaggle ni lo escribas en el código: funciona como una contraseña.

### Librerías

Todas vienen instaladas en Colab: `pandas`, `numpy`, `scipy`, `matplotlib`, `requests` y `kagglehub`.

---

## Fuentes de datos

| Fuente | Qué aporta | Temporadas |
|---|---|---|
| Kaggle · [sumitrodatta/nba-aba-baa-stats](https://www.kaggle.com/datasets/sumitrodatta/nba-aba-baa-stats) (datos de Basketball-Reference) | Estadísticas avanzadas y por 100 posesiones | Desde 1985-86 |
| Kaggle · [ulrikthygepedersen/nba-player-salaries](https://www.kaggle.com/datasets/ulrikthygepedersen/nba-player-salaries) | Salarios | 1985-2018 |
| GitHub · [gabriel1200/site_Data](https://github.com/gabriel1200/site_Data) | Salarios por nombre, salarios 2025-26 y tope salarial | Salarios 1991-2024 y 2025-26; tope desde 1984-85 |

**Reglas del catálogo:**
- Salario expresado como % del tope salarial de su temporada.
- Mínimo de 1,500 minutos en la temporada.
- Retirados: su temporada de mayor BPM que tenga salario conocido.
- Posiciones: PG y SG = base; SF = alero; PF y C = pívot.

**Limitaciones conocidas:**
- ESPN, Basketball-Reference y NBA.com bloquean las descargas desde Colab, por eso los salarios de 2025-26 vienen de GitHub.
- Ninguna fuente disponible tiene los salarios de 2024-25. Los retirados cuya mejor temporada fue esa entran con su siguiente mejor temporada con salario.
- El catálogo tiene 131 jugadores actuales y 1,116 retirados. Los actuales son pocos por el filtro de minutos y los salarios encontrados.

---

## Resultados obtenidos

Modo `todos`, 30 corridas por método (semillas 0 a 29), 10,000 evaluaciones por corrida.

| Método | Mediana | Mejor | Peor | Tasa de éxito |
|---|---|---|---|---|
| Algoritmo genético | 43.99 | 45.08 | 39.43 | 60% |
| Azar | 26.97 | 34.02 | 24.13 | 0% |
| Programación lineal entera | 43.83 | — | — | — |

- **El criterio de éxito se cumple**, por un margen pequeño (+0.16).
- **Mejor configuración del barrido:** torneo k = 5, mutación 0.2 y penalización salarial 1.0, con 66.7% de éxito y 96.7% de corridas válidas.
- Una probabilidad de mutación de 0.4 dio la peor mediana en todas las combinaciones.
- **Por qué gana:** el algoritmo y la programación lineal entera coinciden en 4 jugadores (Jokić, Jordan, Gilgeous-Alexander y Wembanyama). La programación lineal entera elige a Vince Carter por su BPM; el algoritmo elige a Shawn Marion, que tiene menos BPM pero usa menos el balón y defiende mejor, y el quinteto completo rinde más (F de 43.83 a 44.27).

> **Pendiente:** los pesos de F (3, 0.2 y 60) son valores iniciales. Se calibrarán con quintetos reales de NBA.com (temporadas 1996-97 a 2024-25, con al menos 850 posesiones). Estos resultados pueden cambiar después de la calibración.
