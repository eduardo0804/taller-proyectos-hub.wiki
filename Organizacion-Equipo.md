# Organización del Equipo y Roles

La estructura del equipo del HUB Taller de Proyectos está diseñada bajo un marco de trabajo ágil (Scrum) complementado con prácticas DevSecOps. A continuación, se detalla el liderazgo global y los entregables obligatorios asignados a cada rol durante el **Sprint 0 (Setup y Planificación)**.

## 👑 Liderazgo Ágil y Producto

### Product Owner (PO)
👤 **Líderes:** Rodríguez Vásquez Jimena Arelly / Lezma Chuchón Samantha Alejandra
Responsables de maximizar el valor del producto y gestionar el Product Backlog.
**Entregables (Sprint 0):**
* 🎯 Visión del producto (Product Vision Board).
* 📦 Definición del MVP (Mínimo Producto Viable).
* 📋 Product Backlog inicial priorizado (MoSCoW o WSJF).
* 📝 Definición de Épicas e Historias de Usuario (formato INVEST).
* ✅ Criterios de Aceptación (Given-When-Then).
* 📊 Configuración del tablero en Azure DevOps (Features / Epics / User Stories).

### Scrum Master
👤 **Líder:** Chamochumbi Salinas Aldo André
Líder servicial que asegura que el equipo comprenda y aplique el marco Scrum.
**Entregables (Sprint 0):**
* 👥 Definición de la estructura del equipo y responsabilidades.
* 📅 Definición del marco de trabajo y Ceremonias Scrum.
* 📏 Establecer el *Definition of Ready (DoR)* y *Definition of Done (DoD)*.
* 🛠️ Configuración inicial en Azure DevOps (Boards Legado Fia y Nanutech).
* 🤝 Acuerdos de dinámicas de trabajo ágiles y registro de reuniones.
* 💰 Gestión de presupuestos y costos de plataforma.

### Líder Gestor de Contenido
👤 **Líder:** Lázaro Bravo Jesús Eduardo
Responsable de la estandarización, centralización y difusión del conocimiento del proyecto (*Single Source of Truth*).
**Entregables (Sprint 0):**
* 📚 Diseño, estructuración y mantenimiento de la Wiki oficial del proyecto.
* 🔄 Estandarización de formatos (Markdown) para todos los documentos técnicos.
* auditing Asegurar que los entregables de los demás líderes estén correctamente documentados y accesibles.
* 📖 Mantenimiento del repositorio de recursos y manuales de equipo.

---

## 🎨 Diseño y Experiencia de Usuario

### Líder UX / UI
👤 **Líder:** Choque Villalta Walter Smith
Responsable de investigar, diseñar y testear la experiencia del usuario final.
**Entregables (Sprint 0):**
* 🧠 Mapa de Empatía y User Persona.
* 🗺️ Customer Journey Map.
* 🎯 Definición del Problema (Point of View).
* ✍️ Bocetos a mano alzada y Prototipos en Figma (Baja/Media fidelidad).
* 🧪 Testeo de interfaces: Informe de testeo, resultados de entrevistas (insights) y rediseño de prototipos.
* 🗣️ Documentación de impacto (Ej. Cómo la entrevista a stakeholders impactó el diseño).

---

## 💻 Desarrollo Core

### Líder FullStack - Frontend
👤 **Líder:** Huamán Carlos Abraham
Responsable de la arquitectura visual de las aplicaciones web y móviles.
**Entregables (Sprint 0):**
* 🏗️ Estructura base del proyecto Frontend.
* ⚙️ Setup del framework (React / Next.js / React Native).
* 🧩 Definición de la arquitectura de UI (Componentes base / Microfrontends).
* 🔌 Integración inicial con APIs (uso de mocks temporales).

### Líder Backend
👤 **Líder:** Vilca Vargas Irwin Edison
Responsable de la lógica de negocio, bases de datos y APIs. Debe asegurar el paso por la tubería DevSecOps.
**Entregables (Sprint 0):**
* 🔌 Diseño de APIs (OpenAPI / Swagger) y definición de Endpoints.
* 🗄️ Modelo de datos inicial (Diagramas ER o UML).
* ⚙️ Configuración base del entorno Backend.
* ☁️ Configuración de servicios Core: AWS (Lambda + API Gateway) y Azure Functions.

---

## 🏗️ Arquitectura, Nube y Seguridad

### Líder Arquitecto
👤 **Líder:** Rodríguez de la Roca Julio Daniel
Define la estructura general, interacciones y decisiones tecnológicas de los sistemas.
**Entregables (Sprint 0):**
* 📐 Arquitectura base del sistema y Diseño de Alto Nivel (HLD).
* 🗺️ Diagramas formales (C4 / ARC42).
* ⚖️ Registro de Decisiones Arquitectónicas (ADR).
* 🛠️ Definición del Stack Tecnológico e informe de componentes principales.
* **Pruebas de Concepto (PoC):** Flujo de datos, Stateless, API-driven, Security by Design, Integración con login existente.

### Líder DevSecOps
👤 **Líder:** Escalante Maguiña Jair Josué
Automatiza la integración, entrega continua y asegura las políticas de seguridad.
**Entregables (Sprint 0):**
* 📂 Repositorio GitHub estructurado con estrategia de ramas (GitFlow).
* 🚀 Pipeline CI/CD inicial (GitHub Actions / Azure DevOps pipelines).
* 🌍 Configuración de entornos aislados (Dev / Staging / Prod).
* 🔐 Gestión de secretos y políticas de seguridad básicas.
* ☁️ Configuración de IAM Roles, Cognito (AWS) y App Services (Azure).

### Líder Ing. Nube
👤 **Líder:** Palomino Zarate Pedro
Responsable del aprovisionamiento, monitoreo y mantenimiento de la infraestructura en Azure y AWS.
**Entregables (Sprint 0):**
* ☁️ Creación de los recursos base en los portales cloud.
* 📊 Monitoreo de consumos y alertas de facturación.
* 🤝 Trabajo en conjunto con DevSecOps y Arquitectura para asegurar la viabilidad del despliegue.

---

## 🧪 Aseguramiento de Calidad

### Líder QA (Quality Assurance)
👤 **Líder:** Chuquicaja Palacios Verónica
Garantiza que el software cumpla con los estándares de calidad y los criterios de aceptación antes de llegar a producción.
**Entregables (Sprint 0):**
* 📋 Documento formal de Plan de Pruebas.
* 🎯 Definición de la Estrategia de Testing (Unitarias, Integración, E2E).
* 🧪 Creación de Casos de Prueba iniciales.
* ✅ Validación estricta de los Criterios de Aceptación definidos por el PO.
* 🛠️ Configuración de herramientas de testing automatizado y reporte de bugs.