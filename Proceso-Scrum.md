# Proceso Scrum — Flujo de Trabajo HUB

Este documento describe el flujo de trabajo completo adoptado por el HUB Taller de Proyectos, basado en el marco **Scrum** y adaptado a las necesidades de los proyectos **Legado Fia** y **NANUTECH**.

El proceso está dividido en dos grandes fases: la **construcción del Product Backlog** y los **ciclos iterativos de Sprint**.

---

## 📦 Fase 1: Construcción del Product Backlog

Esta fase ocurre principalmente durante el **Sprint 0** y define la base de trabajo del proyecto.

### 1. Historias de Usuario

El equipo (Product Owner, UX y líderes técnicos) redacta las historias de usuario que describen las necesidades del sistema desde la perspectiva del usuario final. Cada historia sigue el formato INVEST y debe incluir criterios de aceptación en formato **Dado / Cuando / Entonces**.

### 2. Priorización de Historias

Las historias de usuario son priorizadas en conjunto con el Product Owner utilizando técnicas como **MoSCoW** o **WSJF** (Weighted Shortest Job First), asegurando que las funcionalidades de mayor valor lleguen primero al equipo de desarrollo.

### 3. Especificación de Tareas

Cada historia de usuario es desglosada en tareas técnicas concretas por los líderes de Backend, Frontend, QA, Arquitectura y DevSecOps, permitiendo estimar el esfuerzo real de implementación.

### 📄 Artefacto: Backlog del Proyecto

Con las historias priorizadas y las tareas especificadas, se construye el **Product Backlog**: el listado ordenado y vivo de todo el trabajo que debe realizarse en el proyecto. Es administrado por el Product Owner y revisado en cada sprint.

### Refinamiento del Backlog

El Scrum Master convoca sesiones de refinamiento donde el equipo revisa, aclara y actualiza las historias de usuario del Product Backlog. Se eliminan ambigüedades, se ajustan estimaciones y se asegura que las historias cumplan el *Definition of Ready (DoR)*.

---

## 🔄 Fase 2: Ciclos Iterativos de Sprint

A partir del Sprint 1 (y repitiéndose en cada sprint siguiente), el equipo sigue el flujo completo de planificación, ejecución y revisión.

### 4. Arquitectura Base *(Primer Sprint)*

En el primer sprint, el equipo de Arquitectura y Nube establece los fundamentos técnicos del sistema: diagramas C4, ADRs, stack tecnológico, infraestructura cloud y configuración de ambientes (Dev / Staging / Prod).

### 5. Estimación de Esfuerzo

El equipo estima el esfuerzo de cada historia de usuario utilizando técnicas como **Planning Poker** o Story Points. Esta actividad involucra a todos los roles para obtener una estimación consensuada.

### 6. Planeación de Historias

Se seleccionan del Product Backlog las historias que el equipo se compromete a completar durante el sprint, considerando la velocidad del equipo y las prioridades del Product Owner.

### 7. Planeación del Sprint *(Sprint Planning)*

Ceremonia formal donde se define el **Objetivo del Sprint**, se construye el **Sprint Backlog** y se distribuyen las tareas entre los integrantes. Se establece el *Definition of Done (DoD)* para el ciclo.

### 📄 Artefacto: Backlog del Sprint

El **Sprint Backlog** contiene las historias de usuario y tareas seleccionadas para el sprint en curso. Es propiedad del equipo de desarrollo y se actualiza diariamente.

### 8. Refinamiento de Historias *(Sprint 1 al N)*

Durante el sprint, el equipo continúa refinando las historias futuras del Product Backlog de forma continua, preparando el trabajo del siguiente ciclo sin interrumpir el sprint actual.

### 9. Refinamiento de la Arquitectura *(Sprint 1 al N)*

La arquitectura evoluciona con cada sprint. El Arquitecto y el equipo de Nube revisan y ajustan los diagramas, ADRs y decisiones técnicas según los nuevos requerimientos o hallazgos del sprint en curso.

---

## ⚙️ Ejecución del Sprint

### 10. Desarrollo del Producto

El equipo de desarrollo (Frontend, Backend, DevSecOps, Nube) trabaja en las tareas del Sprint Backlog. QA participa activamente validando funcionalidades conforme se van completando, usando herramientas como Jest, Vitest, Selenium, Postman, pgAdmin, k6 y Klaros-Testmanagement.

### 📦 Artefacto: Incremento Producto Ejecutable

Al finalizar el sprint, el equipo entrega un **Incremento Potencialmente Entregable**: software funcional, probado y que cumple el DoD, listo para ser revisado con los stakeholders.

---

## 🏁 Cierre del Sprint

### 11. Junta Diaria del Sprint *(Daily Scrum)*

Reunión breve diaria (máximo 15 minutos) donde cada integrante responde:
- ¿Qué hice ayer?
- ¿Qué haré hoy?
- ¿Tengo algún impedimento?

El Scrum Master facilita la sesión y gestiona los bloqueadores identificados.

### 12. Revisión del Sprint *(Sprint Review)*

Al finalizar el sprint, el equipo presenta el Incremento al Product Owner y stakeholders. Se evalúa qué se completó, se recibe retroalimentación y se actualiza el Product Backlog según los nuevos aprendizajes.

### 13. Retrospectiva del Sprint *(Sprint Retrospective)*

El Scrum Master facilita una reflexión del equipo sobre el proceso de trabajo:
- ¿Qué funcionó bien?
- ¿Qué debemos mejorar?
- ¿Qué acciones concretas tomamos?

Los acuerdos de mejora se implementan en el siguiente sprint.

---

## 🗺️ Diagrama del Flujo Completo

```
[1. Historias de Usuario]
        ↓
[2. Priorización de Historias]
        ↓
[3. Especificación de Tareas]
        ↓
  📄 [Backlog del Proyecto] ←── [Refinamiento del Backlog]
        ↓
[4. Arquitectura Base] ← (solo Sprint 1)
[5. Estimación de Esfuerzo]
[6. Planeación de Historias]
[7. Planeación del Sprint]
        ↓
  📄 [Backlog del Sprint] ←── [8. Refinamiento de Historias]
                         ←── [9. Refinamiento de Arquitectura]
        ↓
[10. Desarrollo del Producto]
        ↓
  📦 [Incremento Producto Ejecutable]
        ↓
[11. Junta Diaria del Sprint] ← (durante todo el sprint)
        ↓
[12. Revisión del Sprint]
        ↓
[13. Retrospectiva del Sprint]
        ↓
  🔄 Nuevo Sprint → vuelve al paso 5
```

---

## 📌 Artefactos Clave

| Artefacto | Responsable | Descripción |
|---|---|---|
| Product Backlog | Product Owner | Lista priorizada de todo el trabajo del proyecto |
| Sprint Backlog | Equipo de Desarrollo | Trabajo seleccionado para el sprint en curso |
| Incremento | Equipo Completo | Producto funcional y aprobado por QA al cierre del sprint |

## 📅 Ceremonias Clave

| Ceremonia | Frecuencia | Responsable |
|---|---|---|
| Sprint Planning | Inicio de cada sprint | Scrum Master + Equipo |
| Daily Scrum | Diaria | Scrum Master |
| Sprint Review | Fin de cada sprint | Scrum Master + PO |
| Sprint Retrospective | Fin de cada sprint | Scrum Master |
| Refinamiento del Backlog | Continuo (mid-sprint) | Scrum Master + PO |