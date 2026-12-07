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
| Selección | Torneo, k = 3 | La
