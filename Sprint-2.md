# Sprint 2: Despliegue, Contratos y Gestión de Flota

**Periodo:** Semanas 9 y 10
> ⚠️ *La Semana 8 correspondió al período de exámenes parciales y no se realizaron actividades de desarrollo.*

---

## 🚀 Entregables Técnicos por Proyecto

### 🎓 Legado Fia (Azure)

El objetivo del Sprint 2 fue el despliegue completo del sistema Legado del ciclo anterior y la validación, reparación y mejora de los módulos académicos. El equipo full stack coordinó con DevSecOps, Backend, Frontend y UX para corregir inconsistencias y alinear las HUs a los criterios de aceptación reales.

**HUs trabajadas:**

* **HU2 - Gestionar Perfil de Usuario:** Visualización y edición de datos del docente con validación de campos obligatorios y mensajes de retroalimentación.
* **HU3 - Asignar Docente Responsable a Sílabo:** Formulario con selección de docente, sílabo y periodo. Control de duplicidad y restricciones por rol.
* **HU4 - Visualizar Mis Asignaciones:** Panel con filtros por estado (ASIGNADO, EN_REVISIÓN, DESAPROBADO, APROBADO) y restricciones de edición por rol.
* **HU5 - Configurar Alcance de Edición del Sílabo:** Criterios dado/cuando/entonces correctamente estructurados, dependiente de HU1, HU4 y HU5.
* **HU6 - Enviar Correo de Habilitación:** Notificación al docente asignado (complementario, no condiciona el registro).
* **HU18 - Bandeja de Revisión Académica:** Vista centralizada de revisiones pendientes.
* **HU24 - Generar PDF Oficial de Sílabo Aprobado:** Exportación del sílabo firmado digitalmente.
* **HU27 - Bandeja de Seguimiento de Sílabos:** Trazabilidad de estado por periodo académico.

**Asignaciones Full Stack:**

| Integrante | Rol | HUs |
|---|---|---|
| Giovany Ríos | Frontend | Despliegue del sistema legado + reparación HU2 y HU27 |
| Luis Suárez | Backend | HU6, HU18, HU24 |
| Cristhian Salazar | Backend | HU3, HU4, HU5 |
| Abel Salvatierra | Frontend | HU6, HU18, HU24 |
| Jorge Quispe | Frontend | HU3, HU4, HU5 |

**Status:** ✅ 100% — Todas las HUs aprobadas con pruebas unitarias y de integración.

---

### 🚛 NANUTECH (AWS)

El Sprint 2 se enfocó en construir los módulos de contratos comerciales, integración GPS, dashboards ejecutivos y el panel de monitoreo de camiones. El equipo full stack de 10 integrantes trabajó coordinado con el Product Owner y los líderes técnicos.

**HUs trabajadas:**

* **HU5 - Seguimiento de Jornadas:** Monitoreo en tiempo real del estado de turno del chofer.
* **HU6 - Panel de Gestión de Contratos Comerciales:** CRUD de contratos con reglas de tarifa y vigencia.
* **HU7 - Detalles y Configuración de Contrato:** Vista detallada con edición y configuración de condiciones.
* **HU8 - Integración GPS:** Conexión con proveedores externos. Entidades `gps_proveedor_formatos` y `gps_registros` validadas en base de datos.
* **HU11 - Panel de Monitoreo y Gestión de Camiones:** Seguimiento de flota en tiempo real.
* **HU12 - Dashboard Ejecutivo de Métricas y Estadísticas:** KPIs operativos para administración.
* **HU14 - Registro de Nuevo Contrato y Reglas de Tarifa:** Formulario completo con validación de reglas de negocio.
* **HU16 - Dashboard Gerencial:** Vista estratégica de alto nivel para gerencia.

**Asignaciones Full Stack:**

| Integrante | Rol | HUs |
|---|---|---|
| Irwin Vilca | Backend | HU11, HU8 + iniciativa app móvil Android (Sprint 3) |
| Josmer Jáuregui | Backend | HU5, HU6 |
| Bryan Valdivia | Backend | HU7 |
| Andrea Campos | Backend | HU12 |
| Aylin Santa Cruz | Backend | HU14 |
| Enrique Paco | Backend | HU16 |
| Junior Tovar | Frontend | HU5, HU8 |
| Jose Villegas | Frontend | HU6, HU7 |
| Renzo López | Frontend | HU11, HU14 |
| Ángel Palomino | Frontend | HU12, HU16 |

**Status:** ✅ 100% — Todas las HUs aprobadas con pruebas unitarias y de integración.

---

## 🌟 Iniciativa Destacada: App Móvil Android

Irwin Vilca desarrolló de forma adicional a sus responsabilidades formales del Sprint 2 (HU11 y HU8 — 7 puntos de estimación) una **aplicación móvil Android** integrada con la infraestructura AWS del proyecto. La app incluye:

* Estado de conexión y jornada asignada (datos del conductor, placa, contrato, ruta).
* Cronómetro de tiempo transcurrido y reglas generales de Nanutech.
* Opciones de inicio de turno, sincronización de pendientes y limpieza de datos locales.
* Integración directa con los servicios en nube coordinada con Pedro Palomino (Nube).

La reunión de líderes del **3 de mayo de 2026** aprobó formalmente esta iniciativa como propuesta para el **Sprint 3**.

---

## 🧪 Reporte de QA

### Herramientas utilizadas

| Herramienta | Propósito |
|---|---|
| Jest / Vitest | Pruebas unitarias |
| Selenium | Pruebas E2E automatizadas de interfaz |
| Postman | Validación de APIs y endpoints |
| pgAdmin | Verificación de integridad de base de datos |
| k6 | Pruebas de carga y rendimiento |
| Klaros-Testmanagement | Gestión centralizada de casos y suites de prueba |

### Asignaciones QA

**Legado Fia:**
* **Sam Espinoza:** HU2, HU3, HU4 y HU5.
* **Rodrigo Barrios:** HU6, HU18, HU24 y HU27. Revisión de HUs con el Product Owner.

**NANUTECH:**
* **Luis Hernández:** HU5, HU6, HU7 y HU8.
* **Oskar Morales:** HU11, HU12, HU14 y HU16.

### Klaros-Testmanagement en Azure

Se desplegó Klaros-Testmanagement (Community Edition) en una VM Azure Standard B2s (IP: `20.75.93.99:18080`, región East US 2). Configuración realizada:

* Conexión RDP para administración remota.
* Regla NSG habilitando el puerto 18080 (TCP).
* Tarea programada en Windows Task Scheduler para inicio automático del servicio.
* Cuentas personalizadas creadas para los **36 integrantes** del equipo Scrum.

---

## ⚠️ Blockers e Impedimentos

* **Gestión de secrets:** La configuración de secrets en el despliegue de Legado generó retrasos iniciales. Resuelto en reunión con el equipo DevSecOps.
* **Herencia del ciclo anterior:** El proyecto Legado fue entregado incompleto en el ciclo pasado, requiriendo revisión exhaustiva antes de continuar.
* **Ventana QA reducida:** Las extensiones de horario al equipo Full Stack hasta las 10:30 pm limitaron el tiempo disponible para la ejecución completa de pruebas de integración.
* **Cambios de última hora:** Renombrado de carpetas y variables comunicados a destiempo generaron riesgos en el proceso de `git pull`.

---

## 📅 Ceremonias Scrum realizadas

| Fecha | Ceremonia | Participantes |
|---|---|---|
| Lun 27 Abr | Daily Scrum 01 (Sprint Planning) | 18 integrantes |
| Mié 29 Abr | Daily Scrum 02 | Equipo completo |
| Vie 1 May | Daily Scrum 03 | 20 integrantes |
| Lun 4 May | Daily Scrum 04 | 16 integrantes |
| Mié 6 May | Daily Scrum 05 | Equipo completo |

---

## 🔜 Próximos Pasos (Sprint 3)

* Incorporar oficialmente la app móvil Android de Irwin Vilca como HU del Sprint 3.
* Investigar herramientas de prueba para Android (Espresso, Appium) desde el área QA.
* Reforzar la gestión de tiempos de entrega Full Stack para garantizar ventana de QA suficiente.
* Continuar con HUs del backlog validadas por el Product Owner.