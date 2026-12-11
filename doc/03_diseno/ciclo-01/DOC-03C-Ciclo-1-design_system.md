# Sistema de diseño
## Ginora – decisiones visuales y de interacción

**Código:** DOC-03C
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Implementado
**Bases:** wireframes del médico (`mockups/`), heurísticas de Nielsen (DOC-01C RNF-04).

---

## 1. Tipografía

Segoe UI 9pt (base) — estándar WinForms; 11–12pt en títulos de paneles y el logo "G" del login.

## 2. Color

| Elemento | Uso |
|---|---|
| Encabezado de grilla "Usuarios" | Naranja — heredado del wireframe original |
| Botón Guardar nota | Fue verde destacado → normalizado a estilo estándar por feedback del usuario |
| Panel paciente / acciones | Slate claro (226-232-240) |
| StatusStrip | Informativo, texto oscuro |

Regla: color para **afordancia de estado** (habilitado/bloqueado) y acentos del wireframe, no decoración.

## 3. Layout

- Ventana principal: redimensionable, `MinimumSize` 1000×640 (corrige solapamiento del panel de foto).
- `SplitContainer` editor/notas recientes: proporción se mantiene al maximizar.
- Filas de campos pareadas y alineadas; fecha de nacimiento en fila propia final.

## 4. Interacción

- **Predictivo**: dropdown bajo el campo activo; Enter = primera sugerencia, ↓ abre lista, click elige, Esc cierra. Campos combinados (AND).
- **Bloqueo**: sin paciente seleccionado, acciones deshabilitadas.
- **Confirmaciones**: eliminar paciente/nota/foto pide confirmación.
- **Teclado**: Enter acepta, Esc cancela en diálogos.
- **Estado**: StatusStrip narra cada evento con `HH:mm:ss`; usuario logueado a la derecha.
- **Placeholders** + labels juntos en campos de búsqueda (Apellido/Nombre).

## 5. Heurísticas de Nielsen — checklist aplicado

| Heurística | Aplicación |
|---|---|
| Visibilidad del estado | StatusStrip con eventos; contador de resultados |
| Match con el mundo real | Lenguaje del médico (carnet, historia clínica, nota) |
| Control y libertad | Esc/Enter, autosave de posición en grilla |
| Consistencia | Botones y diálogos con patrón único |
| Prevención de errores | Solo dígitos en carnet/documento; bloqueo sin paciente |
| Reconocimiento > recuerdo | Títulos con paciente, placeholders, tooltips |
| Recuperación de errores | Mensajes en español con acción sugerida |
