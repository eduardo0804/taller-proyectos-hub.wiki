# Especificaciones Técnicas: Legado Fia

## 1. Resumen del Problema
Actualmente, la gestión académica (sílabos, esquemas de evaluación, planes de estudio) se realiza manual o semiautomáticamente, con mucha redundancia, riesgo de errores y múltiples versiones desactualizadas entre Word, Excel y PDFs. El objetivo es construir un sistema automatizado que gestione estos elementos desde una única fuente de verdad (base de datos), y que todos los documentos se generen automáticamente desde ahí.

## 2. Objetivos del Sistema
* Automatizar la generación y actualización de sílabos.
* Sincronizar docentes por curso según semestre.
* Vincular automáticamente sumillas al catálogo de sílabos.
* Automatizar el uso de esquemas de evaluación por curso con el SAP.
* Centralizar y exportar el plan de estudios en múltiples formatos (Word, Excel, PDF) según destinatario (SUNEDU, Calidad, Acreditación).
* Evitar trabajo duplicado y múltiples versiones desactualizadas de documentos.

## 3. Módulos del Sistema

### 3.1. Módulo de Cursos y Docentes
* Gestión de cursos por semestre.
* Gestión de docentes asignados.
* Actualización automática del docente en el sílabo.

### 3.2. Módulo de Sílabos
* CRUD de sílabos.
* Generación automática de sílabos PDF.
* Asociación de docentes, sumillas, esquema de evaluación.
* Herencia del sílabo de un semestre a otro.
* Actualización en lote por cambios de semestre.

### 3.3. Módulo de Catálogo de Sílabos
* Documento PDF auto-generado con la sumilla de cada sílabo.
* Refresca automáticamente si la sumilla de un curso cambia.

### 3.4. Módulo de Esquemas de Evaluación
* Base de esquemas (45, 46, etc).
* Asociación de curso ↔ esquema.
* Generación automática de documento resumen.
* CRUD de fórmulas y ponderaciones.

### 3.5. Módulo de Plan de Estudios
* Base de datos única de plan de estudios.
* Exportación en múltiples formatos (según formato SUNEDU, Calidad, Acreditación).
* Control de versiones.
* Auto-sincronización con malla curricular.

### 3.6. Módulo de Malla Curricular
* Visualización de cursos, requisitos, créditos, semestres.
* Cambios automáticos al cambiar código/plan.
* Interfaz visual (drag & drop, líneas de prerrequisitos, etc).

### 3.7. Reportes
* Curso con esquema asociado.
* Curso con docente asignado por semestre.
* Historial de cambios.
* Exportación a Excel, Word, PDF.

## 4. Vistas Frontend (Pantallas del Sistema)

| Vista | Funcionalidad Principal |
| :--- | :--- |
| **Login/Panel Admin** | Control de usuarios y roles. |
| **Gestión de Cursos** | Ver, editar, importar cursos por semestre. |
| **Gestión de Docentes** | Vincular docentes a cursos por semestre. |
| **Sílabos** | Crear sílabos, asignar sumillas, generar PDFs. |
| **Catálogo de Sílabos** | Vista general de sumillas por curso. |
| **Esquemas de Evaluación** | Crear, editar esquemas. Asociarlos a cursos. |
| **Plan de Estudios** | Crear plan, definir códigos, exportar. |
| **Malla Curricular** | Vista visual de malla por plan. |
| **Reportes** | Panel para exportación de reportes por filtros. |
| **Configuración de Semestres** | Actualización masiva por inicio de semestre. |

## 5. Detalles Arquitectónicos

### Relaciones clave para el Backend:
* Un curso tiene muchos sílabos (uno por semestre).
* Un sílabo tiene una sumilla, un esquema de evaluación, y un docente asignado.
* Un plan de estudios tiene muchos cursos.
* Una malla curricular representa la relación visual de cursos por semestre y prerrequisitos.

### Generar Documentos automáticos:
* **PDF Generation:** `puppeteer` o `react-pdf` para sílabos y catálogos.
* **DOCX/Excel:** `docx`, `exceljs` o integración con Google Docs/Sheets API.

## 6. Funcionalidades Clave Automáticas
* ✅ Clonar sílabos por semestre.
* ✅ Cambio de docente reflejado automáticamente en los documentos.
* ✅ Actualización de sumillas sincronizada en el catálogo.
* ✅ Actualización de esquemas reflejada en el sílabo.
* ✅ Cambio en código o plan reflejado en malla, plan y sílabos.
* ✅ Generación automática de todos los documentos requeridos.

---

## 7. Alineación de Requerimientos con el Sistema Q10
Análisis sobre cómo el desarrollo cubre los requerimientos frente a las funcionalidades nativas de Q10 Academic Manager.

1. **Actualización automática de sílabos por semestre:** Q10 utiliza "Diseño Curricular" y "Listado de Cursos" para gestionar la oferta, lo que facilita el control automatizado.
2. **Actualización automática del docente en los sílabos:** Q10 centraliza la "Asignación académica docentes", permitiendo reflejar cambios de forma automática.
3. **Catálogo de sílabos sincronizado con sumillas:** El "Diseño Curricular" de Q10 vincula contenidos, evitando duplicidades.
4. **Automatización de esquemas de evaluación:** Q10 maneja esto mediante informes o configuraciones avanzadas personalizadas.
5. **Reporte curso con esquema asociado:** Los informes de "preguntas personalizadas" e "histórico de notas cuantitativo" cubren este requerimiento.
6. **Planes de estudio exportables en distintos formatos:** Centralizados desde "Diseño Curricular" para exportación.
7. **Sincronización de códigos de cursos:** Manteniendo una sola fuente oficial ("Listado de cursos"), se evitan inconsistencias.
8. **Automatización de la malla curricular:** Integración de la estructura curricular de Q10 para representación visual.
9. **Evitar duplicidad de versiones:** Centralización de la gestión académica bajo un modelo de control de acceso único.