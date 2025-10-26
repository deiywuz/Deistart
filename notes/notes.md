# Learning Notes

> Regla: por cada video → **3 cosas aprendidas** + **1 duda** + **mini-práctica** + **siguiente paso**.

## [YYYY-MM-DD] Título del video
**Link:** <URL_DEL_VIDEO>  
**Duración vista:** X min

### ✅ 3 cosas aprendidas
1. …
2. …
3. …

### ❓ 1 duda que me quedó
- …

### 🧪 Mini-práctica (10–15 min)
- Pequeño ejercicio que haré para fijar el concepto (ej.: escribir una función `normalize_name()` y probar 3 casos).

### 🎯 Siguiente paso (mañana)
- Una acción concreta de 1 línea (ej.: “Implementar `token_similarity()` y testear 5 ejemplos”).

---

## Índice (opcional)
- [YYYY-MM-DD · Título del video](#yyyy-mm-dd-título-del-video)

## [2025-10-26] Pandas: lectura de CSV y filtrado básico
**Link:** https://youtu.be/xxxxx  
**Duración vista:** 32 min

### ✅ 3 cosas aprendidas
1. `pd.read_csv()` con `dtype` para evitar inferencias raras.
2. Filtrado con `df[df["score"] >= 80]` y encadenar condiciones con `&`.
3. Guardar limpio con `df.to_csv("clean.csv", index=False)`.

### ❓ 1 duda que me quedó
- ¿Cuándo conviene `usecols=` vs. cargar todo y luego seleccionar columnas?

### 🧪 Mini-práctica
- Cargar `students.csv`, filtrar “Masters” admitidos en 2022 y guardar `masters_2022.csv`.

### 🎯 Siguiente paso
- Probar `df.assign()` para crear una columna `admit_year_int`.
