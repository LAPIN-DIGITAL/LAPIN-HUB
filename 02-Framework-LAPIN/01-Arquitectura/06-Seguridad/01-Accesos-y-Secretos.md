# Accesos y secretos

**Versión:** 0.1 · **Fecha:** 30/11/2026 · **Autor:** LD-ARQ · **Estado:** Propuesta

## Modelo de acceso
La lectura se comparte entre integrantes autorizados del proyecto. La escritura del repositorio se centraliza en un responsable operativo; Dirección conserva el control. Los demás integrantes transfieren propuestas y hallazgos mediante handoff.

## Criterios técnicos
- Separar identidades humanas, agentes y servicios cuando la plataforma lo permita.
- Limitar permisos por repositorio, entorno y operación. Comprobar permisos efectivos, no solo instrucciones de comportamiento.
- Usar credenciales de alcance mínimo y duración limitada cuando sea viable. Revocar accesos que ya no sean necesarios.
- Mantener secretos fuera del código, documentación, commits, handoffs y logs; usar mecanismos de configuración segura del entorno.
- Ante exposición, revocar o rotar el secreto, investigar alcance y documentar la respuesta. Borrar un archivo no elimina su historial.
- Antes de escribir, verificar la versión vigente y detenerse ante conflictos; no sobrescribir cambios ajenos.

## Evidencia esperada
Matriz de accesos y pruebas de lectura, escritura autorizada y denegación. Las capacidades concretas de las integraciones IA/GitHub requieren validación experimental; no se presuponen.
