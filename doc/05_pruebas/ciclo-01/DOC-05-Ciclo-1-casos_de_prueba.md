# Casos de prueba
## Ginora – Ciclo 1

**Código:** DOC-05
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Ejecutado — 5/5 automáticos + verificaciones manuales
**Bases:** `Ginora.Tests/`, sesiones de verificación sobre DB real (copia).

---

## 1. Pruebas automáticas (xunit, `Ginora.Tests`)

| Test | Qué valida | Estado |
|---|---|---|
| Importación Excel básica | Crea pacientes desde plantilla Palm | Verde |
| Importación con duplicados | Carnet único omite repetidos (incl. dentro del archivo) | Verde |
| Carnet inválido | Filas con identificador vacío/no numérico cuentan como error | Verde |
| Búsqueda de pacientes | Filtros carnet/apellido/nombre | Verde |
| Guardado de nota | Nota persiste con fechas | Verde |

## 2. Verificaciones manuales ejecutadas

| Caso | Resultado |
|---|---|
| Importación real `contactos_palm_z22.xlsx` | 13.408 → **13.228** en ~10 s; 136 omitidos; 44 errores |
| Migración ALTER TABLE sobre copia de DB real | 13.228 intactos; `ContenidoRtf` y `NotaHistorial` creados |
| Búsqueda con acentos | `fernandez`/`Fernández`/`FERNANDEZ`/`fernändez` → mismos 112 |
| Filtro combinado predictivo | `aguirre`+`sofia` → exactamente Aguirre Sofia Celeste |
| Trazabilidad | `Creada → Editada (v1) → Eliminada (v2)` completa |
| Recuperación de clave | Código malo rechazado, bueno restablece, login con nueva clave OK |
| Respeto de datos reales | `GINORA_HOME` apunta verificación a copia, nunca a la DB del usuario |

## 3. Checklist manual por pantalla (para betas)

- [ ] Login: crear admin → cerrar sesión → reingresar → recordar usuario
- [ ] Recuperación: código a correo, 15 min de vencimiento, clave nueva
- [ ] Bienvenida: solo con DB vacía; crear paciente / importar
- [ ] Búsqueda: predictivo en 3 campos, combinación AND, sin acentos
- [ ] Nota: formato RTF, guardar limpia editor, aparece en recientes
- [ ] Recientes: filtro Todas/Hoy/7d/30d; clic carga al editor
- [ ] Historial: ver trazabilidad, eliminar con confirmación
- [ ] Pacientes: filtros, abrir con `▶` y doble clic
- [ ] Ficha: 3 tabs, fecha de nacimiento, edad calculada
- [ ] Usuarios: crear usuario, restablecer clave, no auto-eliminar admin
- [ ] SMTP: prueba de envío, correo soporte
- [ ] Feedback: reportar error y sugerencia llegan al correo soporte
- [ ] Crash: excepción ofrece reporte con stack trace
- [ ] Responsive: maximizar → split mantiene proporción, nada solapa

## 4. Cobertura y brecha

Tests automáticos cubren servicios y esquema (sin UI, por diseño WinForms). Las pantallas se verifican manualmente en cada iteración — la checklist de §3 es la base de la regresión manual de la beta.
