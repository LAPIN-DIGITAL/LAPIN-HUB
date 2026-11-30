# Seguridad desde el diseño

**Versión:** 0.1 · **Fecha:** 30/11/2026 · **Autor:** LD-ARQ · **Estado:** Propuesta

## Propósito
Integrar la protección de activos, datos y operaciones desde el análisis hasta la retirada del producto.

## Criterios técnicos
- Identificar activos, datos sensibles, actores, límites de confianza y amenazas relevantes antes de implementar.
- Aplicar mínimo privilegio, denegación por defecto y autorización del lado servidor para cada operación protegida.
- Validar entradas, parametrizar consultas y codificar salidas según su contexto. No confiar en controles exclusivamente visuales.
- Proteger comunicaciones y almacenamiento según sensibilidad; evitar datos sensibles en logs y mensajes de error.
- Mantener inventario de dependencias, revisar vulnerabilidades y licencias, y actualizar según riesgo.
- Definir conservación, eliminación y recuperación de datos según necesidades y obligaciones aplicables.

## Validación
Comprobar accesos permitidos y denegados, manipulación de entradas, exposición de datos y dependencias. Registrar evidencia, limitaciones y riesgos residuales; escalar hallazgos críticos antes de publicar.

Los controles concretos se ajustan al riesgo del proyecto. Este documento no sustituye la revisión independiente de Seguridad.
