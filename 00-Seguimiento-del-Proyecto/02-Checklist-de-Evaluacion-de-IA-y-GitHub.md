> **Versión:** 2.1  
> **Fecha:** 01/12/2026  
> **Autor:** Jessica + LAPIN-DP  
> **Prioridad:** ALTA  
> **Estado:** PENDIENTE

---

# Checklist de evaluación de IA, GitHub e integraciones

## 1. Contexto

LAPIN DIGITAL necesita proteger su propiedad intelectual sin comprometer la capacidad operativa de sus integrantes IA y agentes.

Actualmente, la visibilidad pública de LAPIN HUB facilita el acceso a la documentación, pero también expone el conocimiento y el trabajo desarrollado.

La evolución del modelo requiere evaluar las capacidades reales de acceso, colaboración, seguimiento y automatización antes de adoptar decisiones sobre la infraestructura de trabajo.

## 2. Objetivo

Determinar qué herramientas, planes, modalidades e integraciones permiten operar el modelo de LAPIN DIGITAL de manera segura, eficiente y sostenible.

La evaluación deberá priorizar soluciones de bajo costo, evitando dependencias tecnológicas innecesarias y preservando la independencia de los proyectos.

## 3. Preparación

- [ ] Crear repositorios de prueba público y privado, sin información sensible.
- [ ] Preparar archivos Markdown, código, ramas e issues de prueba.
- [ ] Preparar un listado de pendientes representativo.
- [ ] Preparar casos de seguimiento mediante Issues y Projects.
- [ ] Identificar los permisos e integraciones disponibles.
- [ ] Preparar escenarios de lectura, escritura y revisión independiente.
- [ ] Definir casos de acceso autorizado y no autorizado.
- [ ] Establecer condiciones comparables para las pruebas.

## 4. Herramientas y modalidades candidatas

| Herramienta | Plan | Modalidad | Costo | Estado |
|---|---|---|---|---|
| ChatGPT | Gratuito | Conversacional | — | PENDIENTE |
| ChatGPT | Contratado | Conversacional | — | PENDIENTE |
| ChatGPT | Contratado | Agente / Work | — | PENDIENTE |
| Codex | Según disponibilidad | Agente de desarrollo | — | PENDIENTE |
| Claude | Gratuito | Conversacional | — | PENDIENTE |
| Claude | Pago | Conversacional | — | PENDIENTE |
| Claude Code | Según disponibilidad | Agente de desarrollo | — | PENDIENTE |
| Gemini | Gratuito | Conversacional | — | PENDIENTE |
| GitHub Copilot | Gratuito | Asistente / Agente | — | PENDIENTE |

La inclusión de una herramienta no constituye una decisión de contratación.

Podrán incorporarse otras alternativas cuando exista una necesidad concreta que justifique su evaluación.

## 5. Capacidades de acceso y operación

Repetir esta matriz por herramienta, plan y modalidad.

No asumir que una capacidad disponible en un repositorio público también funciona en uno privado.

| Capacidad a evaluar | Público | Privado |
|---|---|---|
| Acceder mediante URL directa. | Por evaluar | Por evaluar |
| Acceder mediante integración autenticada con GitHub. | Por evaluar | Por evaluar |
| Navegar por la estructura completa del repositorio. | Por evaluar | Por evaluar |
| Leer archivos Markdown y código fuente. | Por evaluar | Por evaluar |
| Consultar el historial de commits y modificaciones. | Por evaluar | Por evaluar |
| Crear archivos y carpetas. | Por evaluar | Por evaluar |
| Modificar archivos existentes. | Por evaluar | Por evaluar |
| Crear y gestionar ramas. | Por evaluar | Por evaluar |
| Realizar commits y publicar cambios. | Por evaluar | Por evaluar |
| Crear y gestionar pull requests. | Por evaluar | Por evaluar |
| Consultar issues y tareas de GitHub Projects. | Por evaluar | Por evaluar |
| Crear y actualizar issues y tareas. | Por evaluar | Por evaluar |
| Ejecutar actividades de manera autónoma. | Por evaluar | Por evaluar |
| Mantener el acceso entre sesiones de trabajo. | Por evaluar | Por evaluar |
| Configurar permisos y limitar el acceso a repositorios específicos. | Por evaluar | Por evaluar |

## 6. Seguridad, permisos e integridad

- [ ] Verificar el acceso de integrantes autorizados a repositorios públicos y privados.
- [ ] Verificar la imposibilidad de acceder a repositorios privados no autorizados.
- [ ] Verificar la separación entre permisos de lectura y escritura.
- [ ] Comprobar que un integrante con permisos de consulta no pueda modificar información.
- [ ] Evaluar la aplicación del modelo de escritura centralizada por proyecto.
- [ ] Verificar las capacidades reales de las integraciones y sus restricciones.
- [ ] Evaluar mecanismos de detección de versiones desactualizadas.
- [ ] Simular modificaciones concurrentes y conflictos.
- [ ] Verificar que las actualizaciones no produzcan pérdidas de información.
- [ ] Evaluar mecanismos de recuperación ante errores o interrupciones.
- [ ] Verificar la trazabilidad de las modificaciones.
- [ ] Evaluar los riesgos de exposición de información y credenciales.

Las pruebas deberán realizarse sobre recursos de experimentación, sin modificar los permisos ni la visibilidad de los repositorios operativos.

## 7. Evaluación del sistema de seguimiento

### 7.1 Alternativas

Evaluar mediante casos de uso equivalentes:

- [ ] Listados Markdown versionados.
- [ ] GitHub Issues.
- [ ] GitHub Projects.
- [ ] Combinaciones de mecanismos cuando exista una separación clara de responsabilidades.

### 7.2 Casos de uso

- [ ] Registrar una nueva necesidad.
- [ ] Clasificarla por tema y subtema.
- [ ] Consultar y localizar pendientes.
- [ ] Establecer y modificar prioridades.
- [ ] Actualizar estados.
- [ ] Registrar bloqueos y dependencias.
- [ ] Vincular uno o varios pendientes con tareas.
- [ ] Actualizar una necesidad parcialmente resuelta.
- [ ] Retirar una necesidad resuelta.
- [ ] Recuperar los antecedentes y motivos de una resolución o descarte.
- [ ] Consultar información de diferentes proyectos autorizados.
- [ ] Integrar la información con herramientas de visualización y automatización.

### 7.3 Validación de Markdown

En caso de mantener Markdown como alternativa:

- [ ] Evaluar la lectura de múltiples tablas organizadas temáticamente.
- [ ] Validar encabezados y cantidad de columnas.
- [ ] Evaluar el tratamiento de campos vacíos y caracteres especiales.
- [ ] Detectar registros duplicados o estructuras inválidas.
- [ ] Evaluar mecanismos de identificación técnica automática, si fueran necesarios.
- [ ] Verificar ciclos completos de lectura, modificación y escritura.
- [ ] Comprobar que se preserven registros, campos y relaciones.
- [ ] Evaluar el comportamiento ante cambios en las categorías y aumento del volumen de información.

### 7.4 Criterios de comparación

| Criterio | Markdown | Issues | Projects |
|---|---|---|---|
| Facilidad de consulta humana | — | — | — |
| Facilidad de actualización | — | — | — |
| Procesamiento por IA | — | — | — |
| Identificación de registros | — | — | — |
| Trazabilidad | — | — | — |
| Integridad de información | — | — | — |
| Flexibilidad temática | — | — | — |
| Capacidades de automatización | — | — | — |
| Acceso e integración | — | — | — |
| Dependencia tecnológica | — | — | — |
| Esfuerzo de mantenimiento | — | — | — |
| Costos y límites de uso | — | — | — |

No deberá adoptarse una alternativa únicamente por su disponibilidad técnica.

La solución deberá responder al estándar institucional de seguimiento y evitar fuentes paralelas de información.

## 8. Acceso al conocimiento y aislamiento de contexto

### 8.1 Conocimiento institucional

- [ ] Evaluar mecanismos de consulta directa de LAPIN HUB.
- [ ] Evaluar cómo adquieren los integrantes el conocimiento institucional.
- [ ] Evaluar cómo recuperan las versiones vigentes.
- [ ] Identificar cuándo resulta necesario duplicar información y cuándo puede evitarse.
- [ ] Evaluar integraciones autenticadas y APIs cuando aporten valor.

### 8.2 Independencia de proyectos

- [ ] Evaluar el aislamiento del contexto entre instancias dedicadas a diferentes proyectos.
- [ ] Verificar el alcance real de la memoria y las fuentes de conocimiento disponibles.
- [ ] Evaluar la separación de permisos, herramientas y repositorios.
- [ ] Detectar posibles incorporaciones de contexto ajeno al proyecto.
- [ ] Verificar que la consulta de conocimiento institucional no comprometa la independencia operativa.

### 8.3 Inicialización y recuperación

- [ ] Evaluar mecanismos de inducción de integrantes.
- [ ] Evaluar la recuperación del contexto después de una interrupción.
- [ ] Evaluar mecanismos de reinducción ante pérdida de contexto o desviaciones.
- [ ] Determinar qué información resulta necesaria según el rol, proyecto y actividad.
- [ ] Evitar la carga indiscriminada de documentación.

## 9. Validación del circuito de colaboración

Realizar una experiencia completa que permita evaluar el modelo de trabajo distribuido.

- [ ] Identificar una necesidad o hallazgo.
- [ ] Generar un Handoff contextualizado.
- [ ] Verificar la comprensión del integrante receptor.
- [ ] Evaluar y autorizar la intervención correspondiente.
- [ ] Ejecutar el trabajo dentro del alcance autorizado.
- [ ] Publicar los cambios mediante el responsable autorizado.
- [ ] Realizar una revisión independiente.
- [ ] Verificar resultados y evidencias.
- [ ] Registrar las aclaraciones, intervenciones humanas y retrabajos necesarios.

Evaluar si el circuito permite distribuir el conocimiento y la revisión manteniendo centralizada la escritura.

## 10. Evaluación de costos y esfuerzo operativo

Para cada alternativa:

- [ ] Identificar restricciones según plan y modalidad.
- [ ] Diferenciar acceso directo, integración autenticada y herramientas locales.
- [ ] Identificar costos adicionales y límites de uso.
- [ ] Evaluar el consumo de tokens cuando sea posible medirlo.
- [ ] Evaluar el tiempo y esfuerzo humano requerido.
- [ ] Evaluar el esfuerzo de coordinación entre integrantes.
- [ ] Evaluar el comportamiento ante el crecimiento del volumen de trabajo.
- [ ] Identificar dependencias de proveedores.
- [ ] Evaluar posibilidades de sustitución o evolución.
- [ ] Comparar los beneficios obtenidos con el costo total de operación.

Se priorizarán las soluciones gratuitas que resulten suficientes.

La contratación de herramientas o el desarrollo de soluciones propias deberá justificarse mediante los beneficios esperados y las necesidades comprobadas.

## 11. Registro de resultados

Cada prueba deberá conservar, según corresponda:

| Campo | Contenido |
|---|---|
| Herramienta | Alternativa evaluada. |
| Plan y modalidad | Condiciones concretas de utilización. |
| Caso de prueba | Capacidad o comportamiento evaluado. |
| Resultado esperado | Comportamiento que se busca comprobar. |
| Resultado obtenido | Comportamiento efectivamente observado. |
| Evidencia | Referencia al resultado de la prueba. |
| Limitaciones | Restricciones, errores o bloqueos. |
| Intervención humana | Participación necesaria para completar la actividad. |
| Costo | Costos y consumos identificados. |
| Conclusión | Interpretación fundamentada del resultado. |

El registro podrá adaptarse a la naturaleza de cada prueba.

Deberá distinguirse entre capacidades anunciadas, hipótesis, resultados comprobados y aspectos pendientes de verificar.

### Resultados preliminares — 30/11/2026

Dirección informó pruebas exitosas de lectura de repositorios públicos y privados mediante ChatGPT Plus con GitHub autenticado, y creación y publicación de un Markdown por otro integrante. No se dispone aquí del commit de prueba ni de una medición de consumo; no se certifican permisos por instancia ni escritura privada. La matriz permanece abierta para validación controlada.

Se decidió conservar los Handoffs en el repositorio de cada proyecto y elegir publicación manual o mediante IA según beneficio, permisos y consumo. Se prioriza reservar capacidad de IA para actividades de mayor valor, especialmente programación. La privatización de LAPIN HUB y la migración quedan pendientes de implementación y verificación de acceso.

## 12. Decisiones que deberá permitir tomar

- [ ] Definir la política de confidencialidad, propiedad intelectual y publicación.
- [ ] Determinar qué repositorios serán públicos y cuáles privados.
- [ ] Determinar qué documentación del framework podrá publicarse.
- [x] Definir dónde almacenar y cómo conservar los Handoffs: repositorio del proyecto, sujeto a confidencialidad.
- [ ] Definir los mecanismos de acceso al conocimiento institucional y operativo.
- [ ] Definir los permisos de los integrantes.
- [ ] Seleccionar herramientas, planes e integraciones compatibles con el modelo.
- [ ] Determinar el mecanismo de seguimiento más adecuado.
- [ ] Definir las condiciones de integración con sistemas de visualización y gestión multiproyecto.
- [ ] Determinar los mecanismos de aislamiento y recuperación de contexto.
- [ ] Identificar las posibilidades reales de colaboración y automatización.
- [ ] Determinar qué costos y limitaciones resultan aceptables.
- [ ] Identificar las investigaciones adicionales necesarias.

## 13. Documentación de la experiencia

Una vez finalizada la evaluación, deberá redactarse la documentación correspondiente en `01-Historia-y-Evolucion/`.

Deberá conservar:

- **Contexto:** por qué surgió la necesidad de realizar esta investigación.
- **Tesis inicial:** qué hipótesis buscamos comprobar.
- **Experimentación:** qué herramientas y alternativas evaluamos.
- **Resultados:** qué capacidades y limitaciones comprobamos.
- **Conclusiones:** qué aprendimos durante el proceso.
- **Decisiones:** qué soluciones adoptamos, cuáles descartamos y por qué.
- **Impacto:** cómo afectan estas decisiones al modelo de trabajo de LAPIN DIGITAL.

La documentación deberá permitir recuperar el conocimiento generado sin repetir innecesariamente las pruebas.

## 14. Criterio de finalización

La evaluación no se considerará finalizada únicamente por completar las pruebas.

Deberá proporcionar información suficiente para fundamentar las decisiones correspondientes, identificar las limitaciones y registrar las necesidades que permanezcan pendientes.

La documentación de la experiencia forma parte del criterio de cierre.

## 15. Consideraciones

Este archivo es un checklist operativo, no un documento histórico.

Las pruebas podrán organizarse en diferentes tareas, sin necesidad de ejecutar toda la investigación simultáneamente.

No se deberán repetir pruebas que ya cuenten con evidencia suficiente y aplicable.

No deberán modificarse las condiciones de visibilidad, seguridad o permisos de los repositorios operativos sin autorización de Dirección.

No se considerará validada ninguna capacidad únicamente por encontrarse disponible en la documentación de un proveedor.

---

**Primero comprobar. Después decidir. Finalmente implementar.**