# Contratos de datos
## Ginora – esquema SQLite y convenciones

**Código:** DOC-03B
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Implementado
**Bases:** `Ginora/Models/`, `Ginora/Data/`, DOC-02.

---

## 1. Tablas

### Pacientes

| Columna | Tipo | Nota |
|---|---|---|
| Id | INTEGER PK | interno |
| Carnet | INTEGER UNIQUE | ficha del médico (Identificador Palm) |
| Apellido, Nombre | TEXT | reparto heurístico, editable |
| NombreCompleto | TEXT | dato crudo para búsqueda |
| Documento, Sexo, Ocupacion | TEXT | datos personales |
| FechaNacimiento | TEXT (ISO) | edad se calcula en UI |
| Telefono, TelefonoAlt, Email | TEXT | contacto |
| Direccion, Localidad, Provincia, CodigoPostal | TEXT | domicilio |
| ObraSocial, NumeroAfiliado | TEXT | cobertura |
| GrupoSanguineo, Alergias, Antecedentes, MedicacionHabitual | TEXT | salud |
| Observaciones | TEXT | libre |
| Creado, Modificado | TEXT (ISO) | auditoría |

### Notas

| Columna | Tipo | Nota |
|---|---|---|
| Id | INTEGER PK | |
| PacienteId | INTEGER FK → Pacientes | cascada al eliminar |
| Contenido | TEXT | texto plano (búsquedas/preview) |
| ContenidoRtf | TEXT | RTF del RichTextBox |
| Creada, Editada | TEXT (ISO) | ambas se muestran en grillas |

### Fotos

| Columna | Tipo | Nota |
|---|---|---|
| Id, PacienteId (FK) | INTEGER | |
| Ruta | TEXT | `fotos/{pacienteId}/{archivo}` |
| Descripcion | TEXT | opcional |
| Creada | TEXT | |

### NotaHistorial (trazabilidad — nunca se borra)

| Columna | Tipo | Nota |
|---|---|---|
| Id | INTEGER PK | |
| NotaId | INTEGER | referencia histórica |
| Accion | TEXT | `Creada` / `Editada` / `Eliminada` |
| ContenidoAnterior | TEXT | snapshot previo |
| Usuario | TEXT | quién ejecutó la acción |
| Fecha | TEXT (ISO) | |

### Usuarios

| Columna | Tipo | Nota |
|---|---|---|
| Id | INTEGER PK | |
| NombreUsuario | TEXT UNIQUE | login |
| Correo | TEXT | recuperación |
| ClaveHash | TEXT | PBKDF2 (salt$hash) |
| EsAdmin | INTEGER | rol |
| CodigoRecuperacion, CodigoVence | TEXT | código hasheado + vencimiento |
| Creado | TEXT | |

### Configuracion (clave-valor)

| Clave | Uso |
|---|---|
| `SmtpHost`, `SmtpPuerto`, `SmtpUsuario`, `SmtpClave`, `SmtpRemitente`, `SmtpSsl` | envío de correos |
| `CorreoSoporte` | destino de reportes feedback |
| `UltimoUsuario` | "Recordar usuario" del login |
| `PasswordHash` | **legacy** de la clave única (migrada a `Usuarios`) |

## 2. Convenciones

- Fechas ISO `o` en TEXT (SQLite no tiene datetime); UI formatea `dd/MM/yyyy HH:mm`.
- Carnet: prefijo numérico en sugerencias, exacto en carga directa.
- Comparaciones de texto normalizadas (sin acentos, mayúsculas) — ver DOC-02 §4.
- Sugerencias según campo: carnet → `CARNET - Apellido y Nombre`; apellido → `Apellido y Nombre - CARNET`; nombre → `Nombre y Apellido - CARNET`.
