# Persistencia e integridad de datos

**Versión:** 0.1 · **Fecha:** 30/11/2026 · **Autor:** LD-ARQ · **Estado:** Propuesta

## Propósito
Elegir mecanismos de persistencia proporcionales al volumen, sensibilidad, concurrencia y necesidades de recuperación del proyecto.

## Criterios
- Identificar la fuente de verdad de cada conjunto de datos y sus responsables.
- Definir esquema, restricciones, relaciones y reglas de validación antes de implementar persistencia.
- Aplicar transacciones cuando una operación requiera cambios indivisibles. Evitar escrituras silenciosas sobre versiones desactualizadas.
- Versionar migraciones y probarlas con datos representativos no sensibles. Prever recuperación ante fallos.
- Definir retención, eliminación, exportación y copias de seguridad según criticidad y obligaciones aplicables.
- Comprobar restauraciones; una copia no verificada no garantiza recuperación.

## Evidencia esperada
Modelo de datos, pruebas de integridad, procedimiento de migración y recuperación proporcional al riesgo. No se prescribe un motor de base de datos ni se exige uno cuando los archivos sean suficientes.
