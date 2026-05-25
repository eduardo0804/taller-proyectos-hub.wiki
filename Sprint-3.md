# Sprint 3: Gestión Integral del Sílabo y Acceso Móvil Operativo

**Periodo:** Semanas 11 y 12

---

## 🚀 Entregables Técnicos por Proyecto

### 🎓 Legado Fia (Azure)

El objetivo central del Sprint 3 fue el desarrollo, optimización y validación de las funcionalidades clave para la gestión integral del sílabo, enfocándose fuertemente en las vistas e interacciones del Docente y del Director Académico.

**Metodología y Validación:**
El equipo UX aplicó metodologías de **Design Thinking** para iterar sobre los prototipos de alta fidelidad en Figma. Estos rediseños fueron validados colaborativamente y en directo con las autoridades académicas y stakeholders (Waldy Granda y Jannet Bélgica de la Torre), asegurando que el producto final reflejara exactamente las necesidades de la escuela.

**HUs trabajadas y completadas (13 en total):**

* **HU09:** Gestionar datos generales del sílabo.
* **HU10:** Gestionar sumilla del sílabo.
* **HU11:** Gestionar competencias y componentes del sílabo.
* **HU12:** Gestionar programación de contenidos por unidades y semanas.
* **HU13:** Gestionar estrategias metodológicas y recursos didácticos.
* **HU14:** Seleccionar esquema de evaluación de aprendizaje.
* **HU15:** Gestionar fuentes de consulta (bibliográficas y electrónicas).
* **HU16:** Registrar aportes de la asignatura a resultados del estudiante.
* **HU17:** Gestionar cronograma de actividades.
* **HU19:** Visualizar historial de versiones del sílabo.
* **HU20:** Registrar observaciones en la revisión académica (flujo Director).
* **HU21:** Generar reportes consolidados del estado de los sílabos.
* **HU22:** Aprobar o rechazar sílabo (flujo Director).

**Status:** ✅ 100% — Las 13 Historias de Usuario fueron entregadas dentro del plazo establecido, con trazabilidad consolidada entre los requerimientos (QA), el diseño (UX) y el código (Frontend).

---

### 🚛 NANUTECH (AWS)

El Sprint 3 se dedicó a la construcción y validación de las interfaces móviles operativas de la tripulación en terreno (App Android/Chofer). El enfoque principal estuvo en garantizar la seguridad perimetral de la aplicación, la exactitud temporal y la gestión preventiva de emergencias en carretera.

**HUs trabajadas y completadas:**

* **HU01 - Acceso al Sistema y Recuperación de Cuenta de la App Móvil:** Autenticación segura implementada visualmente, con bloqueos automáticos paramétricos tras 5 intentos fallidos.
* **HU03 - Marcado de Inicio y Fin de Turno con sincronización temporal:** Registro de jornadas laborales integrado con cronómetros digitales de alta visibilidad en tiempo real para el chofer.
* **HU21 - Gestión de Alertas y Auxilio Mecánico:** Mecanismo de Alerta SOS diseñado y validado con temporizador de presión prolongada (3 segundos) para mitigar pulsaciones accidentales y falsos positivos en ruta.

**Status:** ✅ 100% — Módulos móviles operativos y listos para pruebas en terreno. Formularios optimizados para minimizar la carga cognitiva del conductor.

---

## 🧪 Trazabilidad y Calidad (QA)

El equipo de Quality Assurance mantuvo el uso de **Klaros-Testmanagement** (desplegado en Azure) para la gestión centralizada de las pruebas.

* Se realizaron reuniones conjuntas con el equipo UX para revisar los rediseños en Figma del Sistema FIA Legado.
* Se elaboraron tablas de requerimientos estrictas para validar los Criterios de Aceptación (Given-When-Then) de las 16 HUs desarrolladas en el Sprint.
* Se aseguró la coordinación con los equipos Frontend para garantizar que la integración de componentes respetara la lógica validada en el prototipado.

---

## ⚠️ Blockers e Impedimentos Reportados

* **Ceremonias Scrum Incompletas:** Se detectó una falta de comunicación constante y ausencia de participación activa de roles de liderazgo (Scrum Master y Arquitecto) en ceremonias clave como las Dailys y el Sprint Planning, lo que generó algunos vacíos en la coordinación de tareas.
* **Validación con Stakeholders (Nanutech):** La trazabilidad técnica final y la confirmación definitiva de requerimientos operativos móviles se vio temporalmente limitada por la necesidad de ejecutar más reuniones y sesiones de alineación con el stakeholder principal (Ing. Linossi).
* **Validación con Stakeholders (Legado):** Se reportó la ausencia de uno de los stakeholders clave (Rubén Farje) en algunas reuniones de validación y definición.

---

## 🔜 Próximos Pasos

* **Para el Equipo de Liderazgo:** Reforzar y exigir la participación obligatoria y activa de todos los líderes globales (especialmente Scrum Master y Arquitecto) en las ceremonias del marco ágil (Daily, Planning, Review, Retrospective) para garantizar el éxito del cierre de proyecto.
* **Para Legado Fia:** Confirmar la validación final de la plataforma con la totalidad de los stakeholders directivos.
* **Para Nanutech:** Agendar sesiones exclusivas de retroalimentación con el Ing. Linossi para consolidar la trazabilidad, y realizar pruebas de integración de los componentes móviles (offline) en campo real con dispositivos físicos.