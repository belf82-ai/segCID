# SegCID · Seguimiento Ciudadano

Portal web para que la ciudadanía reporte anomalías urbanas (baches, alumbrado, drenaje, banquetas…)
y para que el gobierno local las modere, atienda y publique en un mapa.

**Stack:** .NET 10 · ASP.NET Core Razor Pages · Entity Framework Core 10 (Npgsql) · PostgreSQL ·
Leaflet 1.9.4 + OpenStreetMap · Google Drive API v3 · SixLabors.ImageSharp · MailKit.

Versión: **1.0.0** (ver `changelog.txt`).

---

## 1. Estructura

```
SegCID.slnx
changelog.txt
sql/
  001_create_database.sql          ← crea base, esquemas y tablas
  LEEME_ORDEN_EJECUCION.md         ← en qué orden ejecutar los scripts
src/SegCID.Web/
  Program.cs                       ← arranque (sólo llama a módulos)
  Configuracion/                   ← clases de opciones de appsettings
  Datos/SegCidDbContext.cs         ← EF Core (SIN migraciones)
  Dominio/                         ← entidades y constantes (roles, estatus…)
  Infraestructura/                 ← registro de servicios, OAuth, rate limiting, encabezados
  Endpoints/                       ← API del mapa, proxy de fotos, identificaciones, CSV
  Servicios/
    Almacenamiento/GoogleDriveStorageService.cs
    Imagenes/ProcesadorImagenes.cs
    Seguridad/                     ← AES, validación de archivos, anti-XSS, bitácora, claims
    Usuarios/ Reportes/ Notificaciones/
  Pages/                           ← Razor Pages (Index = mapa público, Ciudadano/, Admin/, Cuenta/)
  wwwroot/js/                      ← JS sin scripts en línea (CSP estricta)
```

## 2. Requisitos

- .NET SDK 10
- PostgreSQL 14 o superior
- (Para fotos/identificaciones) Proyecto en Google Cloud con Drive API y cuenta de servicio
- (Para login real) Apps OAuth de Google, Facebook y/o Microsoft
- (Opcional) Servidor SMTP para correos

## 3. Puesta en marcha en localhost (5 minutos)

1. **Base de datos**: ejecuta `sql/001_create_database.sql` (ver `sql/LEEME_ORDEN_EJECUCION.md`).
2. **Cadena de conexión**: en `appsettings.json` ya apunta a `localhost/segcid` con el rol `segcid_app`.
   Si cambiaste la contraseña, actualízala (mejor con user-secrets, ver paso 4).
3. **Ejecuta**:
   ```bash
   cd src/SegCID.Web
   dotnet run --launch-profile https
   ```
   Abre https://localhost:7074
4. **Secretos** (recomendado: nunca en appsettings.json):
   ```bash
   cd src/SegCID.Web
   dotnet user-secrets set "ConnectionStrings:SegCID" "Host=localhost;Database=segcid;Username=segcid_app;Password=TU_PASSWORD"
   # Clave AES-256 para identificaciones (32 bytes en Base64). Genera una:
   #   PowerShell:  [Convert]::ToBase64String((1..32 | % { Get-Random -Max 256 }) -as [byte[]])
   #   Linux/macOS: openssl rand -base64 32
   dotnet user-secrets set "Seguridad:ClaveCifradoIdentificaciones" "TU_CLAVE_BASE64"
   ```
   ⚠️ Respalda la clave AES: si se pierde, las identificaciones guardadas no se pueden descifrar.

5. **Probar sin OAuth**: en entorno `Development` la pantalla de login muestra
   "Acceso de desarrollo". El correo `admin@segcid.local` (definido en
   `appsettings.Development.json → Seguridad:CorreosAdministradoresIniciales`) entra como
   **administrador aprobado**; cualquier otro correo entra como ciudadano pendiente.
   Este acceso **no existe** fuera de Development.

### Primer administrador en producción

Pon tu correo en `Seguridad:CorreosAdministradoresIniciales` antes de tu primer login, o promuévete por SQL:

```sql
UPDATE seguridad.usuarios SET rol = 'administrador', estatus = 'aprobado' WHERE lower(correo) = 'tu@correo.com';
```

## 4. Configuración (appsettings.json)

| Sección | Clave | Descripción |
|---|---|---|
| `Autenticacion` | `Google/Facebook/Microsoft: ClientId, ClientSecret` | Credenciales OAuth. Un proveedor sin ambas claves no aparece. |
| `Almacenamiento` | `CredencialesJsonPath` | Ruta al JSON de la cuenta de servicio (fuera del repo). |
| | `DriveFolderIdReportes` | Carpeta de Drive para fotos de reportes. |
| | `DriveFolderIdIdentificaciones` | Carpeta de Drive **restringida** para identificaciones cifradas. |
| | `MaxImageWidth` | Ancho máximo (1200). |
| | `ImageQuality` | Calidad JPEG (50). |
| | `TamanoMaximoArchivoMB` | Tamaño máximo por archivo (10). |
| | `UsuarioDelegado` | Sólo Google Workspace con delegación de dominio (opcional). |
| `Seguridad` | `ClaveCifradoIdentificaciones` | Clave AES-256 en Base64. |
| | `ReportesPorHora` | Límite por IP y por usuario (5). |
| | `CorreosAdministradoresIniciales` | Correos que nacen como administrador. |
| `Correo` | `Habilitado, Servidor, Puerto, Seguridad, Usuario, Contrasena, RemitenteCorreo, UrlPortal` | SMTP. Con `Habilitado=false` los correos sólo se registran en log. |
| `Mapa` | `Latitud, Longitud, Zoom` | Centro inicial del mapa (cámbialo a tu ciudad). |

Cualquier clave puede venir de variables de entorno con doble guion bajo, p. ej.
`Almacenamiento__DriveFolderIdReportes`.

## 5. Google Drive: cuenta de servicio paso a paso

### 5.1 Crear el proyecto y habilitar la API
1. Entra a https://console.cloud.google.com/ y crea un proyecto (p. ej. `segcid`).
2. Menú **APIs y servicios → Biblioteca**, busca **Google Drive API** y pulsa **Habilitar**.

### 5.2 Crear la cuenta de servicio y su clave JSON
1. **APIs y servicios → Credenciales → Crear credenciales → Cuenta de servicio**.
2. Nombre: `segcid-drive`. No necesita roles de proyecto. Finaliza.
3. Abre la cuenta creada → pestaña **Claves → Agregar clave → Crear clave nueva → JSON**.
   Se descargará un archivo `.json`. **Trátalo como contraseña**.
4. Copia el correo de la cuenta de servicio, del tipo
   `segcid-drive@segcid.iam.gserviceaccount.com`.

> Si tu organización bloquea la creación de claves (política `iam.disableServiceAccountKeyCreation`),
> un administrador de Google Cloud debe permitirla para este proyecto.

### 5.3 Crear y compartir las carpetas
1. En Google Drive crea dos carpetas: `SegCID-Reportes` y `SegCID-Identificaciones`.
2. En cada carpeta: **Compartir** → pega el correo de la cuenta de servicio → rol **Editor**
   → desmarca "Notificar" → Compartir.
3. **Identificaciones**: no la compartas con nadie más; en "Acceso general" deja **Restringido**.
   Los archivos ahí van además cifrados con AES-256, así que ni quien abra Drive puede leerlos.
4. Copia el ID de cada carpeta: es la parte final de la URL
   `https://drive.google.com/drive/folders/`**`1AbC…xyz`**.

> ⚠️ **Importante sobre la cuota:** desde 2024 las cuentas de servicio **no tienen espacio propio**
> en Drive. Si las carpetas están en "Mi unidad" de una cuenta personal (@gmail.com), la subida falla con
> `storageQuotaExceeded: Service Accounts do not have storage quota`. Soluciones:
> - **Recomendada:** crear las carpetas dentro de una **Unidad compartida** (Shared Drive, requiere
>   Google Workspace) y agregar la cuenta de servicio como miembro con rol **Administrador de contenido**.
>   El código ya usa `SupportsAllDrives = true`.
> - Con Workspace también puedes usar **delegación de todo el dominio** y poner en
>   `Almacenamiento:UsuarioDelegado` el correo del usuario dueño del espacio.

### 5.4 Configurar SegCID
1. Guarda el JSON fuera del repositorio, p. ej. `C:\segcid\credenciales\drive-sa.json`
   (o `src/SegCID.Web/credenciales/`, que está en `.gitignore` y no se publica).
2. Configura:
   ```bash
   dotnet user-secrets set "Almacenamiento:CredencialesJsonPath" "C:\\segcid\\credenciales\\drive-sa.json"
   dotnet user-secrets set "Almacenamiento:DriveFolderIdReportes" "ID_CARPETA_REPORTES"
   dotnet user-secrets set "Almacenamiento:DriveFolderIdIdentificaciones" "ID_CARPETA_IDENTIFICACIONES"
   ```
3. Al arrancar, si falta algo, el log muestra una advertencia.

Las fotos **no se hacen públicas en Drive**: el portal las sirve por `/foto/{id}` usando la cuenta de servicio
y sólo si el reporte está publicado (o para el autor y moderación).

## 6. Proveedores OAuth

URLs de retorno para localhost (agrega también las de tu dominio en producción):

| Proveedor | Dónde se crea | URI de redirección |
|---|---|---|
| Google | Google Cloud Console → APIs y servicios → Pantalla de consentimiento OAuth + Credenciales → ID de cliente OAuth (Aplicación web) | `https://localhost:7074/signin-google` |
| Facebook | https://developers.facebook.com → Crear app → Inicio de sesión con Facebook → Configuración → URI de redireccionamiento válidos. Solicita el permiso `email`. | `https://localhost:7074/signin-facebook` |
| Microsoft | Portal de Azure → Microsoft Entra ID → Registros de aplicaciones → Nuevo registro → tipo de cuenta "cualquier directorio + cuentas personales" → Web | `https://localhost:7074/signin-microsoft` |

```bash
dotnet user-secrets set "Autenticacion:Google:ClientId" "..."
dotnet user-secrets set "Autenticacion:Google:ClientSecret" "..."
dotnet user-secrets set "Autenticacion:Facebook:ClientId" "APP_ID"
dotnet user-secrets set "Autenticacion:Facebook:ClientSecret" "APP_SECRET"
dotnet user-secrets set "Autenticacion:Microsoft:ClientId" "..."
dotnet user-secrets set "Autenticacion:Microsoft:ClientSecret" "..."
```

Usa el perfil **https** (`dotnet run --launch-profile https`): Facebook y Microsoft exigen HTTPS.
Si el navegador no confía en el certificado de desarrollo: `dotnet dev-certs https --trust`.

## 7. Flujo funcional

1. El ciudadano entra con Google/Facebook/Microsoft → se crea con rol **ciudadano** y estatus **pendiente**.
2. (Opcional) Adjunta su identificación en **Mis reportes → Mi identificación** (se cifra y va a la carpeta restringida).
3. El administrador la revisa en **Administración → Usuarios** ("Ver (auditado)") y **aprueba** o **rechaza**.
4. Ya aprobado, el ciudadano crea reportes (categoría, descripción, hasta 3 fotos, GPS o pin manual).
5. El reporte nace **Recibido** y **pendiente de moderación**: no aparece en el mapa hasta que un
   moderador/administrador lo **publica**.
6. Moderación cambia el estatus (**en proceso, resuelto, descartado**) con **nota pública**; el ciudadano
   recibe un correo.
7. El mapa público muestra los reportes publicados y contadores por categoría y colonia.
8. Exportación CSV desde **Administración → Reportes** (respeta filtros).

## 8. Seguridad implementada

| Requisito | Implementación |
|---|---|
| Rate limiting | `Infraestructura/ExtensionesServicios.cs → AgregarLimiteReportes`: ventana deslizante de 1 h, 5 por IP **y** 5 por usuario sobre el POST de nuevo reporte; además validación persistente en BD por usuario. |
| AES en reposo + auditoría | `CifradoService` (AES-256-GCM, detecta alteraciones) + SHA-256 de integridad; cada consulta se registra (`IDENTIFICACION_ACCESO`). |
| Validación MIME y tamaño | `ValidadorArchivos`: firma binaria (no confía en extensión/Content-Type), decodificación con ImageSharp, límite de MB, límites de Kestrel. |
| Anti-XSS | `SanitizadorTexto` (HtmlSanitizer sin etiquetas permitidas) + codificación de Razor + JS que usa `textContent` + CSP sin scripts en línea. |
| Consultas parametrizadas | Todo el acceso a datos es LINQ de EF Core (sin SQL concatenado). |
| Autorización por rol | Políticas `UsuarioAprobado`, `Moderacion`, `Administracion`; rol/estatus se refrescan desde BD en cada solicitud (caché 30 s). |
| Anti-falsificación | Tokens antiforgery en todos los POST (Razor Pages los valida automáticamente); login y logout son POST. |
| Bitácora | `seguridad.bitacora` (sólo inserción para el rol de la app): altas, aprobaciones, roles, moderación, cambios de estatus, accesos a identificaciones, exportaciones. |
| Otros | Encabezados de seguridad (CSP, X-Frame-Options…), cookies HttpOnly, EXIF/GPS eliminado de fotos, redirecciones sólo locales, 404 para recursos ajenos. |

## 9. Licencia de ImageSharp

Se usa **SixLabors.ImageSharp 3.2.1** (versión con parches de seguridad). Su licencia "Six Labors Split License"
es gratuita (Apache 2.0) para proyectos open source, organizaciones sin fines de lucro y empresas con menos
de 1 M USD de ingresos anuales. Desde 3.2 las compilaciones **Release** exigen una clave:

- Obtén una clave (comunitaria o comercial) en https://sixlabors.com/pricing/
- Guarda el archivo `sixlabors.lic` en la raíz de la solución (ya está en `.gitignore`), o compila con
  `dotnet publish -c Release -p:SixLaborsLicenseKey=TU_CLAVE`.

Las compilaciones **Debug** (`dotnet run`) funcionan sin clave, sólo muestran una advertencia.

## 10. Base de datos y versiones

- No se usan migraciones de EF. Cualquier cambio de modelo trae un script nuevo `00N_descripcion.sql`.
- Consulta lo aplicado: `SELECT * FROM control.versiones_esquema ORDER BY numero;`
- Cada entrega incluye un zip con el código de esa versión, los scripts SQL nuevos y `changelog.txt`.
