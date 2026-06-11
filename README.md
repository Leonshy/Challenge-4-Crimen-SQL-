# 📚 Books to Scrape — Pipeline de Scraping, Enriquecimiento y Análisis

Proyecto desarrollado como parte del challenge **Penguin Academy — Sistema de Registro Glacial (Detective de Datos)**.

---

## 🎯 Descripción

Este Notebook implementa un mini pipeline de datos completo sobre el sitio [Books to Scrape](https://books.toscrape.com):

```
Scraping → Enriquecimiento (API externa) → Persistencia (SQLite) → Modelado relacional → Consultas → Indexación
```

Se scrapea el catálogo completo (50 categorías, 1000 libros), se enriquece la información de los autores mediante la API de **Open Library**, se persiste todo en una base de datos relacional con relación muchos a muchos entre libros y autores, y finalmente se ejecutan consultas analíticas sobre los datos, incluyendo una medición de performance con y sin índices.

---

## 🚀 Cómo ejecutar

Requiere Python 3.10+ y las siguientes librerías:

```bash
pip install requests beautifulsoup4
```

`sqlite3` viene incluido en la librería estándar de Python.

Abrir `books_to_scrape.ipynb` y ejecutar las celdas en orden, de arriba hacia abajo. El Notebook genera el archivo `books_to_scrape.db` en el mismo directorio.

> ⏱️ El scraping completo (50 categorías, ~1000 libros) tarda 1-2 minutos. El enriquecimiento de autores (48 consultas a Open Library) tarda 30-60 segundos.

---

## 🏗️ Estructura del Notebook

| Sección | Contenido |
|---|---|
| 1. Setup | Conexión a SQLite y creación de tablas (DDL) |
| 2. Scraping de categorías | Extracción de las 50 categorías del sitio |
| 3. Scraping de libros | Recorrido de todas las categorías con paginación, extracción de título/precio/rating |
| 4. Enriquecimiento de autores | Consulta a Open Library, manejo de errores, caché |
| 5. Persistencia | Inserción en `authors`, `books`, `book_author` |
| 6. Consultas analíticas | 5 consultas comentadas + la consulta obligatoria por país |
| 7. Indexación y performance | Medición antes/después de crear índices |

---

## 🧩 Decisiones de diseño

### 1. Origen del autor de cada libro

`books.toscrape.com` es un sitio de prueba que **no incluye autores reales** en sus páginas de libro. Para cumplir con el requisito obligatorio de enriquecimiento de autores vía API, se tomó la siguiente decisión:

> **Cada categoría del sitio tiene asignado un autor real**, mediante un diccionario `AUTOR_POR_CATEGORIA`. Todos los libros de una misma categoría comparten ese autor.

Esto permite que el pipeline de enriquecimiento (Open Library) sea **100% real y funcional** sobre nombres de autores existentes, aunque la asociación libro↔autor sea una decisión de diseño y no un dato provisto por el sitio original.

Como consecuencia:
- 50 categorías → 48 autores únicos (dos autores, *George Orwell* y *C.S. Lewis*, fueron asignados a dos categorías cada uno, generando relación N:M real entre esos autores y libros de distintas categorías)
- Se incluyeron deliberadamente dos "autores trampa" (`Anonimo Desconocido` para la categoría *Default*, y `Autor Inexistente Zzqx` para la categoría *Add a comment*) para poder demostrar el manejo de autores no encontrados en la API

### 2. Manejo de encoding (mojibake)

El sitio entrega su HTML en UTF-8, pero `requests` no siempre detecta esa codificación automáticamente, generando texto corrupto (ej: `£` se mostraba como `Â£`, y apóstrofes tipográficos se mostraban como `â\x80\x99`). Se solucionó forzando `respuesta.encoding = "utf-8"` después de cada `requests.get()`.

### 3. Selección del mejor resultado de Open Library

La API de Open Library puede devolver **múltiples entradas duplicadas** para un mismo autor, muchas de ellas vacías (`work_count = 0`, sin `birth_date`). En vez de tomar el primer resultado (`docs[0]`), se selecciona el resultado con mayor `work_count`, que en la práctica corresponde a la entrada "canónica" del autor con más datos completos.

### 4. Caché de consultas a la API

Se implementó un diccionario `cache_autores` que evita consultar dos veces a la misma autora/autor, dado que varios libros comparten autor. Esto reduce las llamadas a la API de potencialmente cientos a exactamente 48 (una por autor único).

### 5. Manejo de errores de la API

Ante 404, timeout, error de conexión, o `numFound == 0` (autor no encontrado pero sin error HTTP), todos los campos enriquecidos (`birth_year`, `country`, `external_api_id`, `total_known_works`, `api_source`) se guardan como `NULL`, y el caso queda registrado en consola con un mensaje `[INFO]` o `[ERROR]`.

---

## 🗄️ Modelo de datos

### Diagrama UML (ERD)

```
CATEGORIES ||--o{ BOOKS : contiene
BOOKS ||--o{ BOOK_AUTHOR : tiene
AUTHORS ||--o{ BOOK_AUTHOR : escribe

CATEGORIES { int id PK, string name }
BOOKS { int id PK, string title, real price, int rating, int category_id FK }
AUTHORS { int id PK, string name, int birth_year, string country, string external_api_id, int total_known_works, string api_source, string created_at }
BOOK_AUTHOR { int book_id FK, int author_id FK }
```

### Tablas

| Tabla | Descripción |
|---|---|
| `categories` | 50 categorías del sitio |
| `books` | 1000 libros (título, precio, rating, categoría) |
| `authors` | Autores enriquecidos vía Open Library |
| `book_author` | Relación N:M entre libros y autores (clave primaria compuesta) |

### Constraints aplicados

- `PRIMARY KEY` en todas las tablas (compuesta en `book_author`)
- `FOREIGN KEY`: `books.category_id → categories.id`, `book_author.book_id → books.id`, `book_author.author_id → authors.id`
- `UNIQUE`: `categories.name`, `authors.name`
- `CHECK`: `books.price > 0`, `books.rating BETWEEN 1 AND 5`
- `DEFAULT`: `authors.created_at` se completa automáticamente con `datetime('now')`
- `PRAGMA foreign_keys = ON` activado en cada conexión

---

## 📖 Consultas analíticas

1. **Libros con rating > 3 y precio < £10** — sin resultados (ver nota en sección de Performance)
2. **Autor con peor promedio de rating (mínimo 5 libros)** → `Daniel Kahneman`, promedio 1.71 sobre 7 libros
3. **Categoría con mayor precio promedio** → `Suspense`, £58.33 promedio
4. **Top 5 autores con más libros** → encabezado por `Anonimo Desconocido` (152) y `Malcolm Gladwell` (110)
5. **(Obligatoria) País con más libros de rating > 3** → ver limitación abajo

### ⚠️ Limitación de la Consulta 1

Ningún libro del dataset cumple simultáneamente `rating > 3 AND price < £10`. El precio mínimo entre los libros con rating > 3 es significativamente mayor a £10 — esto es una característica real del dataset, no un error de la consulta. El JOIN, WHERE y ORDER BY están correctamente formados y funcionarían sobre un dataset con libros más económicos.

### ⚠️ Limitación de la Consulta 5 (obligatoria)

La API de Open Library **no devuelve consistentemente el campo `country`/nacionalidad** del autor en su endpoint de búsqueda (`/search/authors.json`). Como consecuencia, todos los registros de `authors.country` quedan en `NULL`, y la consulta agrupada por país no devuelve filas.

El mecanismo de la consulta (JOIN `books → book_author → authors`, filtro por rating, `GROUP BY country`) es correcto y fue validado con `COALESCE(a.country, 'Desconocido')`, agrupando exitosamente todos los libros bajo la categoría `'Desconocido'`. Esto demuestra que la consulta funcionaría correctamente si la fuente de datos proveyera el campo `country` de forma consistente.

---

## ⚡ Indexación y performance

Se creó una consulta con triple JOIN (`books → book_author → authors`) filtrando por `birth_year < 1900` y ordenando por precio, y se midió su tiempo de ejecución antes y después de crear los siguientes índices:

```sql
CREATE INDEX idx_books_category_id ON books(category_id);
CREATE INDEX idx_book_author_book_id ON book_author(book_id);
CREATE INDEX idx_book_author_author_id ON book_author(author_id);
CREATE INDEX idx_authors_birth_year ON authors(birth_year);
```

| Medición | Tiempo | Filas |
|---|---|---|
| Sin índice | ~0.65 ms | 266 |
| Con índice | ~0.57 ms | 266 |
| Mejora | ~1.1x | — |

### Análisis

Con un dataset de 1000 libros, SQLite resuelve un *full table scan* en menos de 1 milisegundo, por lo que el índice aporta una mejora marginal (1.1x). Esto es **esperable**: los índices muestran su mayor impacto en datasets grandes, donde evitan recorrer millones de filas.

Como referencia, en el challenge anterior (*Transact SQL*, dataset de ~360.000 filas en `order_items`), la misma estrategia de indexación produjo mejoras de **hasta 875x**. La conclusión es que la indexación es una optimización que **escala con el volumen de datos**: indispensable en datasets grandes, marginal en datasets pequeños como el de este challenge.

---

## 🎁 Bonus implementados

| Bonus | Estado |
|---|---|
| Reportar % de autores no encontrados | ✅ — 1 de 48 autores no encontrado (2.1%) |
| Sistema de caché para la API | ✅ — diccionario `cache_autores`, evita llamadas duplicadas |
| Convertir consulta en gráfico | ⬜ Pendiente |
| Automatizar con SQLAlchemy/Pandas | ⬜ Pendiente |

---

## ✅ Requisitos del challenge cumplidos

| Requisito | Estado | Dónde |
|---|---|---|
| Scraping completo (categorías y libros) | ✅ | Secciones 2 y 3 |
| Integración con API externa (Open Library) | ✅ | Sección 4 |
| Manejo de errores de API (404, timeout, no encontrado) | ✅ | Sección 4 |
| Caché de consultas a la API | ✅ | Sección 4 |
| Modelo relacional N:M libros↔autores | ✅ | Sección 1 (DDL) |
| Diagrama UML | ✅ | Sección "Modelo de datos" de este README |
| DDL completo (CREATE TABLE) | ✅ | Sección 1 |
| Claves primarias y foráneas | ✅ | Todas las tablas |
| Índices definidos | ✅ | Sección 7 |
| 5 consultas comentadas | ✅ | Sección 6 |
| Consulta obligatoria por país | ✅ (con limitación documentada) | Sección 6 |
| Evidencia de indexación antes/después | ✅ | Sección 7 |
| Prueba de datos provenientes de la API | ✅ | Tabla `authors`, columna `api_source` |
| Manejo de errores y normalización | ✅ | Encoding UTF-8, manejo de NULL |

---

## 👨‍💻 Autor

Desarrollado como parte del programa de formación **Penguin Academy** por **leonshy**.
