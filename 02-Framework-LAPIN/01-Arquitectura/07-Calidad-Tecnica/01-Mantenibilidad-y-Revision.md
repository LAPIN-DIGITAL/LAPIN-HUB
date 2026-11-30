# Mantenibilidad y revisión técnica

**Versión:** 0.1 · **Fecha:** 30/11/2026 · **Autor:** LD-ARQ · **Estado:** Propuesta

## Criterios
- Responsabilidades claras, interfaces explícitas y dependencias justificadas.
- Nombres descriptivos, convenciones coherentes y código comprensible sin comentarios redundantes.
- Evitar duplicación perjudicial y abstracciones prematuras.
- Documentar configuración, ejecución, pruebas y restricciones necesarias para reproducir el trabajo.
- Registrar deuda técnica con impacto y propuesta de tratamiento; no convertir toda mejora en bloqueo.

## Revisión independiente
Calidad y Seguridad revisan según sus competencias y transfieren hallazgos al responsable de ejecución. La revisión debe identificar versión, ubicación, evidencia, impacto y resultado esperado. El responsable corrige y aporta pruebas; el revisor verifica la corrección.

```mermaid
flowchart TD
 A[Revision independiente] --> B[Handoff con evidencia]
 B --> C[Direccion autoriza y prioriza]
 C --> D[Responsable tecnico corrige y prueba]
 D --> E[Publicacion autorizada]
 E --> F[Verificacion independiente]
 F --> G{Hallazgo resuelto?}
 G -->|No| B
 G -->|Si| H[Registrar resultado]
```

La composición de perfiles por proyecto requiere evaluación del PO; la independencia de las validaciones no debe perderse al combinar competencias.
