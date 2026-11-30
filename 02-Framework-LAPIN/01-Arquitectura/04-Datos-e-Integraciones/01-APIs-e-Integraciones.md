# APIs e integraciones

**Versión:** 0.1 · **Fecha:** 30/11/2026 · **Autor:** LD-ARQ · **Estado:** Propuesta

## Propósito
Conectar componentes y servicios mediante contratos explícitos y dependencias controladas.

## Criterios
- Documentar entradas, salidas, errores, autenticación, permisos y compatibilidad del contrato.
- Validar entradas en los límites del sistema y no confiar en respuestas externas sin comprobación.
- Aplicar tiempos de espera, límites de reintentos y tratamiento de fallos. Reintentar escrituras únicamente cuando sean idempotentes o exista deduplicación segura.
- Aislar detalles de proveedores cuando el costo de sustitución lo justifique; evitar abstracciones sin necesidad demostrada.
- Verificar capacidades, cuotas, licencias y costos reales antes de comprometer una integración.
- No registrar credenciales ni información sensible en logs. Utilizar permisos mínimos.

## Validación
Probar contrato, errores, indisponibilidad, permisos insuficientes y operaciones repetidas. Registrar limitaciones y estrategia de sustitución cuando la dependencia sea crítica.
