# ⚙️ Automation & Systems Integration

<p align="center">
  <a href="https://github.com/miguelnavarrosc/miguelnavarrosc/blob/main/README.md">🏠 Home</a> &nbsp;|&nbsp;
  <a href="https://github.com/miguelnavarrosc/miguelnavarrosc/blob/main/automation.md"><b>⚙️ Automation</b></a> &nbsp;|&nbsp;
  <a href="https://github.com/miguelnavarrosc/miguelnavarrosc/blob/main/fullstack.md">🏛️ Full Stack & Arch</a> &nbsp;|&nbsp;
  <a href="https://github.com/miguelnavarrosc/miguelnavarrosc/blob/main/ai.md">🧠 AI & Machine Learning</a> &nbsp;|&nbsp;
  <a href="https://github.com/miguelnavarrosc/miguelnavarrosc/blob/main/research.md">🔬 Research & Frontier Lab</a>
</p>

---

### 🎯 Overview & Value Proposition

Especializado en **automatización de procesos empresariales**, **integración e interoperabilidad de APIs corporativas** y **soluciones RPA**. 

Diseño sistemas desatendidos que conectan plataformas líderes del mercado (**Microsoft 365, Oracle CX Sales, Oracle Eloqua, Meta Ads, Canvas LMS**) para eliminar fricción operativa, asegurar la trazabilidad de datos críticos y optimizar costos de infraestructura.

---

### 🏆 Proyectos Destacados de Automatización

A continuación, los proyectos y arquitecturas de integración desarrollados:

---

#### 1. 🔄 Omnichannel Lead Synchronization & Tracking Pipeline (Meta ➔ Oracle Eloqua & CX Sales)
* **El Problema:** Pérdida de trazabilidad y retrasos en el traspaso de prospectos comerciales generados en campañas de pauta digital hacia las plataformas corporativas de marketing y ventas.
* **La Solución:** Pipeline híbrido de **RPA y consumo de APIs** que captura leads en tiempo real desde **Meta Lead Ads**, valida y enriquece la información, y la sincroniza bidireccionalmente entre **Oracle Eloqua (Marketing Automation)** y **Oracle CX Sales (CRM)**.
* **Aspectos Técnicos:**
  * Manejo seguro de tokens OAuth2 y autenticación corporativa.
  * Resiliencia ante fallos de red con reintentos exponenciales (*exponential backoff*).
  * Automatización RPA para conciliación de registros en interfaces donde la API tiene restricciones.
* **Stack:** `Python`, `Meta Graph API`, `Oracle Eloqua REST API`, `Oracle CX Sales API`, `Selenium / RPA`, `JSON`, `Webhooks`.

---

#### 2. 🛡️ [SP Version Guard — M365 SharePoint Storage & Version Optimizer](https://github.com/miguelnavarrosc/sp-version-guard)
* **Rol Asumido:** **Analista de Sistemas y Automatización Cloud** *(Practicante de Tecnología)* — Auditoría de infraestructura M365, diagnóstico de causa raíz y desarrollo *end-to-end* de la solución automatizada en producción.
* **El Problema:** El tenant corporativo de Microsoft 365 alcanzó el **100% de cuota (`1.57 TB / 1.57 TB`)**, generando una alerta inminente de paso a **solo lectura**. Se identificó que un solo sitio concentraba **1,737.54 GB** debido a versiones históricas acumuladas, mientras que SharePoint nativo solo permitía un mínimo de 100 versiones con eliminación diferida a 30 días.
* **La Solución & Impacto:** Plataforma web full-stack con **Simulador Dry-Run** (calcula GB liberables antes de borrar), **Modo Producción Real** con doble confirmación, **Delta Sync + SSE** en tiempo real y **Scheduler automático por sitio** con logs auditables. Logró recuperar **340+ GB inmediatos** (`1.57 TB ➔ 1.23 TB` global y `1,737.54 GB ➔ 1,128.03 GB` en el sitio crítico) con **cero pérdida de archivos activos**.
* **Aspectos Técnicos:**
  * Arquitectura Hexagonal / Modular en Python con adaptadores intercambiables (Simulación vs. Producción) y manejo de *throttling* (`HTTP 429` / `Retry-After`) en Graph API.
  * Seguridad empresarial: cifrado en reposo **Fernet (`AES-128-CBC + HMAC-SHA256`)** para credenciales M365, primer arranque atómico (`/setup`) y **RBAC** (`superadmin`, `admin`, `operator`).
  * Persistencia concurrente en **SQLite (WAL)**, servidor **Waitress**, y actualizaciones en vivo mediante **Server-Sent Events (SSE)**.
* **Stack:** `Python`, `Flask`, `Waitress`, `SQLite (WAL)`, `Microsoft Graph API`, `MSAL / OAuth2`, `Azure / Microsoft Entra ID`, `Fernet (AES-128)`, `Server-Sent Events (SSE)`, `JavaScript`, `HTML5`, `CSS3`.
* 👉 **[Ver Repositorio, Arquitectura y Guía de Despliegue →](https://github.com/miguelnavarrosc/sp-version-guard)**

---

#### 3. 🎓 Canvas LMS Notification Engine & Academic Monitoring System
* **El Problema:** Necesidad de supervisar de forma proactiva eventos académicos (entregas de tareas, inactividad, calificaciones) y emitir alertas inmediatas sin requerir supervisión manual de los administradores.
* **La Solución:** Motor de automatización que consulta periódicamente los endpoints de **Canvas LMS REST API**, analiza el estado de actividad de los cursos, persiste el historial en una base de datos relacional **MySQL** y dispara notificaciones automáticas y alertas según reglas de negocio.
* **Aspectos Técnicos:**
  * Modelado relacional en MySQL para tracking de cambios de estado y control de notificaciones duplicadas.
  * Manejo de *Rate Limits* y paginación mediante cabeceras HTTP de Canvas API.
  * Despacho automático de alertas por correo y mensajería.
* **Stack:** `Python`, `Canvas LMS REST API`, `MySQL`, `SQLAlchemy / PyMySQL`, `Task Scheduler / Cron`.

---

### 🛠️ Automation & Integration Stack

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,mysql,postgres,docker,git,github,linux,bash&perline=8" alt="Automation Stack" />
</div>

<br/>

| Dimensión | Tecnologías & Ecosistemas |
| :--- | :--- |
| **Integraciones Enterprise** | Microsoft Graph API (M365, SharePoint), Oracle Eloqua, Oracle CX Sales, Meta Graph API, Canvas LMS |
| **Lenguajes & Automatización** | Python (Requests, HTTPX, Aiohttp, Selenium, Playwright, BeautifulSoup) |
| **Persistencia & Datos** | MySQL, PostgreSQL, SQLite (WAL), Relational Data Modeling, SQL Query Optimization, JSON/CSV ETL |
| **Seguridad & Protocolos** | OAuth 2.0, MSAL, Microsoft Entra ID (Azure AD), Fernet (AES-128), Bearer Tokens, Webhooks, RESTful APIs |
| **Despliegue & Orquestación** | Waitress, Docker, Cron, Windows Task Scheduler, Linux Daemons, GitHub Actions |

---

### 📂 Matriz de Proyectos

| Proyecto | Plataformas Conectadas | Tipo de Solución | Repositorio / Estado |
| :--- | :--- | :--- | :--- |
| **Lead Tracking Pipeline** | Meta Ads ➔ Oracle Eloqua ➔ Oracle CX Sales | RPA + API Integration | *Showcase / Implementado* |
| **[SP Version Guard](https://github.com/miguelnavarrosc/sp-version-guard)** | Microsoft 365, SharePoint Online | Cloud Governance, Full Stack & Graph API | [Publicado en GitHub](https://github.com/miguelnavarrosc/sp-version-guard) |
| **Canvas LMS Monitor** | Canvas LMS ➔ Base de Datos MySQL | Event Monitoring & Notifications | *Showcase / Implementado* |

---

<div align="center">
  <a href="https://github.com/miguelnavarrosc/miguelnavarrosc/blob/main/README.md">← Volver al Perfil Principal</a>
</div>
