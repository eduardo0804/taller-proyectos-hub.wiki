# Procesos de Gestión Logística (NANUTECH)

## Análisis AS IS vs TO BE

El equipo identificó que la fragmentación de datos en hojas de cálculo es el principal cuello de botella para la rentabilidad de la empresa transportista.

## 📉 Procesos AS IS (Estado Actual)
**Gestión fragmentada mediante 3 archivos Excel independientes.**

### Problemas Críticos:
* **Registro de Jornada:** Los choferes reportan por WhatsApp/Llamada; el administrativo tarda más de 10 minutos por registro.
* **GPS Aislado:** El monitoreo se hace entrando manualmente a dos plataformas distintas (gpscontrol y globalgps).
* **Cálculo de Tarifas:** Se realiza manualmente cruzando datos de viajes vs contratos, con alto riesgo de error en la facturación.
* **Visibilidad Cero:** No existe un reporte consolidado de rentabilidad por camión en tiempo real.

## 🚀 Procesos TO BE (Estado Objetivo)
**Centralización en arquitectura Serverless AWS para automatización total.**

### Mejoras Implementadas:
* **App Chofer:** Registro de inicio/fin de turno en **menos de 10 segundos** con geolocalización.
* **Normalización GPS:** Un solo flujo de datos que integra múltiples proveedores automáticamente en RDS.
* **Cálculo Automatizado:** El sistema calcula ingresos por viaje, hora o tonelada basado en los contratos digitales.
* **Dashboard Ejecutivo:** Visualización inmediata de la rentabilidad neta y productividad del conductor.

---
[← Volver al Home](Home)