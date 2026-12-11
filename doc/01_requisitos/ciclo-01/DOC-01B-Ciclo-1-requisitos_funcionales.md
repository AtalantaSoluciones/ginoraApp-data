# Requisitos funcionales
## Ginora – notas médicas de pacientes

**Código:** DOC-01B
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Implementado (ciclo 1)
**Bases:** DOC-01, DOC-01A, código en `ginoraApp/Ginora`.

---

## Pacientes

| ID | Requisito | Estado |
|---|---|---|
| RF-01 | Importar pacientes desde Excel con columnas `Nombre Completo` e `Identificador`. El identificador es el **carnet** (único). Duplicados se omiten, filas inválidas se reportan. El nombre se reparte Apellido/Nombre de forma heurística (editable). | Implementado |
| RF-02 | Descargar plantilla Excel de importación. | Implementado |
| RF-03 | Lista de pacientes con filtros Carnet/Apellido/Nombre (sin acentos), contador de resultados, abrir con botón o doble clic. | Implementado |
| RF-04 | Ficha de paciente en 3 solapas — Datos personales (carnet, apellido, nombre, documento, sexo, fecha de nacimiento + edad, ocupación, teléfonos, email, dirección, localidad, provincia, CP, obra social, afiliado, observaciones); Salud (grupo sanguíneo, alergias, antecedentes, medicación habitual); Fotos (agregar/quitar). | Implementado |
| RF-05 | Eliminar paciente con confirmación (borra notas y fotos en cascada). | Implementado |
| RF-06 | Búsqueda predictiva en pantalla principal: los campos Carnet, Apellido y Nombre forman un **filtro combinado (AND)**. Carnet por prefijo; apellido/nombre por contenido **sin acentos** (también contra el nombre completo). Formato de sugerencia según el campo activo. Al elegir, los campos se completan; al reescribir, los autocompletados se limpian. | Implementado |

## Notas

| ID | Requisito | Estado |
|---|---|---|
| RF-07 | Editor de nota en texto enriquecido (RichTextBox) con barra de formato: negrita, cursiva, subrayado, tachado, viñetas, tamaño, limpiar formato. | Implementado |
| RF-08 | Guardar nota (botón visible abajo-derecha del editor). La nota se persiste en RTF + texto plano para búsquedas. Al guardar, el editor queda limpio. | Implementado |
| RF-09 | Notas recientes del paciente en grilla (Creada/Modificada/Nota) con filtro por rango: Todas / Hoy / 7 días / 30 días. Clic carga la nota al editor. | Implementado |
| RF-10 | Buscar nota (global) e Historial del paciente: grilla con fechas, paciente y preview; eliminar con confirmación. | Implementado |
| RF-11 | **Trazabilidad**: cada Creada/Editada/Eliminada de una nota se registra con fecha, contenido anterior y **usuario**. No se borra nunca. | Implementado |

## Seguridad y usuarios

| ID | Requisito | Estado |
|---|---|---|
| RF-12 | Login con usuario + clave (PBKDF2, hash + salt). Primera ejecución: crear administrador. | Implementado |
| RF-13 | Multi-usuario: el admin crea/edita usuarios (nombre, correo, rol), restablece claves, elimina (no a sí mismo ni al último admin). | Implementado |
| RF-14 | Recuperación de clave por correo: código de 6 dígitos (hash + vencimiento 15 min) enviado por SMTP; sin SMTP, el admin restablece manualmente. | Implementado |
| RF-15 | "Recordar usuario" (solo el nombre, nunca la clave). Cerrar sesión bloquea y vuelve al login. | Implementado |
| RF-16 | Configuración SMTP por el administrador (servidor, puerto, usuario, clave de app, remitente, SSL, correo de soporte) con prueba de envío. | Implementado |

## Producto

| ID | Requisito | Estado |
|---|---|---|
| RF-17 | Reportar error y enviar sugerencia con **contexto automático** (pantalla, últimas 15 acciones, usuario, versión) por correo; fallback `mailto:`. | Implementado |
| RF-18 | Handler global de excepciones: ante un crash, ofrecer reporte con stack trace. | Implementado |
| RF-19 | Barra de estado que relata los últimos cambios con hora. Botones de acción bloqueados sin paciente seleccionado. | Implementado |
| RF-20 | Pantalla de bienvenida en primera ejecución (DB vacía): crear primer paciente o importar Excel. | Implementado |
| RF-21 | Instalador Windows self-contained sin permisos de admin; datos en `%LocalAppData%\Ginora` sobreviven reinstalaciones. | Implementado |
