# Procesos de Gestión Académica (Legado Fia)

## Análisis AS IS vs TO BE (Línea Base Aprobada)

El análisis de procesos fue heredado y validado mediante la división del equipo en grupos especializados AS IS y TO BE, permitiendo identificar la problemática exacta que el sistema **Legado Fia** va a resolver.

## 📉 Procesos AS IS (Estado Actual)

**Identificación completa de procesos actuales** de la gestión de sílabos e información universitaria, documentando redundancias, trabajo manual y múltiples versiones desactualizadas.

### Problemas Identificados:
* Gestión manual de sílabos en Word/Excel/PDF.
* Múltiples versiones desactualizadas de documentos.
* Redundancia en la entrada de datos.
* Falta de sincronización entre documentos académicos.
* Riesgo alto de errores humanos.
* Trabajo duplicado entre departamentos y coordinaciones.

## 🚀 Procesos TO BE (Estado Objetivo)

**Procesos automatizados diseñados** para eliminar redundancia mediante la implementación de un modelo *Single Source of Truth* (Única Fuente de Verdad) en una base de datos centralizada.

### Automatizaciones Planificadas:
* Base de datos única como fuente de verdad.
* Generación automática de sílabos en PDF.
* Sincronización automática de sumillas en el catálogo.
* Actualización automática de docentes por semestre.
* Exportación multi-formato (para SUNEDU, Calidad, Acreditación).
* Herencia automática de sílabos entre semestres.

## 🔍 Brechas Identificadas

**Análisis detallado** de las diferencias entre el estado actual y el objetivo, identificando las automatizaciones clave para la implementación en nuestros Sprints:

* Necesidad de un CRUD automatizado para sílabos.
* Integración requerida entre los distintos módulos del sistema.
* Herencia automática de la información académica entre semestres.
* Generación de reportes y exportaciones automáticas.
* Control de versiones estricto para los planes de estudio.
* Sincronización automática entre todos los documentos generados.

## ✅ Estado de Validación

El proceso de validación (realizado en el análisis previo al desarrollo actual) incluyó:
* **División y Análisis:** Separación del equipo en grupos AS IS y TO BE para análisis paralelo.
* **Refinamiento:** Múltiples iteraciones y consolidación de hallazgos.
* **Aprobación:** Aprobación formal de procesos por todo el equipo y definición de criterios de aceptación.

## 🎯 Impacto Esperado

La implementación de los procesos TO BE a través de **Legado Fia** eliminará:
* **80%** del trabajo manual repetitivo.
* El riesgo de inconsistencias entre documentos formales.
* El tiempo de generación de documentos (pasando de horas a minutos).
* Los errores humanos en la transcripción de datos.

---
**Estado Actual:** Los procesos están completamente validados y sirven como los requerimientos core para la fase de desarrollo del Ciclo 2026-I.

[← Volver al Home](Home)