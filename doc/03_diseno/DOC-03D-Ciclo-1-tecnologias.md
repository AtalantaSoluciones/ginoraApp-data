# Tecnologías
## Ginora – stack con versiones

**Código:** DOC-03D
**Versión:** 0.1
**Fecha:** 11 de diciembre de 2026
**Estado:** Vigente
**Bases:** DOC-02A (comparativas), `Ginora.csproj`, `installer/Ginora.iss`.

---

| Capa | Tecnología | Versión | Rol |
|---|---|---|---|
| Lenguaje | C# | 12 / .NET **11.0.100** | App completa |
| UI | Windows Forms | .NET 11 (net11.0-windows) | Todas las pantallas |
| Persistencia | SQLite + EF Core | EF Core 11 | ORM + migrador |
| Excel | ClosedXML | 0.105.1 | Importación padrón |
| Editor | RichTextBox (RTF) | nativo | Notas con formato |
| Seguridad | PBKDF2-SHA256 | 100k iteraciones | Hash de claves |
| Correo | System.Net.Mail SmtpClient | BCL | Recuperación + reportes |
| Instalador | Inno Setup | 6.7.3 | Setup per-user |
| Tests | xunit | — | `Ginora.Tests` (5 tests) |
| IDE | JetBrains Rider | — | Solución `ginoraApp.slnx` |
| Control de versión | Git + GitHub (`gh`) | — | `AtalantaSoluciones/ginoraApp` |

## Notas de entorno

- `dotnet` **no está en PATH**: está en `C:\Users\jmfer\.dotnet\dotnet.exe`. Rider lo resuelve solo.
- Publicación instalador:
  ```
  dotnet publish Ginora/Ginora.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -o installer/publish
  "%LocalAppData%\Programs\Inno Setup 6\ISCC.exe" installer\Ginora.iss
  ```
- Datos: `%LocalAppData%\Ginora` (override `GINORA_HOME`).
- Repos: app en `ginoraApp` (main/develop/feature-*), datos en `ginoraApp-data`.
