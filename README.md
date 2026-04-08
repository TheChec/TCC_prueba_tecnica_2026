# TCC Emails — Automatización de Consulta Judicial y Envío de Documentos

**Prueba Técnica | Parametrizador / Desarrollador de Automatizaciones RPA**
**Departamento DIA — TCC Tecnología, Consultoría y Capacitación**

---

## 1. Herramienta utilizada

| Atributo        | Detalle                                  |
|-----------------|------------------------------------------|
| Herramienta     | **UiPath Studio Community Edition**      |
| Versión Studio  | 26.0.190.0                               |
| Target Framework| Windows                                  |
| Lenguaje        | C#                                       |
| Versión proyecto| 1.0.32                                   |

**¿Por qué UiPath?**
UiPath ofrece integración nativa con Gmail a través del paquete `UiPath.GSuite.Activities`, lo que permite configurar un Event Trigger real sobre la bandeja de entrada sin polling manual. Además, su integración con UiPath Orchestrator permite gestionar el ciclo de vida del proceso (publicación, trigger, monitoreo de ejecuciones) de forma centralizada, lo cual es ideal para un escenario de automatización desatendida como este.

---

## 2. Resumen de la solución

El robot monitorea una bandeja de entrada de Gmail. Cuando llega un correo nuevo, extrae el nombre de la persona de la primera línea del cuerpo, lo consulta en el portal de la Rama Judicial de Colombia, accede al **sexto resultado**, descarga el documento DOC del detalle del proceso, lo renombra con un nombre descriptivo y lo envía por correo electrónico como adjunto.

### Diagrama del flujo

```
┌─────────────────────────────────────────────────────────────────┐
│                    TRIGGER (Event-Based)                        │
│         Gmail INBOX → NewEmailReceived (GSuite Activity)        │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  PASO 1 — Extracción del nombre                                 │
│  mail_data.Body.Split("\r\n")[0].Trim()                         │
│  Validación: vacío o caracteres especiales  \ / : * ? " < > |  │
└──────────┬──────────────────────────────────────────────────────┘
           │
     ┌─────┴─────┐
     │           │
  [Inválido]  [Válido]
     │           │
     ▼           ▼
  Envío de   ┌──────────────────────────────────────────────────┐
  correo de  │  PASO 2 — Navegación web (Firefox)               │
  error      │  URL: consultaprocesos.ramajudicial.gov.co       │
             │  • Selecciona "Todos los Procesos"               │
             │  • Tipo de Persona: Natural                      │
             │  • Escribe nombre en el formulario               │
             │  • Click "CONSULTAR"                             │
             └──────────────────┬───────────────────────────────┘
                                │
                                ▼
             ┌──────────────────────────────────────────────────┐
             │  PASO 3 — Selección del sexto resultado          │
             │  Selector tableRow='7' (fila 7 = 6° dato)       │
             │  Click en el Número de Radicación                │
             └──────────────────┬───────────────────────────────┘
                                │
                                ▼
             ┌──────────────────────────────────────────────────┐
             │  PASO 4 — Descarga del documento                 │
             │  Click "Descargar DOC"                           │
             │  Si no disponible: fallback a "Descargar CSV"    │
             │  Wait for Download → captura FileInfo            │
             │  Renombra: detalle_proceso_{nombre}_{fecha}.ext  │
             └──────────────────┬───────────────────────────────┘
                                │
                                ▼
             ┌──────────────────────────────────────────────────┐
             │  PASO 5 — Envío por correo                       │
             │  To: jhrey@tcc.com.co                            │
             │  Asunto: [RPA] Detalle Proceso - {nombre} -{fecha}│
             │  Cuerpo: nombre, URL proceso, fecha ejecución    │
             │  Adjunto: documento descargado                   │
             └──────────────────────────────────────────────────┘
```

---

## 3. Cómo configurar y ejecutar el bot

### Requisitos previos

| Requisito                          | Detalle                                                     |
|------------------------------------|-------------------------------------------------------------|
| UiPath Studio / Robot              | v26.x, licencia Community o Enterprise                     |
| UiPath Orchestrator                | Tenant activo con robot conectado (Attended/Unattended)    |
| UiPath Assistant                   | Instalado y conectado al Orchestrator                       |
| Firefox                            | Instalado en la máquina del robot                           |
| Cuenta Gmail                       | Con acceso OAuth2 configurado en UiPath Integration Service |
| UiPath.GSuite.Activities           | v3.8.0-preview (incluido en project.json)                  |

### Paso 1 — Importar el proyecto en UiPath Studio

1. Abrir **UiPath Studio**
2. Ir a **File → Open** y seleccionar la carpeta del proyecto (`TCC Emails/`)
3. UiPath restaurará automáticamente los paquetes NuGet al abrir

### Paso 2 — Configurar la conexión Gmail

1. En UiPath Studio ir a **Project → Integration Service**
2. Añadir conexión de tipo **Gmail (Google)**
3. Autenticar con OAuth2 con la cuenta de Gmail que recibirá los correos
4. Copiar el `Connection ID` generado
5. Abrir `Main.xaml` y verificar que la actividad `NewEmailReceived` apunta a ese `ConnectionId`

> La variable `mail_tcc` (línea 184 de `Main.xaml`) define el correo de destino. Cambiar a `jhrey@tcc.com.co` antes de publicar.

### Paso 3 — Publicar en Orchestrator

1. En UiPath Studio: **Design → Publish**
2. Seleccionar el tenant/folder de Orchestrator
3. El proceso quedará listado en **Orchestrator → Automations → Processes**

### Paso 4 — Configurar el Event Trigger en Orchestrator

1. Ir a **Orchestrator → Automations → Triggers**
2. Click en **Add Trigger → Event Trigger**
3. Configurar:
   - **Connector**: Gmail
   - **Event**: Email Received
   - **Folder**: INBOX
   - **Connection**: la conexión OAuth2 del paso 2
   - **Process**: TCC Emails
4. Activar el trigger

A partir de este momento el robot se ejecutará automáticamente con cada correo entrante.

### Variables de configuración

Desde la versión 1.0.32, `mail_tcc` y `url_pag` se inicializan mediante actividades `Assign` explícitas al inicio de la secuencia principal, en lugar de valores `Default` en la declaración de la variable. Esto las hace más visibles y fáciles de localizar para cambiarlas.

| Variable      | Assign en Main.xaml | Valor actual                                                       | Descripción                                          |
|---------------|---------------------|--------------------------------------------------------------------|------------------------------------------------------|
| `mail_tcc`    | Assign_23 (línea ~257) | `"chechoosorio@hotmail.com"`                                    | **Cambiar a** `"jhrey@tcc.com.co"` antes de publicar |
| `url_pag`     | Assign_24 (línea ~269) | `"https://consultaprocesos.ramajudicial.gov.co/Procesos/NombreRazonSocial"` | URL del portal Rama Judicial — usada también en la navegación del browser |
| Retry Interval| RetryScope activity | 5 segundos                                                         | Tiempo entre reintentos                              |
| Retry Count   | RetryScope activity | 3 (default)                                                        | Número de reintentos antes de fallar                 |

> **Nota importante — `SaveAsDraft = True`**: el `SendEmailConnections` tiene `SaveAsDraft="True"`, lo que significa que el correo se guarda como borrador en lugar de enviarse. Esto es útil para pruebas. **Cambiar a `False` para producción.**

---

## 4. Decisiones técnicas clave

### Estrategia para identificar el sexto resultado

El portal de la Rama Judicial renderiza los resultados en una tabla HTML. El selector utilizado es:

```xml
<webctrl tag='TABLE' />
<webctrl tableRow='7' tag='TD' idx='2' />
<webctrl tag='SPAN' />
```

La fila `tableRow='7'` corresponde al **6° resultado de datos** (la fila 1 es el encabezado de la tabla). Se usa un `WaitUiElementAppear` previo para garantizar que la tabla haya cargado antes de intentar hacer clic, evitando errores por carga tardía.

### Extracción del nombre desde el correo

```csharp
client_name = mail_data.Body.Split(new string[]{"\r\n"}, StringSplitOptions.None)[0].Trim()
```

Se toma la **primera línea** del cuerpo del correo y se aplica `Trim()` para eliminar espacios. Luego se valida con una expresión regular que elimina caracteres especiales problemáticos (`\ / : * ? " < > |`) y verifica que el resultado no quede vacío.

### Manejo de la descarga del archivo

Se utiliza la actividad nativa `GetLastDownloadedFile` de UiPath, que monitorea el directorio de descargas (`%USERPROFILE%\Downloads`) y espera a que aparezca un nuevo archivo. Esto es más robusto que un `Delay` fijo porque adapta la espera al tiempo real de descarga.

El archivo se renombra con el patrón:
```
detalle_proceso_{client_name}_{yyyyMMdd}{extension}
```

### Fallback DOC → CSV

Si al ingresar al detalle el mensaje "El documento solicitado no está disponible" aparece, el flujo hace clic en "Volver" y descarga el CSV como alternativa, garantizando que siempre se adjunte algún documento.

### URL dinámica en el navegador (v1.0.32)

La URL de navegación de Firefox ya no está hardcodeada en el selector del `NApplicationCard`. Ahora se toma directamente de la variable `url_pag` a través de `TargetApp.Url`:

```csharp
// TargetApp.Url
url_pag.ToString()
```

Esto significa que cambiar la URL del portal requiere modificar únicamente el `Assign` de `url_pag` al inicio del flujo, sin tocar los selectores de UI.

### Cuerpo del correo de respuesta (v1.0.32)

El cuerpo del correo exitoso ahora incluye la URL del portal consultado y la fecha/hora de ejecución:

```csharp
mail_tcc_body = client_name.ToString() + url_pag + DateTime.Now
```

### Mecanismo de reintentos

El flujo principal está envuelto en un `RetryScope` con intervalo de 5 segundos. Si el navegador no carga o un selector falla, el proceso reintenta la secuencia completa antes de notificar el error.

---

## 5. Manejo de errores

| Escenario                          | Comportamiento                                                        |
|------------------------------------|-----------------------------------------------------------------------|
| Nombre vacío o con caracteres inválidos | `error_sequence = true` → envía correo de error con la razón      |
| Página no carga / selector falla   | `RetryScope` reintenta hasta agotar intentos → log + correo de error |
| Botón "Descargar DOC" no aparece (sin resultados) | `error_sequence = true`, `mail_tcc_body = "No se encontro registros"` → correo de error |
| DOC no disponible en el detalle    | Fallback automático a descarga CSV                                    |
| Error general en ejecución         | Envía correo a `mail_tcc` con razón del error y fecha (`date_error`) |

Los errores quedan registrados en el **log de UiPath Orchestrator** con nivel `Error` y también se notifican por correo.

---

## 6. Limitaciones y trabajo pendiente

### No implementado en esta versión
- Las variables `mail_tcc` y `url_pag` aún tienen valores hardcodeados dentro del flujo (pendiente mover a Assets de Orchestrator para cambiarlas sin republicar)
- No se procesa múltiples correos en paralelo (solo uno por ejecución del trigger)
- El selector del sexto resultado asume que siempre hay al menos 6 resultados (sin validación previa del conteo de filas)
- No existe un registro histórico en base de datos de las consultas realizadas

### Mejoras con más tiempo
- Mover todas las variables configurables a **Assets de Orchestrator** para parametrización sin redeploy
- Agregar validación del número de resultados antes de intentar acceder al sexto
- Implementar logging estructurado (JSON) exportable a un dashboard
- Soporte para procesar múltiples correos pendientes en una misma ejecución
- Contenedor Docker para entornos sin UI (usando UiPath Headless)

---

## Estructura del repositorio

```
rpa-consulta-judicial/
├── flujo/                    ← Proyecto UiPath (esta carpeta)
│   ├── Main.xaml             ← Flujo principal
│   ├── project.json          ← Dependencias y metadatos
│   └── project.uiproj        ← Archivo de proyecto Studio
├── screenshots/              ← Capturas de pantalla de ejecución
├── logs/                     ← Logs de ejecuciones de ejemplo
│   └── ejecucion_exitosa_20260408.log
└── README.md                 ← Este archivo
```

---

## Dependencias NuGet

| Paquete                          | Versión         |
|----------------------------------|-----------------|
| UiPath.GSuite.Activities         | 3.8.0-preview   |
| UiPath.Mail.Activities           | 2.8.0-preview   |
| UiPath.UIAutomation.Activities   | 25.10.28        |
| UiPath.System.Activities         | 26.2.4          |
| UiPath.Excel.Activities          | 3.4.1           |
| UiPath.WebAPI.Activities         | 1.13.3          |

---

## Changelog

### v1.0.32
- `mail_tcc` y `url_pag` movidas de valores `Default` en la declaración de variable a actividades `Assign` explícitas al inicio de la secuencia — mayor visibilidad y facilidad de cambio
- `url_pag` ahora se usa dinámicamente en `TargetApp.Url` del `NApplicationCard` (antes hardcodeada en el selector)
- Cuerpo del correo de éxito (`mail_tcc_body`) actualizado para incluir `url_pag` y `DateTime.Now`
- `SendEmailConnections` configurado con `SaveAsDraft="True"` para pruebas seguras sin envío real
- Nuevo caso de error: cuando no se encuentra el botón "Descargar DOC" (sin resultados), se establece `error_sequence = true` con mensaje "No se encontro registros"

### v1.0.31
- Versión inicial: trigger Gmail, consulta Rama Judicial, descarga DOC/CSV, envío por correo

---

## Contacto evaluador

**Jairo Humberto Rey Castro** — jhrey@tcc.com.co — +57 315 667 5317
