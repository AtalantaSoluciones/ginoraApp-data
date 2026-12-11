# Decisiones tecnológicas
## Ginora – comparativas que definieron el stack

**Código:** DOC-02A
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Aprobado (aplicado)
**Bases:** DOC-00, DOC-01.

---

## 1. Persistencia: SQLite

| Opción | Veredicto | Motivo |
|---|---|---|
| **SQLite (EF Core)** | **Elegido** | Archivo único, transacciones, cero instalación, maduro. Backup trivial. |
| SQL Server LocalDB | Descartado | Requiere instalación y servicio; peso innecesario para una PC. |
| Archivos planos (JSON/XML) | Descartado | Sin transacciones ni consultas; riesgo de corrupción con 13k pacientes + notas. |
| LiteDB | Descartado | Embebido y simple, pero menor ecosistema y sin el tooling de EF Core. |
| Access (.accdb) | Descartado | Dependencia de drivers y red flags de concurrencia. |

Fotos **fuera** de la DB: archivos en disco + ruta en tabla (regla de oro para imágenes).

## 2. ORM: EF Core Sqlite

Consultas LINQ, migración manual de esquema (`ALTER TABLE` por columna faltante) para no perder datos. `EnsureCreated` solo crea tablas inexistentes.

## 3. Excel: ClosedXML

| Opción | Veredicto |
|---|---|
| **ClosedXML 0.105.1** | **Elegido** — MIT, API simple, lee .xlsx sin Excel instalado. |
| EPPlus | Descartado — licencia comercial desde v5. |

## 4. Editor de notas: RichTextBox nativo

| Opción | Veredicto |
|---|---|
| **RichTextBox (RTF)** | **Elegido** — nativo, formato real (negrita/viñetas/tamaño), se guarda como `ContenidoRtf` + plano para búsquedas. |
| WebView2 + editor HTML | Descartado — dependencia WebView2 y complejidad innecesaria. |
| TextBox plano | Descartado — el médico pidió controles de formato. |

## 5. Correo: SmtpClient + mailto fallback

| Opción | Veredicto |
|---|---|
| **SmtpClient configurado por el admin** | **Elegido** — recuperación de clave y reportes sin backend propio; sirve en la PC del consultorio. |
| mailto: | **Fallback** — abre el cliente de correo prellenado si SMTP no está configurado. |
| Google Forms | Descartado — fuerza navegador, pierde el contexto automático, no captura pantalla/acciones. |
| Endpoint/API propia | Postergado — requiere backend; se evalúa si hay betas de terceros. |

## 6. Instalador: Inno Setup, per-user, self-contained

| Opción | Veredicto |
|---|---|
| **Inno Setup + publish self-contained single-file** | **Elegido** — wizard estándar, sin UAC (`PrivilegesRequired=lowest`), sin .NET en la PC destino. |
| WiX/MSI | Descartado — más complejo, pide admin por defecto. |
| ClickOnce | Descartado — soporte pobre en .NET moderno. |
| MSIX | Descartado — firma/confianza de certificados complica la distribución manual. |
| ZIP portable | Fallback documentado — sin acceso directo ni desinstalador. |

## 7. Framework: .NET 11 + WinForms

Pedido explícito: "aplicación de Windows, tecnología C#". WinForms da designer, RichTextBox y velocidad de iteración. SDK en `C:\Users\jmfer\.dotnet` (no en PATH; Rider lo resuelve).
