# Damian Fabricio Macancela Caguana

**Estudiante de Ciberseguridad (ITSA) & Derecho (UTPL) · Cuenca, Ecuador**

<p align="left">
  <a href="https://damianmacancela.github.io"><img src="https://img.shields.io/badge/Portafolio_Web-damianmacancela.github.io-0EA5E9?style=for-the-badge" alt="Portafolio Web" /></a>
  <a href="https://www.linkedin.com/in/damian-fabricio-macancela-b0a24b3b5"><img src="https://img.shields.io/badge/LinkedIn-Damian_Macancela-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:damianmacancela@gmail.com"><img src="https://img.shields.io/badge/Email-damianmacancela%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

Desarrollo herramientas de seguridad defensiva para Windows, Microsoft Entra ID y monitoreo financiero (PowerShell, C#, KQL y Python), junto con proyectos enfocados en la aplicación técnica de la **Ley Orgánica de Protección de Datos Personales (LOPDP)** y normativa financiera ecuatoriana (**SEPS**).

Cuento con experiencia de prácticas pre-profesionales en una cooperativa de ahorro y crédito en Azuay (evaluación de controles DLP, revisión de accesos en estaciones de trabajo y cumplimiento LOPDP/SEPS) y participo como representante estudiantil en el Consejo del ITSA.

---

### Proyectos Técnicos Principales

| Repositorio | Qué resuelve | Stack y verificación |
| :--- | :--- | :--- |
| **[DriverTriage](https://github.com/DamianMacancela/DriverTriage)** | Triaje estático de solo lectura para drivers de kernel Windows (`T1068` BYOVD). Compila en memoria un parser PE64 en C# (`Private/PEParser.cs`) para detectar importaciones peligrosas, secciones RWX y resolución dinámica de APIs, y genera políticas WDAC en modo auditoría. | `PowerShell` · `C#` · `PE64` · `WDAC` · `Pester CI` |
| **[FinSecOps-EC](https://github.com/DamianMacancela/FinSecOps-EC)** | Suite de SecOps bancario y GRC para Ecuador: reglas WAF (`ModSecurity` / `DPoP RFC 9449`), hardening T-SQL (DDM, RLS y Ledger), reglas KQL para Microsoft Sentinel (incluyendo UEBA y AiTM), triage SOAR en Python con árbol de Merkle SHA-256 y exportación STIX 2.1. | `Sentinel KQL` · `Python` · `T-SQL` · `STIX 2.1` · `CI` |
| **[EntraHunt](https://github.com/DamianMacancela/EntraHunt)** | Módulo PowerShell para recolección y correlación de eventos en Microsoft Entra ID mediante Graph API (password spraying, fatiga MFA, reglas de buzón y permisos OAuth2) con seudonimización local de PII antes de triaje asistido. | `PowerShell` · `Graph API` · `Entra ID` · `Pester CI` |
| **[HuntKit](https://github.com/DamianMacancela/HuntKit)** | Toolkit de auditoría de persistencia en Windows que captura líneas base en JSON (Run Keys, Tareas Programadas y suscripciones WMI) y detecta derivas contra el estado limpio en entornos de laboratorio. | `PowerShell 7` · `WMI / CIM` · `Registry` · `Pester CI` |

---

### Aplicaciones Web & Cumplimiento LOPDP

| Repositorio | Descripción | Stack |
| :--- | :--- | :--- |
| **[ZeroTrust Redact](https://github.com/DamianMacancela/ZeroTrust)** | Aplicación web para censura local de PII en PDF e imágenes directamente en el navegador del usuario mediante Web Workers, sin transferir los documentos originales al servidor ([Demo](https://zerotrust-redact.vercel.app)). | `Next.js` · `TypeScript` · `Web Workers` · `pdf-lib` |
| **[lopdp-compliance-saas](https://github.com/DamianMacancela/lopdp-compliance-saas)** | Prototipo de plataforma y stack self-hosted para gestión LOPDP: scripts de descubrimiento de PII, Registro de Actividades de Tratamiento (RAT), flujos ARSOP+ en n8n y esquema PostgreSQL. | `Next.js` · `PostgreSQL` · `Docker` · `Python` |
| **[alerta-paute](https://github.com/DamianMacancela/alerta-paute)** | Plataforma comunitaria de alerta temprana para incendios forestales y deslizamientos en Paute, Ecuador. Clasificación preliminar por reglas/IA con validación técnica humana obligatoria. | `Python` · `FastAPI` · `pytest` |

---

### Criterios Técnicos de Trabajo

* **Código verificable:** Pruebas automatizadas (`Pester`, `unittest`, `pytest`) y validación continua en GitHub Actions donde aplica.
* **Minimización de datos:** En flujos con asistencia de IA o redacción documental, se prioriza procesamiento local o seudonimización previa de identificadores personales.
* **Solo entornos autorizados:** Las herramientas de análisis y laboratorio operan en modo lectura defensiva o sobre entornos locales controlados.

---

### Contacto

* **Portafolio Web:** [damianmacancela.github.io](https://damianmacancela.github.io)
* **Correo:** [damianmacancela@gmail.com](mailto:damianmacancela@gmail.com)
* **LinkedIn:** [linkedin.com/in/damian-fabricio-macancela-b0a24b3b5](https://www.linkedin.com/in/damian-fabricio-macancela-b0a24b3b5)
