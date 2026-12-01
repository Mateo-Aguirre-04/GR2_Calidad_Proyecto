# Gestión y aseguramiento de calidad de Huertos.ec V2

**Equipo QualityDevelopersGroup**  
**Gestor Óscar Tamayo**  
**Inicio de preparación 1 de diciembre de 2026**

Este documento organiza el trabajo de V2 y las evidencias necesarias para revisarlo. Las fechas de los hitos están pendientes de acuerdo del equipo. La implementación de cada funcionalidad y la aprobación de sus resultados se registrarán en su Issue y PR.

## Roles y responsabilidades

| Integrante | Cuenta GitHub | Rol | Trabajo principal |
|---|---|---|---|
| Óscar Tamayo | OscarTamayoL | Gestor | Tablero, hitos, seguimiento, organización de la entrega, video e informe |
| Emilio Camino | Emilio-Camino | Analista | Matriz ISO, HU/HUC, criterios de aceptación y curación de datos MSP |
| Karen Mosquera | 2005Kamt | Diseñadora | Prototipos, adaptación a dispositivos, arquitectura y MER |
| Velky Jibaja | amsipan | Programador Track A | Usos medicinales, región/altitud, rangos, correcciones y refactorización |
| Mateo Aguirre | Mateo-Aguirre-04 | Programador Track B | Perfiles MSP, Foro IA, checklist ancestral, seguridad, CI y despliegue |
| Jorge Oviedo | Yaisein | Tester | Regresión, pruebas funcionales y de calidad, defectos y validación de QA |

## Tablero Kanban

El [tablero de Huertos.ec V2](https://github.com/users/OscarTamayoL/projects/1) contiene las siete tareas de arranque y agrupa las tarjetas por el campo `Status`. Está alojado en la cuenta OscarTamayoL. Óscar decidió mantenerlo privado y dar edición a los otros cinco integrantes. La profesora necesitará acceso autorizado o una demostración del tablero para revisar la evidencia.

Los accesos Write de Emilio-Camino, 2005Kamt, amsipan, Mateo-Aguirre-04 y Yaisein se verificaron en la configuración del Project. Para mostrar el tablero en la pestaña Projects del repositorio, Mateo debe crear una copia en su cuenta y vincularla, porque GitHub exige el mismo propietario para esa asociación. Los siete Issues ya están incorporados al tablero de Óscar y pueden gestionarse mediante su enlace directo.

Los cuatro hitos y las quince etiquetas previstas existen en el repositorio. Se reutilizó la etiqueta `bug`, que ya estaba creada.

| Issue de arranque | Responsable |
|---|---|
| [#36 Gestión y flujo de revisión](https://github.com/Mateo-Aguirre-04/GR2_Calidad_Proyecto/issues/36) | Óscar |
| [#37 ISO, HU/HUC y datos MSP](https://github.com/Mateo-Aguirre-04/GR2_Calidad_Proyecto/issues/37) | Emilio |
| [#38 Diseño, arquitectura y MER](https://github.com/Mateo-Aguirre-04/GR2_Calidad_Proyecto/issues/38) | Karen |
| [#39 Preparación del Track A](https://github.com/Mateo-Aguirre-04/GR2_Calidad_Proyecto/issues/39) | Velky |
| [#40 CI y preparación del Track B](https://github.com/Mateo-Aguirre-04/GR2_Calidad_Proyecto/issues/40) | Mateo |
| [#41 Plan de pruebas V2](https://github.com/Mateo-Aguirre-04/GR2_Calidad_Proyecto/issues/41) | Jorge |
| [#42 Defectos de ESLint de la línea base](https://github.com/Mateo-Aguirre-04/GR2_Calidad_Proyecto/issues/42) | Velky |

| Estado | Cuándo utilizarlo |
|---|---|
| Backlog | Trabajo definido que todavía no se comprometió para la semana |
| Por hacer | Trabajo que el equipo acordó abordar en el hito o semana actual |
| En progreso | El responsable comenzó y dejó el enlace a su rama o evidencia de avance |
| En revisión (PR/QA) | Hay un PR abierto y se espera revisión, controles de CI y validación de QA |
| Hecho | Se cumplieron los criterios de aceptación y la Definition of Done |

Al arrancar, los Issues nuevos permanecen en Backlog. Óscar y el responsable acuerdan cuáles pasan a Por hacer. Abrir un PR permite pasar a En revisión (PR/QA). El cierre y el paso a Hecho requieren que QA haya registrado su validación.

Las automatizaciones del tablero deben respetar esta validación. Una fusión o el cierre automático de un Issue por `Closes #N` solo corresponde después de completar la revisión y la verificación de QA.

## Hitos y cronograma

| Hito | Entregable | Fecha límite | Criterio de cierre |
|---|---|---|---|
| M1 Análisis ISO 25010, HU V2 y Diseño | Matriz ISO, HU/HUC, datos MSP, prototipos, arquitectura y trabajo asignado | Pendiente de acuerdo | Documentos revisados y aceptados por el equipo |
| M2 Implementación Core y CI | Tracks A y B integrados mediante PR | Pendiente de acuerdo | Revisión de pares, controles correctos y evidencia de QA |
| M3 Refactorización, Despliegue V2 y Pruebas | Aplicación desplegada y regresión completa | Pendiente de acuerdo | Cero defectos críticos abiertos y casos de prueba actualizados |
| M4 Repo V2, Video e Informe Final | Repositorio organizado, video e informe PDF | Pendiente de acuerdo | Enlaces accesibles y entregables revisados |

Al acordar las fechas, Óscar las registra en los Milestones de GitHub y en esta tabla. Un bloqueo debe indicarse en el Issue con su causa, la dependencia y el siguiente paso. El seguimiento registra avances, revisiones y pruebas por integrante para reconocer el trabajo de cada rol.

## Etiquetas y trazabilidad

| Categoría | Etiquetas |
|---|---|
| Rol | `rol:pm`, `rol:analista`, `rol:diseno`, `rol:dev`, `rol:qa` |
| Tipo | `feat`, `bug`, `refactor`, `docs` |
| Calidad | `iso:funcional`, `iso:rendimiento`, `iso:interaccion`, `iso:seguridad`, `iso:safety`, `iso:flexibilidad` |

Cada Issue debe incluir responsable, hito y etiquetas aplicables. Las historias incluyen identificador HU/HUC y criterios de aceptación. Los requisitos de calidad deben indicar métrica, umbral, entorno y método de medición. Emilio validará la matriz completa de ISO/IEC 25010:2023 y sus prioridades.

La evidencia sigue el recorrido Issue → rama → commit → PR → revisión → CI → caso de prueba → cierre. Los commits usan `feat:`, `fix:`, `refactor:`, `test:` o `docs:` según el cambio.

## Definition of Done

Un Issue puede pasar a Hecho cuando se cumplan todos estos puntos.

1. El PR referencia el Issue con `Closes #N`.
2. Otro integrante aprobó el PR.
3. Los controles de CI finalizaron correctamente.
4. La documentación de requisitos, arquitectura, herramientas o pruebas afectada está actualizada.
5. QA registró la versión probada, el resultado y la evidencia de los criterios de aceptación.

## CI y protección de main

El workflow `Quality CI` comprueba backend, frontend, ESLint, build y MkDocs. Las pruebas de integración usan un PostgreSQL efímero con la base `gr2_checklist_test`. Las pruebas del frontend se ejecutan en serie porque los servidores Vite creados por los casos comparten el puerto HMR.

| Check | Comprobación |
|---|---|
| Backend tests | `pnpm test` en backend, con PostgreSQL de pruebas |
| Frontend tests | `pnpm test` en huertos-ecuador |
| Frontend lint | `pnpm lint` en huertos-ecuador |
| Frontend build | `pnpm build` en huertos-ecuador |
| Documentation build | `mkdocs build` en la raíz |
| Quality gate | Resultado conjunto de los cinco controles |

Un administrador debe configurar la regla de `main` en Settings → Branches o Rulesets. La cuenta OscarTamayoL tiene permiso de escritura, pero no de administración al preparar este trabajo.

- Exigir Pull Request antes de fusionar.
- Exigir una aprobación de otro integrante.
- Exigir el check `Quality gate` después de que el workflow haya ejecutado por primera vez.
- Aplicar las restricciones a los administradores y revisar las excepciones de bypass.
- Impedir force push y eliminación de `main`.

El botón de fusión debe utilizarse después de la validación de QA. La aprobación de código y CI representan verificaciones distintas de la aceptación funcional.

La configuración y los documentos se revisan en el [PR #43](https://github.com/Mateo-Aguirre-04/GR2_Calidad_Proyecto/pull/43), abierto en borrador desde `oscar/gestion-calidad-v2`.

## Verificación local del arranque

La línea base revisada proviene del commit `d394428` de main.

| Comprobación | Resultado local | Seguimiento |
|---|---|---|
| Backend | 47 pruebas correctas, 0 fallidas, 5 omitidas | Las 5 de PostgreSQL deben ejecutarse en CI con su base temporal |
| Frontend | 4 pruebas correctas al ejecutarlas en serie | Se actualizó el script para evitar la colisión de Vite |
| Build frontend | Correcto | Revisar la advertencia de tamaño del bundle en el Track A |
| ESLint | 4 errores y 2 advertencias existentes | Corrección asignada al Track A antes de aprobar el check |
| MkDocs | Compilación correcta | Verificar también el check Documentation build del PR |

La [ejecución de CI del commit c8ef1e4](https://github.com/Mateo-Aguirre-04/GR2_Calidad_Proyecto/actions/runs/46741765161) completó correctamente Backend tests, Frontend tests, Frontend build y Documentation build. Frontend lint y Quality gate fallaron por el defecto #42. Se corrigió una fixture de integración que usaba la fecha real de PostgreSQL en lugar del reloj simulado del caso.

Los errores de ESLint afectan a ModalInvitar, ModalUnirse y SeleccionGremio. Las advertencias señalan dependencias de efectos en ModalInvitar y useClima. La evidencia de cierre debe incluir una ejecución posterior de `pnpm lint` y pruebas de invitación e ingreso al gremio.

## Organización de la entrega V2

La documentación de gestión de V2 se encuentra en `docs/v2/`. El código de la línea base está en `backend/` y `huertos-ecuador/`. En M4 se debe preparar la carpeta específica de código V2 y la de documentos V2 exigidas por la entrega, actualizar sus rutas en el README, CI, MkDocs y despliegue, y verificar que el proyecto siga arrancando desde los comandos publicados.

El Issue de organización debe registrar la estructura aprobada, el commit entregado y la validación de instalación desde un clon limpio. La reorganización se completa cuando esas comprobaciones pasan.

## Guion del video de entrega

El video dura de 5 a 10 minutos. Antes de grabarlo, el equipo prepara cuentas de prueba para Jugador, Oficial/Maestro y MSP en la versión desplegada.

| Tramo orientativo | Contenido | Evidencia requerida |
|---|---|---|
| 0:00–0:30 | Presentación del equipo y la versión | Nombre del equipo, URL desplegada y commit |
| 0:30–3:00 | Recorrido del Jugador | Usos medicinales, filtros, altitud, siembra y checklist |
| 3:00–4:00 | Oficial o Maestro | Acciones y permisos del perfil |
| 4:00–5:30 | MSP y Foro IA | Funciones implementadas, contexto MSP y advertencias |
| 5:30–7:30 | Organización y calidad | Issues, tablero, PR aprobado, CI, HU/HUC y casos de prueba |
| 7:30–8:00 | Cierre | Enlaces a repositorio, despliegue, documentación e informe |

Los tiempos son una propuesta de grabación. Cada responsable confirma su recorrido con QA antes de grabar. El video final debe mostrar lo implementado en la versión entregada.

## Informe final

El archivo de entrega será `Proyecto-Version2-QualityDevelopersGroup.pdf`. Óscar debe utilizar la plantilla Word de la asignatura y completarla con las evidencias aprobadas de M1 a M4.

| Sección | Contenido a completar |
|---|---|
| Identificación | QualityDevelopersGroup, integrantes, asignatura y fecha de entrega |
| Objetivos y alcance | Requisitos V2 aprobados y cambios respecto de V1 |
| Gestión | Hitos, roles, trazabilidad y participación con enlaces verificables |
| Calidad | Matriz ISO priorizada, métricas, pruebas y resultados reales |
| Producto | Enlaces al repositorio, despliegue y documentación de V2 |
| Demostración | Enlace al video y verificación de acceso |
| Uso de IA | Herramienta, finalidad, archivos afectados y revisión humana |
| Aprendizajes | Hallazgos y decisiones revisados por los seis integrantes |
| Referencias | Documento MSP, ISO/IEC 25010:2023 y documentación técnica consultada |

Para el trabajo de arranque de gestión, la declaración de IA puede registrar que se utilizó ChatGPT con Codex para apoyar la configuración de GitHub, las plantillas, el borrador de CI y la documentación. El equipo debe completar el registro con las herramientas utilizadas por cada integrante en V2.

El PDF final, el enlace al video y las mediciones de V2 quedan pendientes de las implementaciones y validaciones del equipo.

## Referencias técnicas de la configuración

- [Protección de ramas en la API de GitHub](https://docs.github.com/en/rest/branches/branch-protection)
- [GitHub Projects y sus campos en GraphQL](https://docs.github.com/en/graphql/reference/projects)
- [Asociación de un Project al repositorio y restricción de propietario](https://docs.github.com/en/issues/planning-and-tracking-with-projects/managing-your-project/adding-your-project-to-a-repository)
