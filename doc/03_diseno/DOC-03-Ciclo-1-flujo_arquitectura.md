# Flujo y arquitectura
## Ginora – notas médicas de pacientes

**Código:** DOC-03
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Implementado
**Bases:** DOC-01*, `ginoraApp/Ginora`.

---

## 1. Arquitectura en capas (WinForms)

```mermaid
flowchart TD
    subgraph UI["Forms (UI)"]
        LF[LoginForm]
        BF[BienvenidaForm]
        MF[MainForm]
        PF[PacientesForm]
        PE[PacienteEditForm]
        HF[HistorialForm]
        TF[TrazabilidadForm]
        UF[UsuariosForm]
        SC[SmtpConfigForm]
        RC[RecuperarClaveForm]
        CC[CambiarClaveForm]
        FF[FeedbackForm]
    end

    subgraph SV["Services"]
        PS[PacienteService]
        NS[NotaService]
        FS[FotoService]
        EX[ExcelImportService]
        US[UsuarioService]
        SS[SeguridadService]
        CS[CorreoService]
    end

    subgraph DA["Data"]
        CTX[GinoraDbContext EF Core]
        MG[DatabaseMigrator]
        AP[AppPaths]
    end

    UI --> SV --> DA
    DA --> DB[(SQLite ginora.db)]
    FS --> DIR[fotos/ en %LocalAppData%]
    CS --> SMTP[(SMTP externo)]
```

- **Forms → Services → Data**: las pantallas nunca tocan el `DbContext` directo.
- `Sesion` (estático) guarda el usuario logueado y el **log de últimas 15 acciones** que se adjunta a los reportes.
- `AppPaths` resuelve el directorio de datos (`%LocalAppData%\Ginora` o `GINORA_HOME`).
- `DatabaseMigrator` corre en cada arranque: `CREATE TABLE IF NOT EXISTS` + `ALTER TABLE` por columna faltante.

## 2. Ciclo de vida de la aplicación

```mermaid
sequenceDiagram
    Program->>DatabaseMigrator: Migrar esquema
    loop Sesión
        Program->>LoginForm: Mostrar
        alt sin usuarios en DB
            LoginForm->>LoginForm: Modo "crear administrador"
        end
        alt recuperar clave
            LoginForm->>RecuperarClaveForm: usuario/correo
            RecuperarClaveForm->>CorreoService: código 6 dígitos (15 min)
            RecuperarClaveForm->>UsuarioService: validar código + nueva clave
        else login OK
            LoginForm->>Sesion: Iniciar(usuario)
            alt DB sin pacientes
                Program->>BienvenidaForm: crear paciente o importar Excel
            end
            Program->>MainForm: Run (notas, pacientes, usuarios)
            opt Cerrar sesión
                MainForm-->>Program: Resultado=CerrarSesion → vuelve al login
            end
        end
    end
```

## 3. Flujo de nota (con trazabilidad)

1. `MainForm` carga paciente (Enter en Carnet o sugerencia predictiva) → `Sesion.RegistrarAccion`.
2. Escribe en `rtbNota` (RTF) con la toolbar.
3. `▶ Guardar nota` → `NotaService.Guardar` → INSERT en `Notas` + INSERT `NotaHistorial(Accion='Creada', Usuario)`.
4. Editor queda limpio; grillas de recientes/historial se refrescan.
5. Editar/eliminar desde Historial → `NotaHistorial(Accion='Editada'|'Eliminada')` con contenido anterior + usuario.

## 4. Flujo de reporte (feedback)

`FeedbackForm` (error/sugerencia) → captura pantalla + últimas acciones + usuario + versión → `CorreoService.EnviarReporte` (SMTP configurado; destino = correo de soporte) → fallback `mailto:` si no hay SMTP. Crash no manejado → `Program` ofrece reporte con stack trace.
