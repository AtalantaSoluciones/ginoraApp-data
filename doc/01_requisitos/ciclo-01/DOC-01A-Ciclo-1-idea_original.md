# Idea original
## Ginora – redacción de partida del médico

**Código:** DOC-01A
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Aprobado (insumo base del proyecto)
**Bases:** prompt inicial, wireframes adjuntos, `contactos_palm_z22.xlsx`.

---

## 1. Texto de partida

> "Ginora es una aplicación diseñada en Rider que hará lo siguiente: será una aplicación de Windows que nos permitirá guardar las **notas médicas de los pacientes**. Tener de base las siguientes interfaces y diseñar más datos. Tener en cuenta que la app va a ser diseñada para un médico que tenga un panel para el usuario y **subir sus datos de un archivo que venga en una plantilla de Excel**. La persistencia de datos tenemos que fijarnos qué tecnología hay que usar porque se tendrá que **guardar de manera local en la computadora**. La tecnología es C#."

## 2. Wireframes provistos

En `../../03_diseno/ciclo-01/mockups/`:

- **`wireframe_principal.jpg`** — pantalla principal: campo Carnet arriba a la izquierda, "Paciente: Apellido y Nombre", botones "Nueva nota" y "Buscar Nota", bloque grande de texto, panel derecho "Paciente" con foto y botones Editar/Eliminar, botón "Historial", barra inferior con "▶ Guardar nota".
- **`wireframe_usuarios.jpg`** — lista "Usuarios" con filtros Carnet/Apellido/Nombre, grilla con encabezado naranja y botón "▶" para abrir el paciente.

## 3. Insumo de datos

`contactos_palm_z22.xlsx` — export real de la agenda Palm Z22 del médico: 13.408 filas, columnas `Nombre Completo` e `Identificador` (carnet). Análisis en DOC-02.

## 4. Lo que la idea implicaba y no decía

La redacción pedía "panel para el usuario" y persistencia local, pero dejó decisiones por resolver (resueltas en el ciclo 1): formato de la nota (texto rico), seguridad de acceso (login + multi-usuario), qué pasa con datos existentes (migración de esquema), distribución (instalador) y canal de feedback (reportes por correo).
