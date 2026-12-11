# Análisis del padrón Palm Z22
## Ginora – migración de `contactos_palm_z22.xlsx`

**Código:** DOC-02
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Verificado contra el archivo real
**Bases:** `contactos_palm_z22.xlsx` (export real del médico), `Ginora/Services/ExcelImportService.cs`.

---

## 1. El archivo

Export de la agenda de una **Palm Z22**: 13.408 filas, 2 columnas.

| Columna | Contenido | Destino en Ginora |
|---|---|---|
| `Nombre Completo` | "Apellido(s) Nombre(s)" mezclado | Se reparte Apellido/Nombre |
| `Identificador` | Número de ficha del paciente | **Carnet** (clave única) |

## 2. Resultado de la importación real

| Métrica | Valor |
|---|---|
| Filas leídas | 13.408 |
| Pacientes importados | **13.228** |
| Omitidos (carnet duplicado) | 136 |
| Filas con error | 44 |
| Duración | ~10 segundos |

- **Carnet único**: índice UNIQUE en SQLite; duplicados se omiten (no se fusionan).
- Filas con error: identificador vacío/no numérico o nombre vacío — se cuentan y se informan en el resumen de importación.

## 3. Reparto Apellido/Nombre (heurística)

El Palm no separa apellido de nombre. Se aplica una heurística sobre el texto completo y el resultado queda **editable** en la ficha. Los casos ambiguos ("Barro Fernandez Santiago Nicolas") se mitigan buscando también contra `NombreCompleto` en los filtros de apellido/nombre.

## 4. El problema de los acentos (causa raíz)

- El padrón del Palm está **100% sin tildes**: "Fernandez", "Aguirre".
- **SQLite `LIKE` es literal con acentos** y case-insensitive solo para ASCII → "Fernández" no encontraba nada.
- **Solución**: normalización en memoria (FormD → quitar marcas no espaciadoras → mayúsculas) en todos los filtros de texto. El carnet se sigue filtrando en SQL (prefijo/exacto) por performance.
- Verificado: `fernandez` / `Fernández` / `FERNANDEZ` / `fernändez` → mismos 112 resultados.

## 5. Decisiones derivadas

1. `Paciente.Carnet` es `long` único — la clave natural del médico, no el Id interno.
2. `NombreCompleto` se conserva como columna además de Apellido/Nombre: preserva el dato crudo para búsqueda y auditoría.
3. La importación informa conteos exactos (leídas/importadas/omitidas/errores) en lugar de un mensaje genérico.
