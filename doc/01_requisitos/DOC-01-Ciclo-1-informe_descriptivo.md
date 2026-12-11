# Informe descriptivo del proyecto
## Ginora – notas médicas de pacientes en la PC del consultorio

**Código:** DOC-01
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Borrador
**Equipo:** José Manuel Fernández
**Bases:** DOC-00 (fundación), DOC-01A (idea original).

---

## 1. Resumen de la propuesta

Ginora es una **aplicación de escritorio Windows** para que un médico administre las **notas médicas de sus pacientes** en su propia computadora. El padrón de pacientes se carga desde una **plantilla Excel** (en la práctica, el export de su Palm Z22) y los datos persisten **localmente en SQLite**, sin servidor ni internet obligatoria.

El médico trabaja sobre una pantalla principal: busca el paciente por carnet, apellido o nombre; carga su ficha y foto; escribe la nota con formato de texto enriquecido; la guarda; y consulta notas recientes o el historial completo con **trazabilidad** (quién creó, editó o eliminó cada nota y cuándo).

## 2. Problema que se busca resolver

1. El médico trae su padrón de una **Palm Z22** (13.408 contactos): necesita migrarlo sin teclear 13 mil fichas.
2. Las notas médicas deben quedar **en su PC**, no en una nube: simplicidad, privacidad y cero costo de infraestructura.
3. El consultorio puede tener **más de un usuario** (médico, secretaria) → se necesitan cuentas con clave y recuperación.
4. En una beta, los usuarios deben poder **reportar errores y sugerencias** sin salir de la app.

## 3. Usuarios

| Usuario | Necesidad | Beneficio |
|---|---|---|
| Médico (administrador) | Notas médicas de sus pacientes, padrón migrado, control de acceso. | Todo el ciclo de trabajo en una ventana; datos locales; define usuarios. |
| Secretaria / segundo usuario | Cargar pacientes y notas sin tocar configuración. | Cuenta propia; sus acciones quedan en la trazabilidad. |
| Dueño del producto (dev) | Recibir errores y sugerencias de la beta. | Reportes por correo con contexto automático (pantalla, últimas acciones, versión). |

## 4. Propuesta de valor

**Del Excel de la Palm a una historia clínica simple en un día**: se importa el padrón, se busca por cualquier dato del paciente (sin importar tildes), se escribe la nota con formato, y nada se pierde: cada cambio queda auditado y los datos se pueden respaldar copiando una carpeta.

## 5. Alcance del ciclo 1

**Incluido (implementado):** importación Excel, CRUD de pacientes con ficha amplia, fotos, notas RTF con trazabilidad, notas recientes por rango, búsqueda predictiva combinada, multi-usuario con recuperación por correo, reporte de errores/sugerencias, instalador Windows self-contained, release beta.

**Fuera del alcance:** sincronización entre PCs, agenda/turnos, firma digital del instalador, endpoint central de reportes, adjuntos distintos de fotos, historia clínica estructurada (campos clínicos más allá de la nota libre y los datos de salud de la ficha).
