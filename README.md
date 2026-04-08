# TCC Emails — Automatización de Consulta Judicial y Envío de Documentos

**Prueba Técnica | Parametrizador / Desarrollador de Automatizaciones RPA**  
**Departamento DIA — TCC Tecnología, Consultoría y Capacitación**

---

## 1. Herramienta utilizada

| Atributo         | Detalle                             |
|------------------|-------------------------------------|
| Herramienta      | UiPath Studio Community Edition     |
| Versión Studio   | 26.0.190.0                          |
| Target Framework | Windows                             |
| Lenguaje         | C#                                  |
| Versión proyecto | 1.0.37                              |

**¿Por qué UiPath?**

UiPath ofrece integración nativa con Gmail a través del paquete `UiPath.GSuite.Activities`, lo que permite configurar un **Event Trigger real** sobre la bandeja de entrada sin polling manual ni scripts adicionales. Su integración con **UiPath Orchestrator** permite gestionar el ciclo de vida completo del proceso (publicación, trigger, monitoreo de ejecuciones) de forma centralizada, lo que es ideal para un escenario de automatización desatendida como este. Adicionalmente, la actividad `NewEmailReceived` actúa como disparador nativo dentro del propio flujo, eliminando la necesidad de soluciones externas para el trigger de correo.

---

## 2. Resumen de la solución

El robot monitorea una bandeja de entrada de Gmail mediante un Event Trigger. Cuando llega un correo nuevo, extrae el nombre completo de la persona desde la primera línea del cuerpo, lo consulta en el portal de la Rama Judicial de Colombia, accede al **sexto resultado** de la lista, descarga el documento DOC del detalle del proceso, lo renombra con un nombre descriptivo y lo envía por correo electrónico como adjunto.

### Diagrama del flujo

```
┌─────────────────────────────────────────────────────────────────┐
│                    TRIGGER (Event-Based)                        │
│         Gmail INBOX → NewEmailReceived (GSuite Activity)        │
│         Activado por Orchestrator Event Trigger                 │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│  PASO 1 — Extracción y validación del nombre                    │
│  mail_data.Body.Split("\r\n")[0].Trim()                         │
│  Validación: vacío o caracteres especiales  \ / : * ? " < > |  │
└──────────┬──────────────────────────────────────────────────────┘
           │
     ┌─────┴─────┐
     │           │
  [Inválido]  [Válido]
     │           │
     ▼           ▼
  Correo de  ┌──────────────────────────────────────────────────┐
  error      │  PASO 2 — Navegación web (Firefox)               │
             │  URL: consultaprocesos.ramajudicial.gov.co       │
             │  • Selecciona "Todos los Procesos"               │
             │  • Tipo de Persona: Natural                      │
             │  • Ingresa nombre en el formulario               │
             │  • Click "CONSULTAR"                             │
             └──────────────────┬───────────────────────────────┘
                                │
                                ▼
             ┌──────────────────────────────────────────────────┐
             │  PASO 3 — Selección del sexto resultado          │
             │  Selector tableRow='7' (fila 7 = 6° dato)       │
             │  WaitUiElementAppear antes del click             │
             │  Click en el Número de Radicación               │
             └──────────────────┬───────────────────────────────┘
                                │
                                ▼
             ┌──────────────────────────────────────────────────┐
             │  PASO 4 — Descarga del documento                 │
             │  Click "Descargar DOC"                           │
             │  Si no disponible: fallback a "Descargar CSV"   │
             │  GetLastDownloadedFile → captura FileInfo        │
             │  Renombra: detalle_proceso_{nombre}_{fecha}.ext  │
             └──────────────────┬───────────────────────────────┘
                                │
                                ▼
             ┌──────────────────────────────────────────────────┐
             │  PASO 5 — Envío por correo                       │
             │  To: jhrey@tcc.com.co                            │
             │  Asunto: [RPA] Detalle Proceso - {nombre} - {fecha}│
             │  Cuerpo: nombre, URL proceso, fecha ejecución   │
             │  Adjunto: documento descargado                  │
             └──────────────────────────────────────────────────┘
```

### Capturas de pantalla de la ejecución

**Trigger activo en Orchestrator:**

![Event Trigger configurado en Orchestrator](screenshots/01_orchestrator_trigger.png)

**Formulario de consulta Rama Judicial con nombre ingresado:**

![Formulario Rama Judicial](screenshots/02_rama_judicial_formulario.png)

**Selección del sexto resultado:**

![Sexto resultado seleccionado](screenshots/03_sexto_resultado.png)

**Detalle del proceso y descarga DOC:**

![Detalle del proceso](screenshots/04_detalle_proceso_descarga.png)

**Correo enviado con adjunto:**

![Correo enviado exitosamente](screenshots/05_correo_enviado.png)

**Log de ejecución exitosa en Orchestrator:**

![Log Orchestrator](screenshots/06_log_orchestrator.png)

---

## 3. Cómo configurar y ejecutar el bot

### Requisitos previos

| Requisito                | Detalle                                                                 |
|--------------------------|-------------------------------------------------------------------------|
| UiPath Studio / Robot    | v26.x, licencia Community o Enterprise                                 |
| UiPath Orchestrator      | Tenant activo con robot conectado (Attended/Unattended)                |
| UiPath Assistant         | Instalado y conectado al Orchestrator                                   |
| Firefox                  | Instalado en la máquina del robot                                       |
| Cuenta Gmail             | Con acceso OAuth2 configurado en UiPath Integration Service            |
| UiPath.GSuite.Activities | v3.8.0-preview (incluido en `project.json`)                            |

### Paso 1 — Clonar el repositorio

```bash
git clone https://github.com/TheChec/TCC_prueba_tecnica_2026.git
cd TCC_prueba_tecnica_2026
```

### Paso 2 — Importar el proyecto en UiPath Studio

1. Abrir **UiPath Studio**
2. Ir a **File → Open** y seleccionar la carpeta `TCC Emails/`
3. UiPath restaurará automáticamente los paquetes NuGet

### Paso 3 — Configurar la conexión Gmail

1. En UiPath Studio ir a **Project → Integration Service**
2. Añadir conexión de tipo **Gmail (Google)**
3. Autenticar con OAuth2 con la cuenta Gmail que recibirá los correos
4. Copiar el `Connection ID` generado
5. Abrir `Main.xaml` y verificar que la actividad `NewEmailReceived` apunta a ese `ConnectionId`

### Paso 4 — Publicar en Orchestrator

1. En UiPath Studio: **Design → Publish**
2. Seleccionar el tenant/folder de Orchestrator
3. El proceso quedará listado en **Orchestrator → Automations → Processes**

### Paso 5 — Configurar el Event Trigger en Orchestrator

1. Ir a **Orchestrator → Automations → Triggers**
2. Click en **Add Trigger → Event Trigger**
3. Configurar:
   - **Connector**: Gmail
   - **Event**: Email Received
   - **Folder**: INBOX
   - **Connection**: la conexión OAuth2 del paso 3
   - **Process**: TCC Emails
4. Activar el trigger

A partir de este momento el robot se ejecutará automáticamente con cada correo entrante.

### Variables de configuración

| Variable      | Ubicación en Main.xaml | Valor actual                                                                          | Acción requerida                             |
|---------------|------------------------|---------------------------------------------------------------------------------------|----------------------------------------------|
| `mail_tcc`    | Assign_23              | `"chechoosorio@hotmail.com"`                                                          | Cambiar a `"jhrey@tcc.com.co"` en producción |
| `url_pag`     | Assign_24              | `"https://consultaprocesos.ramajudicial.gov.co/Procesos/NombreRazonSocial"` | No requiere cambio                           |
| Retry Interval| RetryScope             | 5 segundos                                                                            | Ajustable según velocidad de red             |
| Retry Count   | RetryScope             | 3 intentos                                                                            | Ajustable                                    |
| `SaveAsDraft` | SendEmailConnections   | `True` (modo prueba)                                                                  | Cambiar a `False` para envío real            |

> **Nota:** `SaveAsDraft = True` guarda el correo como borrador en lugar de enviarlo. Esto es intencional para pruebas seguras. Cambiar a `False` antes de la demo en vivo o producción.

---

## 4. Decisiones técnicas clave

### Estrategia para identificar el sexto resultado

El portal de la Rama Judicial renderiza los resultados en una tabla HTML donde la fila 1 corresponde al encabezado. El selector utilizado es:

```xml
<webctrl tag='TABLE' />
<webctrl tableRow='7' tag='TD' idx='2' />
<webctrl tag='SPAN' />
```

`tableRow='7'` corresponde al **6° resultado de datos** (la fila 1 es el encabezado). Se usa `WaitUiElementAppear` previo para garantizar que la tabla haya cargado antes de intentar el clic, evitando errores por carga tardía de la página.

### Extracción del nombre desde el correo

```csharp
client_name = mail_data.Body.Split(new string[]{"\r\n"}, StringSplitOptions.None)[0].Trim()
```

Se toma la **primera línea** del cuerpo del correo y se aplica `Trim()`. Luego se valida con una expresión regular que descarta caracteres especiales problemáticos (`\ / : * ? " < > |`) y verifica que el resultado no quede vacío. Si la validación falla, se activa el flujo de error.

### Manejo de la descarga del archivo

Se usa la actividad nativa `GetLastDownloadedFile`, que monitorea `%USERPROFILE%\Downloads` y espera a que aparezca un nuevo archivo. Esto es más robusto que un `Delay` fijo porque adapta la espera al tiempo real de descarga.

El archivo se renombra con el patrón:

```
detalle_proceso_{client_name}_{yyyyMMdd}{extension}
```

### Fallback DOC → CSV

Si en el detalle del proceso aparece el mensaje "El documento solicitado no está disponible", el flujo hace clic en "Volver" y descarga el CSV como alternativa, garantizando que siempre haya un adjunto.

### URL dinámica en el navegador

La URL de navegación se toma de la variable `url_pag` a través de `TargetApp.Url`, no está hardcodeada en el selector del navegador. Cambiar la URL del portal solo requiere modificar el `Assign` al inicio del flujo.

### Mecanismo de reintentos

El flujo principal está envuelto en un `RetryScope` (intervalo 5 s, 3 intentos). Si el navegador no carga o un selector falla, el proceso reintenta la secuencia completa antes de escalar el error por correo.

---

## 5. Manejo de errores

| Escenario                                   | Comportamiento                                                               |
|---------------------------------------------|------------------------------------------------------------------------------|
| Nombre vacío o con caracteres inválidos     | `error_sequence = true` → correo de error con la razón                       |
| Página no carga / selector falla            | `RetryScope` reintenta 3 veces → log + correo de error                       |
| Sin resultados (botón DOC no aparece)       | `error_sequence = true`, body `"No se encontro registros"` → correo de error |
| DOC no disponible en el detalle             | Fallback automático a descarga CSV                                           |
| Error general en ejecución                  | Correo a `mail_tcc` con razón del error y fecha (`date_error`)               |

Los errores quedan registrados en el **log de UiPath Orchestrator** con nivel `Error`.

---

## 6. Limitaciones y trabajo pendiente

### No implementado en esta versión

- `mail_tcc` y `url_pag` tienen valores hardcodeados dentro del flujo; lo ideal es moverlos a **Assets de Orchestrator** para cambiarlos sin republicar
- No se procesan múltiples correos en paralelo (solo uno por ejecución del trigger)
- El selector del sexto resultado asume que siempre hay al menos 6 resultados (sin validación previa del conteo de filas)
- No existe registro histórico en base de datos de las consultas realizadas

### Mejoras con más tiempo

- Mover todas las variables configurables a **Assets de Orchestrator**
- Validar el número de resultados antes de intentar acceder al sexto
- Logging estructurado (JSON) exportable a un dashboard
- Soporte para procesar múltiples correos pendientes en una misma ejecución
- Trigger programado adicional (scheduled) como respaldo al event trigger
- Contenedor Docker para entornos sin UI (UiPath Headless)

---

## Estructura del repositorio

```
TCC_prueba_tecnica_2026/
├── TCC Emails/               ← Proyecto UiPath
│   ├── Main.xaml             ← Flujo principal (entry point)
│   ├── project.json          ← Dependencias y metadatos
│   └── project.uiproj        ← Archivo de proyecto Studio
├── screenshots/              ← Capturas de pantalla de ejecución
├── logs/
│   └── ejecucion_exitosa_20260408.log
└── README.md                 ← Este archivo
```

---

## Dependencias NuGet

| Paquete                        | Versión       |
|--------------------------------|---------------|
| UiPath.GSuite.Activities       | 3.8.0-preview |
| UiPath.Mail.Activities         | 2.8.0-preview |
| UiPath.UIAutomation.Activities | 25.10.28      |
| UiPath.System.Activities       | 26.2.4        |
| UiPath.Excel.Activities        | 3.4.1         |
| UiPath.WebAPI.Activities       | 1.13.3        |

---

## Changelog

### v1.0.37 (actual)
- Estabilización de selectores para el portal de la Rama Judicial
- Ajustes menores en manejo de descarga y renombrado de archivo

### v1.0.32
- `mail_tcc` y `url_pag` movidas de valores `Default` a actividades `Assign` explícitas al inicio de la secuencia
- `url_pag` usada dinámicamente en `TargetApp.Url` (antes hardcodeada en el selector)
- Cuerpo del correo de éxito incluye `url_pag` y `DateTime.Now`
- `SendEmailConnections` configurado con `SaveAsDraft="True"` para pruebas seguras
- Nuevo caso de error: botón "Descargar DOC" no encontrado → `"No se encontro registros"`

### v1.0.31
- Versión inicial: trigger Gmail, consulta Rama Judicial, descarga DOC/CSV, envío por correo

---

## Contacto evaluador

**Jairo Humberto Rey Castro** — jhrey@tcc.com.co — +57 315 667 5317
