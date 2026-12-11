# Compendio de la fundación
## Ginora – aplicación de escritorio para notas médicas de pacientes

**Código:** DOC-00
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Borrador
**Equipo:** José Manuel Fernández
**Bases:** prompt inicial del proyecto, wireframes en `../../03_diseno/ciclo-01/mockups/`, plantilla real `contactos_palm_z22.xlsx`.

---

## 1. Qué pasó en la fundación

El proyecto nació en una única sesión de trabajo (10–11 de diciembre de 2026) con tres insumos:

1. **El brief** del médico (texto literal en §2).
2. **Dos wireframes** dibujados por el médico: la pantalla principal (carnet, paciente, editor de notas, foto) y la lista de "Usuarios" con filtros.
3. **La plantilla real** `contactos_palm_z22.xlsx`: un export de agenda Palm Z22 con 13.408 contactos y 2 columnas (`Nombre Completo`, `Identificador`).

De esa sesión salieron las decisiones que estructuran todo el producto:

| Decisión | Resultado | Por qué |
|---|---|---|
| Tecnología | C# + WinForms (.NET 11) | App de escritorio Windows pedida explícitamente. |
| Persistencia | SQLite local (EF Core) | Datos en la PC del médico, cero servidor, backup = copiar carpeta. |
| Excel | ClosedXML | EPPlus pasó a licencia paga; ClosedXML es MIT. |
| Migración de datos | Importador + migrador de esquema | El médico viene de una Palm: el padrón existente no se puede perder. |

## 2. Brief literal (resumen)

> "Aplicación de Windows que permita guardar las notas médicas de los pacientes, para un médico que tenga un panel para el usuario y subir sus datos de un archivo que venga en una plantilla de Excel. La persistencia se guarda de manera local en la computadora."

## 3. Evolución dentro de la sesión

La construcción fue iterativa con feedback del usuario sobre la app corriendo:

- Esquema de Paciente ampliado (obra social, salud, documento, etc.).
- Seguridad: login con clave → multi-usuario con roles.
- Editor de notas con formato (RTF) y trazabilidad.
- Búsqueda predictiva combinada (carnet/apellido/nombre).
- Reporte de errores/sugerencias por correo.
- Instalador self-contained + release beta en GitHub.

El detalle funcional queda en DOC-01B y el técnico en DOC-03*.

## 4. Artefactos heredados

- `contactos_palm_z22.xlsx` — padrón real: 13.408 filas → 13.228 pacientes importados (ver DOC-02).
- `mockups/wireframe_principal.jpg`, `mockups/wireframe_usuarios.jpg` (en `../../03_diseno/ciclo-01/mockups/`) — wireframes originales del médico.
