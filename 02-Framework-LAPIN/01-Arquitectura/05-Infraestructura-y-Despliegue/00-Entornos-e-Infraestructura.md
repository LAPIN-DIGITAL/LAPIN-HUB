# Entornos e infraestructura

**Versión:** 0.1 · **Fecha:** 30/11/2026 · **Autor:** LD-ARQ · **Estado:** Propuesta

## Propósito
Seleccionar infraestructura suficiente para operar el producto con seguridad, previsibilidad y costos sostenibles.

## Criterios
- Definir necesidades de cómputo, almacenamiento, disponibilidad y conectividad antes de seleccionar proveedor.
- Separar desarrollo, pruebas y producción según el riesgo; no se exige infraestructura dedicada para cada entorno si existe aislamiento suficiente.
- Mantener configuración reproducible y versionada, sin secretos. Separar credenciales y datos de producción.
- Evaluar límites gratuitos, costos al crecer, ubicación de datos y posibilidades de migración.
- Definir observabilidad mínima: errores, disponibilidad y consumo de recursos según criticidad.
- Establecer objetivos de recuperación y pérdida tolerable de datos cuando corresponda.

## Evidencia esperada
Diagrama de componentes y dependencias, configuración reproducible, estimación de costos y procedimiento de recuperación. La infraestructura debe evolucionar con la demanda comprobada.
