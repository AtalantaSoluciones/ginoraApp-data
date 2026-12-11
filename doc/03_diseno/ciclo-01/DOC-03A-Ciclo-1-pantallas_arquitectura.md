# Pantallas de la arquitectura
## Ginora – inventario de Forms

**Código:** DOC-03A
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Implementado
**Bases:** DOC-03, `Ginora/Forms/`, wireframes en `mockups/`.

---

## 1. LoginForm

- **Modo login**: logo "G" + "Ginora", usuario, clave, "Recordar usuario", link "¿Olvidó su clave?".
- **Modo primer arranque** (DB sin usuarios): crear administrador (usuario, correo, clave ×2).

## 2. BienvenidaForm

Primera ejecución con DB vacía: dos opciones — *crear el primer paciente* o *importar desde Excel*.

## 3. MainForm (pantalla principal)

```mermaid
flowchart TB
    subgraph TOP["Zona superior"]
        A1["Carnet [__]  Apellido [__]  Nombre [__]  (predictivo combinado)"]
        A2["Paciente: Apellido y Nombre  —  [Nueva nota] [Buscar Nota]"]
    end
    subgraph MID["Zona central (SplitContainer)"]
        B1["Editor RichTextBox + barra de formato"]
        B2["Notas recientes (Creada/Modificada/Nota) + rango"]
    end
    subgraph RIGHT["Panel derecho"]
        C1["Foto del paciente"]
        C2["[Editar] [Eliminar]  +  Historial"]
    end
    subgraph BOT["Pie"]
        D1["[▶ GUARDAR NOTA]  (abajo-derecha del editor)"]
        D2["StatusStrip: eventos con hora  |  usuario logueado"]
    end
```

- Menú `Archivo` (importar Excel, plantilla, cerrar sesión), `Pacientes` (lista, usuarios, correo SMTP, seguridad/clave), `Ayuda` (reportar error, sugerencia).
- Botones de acción bloqueados sin paciente seleccionado.

## 4. PacientesForm

Grilla "Usuarios" (nombre del padrón) con filtros Carnet/Apellido/Nombre, encabezado naranja, contador de resultados, botón `▶` y doble clic para abrir.

## 5. PacienteEditForm

3 solapas — **Datos personales** (fecha de nacimiento al final en fila propia + edad calculada), **Salud** (grupo sanguíneo, alergias, antecedentes, medicación), **Fotos** (agregar/quitar). Carnet/documento solo dígitos.

## 6. HistorialForm

Grilla de notas del paciente **o búsqueda global** de notas en todos los pacientes. Columnas: Creada, Modificada, Paciente, Nota. Botón **Trazabilidad** → cadena de cambios; eliminar con confirmación (queda auditada).

## 7. TrazabilidadForm

Cadena `Creada → Editada (v1) → Eliminada (v2)` con fecha, usuario y contenido anterior de cada evento.

## 8. UsuariosForm (admin)

Grilla de usuarios + crear/editar (nombre, correo, rol admin/usuario), restablecer clave, eliminar (no a sí mismo, no el último admin).

## 9. SmtpConfigForm (admin)

Servidor, puerto, usuario, clave de aplicación, remitente, SSL, **correo de soporte** + "Enviar correo de prueba".

## 10. RecuperarClaveForm

Dos pasos: (1) usuario/correo → envía código de 6 dígitos; (2) código + clave nueva ×2.

## 11. CambiarClaveForm

Clave actual + nueva ×2, por usuario.

## 12. FeedbackForm

Tipo (error/sugerencia), qué intentaba hacer, descripción; adjunta automático: pantalla, últimas 15 acciones, usuario, versión. Botón "Abrir en mi correo" (mailto fallback).
