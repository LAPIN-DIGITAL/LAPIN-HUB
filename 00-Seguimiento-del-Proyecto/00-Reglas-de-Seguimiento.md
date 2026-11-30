> **Versión:** 1.0
> **Fecha:** 30/11/2026
> **Autor:** Jessica + LAPIN-DP
> **Estado:** Propuesta
>
> ---




# Reglas de seguimiento de proyectos


## 1. Propósito

Establecer un mecanismo de seguimiento común para los proyectos de LAPIN DIGITAL, que permita identificar qué falta para alcanzar sus objetivos.

El seguimiento no constituye un inventario de lo existente, sino un registro centralizado de las necesidades pendientes.

El objetivo es facilitar la continuidad del trabajo, la toma de decisiones y la coordinación entre integrantes, sin depender de la memoria humana ni del contexto de una conversación particular.

## 2. Estructura documental

Cada proyecto deberá disponer de la siguiente estructura en la raíz de su repositorio:

```text
00-Seguimiento-del-Proyecto/
├── 00-Reglas-de-Seguimiento.md
└── 01-Listado-de-Pendientes.md
```

- **Reglas de seguimiento:** establece los criterios de gestión y actualización.
- **Listado de pendientes:** concentra las necesidades identificadas para alcanzar los objetivos del proyecto.

Cuando sea necesario, podrán incorporarse documentos complementarios, checklists específicos, planes de investigación o instrumentos de seguimiento que faciliten la ejecución del trabajo.

Estos documentos no deberán generar registros duplicados ni fuentes de información contradictorias.

## 3. Criterios de seguimiento

El listado se construye a partir de la diferencia entre la situación actual del proyecto y el resultado que se desea alcanzar.

Se deberán registrar todas las necesidades identificadas, independientemente de:

- Su prioridad.
- Su complejidad.
- Su fecha estimada de ejecución.
- La existencia de una tarea asociada.
- La disponibilidad de recursos para resolverlas.

Los documentos conceptuales mantienen sus propias definiciones y versionado, sin necesidad de duplicar información de seguimiento.

La ausencia de pendientes registrados no implica que un documento o funcionalidad haya sido validado.

### 3.1. Registro inmediato de nuevas necesidades

Cuando durante el trabajo surja una idea, necesidad, investigación, actividad o mejora relacionada con los objetivos del proyecto, deberá registrarse inmediatamente en el listado de pendientes o en el checklist correspondiente.

Su registro no implica iniciar su ejecución.

Los nuevos pendientes no deberán ampliar automáticamente el alcance de la tarea en curso ni interrumpir innecesariamente el trabajo que se está realizando.

La Dirección determinará cuándo abordarlos, considerando su prioridad, dependencias y disponibilidad.

**Registrar primero. Priorizar después. Ejecutar cuando corresponda.**

## 4. Identificadores

Los identificadores documentales se construyen a partir de la numeración y los niveles de la estructura del repositorio de cada proyecto.

### 4.1. Ejemplo de referencia: pilares de LAPIN HUB

| ID | Pilar |
|---|---|
| 01 | Historia y Evolución |
| 02 | Framework LAPIN |
| 03 | Oficina Virtual |

Cada proyecto utilizará los identificadores correspondientes a su propia estructura documental.

### 4.2. Construcción del identificador

Cada nivel incorpora el prefijo numérico de la carpeta o archivo correspondiente, separado por un guion.

| ID | Nivel | Referencia |
|---|---|---|
| 02 | 1 | Framework LAPIN |
| 02-00 | 2 | Integrantes |
| 02-00-00 | 3 | Legajos |
| 02-00-00-00 | 4 | Recursos Humanos |

**Ruta:** `02-Framework-LAPIN/00-Integrantes/00-legajos/00-Recursos-humanos.md`

El identificador permite reconocer la ubicación del recurso dentro de la estructura documental.

Se deberá conservar también la ruta completa del recurso para garantizar su correcta identificación y localización.

Cuando el documento todavía no exista, se utilizará como referencia la carpeta o nivel documental correspondiente.

### 4.3. Identificación de pendientes individuales

Un mismo recurso documental puede tener múltiples necesidades pendientes.

Por lo tanto, el identificador documental no constituye necesariamente un identificador único del pendiente.

El mecanismo de identificación individual de pendientes deberá ser validado funcional y técnicamente, considerando su futura gestión automatizada y su integración con el Tablero de Control.

## 5. Tipos de pendientes

| Tipo | Descripción |
|---|---|
| DEFINICION | Conceptos, criterios o modelos pendientes de definir. |
| INVESTIGACION | Necesidades de investigación, experimentación o comparación. |
| IMPLEMENTACION | Definiciones pendientes de llevar a la práctica. |
| REVISION | Elementos existentes que requieren revisión, actualización o corrección. |
| VALIDACION | Elementos que requieren comprobar su funcionamiento, adecuación o cumplimiento de los objetivos establecidos. |

Los tipos permiten identificar la naturaleza del trabajo necesario, independientemente de su prioridad o estado.

## 6. Estados

| Estado | Descripción |
|---|---|
| PENDIENTE | Necesidad identificada cuya resolución todavía no se ha iniciado. |
| EN_CURSO | Necesidad sobre la cual se está trabajando. |
| BLOQUEADO | Necesidad cuya resolución no puede continuar debido a un impedimento o dependencia. |

Cuando una necesidad haya sido efectivamente resuelta, deberá retirarse del listado de pendientes.

No se mantendrán registros de elementos completados dentro del listado activo.

La trazabilidad de los cambios se conservará mediante el historial de versiones del repositorio y, cuando corresponda, mediante las tareas asociadas y la documentación de los resultados.

Los bloqueos deberán contar con información suficiente para comprender qué impide continuar.

## 7. Prioridades

| Prioridad | Descripción |
|---|---|
| ALTA | Necesidad cuya resolución tiene especial importancia para el proyecto. |
| MEDIA | Necesidad relevante que puede abordarse posteriormente. |
| BAJA | Necesidad cuya resolución puede postergarse sin afectar significativamente los objetivos actuales. |
| SIN_DEFINIR | Necesidad registrada cuya prioridad todavía no ha sido establecida. |

Toda nueva necesidad podrá registrarse inicialmente con prioridad SIN_DEFINIR, salvo que la Dirección haya establecido otra prioridad.

La asignación y modificación de prioridades corresponde a la Dirección.

La prioridad no determina automáticamente el orden de ejecución.

La selección del próximo trabajo podrá considerar:

- Prioridades.
- Dependencias.
- Disponibilidad de recursos.
- Necesidades actuales del proyecto.
- Oportunidades de trabajo.
- Decisiones de la Dirección.

Una necesidad de prioridad alta puede permanecer pendiente hasta que existan las condiciones necesarias para abordarla.

## 8. Estructura del listado de pendientes

Cada proyecto mantendrá un único listado centralizado de pendientes.

El listado utilizará la siguiente estructura:

| ID documental | Pendiente | Tipo | Estado | Prioridad | Ruta | Tarea vinculada |
|---|---|---|---|---|---|---|

### Descripción de los campos

| Campo | Descripción |
|---|---|
| ID documental | Identificador correspondiente al recurso o nivel documental relacionado. |
| Pendiente | Descripción concreta de la necesidad que debe resolverse. |
| Tipo | Naturaleza del trabajo necesario. |
| Estado | Situación actual del pendiente. |
| Prioridad | Importancia asignada por la Dirección. |
| Ruta | Ubicación completa del recurso o carpeta de referencia. |
| Tarea vinculada | Referencia a la tarea del sistema de gestión, cuando exista. |

Cada fila deberá representar una necesidad concreta.

Un mismo documento, carpeta o componente podrá tener múltiples pendientes asociados.

La descripción deberá permitir comprender qué falta resolver sin necesidad de recuperar la conversación en la que se identificó.

Cuando sea necesario ampliar el contexto, se podrá referenciar un documento complementario o checklist específico.

La existencia de una tarea vinculada no será obligatoria para registrar un pendiente.

## 9. Relación entre pendientes, tareas y checklists

### 9.1. Pendientes

Representan necesidades identificadas para alcanzar los objetivos del proyecto.

Pueden existir sin una planificación inmediata, una fecha de ejecución o un integrante asignado.

### 9.2. Tareas

Representan unidades de trabajo cuya ejecución se ha decidido gestionar.

Una tarea puede resolver uno o varios pendientes.

Un pendiente también puede requerir múltiples tareas para su resolución.

No será necesario crear una tarea por cada necesidad registrada.

El cierre de una tarea no implica automáticamente que todos los pendientes relacionados hayan sido resueltos.

### 9.3. Checklists

Los checklists permiten descomponer, organizar y verificar actividades relacionadas con una tarea, investigación o necesidad específica.

Deberán contener el contexto necesario para comprender:

- Por qué se realiza el trabajo.
- Qué resultado se espera obtener.
- Qué actividades deben realizarse.
- Qué decisiones deben tomarse, cuando corresponda.
- Qué condiciones permiten considerar finalizado el trabajo.

Cuando un checklist se utilice como documento complementario de un pendiente, deberá mantenerse la referencia correspondiente en el listado centralizado.

No será necesario duplicar cada actividad interna del checklist en el listado general.

### 9.4. Control del alcance de las tareas

Cuando durante la ejecución de una tarea se identifiquen nuevas necesidades, estas deberán registrarse.

Si no forman parte del objetivo de la tarea actual, podrán abordarse posteriormente mediante otras tareas.

Una tarea podrá cerrarse cuando haya cumplido su objetivo, aunque existan otros pendientes relacionados con el proyecto.

No deberá cerrarse una tarea cuyo objetivo permanezca incumplido, salvo que la Dirección decida modificar formalmente su alcance o cancelar su ejecución.

## 10. Investigaciones y experimentaciones

Toda investigación deberá partir de una necesidad concreta del proyecto.

### 10.1. Contexto inicial

Antes de comenzar, deberá registrarse:

- El problema o necesidad que origina la investigación.
- La tesis o hipótesis inicial, cuando corresponda.
- El objetivo de la investigación.
- Las preguntas que se busca responder.
- Las alternativas que se deberán evaluar.
- Las decisiones que se espera tomar.
- Los criterios de finalización.

El contexto deberá permitir que otro integrante pueda continuar la investigación sin depender de la conversación que le dio origen.

### 10.2. Ejecución

Durante la investigación se deberán registrar, según corresponda:

- Las alternativas evaluadas.
- Las pruebas realizadas.
- Los resultados obtenidos.
- Las capacidades comprobadas.
- Las limitaciones y bloqueos encontrados.
- Los costos y dependencias identificados.
- Las diferencias entre los resultados esperados y los obtenidos.

Se deberá diferenciar entre información teórica, hipótesis, resultados comprobados y aspectos pendientes de verificar.

### 10.3. Resultados y decisiones

La investigación deberá generar información suficiente para responder las preguntas que la originaron y fundamentar las decisiones correspondientes.

Cuando los resultados no permitan alcanzar una conclusión definitiva, deberán documentarse las limitaciones y las necesidades de investigación adicionales.

### 10.4. Documentación de la experiencia

Una vez finalizada la investigación, se deberá documentar la experiencia en el espacio de historia y evolución correspondiente.

En LAPIN HUB, este conocimiento se incorporará a `01-Historia-y-Evolucion/`.

El documento deberá conservar:

- Contexto y origen de la investigación.
- Tesis o hipótesis inicial.
- Experimentación realizada.
- Resultados obtenidos.
- Conclusiones.
- Decisiones adoptadas y su justificación.
- Alternativas descartadas y sus motivos.
- Impacto sobre el modelo de trabajo o proyecto.

Cuando una experiencia genere conocimiento relevante para el modelo general de LAPIN DIGITAL, deberá incorporarse también al espacio de evolución de LAPIN HUB, mediante documentación o referencia, evitando duplicaciones innecesarias.

La documentación de la experiencia forma parte del criterio de cierre de la investigación.

**Necesidad → investigación → experimentación → resultados → decisión → conocimiento documentado.**

## 11. Responsabilidades de los integrantes

Todos los integrantes de LAPIN DIGITAL, independientemente de su rol o de la tecnología utilizada, deberán contribuir al mantenimiento del seguimiento del proyecto.

Durante el desarrollo de sus actividades deberán:

- Consultar los pendientes relacionados con su trabajo.
- Registrar inmediatamente las nuevas necesidades identificadas.
- Actualizar los pendientes afectados por sus actividades.
- Evitar registros duplicados.
- Informar bloqueos y dependencias.
- Conservar el contexto necesario para garantizar la continuidad.
- Retirar los pendientes cuya resolución haya sido comprobada.
- Respetar la estructura documental y los valores establecidos.
- Respetar las prioridades definidas por la Dirección.

Los integrantes podrán recomendar prioridades, investigaciones, actividades y mejoras, pero no deberán modificar unilateralmente las decisiones de la Dirección.

Cuando un integrante no disponga de acceso o permisos para actualizar el listado, deberá informar las modificaciones necesarias para que puedan ser incorporadas.

La falta de acceso a una herramienta no deberá provocar la pérdida del conocimiento generado.

## 12. Integración con el Tablero de Control

El sistema de seguimiento deberá permitir que la información de los proyectos pueda ser consultada y utilizada por herramientas de gestión, automatizaciones y agentes.

El Tablero de Control es un proyecto independiente de LAPIN DIGITAL que deberá poder consumir la información de los distintos proyectos de la organización, incluido su propio proyecto.

El listado de pendientes y el sistema de gestión de tareas constituyen fuentes complementarias de información.

El Tablero de Control deberá permitir visualizar, según sus definiciones funcionales:

- Necesidades pendientes.
- Prioridades.
- Trabajo en curso.
- Bloqueos.
- Dependencias.
- Tareas vinculadas.
- Información necesaria para seleccionar el próximo trabajo.

El Tablero de Control no deberá generar una fuente paralela de información que obligue a mantener registros duplicados.

La estructura documental deberá favorecer su lectura, interpretación y actualización automatizada.

Los mecanismos técnicos de integración, identificación, acceso, permisos y actualización deberán ser evaluados y validados antes de su implementación.

## 13. Validación del estándar

Las presentes reglas constituyen un estándar transversal para los proyectos de LAPIN DIGITAL.

Antes de consolidar su implementación, deberán ser revisadas desde las perspectivas funcional y técnica.

La validación deberá considerar:

- Claridad y suficiencia de la información.
- Aplicabilidad a distintos tipos de proyectos.
- Consistencia de los datos.
- Identificación individual de pendientes.
- Facilidad de lectura y actualización automatizada.
- Integridad y trazabilidad de la información.
- Compatibilidad con herramientas de gestión.
- Integración con el Tablero de Control.
- Seguridad y permisos de acceso.
- Simplicidad operativa y costos de mantenimiento.

Los resultados de estas validaciones deberán incorporarse al estándar cuando corresponda.

## 14. Evolución del sistema de seguimiento

El sistema de seguimiento deberá evolucionar junto con las necesidades de LAPIN DIGITAL.

No será necesario conocer anticipadamente todos los pendientes de un proyecto para comenzar a trabajar.

Las necesidades podrán aparecer durante la investigación, definición, implementación, validación o utilización de los resultados.

El listado deberá mantenerse actualizado a medida que el proyecto evolucione.

Las herramientas utilizadas podrán cambiar sin que ello implique modificar necesariamente el modelo de seguimiento.

Se priorizarán mecanismos simples, sostenibles, reutilizables y susceptibles de automatización.

**Los procesos permanecen; las herramientas evolucionan.**

**La gestión debe facilitar el trabajo, no convertirse en trabajo adicional.**