# Despliegue y recuperación

**Versión:** 0.1 · **Fecha:** 30/11/2026 · **Autor:** LD-ARQ · **Estado:** Propuesta

## Propósito
Publicar cambios autorizados, verificables y recuperables.

## Flujo recomendado
```mermaid
flowchart TD
    A[Version aprobada] --> B[Pruebas y controles]
    B --> C{Controles superados?}
    C -->|No| D[Corregir y volver a probar]
    D --> B
    C -->|Si| E[Desplegar]
    E --> F[Verificar funcionamiento]
    F --> G{Resultado aceptable?}
    G -->|Si| H[Registrar version]
    G -->|No| I[Ejecutar recuperacion]
```

## Criterios
- Identificar versión, responsable autorizado, entorno y cambios incluidos.
- Ejecutar pruebas y controles de seguridad proporcionales al riesgo antes de publicar.
- Preparar recuperación antes del despliegue, incluyendo migraciones de datos. Revertir código no garantiza revertir datos.
- Verificar funcionamiento posterior y registrar resultado, incidencias y acciones tomadas.
- Automatizar pasos repetibles cuando sea viable; permitir procedimientos manuales documentados mientras se valida la automatización.

## Evidencia esperada
Registro de versión, resultado de pruebas y verificación posterior, y procedimiento de recuperación comprobado según criticidad.
