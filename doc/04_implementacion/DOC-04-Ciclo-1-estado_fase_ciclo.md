# Estado del ciclo
## Ginora – Ciclo 1 (Proceso Unificado)

**Código:** DOC-04
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Ciclo 1 completado — beta publicada
**Bases:** `ginoraApp` (GitHub), release `v0.1.0-beta.1`.

---

## 1. Fases del ciclo 1

| Fase | Contenido | Estado |
|---|---|---|
| Inicio | Brief + wireframes + padrón Palm real (DOC-00/01A) | Cerrada |
| Elaboración | Requisitos + análisis del padrón + decisiones de stack (DOC-01*/02*) | Cerrada |
| Construcción | App completa iterativa con feedback del usuario | Cerrada |
| Transición | Instalador + prerelease GitHub `v0.1.0-beta.1` | **En curso** (beta abierta) |

## 2. Entregado en el ciclo 1

- Importación del padrón real: **13.228 pacientes** desde `contactos_palm_z22.xlsx`.
- Búsqueda combinada carnet/apellido/nombre **sin acentos** + lista filtrada.
- Ficha de paciente ampliada (datos personales, salud, fotos).
- Notas RTF con toolbar, limpieza post-guardado, notas recientes por rango.
- **Trazabilidad** completa de notas con usuario.
- Multi-usuario (roles), recuperación de clave por SMTP, recordar usuario, cerrar sesión.
- Reporte de errores/sugerencias por correo con contexto + handler de crash.
- UI: responsive maximizado, StatusStrip, Nielsen aplicado.
- Instalador Inno Setup self-contained (~41 MB) + release beta.

## 3. Ramas y release

- `main` (base) → `develop` → `feature/002-beta-1` (feedback) → merge `--no-ff` a `develop`.
- Tag `v0.1.0-beta.1` sobre `develop`, prerelease con `GinoraSetup-0.1.0-beta.1.exe`.

## 4. Verificación aplicada

Build 0 warnings; 5/5 tests xunit; migraciones probadas sobre **copia** de la DB real (13.228 pacientes intactos); búsqueda con acentos, filtro combinado, recuperación de clave y trazabilidad verificados end-to-end. Detalle en DOC-05.

## 5. Deuda / próximos ciclos

| Ítem | Nota |
|---|---|
| Firma digital del instalador | SmartScreen advierte; certificado pendiente |
| Endpoint de reportes | Hoy depende del SMTP local; se evalúa API si hay betas externas |
| Tests de UI | Cobertura a nivel servicios; pantallas verificadas a mano |
| Backup automático | Hoy = copiar carpeta; se puede programar |
| Sincronización multi-PC | Fuera del modelo local actual |
| Edad/campos derivados | Calculados en UI, no persistidos (correcto) |
