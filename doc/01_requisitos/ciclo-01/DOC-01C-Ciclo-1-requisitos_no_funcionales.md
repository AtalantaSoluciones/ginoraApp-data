# Requisitos no funcionales
## Ginora – notas médicas de pacientes

**Código:** DOC-01C
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Implementado (ciclo 1)
**Bases:** DOC-01, código en `ginoraApp/Ginora`.

---

## RNF-01 Persistencia local

- **SQLite** en `%LocalAppData%\Ginora\ginora.db` (EF Core 11). Un solo archivo, transacciones reales, cero instalación de motor.
- Fotos como archivos en `%LocalAppData%\Ginora\fotos\{pacienteId}\` — nunca blobs.
- **Backup = copiar la carpeta** `%LocalAppData%\Ginora`.
- `GINORA_HOME` permite redirigir el directorio de datos (tests, portabilidad).

## RNF-02 Esquema evolutivo sin pérdida

- `DatabaseMigrator` aplica `CREATE TABLE IF NOT EXISTS` + `ALTER TABLE` por columna faltante sobre la DB existente (EnsureCreated no altera). Verificado sobre la base real: 13.228 pacientes intactos tras cada extensión.

## RNF-03 Seguridad

- Claves: **PBKDF2-SHA256, 100.000 iteraciones**, salt de 16 bytes, comparación en tiempo constante. Nunca texto plano.
- Códigos de recuperación: 6 dígitos, hash SHA-256, vencimiento 15 minutos, un solo uso.
- SMTP: la clave de la casilla se guarda en `Configuracion` local (PC del consultorio).
- "Recordar usuario" guarda **solo el nombre de usuario**.
- Principio de menor privilegio: gestión de usuarios y SMTP solo para administradores.

## RNF-04 Usabilidad (heurísticas de Nielsen aplicadas)

- Visibilidad del estado: barra inferior que relata cada evento con hora; contador de resultados en la lista.
- Prevención de errores: carnet/documento solo dígitos; confirmaciones en eliminaciones; botones bloqueados sin paciente seleccionado.
- Reconocimiento sobre recuerdo: títulos de ventana con nombre del paciente, tooltips, placeholders.
- Errores claros: mensajes en español con acción sugerida, sin stack traces (estos van solo al reporte).
- Control del usuario: Enter/Esc como aceptar/cancelar en diálogos y en las sugerencias.

## RNF-05 Búsqueda tolerante

- Los datos importados del Palm vienen **sin tildes**: toda comparación de texto normaliza (FormD, sin marcas, mayúsculas). "Fernández" encuentra "Fernandez".
- Carnet: prefijo numérico en sugerencias, exacto en búsqueda directa.

## RNF-06 Distribución

- Instalador **Inno Setup** self-contained (~41 MB): incluye runtime .NET 11, no requiere permisos de administrador ni .NET instalado.
- Los datos sobreviven desinstalación/reinstalación.
- Sin firma digital en esta etapa: SmartScreen advertirá (documentado para el usuario).

## RNF-07 Responsividad

- Ventana principal redimensionable con `MinimumSize` 1000×640: editor y notas recientes reparten espacio (SplitContainer), panel de paciente anclado a la derecha, controles fijos a la izquierda.

## RNF-08 Dependencia de internet

- La app es **offline por diseño**. Internet solo para: envío de códigos de recuperación y de reportes (SMTP). Sin red, se informa claramente y la recuperación queda a cargo del administrador.
