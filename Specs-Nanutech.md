# Especificaciones Técnicas: NANU TECH

## 1. Resumen Ejecutivo
NANU TECH es un sistema de gestión de flota de camiones diseñado para optimizar la operación logística de una empresa transportista con 12 unidades. El sistema centraliza la gestión de contratos, seguimiento GPS, registro de jornadas laborales y análisis ejecutivo de productividad.

### Objetivos del Sistema
* Centralizar la gestión operativa de 12 camiones y sus conductores.
* Automatizar el registro de jornadas laborales desde aplicación móvil.
* Integrar datos GPS de múltiples proveedores en tiempo real.
* Proveer dashboard ejecutivo con métricas de productividad y rentabilidad.
* Gestionar contratos con cálculo automático de tarifas.

### Stack Tecnológico Principal
| Capa | Tecnología |
| :--- | :--- |
| **Frontend** | React (Dashboard Web) + React Native (App Móvil) |
| **Backend** | AWS Lambda (Node.js 18+) + API Gateway REST |
| **Base de Datos** | Amazon RDS PostgreSQL 15 (db.t3.micro) |
| **Almacenamiento** | Amazon S3 (archivos Excel, PDFs, evidencias) |
| **Autenticación** | Amazon Cognito (User Pools + JWT) |

## 2. Introducción

### 2.1 Contexto del Proyecto
La empresa transportista actualmente gestiona su operación mediante 3 archivos Excel independientes:
1. **Control de camiones:** Información de las 12 unidades.
2. **Contratos RRHH:** Gestión de conductores y términos laborales.
3. **Monitoreo de camiones:** Registro manual de ubicaciones y eventos.

Esta gestión fragmentada genera inconsistencias, dificulta el análisis de productividad y limita la capacidad de toma de decisiones basada en datos en tiempo real. NANU TECH surge como solución integral para centralizar, automatizar y optimizar estos procesos.

### 2.2 Propuesta de Valor
* **Reducción de tiempo operativo:** De 10+ minutos a menos de 10 segundos para registro de jornada.
* **Visibilidad en tiempo real:** Integración automática de datos GPS de múltiples proveedores.
* **Análisis ejecutivo:** Dashboard con KPIs de productividad, rentabilidad y eficiencia.
* **Escalabilidad:** Arquitectura serverless que crece automáticamente con la demanda.
* **Optimización de costos:** Pago por uso real sin infraestructura ociosa.

## 3. Alcance del Proyecto

### 3.1 Funcionalidades Incluidas en MVP

**Módulo 1: Registro de Jornada (App Chofer)**
* Selección de contrato activo.
* Botón INICIAR TURNO con timestamp automático.
* Botón FINALIZAR TURNO con cálculo de duración.
* Campo opcional para observaciones.
* *Tiempo de uso objetivo: menos de 10 segundos.*

**Módulo 2: Gestión de Contratos**
* CRUD completo de contratos comerciales.
* Tipos de servicio: por viaje / por hora / por tonelada.
* Configuración de tarifas por tipo de servicio.
* Asignación de camiones a contratos.
* Control de fechas de vigencia.
* Historial de modificaciones.

**Módulo 3: Integración GPS**
* Importación automática diaria (CSV o API).
* Campos mínimos: Fecha, Hora, Velocidad, Estado, Kilómetros.
* Soporte para proveedores: gpscontrol.pe y globalgpsperu.com.
* Normalización de datos de múltiples fuentes.
* Detección de eventos: movimiento, detenido, exceso velocidad.

**Módulo 4: Dashboard Ejecutivo**
* **Por Camión:** Horas totales trabajadas, Horas en movimiento vs detenido, Porcentaje de tiempo detenido, Kilómetros recorridos.
* **Por Conductor:** Horas trabajadas totales, Productividad (KM/hora, entregas/día), Cumplimiento de jornadas.
* **Por Contrato:** Horas invertidas, Ingreso estimado (según tarifa), Costo operativo estimado, Margen de rentabilidad.

### 3.2 Funcionalidades Excluidas del MVP
* Gestión de mantenimientos preventivos.
* Control de combustible y gastos.
* Planificación de rutas optimizadas.
* Notificaciones push en tiempo real.
* Integración con sistema de facturación.
* Reportes personalizados exportables.

## 4. Arquitectura del Sistema

### 4.1 Patrón Arquitectónico
NANU TECH implementa una **arquitectura serverless de tres capas** basada en servicios gestionados de AWS. Esta arquitectura proporciona escalabilidad automática, alta disponibilidad y optimización de costos.

| Capa | Descripción |
| :--- | :--- |
| **Capa de Presentación** | Interfaces de usuario: Dashboard Web (React) y App Móvil (React Native). Consumen APIs REST mediante tokens JWT. |
| **Capa de Lógica de Negocio** | Funciones Lambda (Node.js) que implementan la lógica de los 4 módulos. Expuestas mediante API Gateway con autenticación Cognito. |
| **Capa de Datos** | RDS PostgreSQL para datos estructurados y S3 para archivos. |

### 4.2 Flujo de Datos
1. **Usuario se autentica:** Cognito valida credenciales y emite JWT token.
2. **Cliente envía petición:** App/Web incluye JWT en header Authorization.
3. **API Gateway valida:** Verifica token JWT con Cognito.
4. **Lambda procesa:** Ejecuta lógica de negocio y consulta/modifica datos.
5. **Respuesta al cliente:** JSON con datos o mensaje de error.

### 4.3 Principios de Diseño
* **Serverless-First:** Minimizar gestión de infraestructura.
* **API-Driven:** Toda funcionalidad expuesta vía API REST.
* **Stateless:** Lambdas sin estado, escalamiento horizontal ilimitado.
* **Separation of Concerns:** Cada Lambda responsable de un dominio específico.
* **Security by Design:** Autenticación en todas las rutas, principio de menor privilegio.

## 5. Especificaciones Técnicas por Capa

### 5.1 Capa de Presentación
**Dashboard Web (React)**
* **Framework:** React 18+ con TypeScript
* **Estado Global:** Zustand o Context API
* **Visualización:** Recharts para gráficos, TanStack Table para tablas
* **UI Components:** Tailwind CSS + shadcn/ui
* **HTTP Client:** Axios con interceptors para JWT

**App Móvil (React Native)**
* **Framework:** React Native 0.72+ con Expo
* **Navegación:** React Navigation 6
* **Estado Local:** AsyncStorage para tokens JWT
* **Plataformas:** Android 10+ / iOS 13+

### 5.2 Capa de API y Lógica de Negocio
**Amazon API Gateway**
* **Tipo:** REST API
* **Autenticación:** Cognito User Pool Authorizer
* **CORS:** Habilitado para dominios de frontend
* **Throttling:** 1000 req/seg burst, 500 req/seg steady-state

**AWS Lambda Functions**
* **Runtime:** Node.js 18.x (LTS)
* **Memoria:** 512 MB (ajustable según carga)
* **Timeout:** 30 segundos (máximo para API Gateway)
* **Variables Entorno:** DB_HOST, DB_USER, DB_PASS, JWT_SECRET, S3_BUCKET

### 5.3 Capa de Datos
**Amazon RDS PostgreSQL**
* **Motor:** PostgreSQL 15.x
* **Instancia:** db.t3.micro (2 vCPU, 1 GB RAM) - Free Tier eligible
* **Backups:** Automatizados diarios, retención 7 días.
* **Seguridad:** VPC privada, Security Group restringido, SSL/TLS obligatorio.

**Amazon S3**
* **Bucket Name:** nanutech-files-{environment}
* **Estructura:** /uploads/{type}/{id}/{filename}
* **Lifecycle:** Archivo a Glacier después de 90 días.

## 6. Modelo de Datos
Las entidades principales están normalizadas hasta 3FN para garantizar integridad referencial y minimizar redundancia.

### Camión (trucks)
| Campo | Tipo | Requerido | Descripción |
| :--- | :--- | :--- | :--- |
| `id` | UUID | Sí | PK |
| `plate_number` | VARCHAR(10) | Sí | Placa única |
| `brand` | VARCHAR(50) | Sí | Marca |
| `model` | VARCHAR(50) | Sí | Modelo |
| `year` | INTEGER | Sí | Año fabricación |
| `status` | ENUM | Sí | active, maintenance, inactive |
| `gps_device_id` | VARCHAR(50) | No | ID dispositivo GPS |

*(Nota: Las entidades restantes como Conductor, Contrato, Jornada, Evento GPS siguen un esquema similar).*

## 7. Plan de Desarrollo

### 7.1 Cronograma de Sprints
| Sprint | Duración | Entregables |
| :--- | :--- | :--- |
| **Sprint 0** | 2 semanas | Setup AWS, Product Backlog, User Stories, Diseño UX/UI |
| **Sprint 1** | 2 semanas | Módulo 1 (App Chofer) + Autenticación Cognito + RDS Setup |
| **Sprint 2** | 2 semanas | Módulo 2 (Gestión Contratos) + Módulo 3 (Integración GPS) |
| **Sprint 3** | 2 semanas | Módulo 4 (Dashboard Ejecutivo) + Testing E2E |
| **Sprint 4** | 2 semanas | Refinamiento, Documentación, Deploy a Producción |

### 7.2 Equipo de Desarrollo
* **Líder Frontend:** Dashboard Web y App Móvil
* **Líder Backend:** Lambda Functions y API Gateway
* **Scrum Master:** Facilitación y seguimiento de sprints
* **Product Owner:** Stakeholder principal, priorización backlog
* **Tester:** Testing funcional y de integración
* **Diseñador UX:** Diseño de interfaces y flujos
* **2 Desarrolladores Fullstack:** Soporte en frontend y backend

### 7.3 Definición de Hecho (DoD)
Una Historia de Usuario se considera completada cuando cumple:
* Código completo y revisado (Code Review aprobado).
* Tests unitarios escritos y pasando (>80% coverage).
* Testing manual completado y documentado.
* Deployment en ambiente de staging.
* Documentación técnica actualizada.
* Aceptación del Product Owner.