# AXIA NOMs — MÓDULO NOM-030: SERVICIOS PREVENTIVOS DE SEGURIDAD Y SALUD EN EL TRABAJO

**Especificación para programación v1.3** · 23/12/2026 · Cerebro de Axia NOMs · **Aprobada por el usuario el 23/12/2026 (aprobación final).** Sustituye a la v1.2 (18/12/2026; aprobación final del usuario el 21/12/2026), que queda en el historial (commit 7d8b518). Las marcas «provisional» junto a una aprobación o decisión anterior son históricas.

**Cambios de la v1.3 (23/12/2026; encargos de Axia Compliance del 22/12/2026):**

| Sección | Cambio |
|---|---|
| 3.5 y 3.6 | **Tareas de riesgo y pausas:** el diagnóstico puede registrar, por puesto, la conducción, la maquinaria y los puestos críticos, con el tiempo seguido máximo y la duración de la pausa. Se corrige además un punto repetido de la lista (NOM-035) |
| 3.0, 3.7, 5.2 y 12.3 | Pendiente, acción sugerida, reglas y revalidación de ese bloque |
| 1, 8, 10, 13 y 14 | NOM030_PAUSAS_PUESTO y NOM030_PAUSAS_DX, que Axia Compliance lee para precargar COMPLIANCE_PF_DIAGNOSTICO; políticas de fatiga (COMP-PF) y de vehículos (COMP-VH) como medidas preventivas citables |
| 17 | Casos 41 a 48 |

Los textos de los modelos no cambian: el bloque se imprime como una fila del apartado 3 del DX. **No es una obligación de la NOM-030:** lo pide el reglamento interior de trabajo de Axia RH, art. 11, que fija las pausas con base en el diagnóstico. Por eso el sistema avisa y no bloquea la firma.

Estado: modelo aprobado por el usuario el 02/12/2026; aprobación final el 21/12/2026. Incluye el encargo del mapa de Axia NOMs del 02/12/2026 para la NOM-030:
- TRAMO030 y TRAMO504 con el conteo de Axia RH;
- códigos de firma NOM030-D1 a D3;
- C15 (membrete) y C16 (mes calendario);
- plazo propio de ajuste de tramo;
- plan anual de cumplimiento;
- sin AUTORIDAD_INSPECCION;
- origen «Comisión» en las acciones y CSH_* desde CSH_INTEGRANTES.

Este módulo contiene además los componentes **transversales** de la línea: la matriz de obligaciones y el motor de aplicabilidad (registro, sección 2). Las demás NOMs los usan.

Fuente normativa (cotejada literalmente):
- NOM-030-STPS-2009 (DOF 22/12/2009);
- RFSST (DOF 13/11/2014, sin reformas), arts. 3, fr. XXIX y XXX; 7, fr. I, II, III, V, XIII, XV y XX; 8, fr. III; 9; 45, fr. IV; 48; 49 y 50;
- LFT (última reforma DOF 14/05/2026), arts. 14, 475 Bis, 504, 505 y 506;
- NOM-004-SSA3-2012, 5.4.
- (v1.2) NOM-009-STPS-2011, NOM-011-STPS-2001 y NOM-036-1-STPS-2018, solo en los numerales de exámenes médicos (nota de cotejo de la v1.2).

Documentos de diseño (en caso de duda sobre el porqué; **la especificación manda** en el detalle):
- «NOM-030 - Diagnóstico y diseño» (diagnóstico por numeral, matriz, motor, AEXIS como responsable, C5);
- «NOM-030 - Modelos de designación del responsable» (D-1, D-2, D-3);
- «NOM-030 - Modelo de diagnóstico» (DX);
- «NOM-030 - Modelo de programa» (PR);
- «NOM-030 - Modelos de respuesta inmediata, informe y comunicación» (RI, IA, CO-2);
- «Corte - Módulo NOM-030».

Versión anterior: v1.1 (04/12/2026), aprobada y registrada en el repositorio. Antes: v1.0 (02/12/2026).

**Cambios de la v1.2 (18/12/2026). Encargos que atiende:**
- del mapa, apartado 6: NOM-017 (06/12/2026), NOM-037 (07/12/2026) e instalación de cliente REPSE (09/12/2026, N3.1, decisión del usuario);
- de Axia Compliance (`axia-compliance/encargos-para-axia-noms.md`): exámenes médicos por puesto que exigen las NOMs (15/12/2026); precarga de COMPLIANCE_EM_PERIODICIDAD, aviso de INC-1 para pruebas por accidente y CENTRO_MEDICINA_MODALIDAD (16/12/2026);
- de todas las conversaciones de NOM (05/12/2026): ruta de implementación y tipos de pendiente (se adopta lo de la corrida 1 y se agrega lo nuevo).

| Sección | Cambio | Encargo |
|---|---|---|
| 0 | La unidad de cumplimiento ya no incluye las instalaciones de clientes REPSE: la NOM-030 no aplica en ellas | REPSE, 09/12 |
| 1 | TRAMO030 cuenta en el centro de adscripción (CT_DOMICILIO) al personal que presta servicios en instalaciones de clientes. Nuevos cálculos NOM030_RUTA_PASO y NOM030_DX_DISPONIBLE | REPSE, 09/12; NOM-017, 06/12 |
| 3.0 (nueva) | Ruta de implementación y tipos de pendiente | Todas las NOM, 05/12 |
| 3.1 | Subtipo, proveedor, médico y contrato de medicina del trabajo con nombre de variable; equivalencia con COMPLIANCE_SERVICIO_MEDICO_TIPO | Compliance, 16/12 |
| 3.3 | Instalación de cliente: sin cuestionario de la NOM-030 | REPSE, 09/12 |
| 3.5 | Aspectos con origen «Análisis de EPP» (NOM-017); BIP_CALZADO se precarga de NOM017_CALZADO_PUESTO; fila única de la NOM-037 en los requisitos; nuevo bloque «Exámenes que exige una NOM» (EXP_*) | NOM-017, 06/12; NOM-037, 07/12; Compliance, 15/12 |
| 3.7 | Acción definitiva ligada al uso transitorio del EPP (ACC_EPP_REF); acciones de exámenes en el apartado 3 del programa, que incluyen a las personas en teletrabajo | NOM-017, 06/12; NOM-037, 07/12; Compliance, 15/12 |
| 5.2 y 5.3 | Validaciones nuevas (aspecto de EPP, bloque de exámenes, acción definitiva) | Los mismos |
| 6.1 | Claves nuevas de periodicidad de exámenes (NOM-009, NOM-011, NOM-036-1) | Compliance, 15/12 |
| 6.3 | Avisos nuevos: análisis de EPP firmado, acción definitiva concluida o vencida, exámenes «Por determinar» | NOM-017, 06/12; Compliance, 15/12 |
| 7.2 | N030-25 con evidencia de la NOM-017 | NOM-017, 06/12 |
| 8 | Integraciones nuevas con la NOM-017, la NOM-037 y Axia Compliance; respuesta sobre INC-1 | Todos |
| 8 bis (nueva) | MATRIZ_EXAMENES_NOM y MATRIZ_EXAMENES_PUESTO: exámenes por puesto y periodicidad para Axia Compliance | Compliance, 15/12 y 16/12 |
| 10 | Lo que recibe Axia Compliance, sin nombres | Compliance, 15/12 |
| 11 | N030-25 con evidencia de la NOM-017; sin filas en instalaciones de clientes | NOM-017, 06/12; REPSE, 09/12 |
| 12 | Instalación de cliente fuera del motor de la NOM-030; revalidación por firma del análisis de EPP | REPSE, 09/12; NOM-017, 06/12 |
| 13 y 14 | Variables y dependencias nuevas | Todos |
| 17 | Casos 27 a 40 | Todos |

Los textos de los modelos no cambian. Los valores nuevos de catálogo (DX_ORIGEN «Análisis de EPP») y las filas nuevas de los apartados ya existentes (REQ_* de la NOM-037 y SAL_* de exámenes) se imprimen con las variables que los modelos ya tienen.

**Cotejo de exámenes médicos (18/12/2026), sobre el texto publicado en el Catálogo Mexicano de Normas de la Secretaría de Economía:**
- **NOM-009-STPS-2011** (trabajos en altura): 5.10, practicar exámenes médicos a quienes realizarán trabajos en altura; 14.1, al menos cada año; 14.3, conservar el último examen mientras la persona siga activa.
- **NOM-011-STPS-2001** (ruido): 5.7, vigilar la salud de las personas expuestas a ruido e informarles sus resultados; 8.6, exámenes médicos anuales específicos a cada persona expuesta a 85 dB(A) o más. La Guía de referencia I (audiometría inicial y semestral) **no es obligatoria**: entra como buena práctica.
- **NOM-036-1-STPS-2018** (manejo manual de cargas): 5.3 y capítulo 9, vigilancia a la salud del personal ocupacionalmente expuesto; 9.2 a), exámenes iniciales; 9.2 b), seguimiento clínico anual; 9.3, la hace un médico con conocimientos en medicina del trabajo.
- **No cotejadas:** NOM-010, NOM-012, NOM-013, NOM-014, NOM-015, NOM-024 y las demás de los grupos B y C. Sus filas de exámenes se cargan cuando se cotejen sus filas de la matriz (mapa, grupo C: campo de aplicación por cotejar). No se carga ninguna fila sin cotejo.
- **Vigilancia:** la NOM-011 está en el PNIC 2026 para modificación; si cambia, se versiona su fila con vigencia.

**Cambios de la v1.1 (04/12/2026, encargo del mapa del 03/12/2026: disposiciones de bipedestación, DOF 03/12/2026, vigor 03/03/2027):**

| Sección | Cambio |
|---|---|
| 1 | Nuevo cálculo BIPEDESTACION_CENTRO |
| 3.1 y 5.2 | Con BIPEDESTACION_CENTRO = Sí, NOM030_DIAG_COMPLETO queda fijo en Sí: así el aspecto de trabajo de pie se imprime en el apartado 3 del DX, sin cambiar el texto del modelo |
| 3.5 y 3.7 | Precarga del aspecto de trabajo de pie en el DX y de su acción en el PR |
| 5.3 | La acción de trabajo de pie no se elimina mientras exista el aspecto |
| 8 | Integración con la ficha de trabajo de pie: punto 1 (aspecto y acción en DX y PR firmados) y punto 4 (destino de la canalización médica según la modalidad de medicina del trabajo) |
| 12.3 | Revalidación por cambio de BIPEDESTACION_CENTRO |
| 13 y 14 | Variables nuevas: BIPEDESTACION_CENTRO, NOM030_BIPEDESTACION_DX_PR y NOM030_DESTINO_CANALIZACION. Dependencia de la ficha de trabajo de pie. La NOM-035 ya expone los agregados con los nombres de la NOM-030 (C22, resuelta) |
| 6.1 | Se anota C23: todo plazo en días se cuenta en días naturales |
| 17 | Casos 23 a 26 |

Los textos de los modelos no cambian.

**Cotejo de las disposiciones de bipedestación (04/12/2026, DOF del 03/12/2026, PDF entregado por el usuario).**
- **Quinta, fr. IV.** Las medidas deben asentarse en el reglamento interior de trabajo y considerarse «en el diagnóstico, el programa y las medidas de seguridad e higiene» de la NOM-030. Es el fundamento del aspecto y de la acción.
- **Quinta, fr. VI.** Ordena considerar las características de los puestos: espacios, tipo de piso, tiempo de pie y tipo de calzado. Pasan a ser campos del aspecto del DX (3.5).
- **Cuarta, fr. IV.** Define los factores de riesgo (tiempo, postura, movilidad, descansos, superficie y puesto).
- **Lo que la NOM-030 solo cita:** la Quinta, fr. IX a XI (informar, señalizar, canalizar) y la Sexta, inciso c) (reporte de fallas de asientos por la comisión). Los diseña la ficha.
- **Vigor:** a los 90 días de la publicación (03/03/2027); abroga las disposiciones del 17/07/2025.
- **No cotejado aquí:** el Anexo Único (en el PDF es una imagen sin texto). Lo resuelve la conversación de la ficha, porque define si el centro es sujeto obligado (Quinta, fr. I).

---

> **Nota de Cerebro (21/12/2026; sustituye a la del 19/12/2026).** TRAMO030 **lee PLANTILLA_CENTRO_ADSCRIPCION** (diccionario v1.27, 6) y ya no se calcula en el módulo. Axia Plataforma confirmó que su definición es la de esta especificación: CENTRO_PLANTILLA_NUM del centro, con las suspendidas incluidas, más las personas adscritas al centro (CT_DOMICILIO) que prestan servicios en una instalación de cliente (C38 del mapa, resuelta). TRAMO504 no cambia. La NOM-017 v1.3 ya confirmó ACC_EPP_REF y NOM030_DX_DISPONIBLE. Nada más cambia.

> **Nota de Cerebro (23/12/2026; diagrama y documentos de referencia; aprobado por el usuario ese día).** El programa NOM030-PR lleva un anexo de documentos de referencia; el procedimiento NOM030-RI, el Anexo 2 (diagrama, `anexos/diagramas/NOM030-RI.html`) y el Anexo 3 (documentos de referencia), y su anexo de personas pasa a llamarse Anexo 1. El diagnóstico, las designaciones, el informe anual y el comunicado no llevan anexos. Textos: `anexos/nom-030/`. El diagrama es parte del documento: entra en su huella, lleva texto alternativo y sus marcas [SI …] se resuelven al generar. Un cambio solo en la lista de referencias genera versión nueva con apartados «Anexo de referencias», sin acuse nuevo. Si una marca del cliente cambia un numeral que el diagrama cita, se avisa a AEXIS antes de publicar. Un documento ya firmado no se vuelve a emitir por esto. Sin variables nuevas. Regla común: `axia-compliance/modelos/Carátula de las políticas.md`, sección 4 (decisión DR-1 del usuario, 23/12/2026).

> **Nota de Cerebro (25/12/2026; aviso de Axia Compliance del 23/12/2026).** Axia Compliance adoptó la regla de precarga de COMPLIANCE_PF_DIAGNOSTICO de la sección 8 y ya lee NOM030_PAUSAS_PUESTO y NOM030_PAUSAS_DX. Se precisan dos puntos en la sección 8: los centros en «No aplica» no cuentan y un valor corregido por Axia Compliance no se sobrescribe (caso 49). Axia Plataforma registró las variables de la v1.3 (diccionario v1.35). La especificación sigue en v1.3.

## 0. Convenciones

- **Variables.** Nombres canónicos del diccionario único. Los textos usan `{{VARIABLE}}` y `[SI …] … [FIN SI]`; las marcas nunca se imprimen.
- **Cifras.** Ningún plazo, periodicidad ni umbral va en el código ni en los textos.
  - Viven en la tabla de plazos con vigencia (6.1) y en UMBRALES_NOM (umbrales de 100 y 300).
  - Los textos imprimen fechas ya calculadas.
- **PDF.** Rige la regla general de PROGRAMACION.md: impresión del navegador, con vista previa y «Descargar todos».
- **Texto justificado (23/12/2026, decisión del usuario).** El cuerpo de todos los documentos se imprime justificado: párrafos, numerales, incisos, viñetas y notas, con el último renglón de cada párrafo a la izquierda. Los títulos y subtítulos conservan su formato. Tampoco se justifican las celdas de las tablas, los datos de identificación, los bloques de firma ni los diagramas. La vista previa se ve igual.
- **Marca (C15):**
  - Solo IA lleva membrete de AEXIS (AEXIS_MEMBRETE), y solo cuando el responsable del centro es AEXIS.
  - Ningún otro documento del módulo lleva marca AEXIS ni Axia.
  - En las designaciones, AEXIS aparece solo con los datos que exige la NOM.
- **Unidad de cumplimiento:** el centro de trabajo de la Empresa.
  - (v1.2; N3.1, decisión del usuario del 09/12/2026) **La NOM-030 no aplica en las instalaciones de clientes REPSE** (lugar de tipo «Instalación de cliente»): no tienen responsable, diagnóstico, programa, RI, informe ni filas de la matriz de la NOM-030. Las instalaciones no son de la Empresa; lo del lugar es del cliente beneficiario.
  - El personal que presta servicios en ellas cuenta en su centro de adscripción (CT_DOMICILIO), sin apartado especial en el diagnóstico de ese centro.
  - Esto sustituye lo que decía «NOM-030 - Diagnóstico y diseño», 4.2 («para centros en instalaciones de un cliente REPSE, cuentan solo las personas de la Empresa asignadas a esa instalación»).
- **Configuración propia de la línea:** «configuración NOMs», por empresa y por centro.
- **Clientes sin Axia RH (modalidad 2):** las personas y los centros vienen de la carga de plantilla, con los mismos nombres de variable.

---

## 1. Arquitectura

| Entidad | Nivel | Contenido |
|---|---|---|
| Catálogo de responsables | Empresa | RESPONSABLES_NOMS (común a todas las NOMs) |
| Configuración NOM-030 | Centro | Modalidad, responsables, alcance del diagnóstico, medicina del trabajo, puestos de RI, PASST/SAST, contratistas |
| Perfil del centro | Centro | PERFIL_SST_CENTRO: respuestas del motor de aplicabilidad (sección 12) |
| Matriz | Plataforma y centro | MATRIZ_OBLIGACIONES (catálogo con vigencia) e instancia por centro con estado y evidencia (sección 11) |
| Designación | Centro | NOM030_DESIGNACION: documento D-1, D-2 o D-3 |
| Diagnóstico | Centro | NOM030_DIAGNOSTICO, versionado, con filas DX_*, AG_* y PC_* y la visita (NOM030_VISITA) |
| Programa | Centro | NOM030_PROGRAMA, versionado, con filas ACC_*, SAL_*, EM_* y PROC_* |
| Seguimiento | Acción | NOM030_SEGUIMIENTO: avance y evidencia por acción |
| Respuesta inmediata | Centro | NOM030_RI (documento) y NOM030_RIESGO_GRAVE (eventos) |
| Informe | Centro | NOM030_INFORME |
| Comunicación | Documento y persona | Acuses de la comisión (dentro de DX y PR) y acuses CO-2 |

**Cálculos de sistema:**
- **TRAMO030**, por centro: «<100» o «≥100».
  - Sale de CENTRO_PLANTILLA_NUM: relaciones vigentes a la fecha de corte, con las suspendidas incluidas, por lugar de prestación titular (PERSONA_CENTRO_HISTORIAL). El umbral se lee de UMBRALES_NOM.
  - (v1.2; N3.1) **Excepción de instalación de cliente:** se suman las personas con lugar de prestación titular en una instalación de cliente cuyo centro de adscripción (CT_DOMICILIO) es el centro. Es la misma excepción de la NOM-019 y la NOM-035. Las instalaciones de clientes no tienen TRAMO030.
  - Se recalcula con cada evento de alta, baja o cambio de centro, y con cada cambio de CT_DOMICILIO o del lugar de prestación.
  - Criterio confirmado para la NOM-030 (02/12/2026): contar a las suspendidas es la lectura conservadora, porque mantienen la relación de trabajo con el centro.
- **TRAMO504**, por empresa: «≤100», «101-300» o «>300».
  - Sale de PLANTILLA_NUM, con el mismo criterio y los umbrales de UMBRALES_NOM (LFT 504, «a su servicio»; decisión del 17/11/2026).
- **BIPEDESTACION_CENTRO**, por centro (v1.1): «Sí», «No» o «Por determinar».
  - «Sí» si alguna persona con relación vigente y lugar de prestación titular en el centro ocupa un puesto con PUESTO_BIPEDESTACION distinto de «No» (organigrama de Axia RH).
  - «Por determinar» si algún puesto del centro no tiene ese dato (modalidad 2 o puesto sin capturar); la visita de confirmación lo resuelve.
  - Se recalcula con cada evento de alta, baja o cambio de centro y con cada cambio del organigrama.
  - Es un cálculo con datos de Axia RH, no una variable de captura.
  - (v1.2) Solo cuentan las personas que trabajan en el centro (lugar de prestación titular). El personal en instalaciones de clientes no se suma: el diagnóstico no tiene apartado para ellas (N3.1).
- **NOM030_RUTA_PASO** (centro, v1.2): estado de cada paso de la ruta (3.0), con el semáforo único de la línea. Lo leen el tablero, la bandeja y los bloqueos de otras NOMs.
- **NOM030_DX_DISPONIBLE** (centro y área, v1.2): «Sí» cuando el área tiene un diagnóstico firmado vigente o una visita de confirmación cerrada (NOM030_VISITA) que la recorrió; si no, «No». Es lo que bloquea el paso 3 de la NOM-017 («Analiza los riesgos»); el paso 4 de esta ruta se completa solo con el DX firmado.
- **NOM030_PAUSAS_PUESTO** (centro, puesto y tarea, v1.3): pausas del bloque «Tareas de riesgo y pausas» del **DX firmado vigente** (3.5): tarea, tiempo seguido máximo, duración de la pausa y estado. Sin nombres.
- **NOM030_PAUSAS_DX** (centro, v1.3):
  - «No aplica»: ningún puesto del centro tiene tareas de riesgo;
  - «Sí»: el DX firmado vigente trae todos los puestos con tareas de riesgo en «Determinado»;
  - «En proceso»: el bloque ya se empezó, pero el DX no está firmado, alguna fila está «Por determinar» o apareció un puesto que el DX firmado no contempla;
  - «No»: hay puestos con tareas de riesgo y el bloque está vacío, o el DX firmado no imprime el apartado 3.

---

## 2. Catálogo de eventos

| Evento | Lo abre | Disparador | Documento | Firma |
|---|---|---|---|---|
| NOM030_DESIGNACION | RH o AEXIS | Alta del centro; baja o cambio de centro del titular, suplente o enlace; fin del contrato del externo; cambio de modalidad; paso a ≥100 con modalidad Patrón | D-1, D-2 o D-3 | Sección 9.3 |
| NOM030_CUESTIONARIO | RH, AEXIS o el sistema (autodiagnóstico) | Alta del centro; revisión anual; evento del motor (12.3) | Sin documento; forma PERFIL_SST_CENTRO | — |
| NOM030_DIAGNOSTICO | Responsable | Primera vez; revisión anual; «Por revisar» por evento | DX | Responsable y representante; acuses de la comisión |
| NOM030_VISITA | Responsable (AEXIS) | Antes de firmar cada diagnóstico; puede coincidir con un recorrido ordinario de la comisión (NOM-019, P12) | Sin documento propio; sus datos se imprimen en DX | — |
| NOM030_PROGRAMA | Responsable | Diagnóstico confirmado y firmado; vencimiento anual; «Por actualizar» | PR | Responsable y representante; acuses de la comisión |
| NOM030_SEGUIMIENTO | Responsable de ejecución o responsable | Avance de una acción | Sin documento; alimenta IA | — |
| NOM030_RI | Responsable | Alta del centro; cambio de puestos; revisión anual (BP) | RI | Responsable y representante |
| NOM030_RIESGO_GRAVE | Cualquier usuario del centro; reporte por QR de la NOM-019 | Detección de un riesgo grave e inminente | Sin documento; alimenta DX, PR e IA | — |
| NOM030_INFORME | Sistema | Vencimiento de la periodicidad del informe | IA | Responsable y representante |
| NOM030_COMUNICACION | Sistema | Firma de DX o PR; alta de persona en el centro; nueva versión de RI o PR | Acuses de la comisión (bloque en DX y PR); CO-2 | Acuse |

---

## 3. Pantallas

### 3.0 Ruta de implementación y pendientes (v1.2)

La forma, el semáforo y las reglas de experiencia son los de `especificaciones/corrida-1-experiencia-de-axia-noms.md` (secciones 2, 3.3 y 4). Esta especificación adopta la ruta y los pendientes de la NOM-030 que ahí diseñó Cerebro y solo agrega lo de la v1.2. Si una pantalla de esta especificación contradice la corrida en la forma, rige la corrida; en el fondo, rige esta especificación.

**Ruta** (tarjeta «Servicios preventivos · NOM-030»; no aparece en las instalaciones de clientes):

| # | Paso | Qué hace la persona | Se completa con | Bloqueado por |
|---|---|---|---|---|
| 1 | Configura | Modalidad, responsable titular y suplente, medicina del trabajo, alcance del diagnóstico (3.1) | Configuración completa | — |
| 2 | Designa al responsable | Asistente D-1, D-2 o D-3 según la modalidad, con vista previa y firma | Designación vigente | Paso 1 |
| 3 | Responde la aplicabilidad | Cuestionario de una pregunta por pantalla (3.3) | Sin respuestas pendientes | — |
| 4 | Haz el diagnóstico | Captura por área con fotografía, puestos con exámenes (v1.2), visita de confirmación (AEXIS) en el teléfono y firma | DX firmado | Pasos 2 y 3 |
| 5 | Arma el programa | Acciones ya sugeridas por cada aspecto, requisito y examen; responsables y fechas; indicador de cobertura | PR firmado | Paso 4 |
| 6 | Comunica | Envío a la comisión (acuses) y CO-2 al personal | N030-12 en «Cumple» | Paso 5; comisión constituida (NOM-019) |
| 7 | Prepara la respuesta inmediata | Puestos que suspenden y que autorizan la reanudación | RI firmada | Paso 2 |
| 8 | Opera | Seguimiento de acciones, riesgos graves, revisión anual | Recurrente | Paso 5 |
| 9 | Informa | Informe anual con valoración | IA firmado | Primer programa firmado |

El estado de cada paso se expone en NOM030_RUTA_PASO. Para la NOM-017 se expone además NOM030_DX_DISPONIBLE (sección 1), porque su análisis puede empezar con la visita cerrada, antes de la firma del DX. La ficha de trabajo de pie entra como paso o como tarjeta propia, según la diseñe su conversación.

**Tipos de pendiente para la bandeja** (los de la corrida 1, 3.3, más los nuevos):

| Pendiente | Para quién | Se cierra cuando |
|---|---|---|
| Designa al responsable; firma la designación | RH, Dirección, AEXIS | Designación vigente firmada |
| Elige la modalidad de medicina del trabajo | RH, AEXIS | Modalidad guardada |
| Captura el diagnóstico; programa la visita de confirmación; firma el diagnóstico | Responsable, AEXIS | Diagnóstico firmado |
| (v1.2) Indica qué puestos están expuestos para los exámenes que exige una NOM | Responsable, AEXIS | Bloque EXP_* sin filas «Por determinar» |
| (v1.3) Indica las pausas de las tareas de riesgo (solo si el centro tiene puestos con esas tareas) | Responsable, AEXIS | NOM030_PAUSAS_DX = Sí o No aplica |
| (v1.2) Revisa los aspectos que agregó el análisis de equipo de protección | Responsable | Nueva versión del DX firmada |
| Emite o renueva el programa; registra el avance de una acción (responsable de ejecución); valida evidencia | Responsable; responsable de ejecución | Programa vigente; acción concluida |
| Atiende un riesgo grave; autoriza la reanudación | Puestos de RI, responsable | Evento cerrado |
| Firma el informe anual; acusa recibo del diagnóstico y del programa (integrantes de la comisión) | Responsable; integrantes | Firmado; acuse registrado |

Estados vacíos (corrida 1, sección 5): «Informe anual» sin programa firmado dice «Todavía no aplica: se ancla en el primer programa»; «Comunicación» sin documentos firmados dice «Todavía no aplica: primero firma el diagnóstico». Los dos en gris.

### 3.1 Configuración NOM-030 (centro)

- TRAMO030 y TRAMO504 calculados, sin edición.
- **NOM030_MODALIDAD:**
  - Patrón (solo con TRAMO030 = <100) / Interno / Externo / Mixto.
  - Si se elige un responsable de tipo AEXIS, el sistema propone Mixto.
- **NOM030_RESPONSABLE:**
  - selección de RESPONSABLES_NOMS: titular y suplente;
  - en Mixto, además el enlace interno (persona del alta).
- NOM030_CONTRATO_FECHA (Externo o Mixto) y NOM030_APOYO_EXTERNO (Patrón).
- NOM030_DIAGNOSTICO_ALCANCE (Integral / Por área, con tabla de áreas) y NOM030_DIAG_COMPLETO (solo con <100; Sí por omisión; fijo en Sí y sin edición cuando BIPEDESTACION_CENTRO = Sí).
- **CENTRO_MEDICINA_MODALIDAD:**
  - Interna (personal propio / proveedor privado contratado) o Externa (institución pública de seguridad social).
  - Con proveedor privado: razón social, médico responsable y contrato.
  - (v1.2) Nombres de variable de esos campos, que ya existían sin nombre: CENTRO_MEDICINA_SUBTIPO (Personal propio / Proveedor privado; solo con Interna), CENTRO_MEDICINA_PROVEEDOR (razón social), CENTRO_MEDICINA_MEDICO (nombre del médico responsable) y CENTRO_MEDICINA_CONTRATO (archivo). Son configuración NOMs (centro), no datos de Axia RH.
  - (v1.2) **Equivalencia para Axia Compliance** (encargo del 16/12/2026; la registra Axia Plataforma en PL-7): Interna + Personal propio → COMPLIANCE_SERVICIO_MEDICO_TIPO «Personal propio»; Interna + Proveedor privado → «Proveedor privado»; Externa → «Institución pública». Con Proveedor privado, CENTRO_MEDICINA_PROVEEDOR precarga COMPLIANCE_SERVICIO_MEDICO_NOMBRE. Es precarga editable en Axia Compliance; un cambio aquí la avisa allá, sin sobrescribir lo que Compliance ya capturó.
- NOM030_RI_PUESTOS_AUTORIZADOS y NOM030_RI_PUESTOS_AVISO (puestos del organigrama).
- CENTRO_PASST_SAST, CENTRO_RECIBE_CONTRATISTAS y CO2_CONSULTA.

### 3.2 Configuración NOM-030 (empresa)

- RESPONSABLES_NOMS (alta de responsables con evidencias de capacitación).
- Plazos internos, sin valor legal, editables por AEXIS o RH: NOM030_ALERTA_DIAS (30 por omisión), NOM030_DIAS_AJUSTE_TRAMO y NOM030_DIAS_COMUNICACION.

### 3.3 Cuestionario de aplicabilidad (centro)

- Bloques de CUESTIONARIO_APLICABILIDAD (sección 12), con respuestas Sí / No / No sé y evidencia opcional por respuesta.
- **Precarga:** lo que el sistema ya sabe (conteo, turnos, atributos de puesto, teletrabajo, REPSE) se muestra precargado y no se pregunta.
- Si el centro viene del autodiagnóstico, sus respuestas se precargan marcadas «Del autodiagnóstico, por confirmar en la visita» (R13).
- (v1.2; N3.1) En una instalación de cliente, el cuestionario solo trae las preguntas de la NOM-017 (P21 y P06 a P15) sobre lo que hace el personal ahí. Las de la NOM-030 no se preguntan.

### 3.4 Matriz del centro

Tabla de las filas activas, con:
- NOM, numeral, tipo, estado, evidencia, vencimiento y responsable;
- mes de regularización del plan anual (sección 7), si la fila no cumple.

Además:
- Las filas inactivas se ven con su motivo («No aplica: …»).
- Filtros por NOM, estado y tipo.

### 3.5 Diagnóstico

1. **Captura de la Empresa:** condiciones (DX), agentes (AG) y peligros circundantes (PC), con fotografías.
   - Precarga de los hallazgos de las actas de recorrido de la comisión (origen «Recorrido de la comisión»).
   - Precarga de los estudios de terceros (grupo C).
   - Los peligros circundantes se eligen de CATALOGO_PELIGROS_EXTERNOS.
   - **Trabajo de pie (v1.1).** Con BIPEDESTACION_CENTRO = Sí, el sistema crea una fila DX con origen «Puestos de pie (Axia RH)»:
     - área: las áreas de esos puestos;
     - elemento: Proceso;
     - condición: «Puestos que se desempeñan de pie:», seguida de la lista de puestos con su tipo (estática o dinámica) y si tienen asiento en el puesto (PUESTO_ASIENTO_EN_PUESTO);
     - por puesto, los factores de la Quinta, fr. VI (campos BIP_* del evento del diagnóstico): BIP_TIEMPO_PIE (tiempo que permanecen de pie en la jornada), BIP_PISO (tipo de piso o superficie), BIP_ESPACIO (espacio del puesto) y BIP_CALZADO (tipo de calzado). Los captura la Empresa y se confirman en la visita. Cuando el puesto tenga calzado determinado en el análisis firmado de la NOM-017, BIP_CALZADO se precarga de NOM017_CALZADO_PUESTO (v1.2: nombre del dato que expone la NOM-017), editable y marcado «Viene de la NOM-017», sin captura doble;
     - las características físicas de cada persona (también de la fr. VI) **no** se registran en el DX: son datos personales y se atienden con los exámenes médicos (LFT 423, fr. VIII; Sexta, inciso d) y la canalización (Quinta, fr. XI), sin datos de salud en este módulo;
     - riesgo sugerido: «Fatiga y molestias musculoesqueléticas y circulatorias por trabajo de pie prolongado»;
     - prioridad: Media.
     El responsable puede editar la redacción, la prioridad y la evidencia, pero no eliminar la fila mientras BIPEDESTACION_CENTRO = Sí. La lista de puestos se actualiza sola en cada versión.
   - **Análisis de EPP (v1.2; encargo de la NOM-017).** Al firmarse un análisis de riesgos de la NOM-017 (NOM017-AR), cada riesgo con AR_REQUIERE = Sí entra como fila DX con origen «Análisis de EPP» (valor nuevo de DX_ORIGEN):
     - área del riesgo; elemento: el que corresponda del catálogo (por omisión, Proceso);
     - condición: el riesgo del análisis, con los puestos que lo tienen; riesgo: AR_CONSECUENCIA (editable);
     - prioridad sugerida (propuesta): Alta si el uso del EPP es transitorio (T), porque el equipo cubre por ahora un control que falta; Media en los demás casos;
     - evidencia: enlace al NOM017-AR firmado.
     El diagnóstico pasa a «Por revisar». El responsable edita la redacción y la prioridad, pero no elimina la fila mientras el análisis vigente tenga ese riesgo. Si el riesgo ya está en una fila DX del área, el sistema propone ligarlo a ella en lugar de duplicarlo.
   - **Tareas de riesgo y pausas (v1.3; encargo de Axia Compliance del 22/12/2026).** Bloque por puesto y tarea, para que las pausas del reglamento interior de trabajo (art. 11) y de la política de prevención de la fatiga tengan su base en el diagnóstico:
     - PAU_PUESTO (puesto del organigrama del centro); PAU_TAREA: Conducción de vehículos · Maquinaria o equipo que pueda causar una lesión grave · Puesto crítico para la seguridad; PAU_TIEMPO_MAX (minutos seguidos que se permiten sin pausa); PAU_DURACION (minutos mínimos de la pausa); PAU_ESTADO (Determinado / Por determinar); PAU_FUENTE (Organigrama / Axia Compliance / Captura / Visita de confirmación / Propuesta de la comisión);
     - **puestos que se proponen:** los que tienen PUESTO_CRITICO_SEGURIDAD = Sí; con Axia Compliance activa, también los de COMPLIANCE_PF_PUESTOS con su tarea y los de las personas con COMPLIANCE_VH_ROL que incluye «Conduce», mostrados como puestos y sin decir quién. El responsable agrega, quita y confirma. Un puesto puede tener más de una tarea, cada una en su fila;
     - **valores que se proponen:** con Axia Compliance activa, los de COMP-PF (COMPLIANCE_PF_HORAS_CONTINUAS, convertida a minutos, y COMPLIANCE_PF_MINUTOS_CONDUCCION o _MINUTOS_PAUSA). Sin ella, los campos llegan vacíos: la NOM-030 no los fija, así que el sistema no los sugiere como si fueran obligatorios;
     - **más exigente:** si el diagnóstico pide pausas más largas o más frecuentes que COMP-PF, rigen las del diagnóstico (COMP-PF 4.5). Si son menos exigentes, el sistema lo advierte sin bloquear: «La política de prevención de la fatiga pide más; se aplica la política»;
     - **las pausas que coinciden no se suman:** si una persona tiene pausas por varias causas al mismo tiempo, se toma la más larga (COMP-PF 4.2);
     - **impresión:** una sola fila DX con origen «Tareas de riesgo» (valor nuevo de DX_ORIGEN); área: las de esos puestos; elemento: Proceso; condición: «Puestos con tareas que requieren pausas:», seguida de cada puesto con su tarea y «pausa de al menos [PAU_DURACION] minutos por cada [PAU_TIEMPO_MAX] minutos seguidos como máximo» o «por determinar»; riesgo sugerido: «Accidentes por fatiga o pérdida de atención»; prioridad: Media. La redacción y la prioridad son editables;
     - si el centro tiene estos puestos y NOM030_DIAG_COMPLETO = No, el sistema propone cambiarlo a Sí, porque de otro modo la fila no se imprime. El responsable puede mantener No; NOM030_PAUSAS_DX queda entonces en «No»;
     - sin nombres ni avisos de fatiga de nadie: solo puestos.
2. **Requisitos:** se generan de la instancia de la matriz (REQ_* y NA_*). No se capturan.
   - **Teletrabajo (v1.2; encargo de la NOM-037).** Con NOM037_REQUIERE = Sí, las filas de la NOM-037 se imprimen como **una sola fila REQ**: norma NOM-037-STPS-2023; requisito «Condiciones de seguridad y salud en los lugares de teletrabajo»; por qué aplica, «El centro tiene personas en teletrabajo adscritas a él»; estado, el peor de las filas N037 activas del centro; evidencia, «Expediente de teletrabajo (EXP-037)». No se crean filas DX por persona ni por domicilio, y la visita de confirmación no recorre domicilios: el lugar de teletrabajo se verifica en el módulo de la NOM-037.
3. **Exámenes que exige una NOM (v1.2; encargo de Axia Compliance del 15/12/2026).** Bloque del evento del diagnóstico, **sin texto impreso propio** (los modelos no cambian). Por cada fila de MATRIZ_EXAMENES_NOM (sección 8 bis) cuya NOM esté activa en el centro, el responsable indica los puestos expuestos:
   - EXP_EXN (fila del catálogo), EXP_PUESTOS (puestos del organigrama del centro), EXP_ESTADO (Determinado / Por determinar / Sin puestos expuestos) y EXP_FUENTE (Agente del diagnóstico / Captura / Visita de confirmación);
   - **precarga:** si la fila depende de un agente (por ejemplo, ruido), se proponen los puestos de AG_EXPUESTOS del agente; si el agente está «Por determinar», la fila queda «Por determinar»; si depende de una actividad (por ejemplo, trabajos en altura o manejo manual de cargas), se proponen los puestos cuyas actividades lo indiquen y el responsable confirma;
   - se confirma en la visita como cualquier otra fila;
   - el bloque no contiene nombres ni datos de salud: solo puestos.
4. **NOM-035:** se agregan sus resultados agregados si hay evaluación vigente y el grupo alcanza NOM035_GRUPO_MIN.
5. **Estado Preliminar:** se puede imprimir con la leyenda, pero no se firma.
6. **Visita de confirmación (3.6):** el responsable confirma o ajusta cada fila, también las del bloque de exámenes. Cada diferencia con lo declarado crea una fila con origen «Visita de confirmación».
7. **Prioridad** por fila (Alta / Media / Baja) y numeración DX-n.
8. **Firma**, envío a la comisión para acuse y tarea de programa. Al firmar se recalcula MATRIZ_EXAMENES_PUESTO (8 bis).

### 3.6 Visita de confirmación (móvil, con modo sin conexión)

- Se programa en el calendario común. Si coincide con un recorrido ordinario de la comisión (P12), se liga a él (NOM030_VISITA_RECORRIDO) y AEXIS asiste como asesor, sin voto.
- **Lista por área:**
  - filas declaradas por la Empresa;
  - respuestas «No sé» del cuestionario;
  - requisitos «Por determinar»;
  - aspectos del diagnóstico anterior;
  - (v1.2) puestos del bloque de exámenes, sobre todo los «Por determinar»;
  - (v1.3) puestos con tareas de riesgo: si la tarea existe y si las pausas se pueden cumplir.
- **Por punto:** Confirmado / Diferente (con descripción y fotografía) / No se pudo verificar.
- Las fotografías se toman en la aplicación y no se guardan en la galería. Aviso de no fotografiar rostros.
- **Cierre:** fecha, áreas recorridas, personas de AEXIS y del centro que participaron.

### 3.7 Programa

**Editor con tres pestañas:**
- Acciones preventivas y correctivas (ACC_*);
- Salud y adicciones (SAL_*);
- Emergencias (EM_*).

**Precargas:**
- una acción sugerida por cada fila DX, cada requisito distinto de «Cumple» y cada «Por determinar»;
- medidas aceptadas de la comisión, con origen «Comisión»;
- acciones vigentes de ACCIONES_AUTORIDAD_SALUD;
- acciones de emergencia del módulo NOM-002 y de los PC_*;
- ajustes aceptados del último informe, con origen «Informe anual»;
- **trabajo de pie (v1.1):** una acción ligada a la fila DX de trabajo de pie, con origen Diagnóstico, que el responsable puede editar:
  - texto sugerido: «Aplicar y verificar las medidas para el trabajo de pie previstas en las disposiciones de bipedestación (Quinta) y en el reglamento interior de trabajo: asientos o sillas con respaldo en el puesto o en un área de descanso señalizada; descansos periódicos; atención a las características de los puestos (espacio, piso, tiempo de pie y calzado); información al personal sobre los riesgos y las medidas; canalización médica de quien presente molestias, y atención de las fallas de los asientos reportadas por la comisión de seguridad e higiene»;
  - responsable de ejecución sugerido: RH;
  - término sugerido: el que sea anterior entre el fin de vigencia del programa y FECHA_VIGOR_BIPEDESTACION (tabla de plazos), si esta fecha todavía no ha llegado.
- **Acción definitiva del EPP transitorio (v1.2; encargo de la NOM-017).** Cuando en el análisis de la NOM-017 un riesgo se marca con uso T («se va a instalar otra medida; el equipo es mientras tanto»), la NOM-017 crea en línea la acción de control que sustituirá al equipo:
  - se guarda en el borrador de la siguiente versión del programa, con ACC_ORIGEN = Diagnóstico, ACC_DX_REF = la fila DX «Análisis de EPP» de ese riesgo (se liga al firmarse el análisis) y ACC_EPP_REF = la fila del análisis (nuevo);
  - el programa vigente pasa a «Por actualizar»;
  - mientras el análisis vigente tenga ese riesgo con uso T, la acción no se elimina: solo se edita (texto, responsable, fechas);
  - al pasar la acción a «Concluida», el sistema avisa a la NOM-017 para revisar el análisis: el uso T cambia a C o R, o el equipo deja de requerirse. La NOM-030 no cambia el análisis;
  - si la acción pasa a «Vencida», el aviso de acción vencida va también al responsable de la NOM-017, porque el equipo transitorio sigue en uso.
- **Tareas de riesgo y pausas (v1.3).** Una acción ligada a la fila DX «Tareas de riesgo», con origen Diagnóstico, editable:
  - texto sugerido: «Aplicar las pausas que indica el diagnóstico en las tareas de riesgo, organizar los relevos y verificar que se cumplan»;
  - con COMP-PF publicada se agrega «, conforme a la política de prevención de la fatiga»; si además hay puestos de conducción y COMP-VH está publicada, «y a la política de vehículos». COMP-VH no cubre montacargas ni maquinaria: para esos puestos no se cita;
  - responsable de ejecución sugerido: la jefatura del área; término sugerido: el fin de vigencia del programa;
  - evidencia sugerida: «Programa de trabajo con pausas y relevos».
- **Exámenes que exige una NOM (v1.2; encargos de Axia Compliance del 15/12/2026 y de la NOM-037 del 07/12/2026).** Por cada fila del bloque de exámenes del DX (EXP_*) con puestos expuestos, una acción en el apartado 3 (SAL_*), editable:
  - acción sugerida: «Practicar [examen de la fila] a las personas de los puestos [EXP_PUESTOS], incluidas las que están en teletrabajo»;
  - fuente (SAL_FUENTE): «STPS, [NOM] y numeral» de la fila del catálogo; así queda probado el «que dicten las autoridades» del 7.1 b);
  - término: el fin de vigencia del programa; periodicidad: la de la fila, informativa;
  - responsable de ejecución sugerido: RH; evidencia sugerida: «Relación de exámenes practicados por puesto, sin resultados». Con Axia Compliance activa, la evidencia es el avance de sus exámenes periódicos del puesto, como conteo sin nombres (encargo; no bloquea);
  - **teletrabajo (NOM-037, 5.11):** las acciones de exámenes se definen por puesto y alcanzan a todas las personas del puesto adscritas al centro, también las que tienen TELETRABAJO_ACTIVO = Sí. El módulo de la NOM-037 no crea exámenes: remite a estas acciones (fila N037-13).

**Indicador de cobertura:** muestra los aspectos sin acción. Mientras falte alguno, «Emitir» está desactivado. (v1.2) Cuenta también las filas del bloque de exámenes con puestos expuestos.

**Responsables de ejecución:** persona del alta, puesto del organigrama o proveedor (texto, más la persona de la Empresa que lo supervisa).

### 3.8 Seguimiento

- **Bandeja del responsable de ejecución:** solo sus acciones, con fecha de término, evidencia esperada y botón «Registrar avance» (porcentaje, comentario, evidencia).
- **Tablero del responsable de seguridad y salud:** todas las acciones con su estado; validar evidencia; marcar «Concluida».
- Una acción solo llega a «Concluida» con evidencia validada por el responsable. Sin evidencia queda «Declarada sin evidencia».

### 3.9 Riesgo grave e inminente

- **Registro rápido** desde la plataforma o desde el QR de la NOM-019: área, descripción, fotografía, medidas tomadas y si se suspendió la actividad.
- **Aviso inmediato** a NOM030_RI_PUESTOS_AVISO y al responsable, sin esperar a la comisión. Si la persona del puesto tiene turno, el aviso se envía de todos modos: es una emergencia.
- **Reanudación:** solo la autoriza un puesto de NOM030_RI_PUESTOS_AUTORIZADOS, con registro de quién la autorizó y cuándo.
- **Cierre:** el responsable analiza el evento. El sistema crea una fila DX con origen «Riesgo grave» y una acción ACC con el mismo origen.

### 3.10 Informe anual

- Contadores y tablas generados del seguimiento (INF_*, RG_*).
- Campo obligatorio NOM030_INF_VALORACION.
- Ajustes propuestos (AJ_*) que la Empresa acepta o rechaza; los aceptados se vuelven tareas del siguiente diagnóstico o programa.

### 3.11 Comunicación

**Comisión:**
- Envío del DX y del PR firmados a cada integrante vigente de CSH_INTEGRANTES.
- Estado de acuses por integrante.
- Recordatorio a quien no acuse en NOM030_DIAS_COMUNICACION.

**Personas trabajadoras:**
- Envío de CO-2, con la redacción editable de CO2_RIESGOS y CO2_ACCIONES antes de enviar.
- Porcentaje de acuses del centro como indicador de preparación para la entrevista.
- Carga del acuse impreso digitalizado para quien no tenga acceso.

### 3.12 Tablero NOM-030 (RH, Dirección, AEXIS)

Por centro:
- tramo, modalidad y responsable;
- estado del diagnóstico (Preliminar / Confirmado / Por revisar) y del programa (Vigente / Por actualizar / Vencido);
- acciones vencidas, comunicación pendiente y próximos vencimientos;
- filas de la matriz que no cumplen, con su mes del plan anual;
- botón «Expediente de inspección» (EXP-030).

### 3.13 Expediente de inspección (EXP-030)

PDF con el índice y los documentos en el orden de la sección 9.2. Lo pueden generar RH, Dirección y AEXIS.

---

## 4. Estados

### 4.1 Designación
Sin responsable → Vigente → No vigente (baja, cambio, fin del contrato, revocación o renuncia).

Con «Sin responsable», el sistema no permite firmar DX, PR, RI ni IA.

### 4.2 Diagnóstico
Borrador → Preliminar (captura completa, sin visita) → Confirmado (con NOM030_VISITA) → Firmado → Por revisar (evento del motor, riesgo grave, cambio de tramo, ajuste aceptado del informe o vencimiento de la revisión anual) → Superado (nueva versión firmada).

### 4.3 Programa
Borrador → Firmado (vigente) → Por actualizar (cambió el diagnóstico o el catálogo de autoridades) → Vencido (pasó la periodicidad sin nueva versión) → Superado.

### 4.4 Acciones
Programada → En curso → Concluida (con evidencia validada) / Declarada sin evidencia / Vencida. Las «Multianuales» pasan a la versión siguiente con su estado.

Con origen «Comisión», el estado se comparte con CSH_MEDIDA.

### 4.5 Filas de la matriz
No aplica · Por determinar · Pendiente · En curso · Cumple · Declarada sin evidencia · Vencida · Incumplida.

Estos estados son comunes a toda la línea. Una fila solo pasa a «Cumple» con evidencia vigente.

### 4.6 Documentos
Borrador → Pendiente de firma → Firmado → Entregado (acuses) → No vigente.

---

## 5. Validaciones

### 5.1 Designación
1. La modalidad Patrón solo se permite con TRAMO030 = <100. Si el centro pasa a ≥100, D-1 pasa a «No vigente» al firmarse la nueva designación y se abre la alerta de ajuste.
2. D-2 exige un titular con alta activa en el centro.
3. D-3 exige titular y suplente del externo. En Mixto, exige además un enlace con alta activa en el centro.
4. RESPONSABLES_NOMS de tipo Persona trabajadora debe referir a una persona del alta. Con D-2, el sistema pide la constancia de capacitación (N030-16) y avisa si falta, sin bloquear la firma.

### 5.2 Diagnóstico
1. No se firma sin NOM030_VISITA.
2. Cada fila DX lleva prioridad y origen.
3. Si hay agentes sin estudio, AG_ESTADO = «Por determinar». El texto «no aplica» no existe en este apartado.
4. Con TRAMO030 = ≥100, o con NOM030_DIAG_COMPLETO = Sí, se exigen los apartados 3 a 5, aunque sea con la frase de «no se identificaron».
5. (v1.1) Con BIPEDESTACION_CENTRO = Sí, NOM030_DIAG_COMPLETO no puede ser «No» y la fila DX de trabajo de pie es obligatoria.
6. (v1.2) Mientras el análisis vigente de la NOM-017 tenga un riesgo con AR_REQUIERE = Sí, su fila DX «Análisis de EPP» no se elimina.
7. (v1.2) El bloque de exámenes no impide firmar: una fila «Por determinar» se firma así y genera el pendiente del 3.0. Se exige que cada fila tenga estado.
8. (v1.3) El bloque «Tareas de riesgo y pausas» nunca impide firmar. Si hay puestos con esas tareas y el bloque está vacío o con filas «Por determinar», el sistema lo advierte al firmar: «El reglamento interior de trabajo fija las pausas con base en este diagnóstico. Todavía faltan las de [puestos].» La primera parte solo se muestra si el centro usa el reglamento de Axia RH.
9. (v1.3) PAU_ESTADO = Determinado exige PAU_TIEMPO_MAX y PAU_DURACION, los dos enteros mayores que cero.

### 5.3 Programa
1. Cobertura completa: cada aspecto DX, cada requisito no cumplido y cada «Por determinar» tiene al menos una acción.
2. ACC_DX_REF es obligatorio con ACC_ORIGEN = Diagnóstico.
3. Con TRAMO030 = ≥100, todas las acciones llevan responsable de ejecución (ACC, SAL, EM).
4. El responsable de ejecución no puede ser el responsable externo, salvo que NOM030_EJECUCION_EXTERNO = Sí (marca del contrato; No por omisión).
5. La fecha de término debe ser igual o posterior a la de inicio. Si pasa NOM030_PROG_FIN, la acción se marca «Multianual».
6. SAL_FUENTE y EM_FUENTE son obligatorias.
7. NOM030_OPINION_MEDICA_FECHA es obligatoria con CENTRO_MEDICINA_MODALIDAD = Interna.
8. (v1.1) Mientras exista la fila DX de trabajo de pie, su acción no se puede eliminar; solo se edita. La cobertura (regla 1) ya la exige.
9. (v1.2) Una acción con ACC_EPP_REF no se elimina mientras el riesgo siga con uso T en el análisis vigente de la NOM-017.
10. (v1.2) Cada fila del bloque de exámenes con puestos expuestos tiene al menos una acción SAL con su fuente. Las filas «Por determinar» también piden acción (por ejemplo, el estudio que falta), como cualquier «Por determinar».

### 5.4 Respuesta inmediata
- Al menos un puesto en NOM030_RI_PUESTOS_AUTORIZADOS y otro en NOM030_RI_PUESTOS_AVISO, con persona activa en el centro.
- En modalidad Externa o Mixta, ninguno puede ser solo del externo.

### 5.5 Informe
No se firma sin NOM030_INF_VALORACION.

### 5.6 Comunicación
N030-12 pasa a «Cumple» cuando:
- todos los integrantes vigentes de la comisión acusaron recibo del DX y del PR firmados;
- CO-2 se envió a todas las personas del centro.

El porcentaje de acuses de CO-2 es un indicador, no una condición.

---

## 6. Plazos, periodicidades y alertas

### 6.1 Tabla de plazos (con vigencia; la administra AEXIS)

| Clave | Valor vigente | Unidad de cómputo | Fuente | Tipo |
|---|---|---|---|---|
| PERIODICIDAD_NOM030_PROGRAMA | 12 | Meses calendario (C16) | 4.4 y 4.4.1 | Obligación |
| PERIODICIDAD_NOM030_INFORME | 12 | Meses calendario (C16) | 5.7 | Obligación |
| PERIODICIDAD_NOM030_REVISION_DIAG | 12 | Meses calendario (C16) | 5.9 (revisión anual) | Buena práctica |
| PERIODICIDAD_NOM030_REVISION_RI | 12 | Meses calendario (C16) | 5.3 | Buena práctica |
| CONSERVACION_NOM030 | 24 | Meses calendario (C16) | 4.8 y 9.3 | Obligación (mínimo) |
| VIGENCIA_NOM030_DICTAMEN_UV | 24 | Meses calendario (C16) | Capítulo 8 | Estratégica (opcional) |
| PERIODICIDAD_NOM009_EXAMEN (v1.2) | 12 | Meses calendario (C16) | NOM-009-STPS-2011, 14.1 («al menos cada año») | Obligación (máximo) |
| PERIODICIDAD_NOM011_EXAMEN (v1.2) | 12 | Meses calendario (C16) | NOM-011-STPS-2001, 8.6 (exámenes anuales, 85 dB(A) o más) | Obligación |
| PERIODICIDAD_NOM011_AUDIOMETRIA_GUIA (v1.2) | 6 | Meses calendario (C16) | NOM-011-STPS-2001, Guía de referencia I (no obligatoria) | Buena práctica |
| PERIODICIDAD_NOM036_1_EXAMEN (v1.2) | 12 | Meses calendario (C16) | NOM-036-1-STPS-2018, 9.2 b) (seguimiento clínico anual) | Obligación |

(v1.2) Las periodicidades de exámenes las usa MATRIZ_EXAMENES_NOM (8 bis); en las de obligación, la cifra es el **máximo** entre exámenes: el servicio médico puede fijar una menor.

**Plazos internos** (configuración NOMs, empresa), en días naturales y sin valor legal: NOM030_ALERTA_DIAS, NOM030_DIAS_AJUSTE_TRAMO y NOM030_DIAS_COMUNICACION. Todo plazo en días, de la norma, de la ley o interno, se cuenta en días naturales (C23).

**Fecha con vigencia (v1.1):** FECHA_VIGOR_BIPEDESTACION, plataforma, 03/03/2027 (disposiciones de bipedestación, DOF 03/12/2026, Transitorio Primero; cotejado). Solo se usa para sugerir el término de la acción de trabajo de pie; no se imprime en los textos.

La NOM-030 no fija plazos en días.

### 6.2 Regla de mes calendario (C16)

Es la misma regla de la NOM-019 (especificación NOM-019, 6.2). Para una periodicidad de N meses con ancla en una fecha del mes M:
- **Vencimiento:** el último día del mes M + N.
- **Día exacto:** la misma fecha del mes M + N, o el último día del mes si ese día no existe. Ese día sale el aviso «vence hoy contado por días».

| Periodicidad | Ancla |
|---|---|
| Programa | Fecha de firma del programa vigente |
| Informe | Fecha de firma del último informe. El primero se ancla en la firma del primer programa |
| Revisión del diagnóstico | Fecha de firma del diagnóstico vigente |
| Revisión de RI | Fecha de firma de la RI vigente |
| Conservación | Fecha de cada documento |
| Dictamen de unidad de verificación | Fecha del dictamen |

**Fecha que se imprime en el programa (aprobada por el usuario el 02/12/2026, provisional).** NOM030_PROG_FIN = día anterior a la fecha aniversario de NOM030_PROG_INICIO.
- La vigencia impresa nunca rebasa el año contado por días, que es lo que revisará un inspector.
- El estado «Vencido» y los avisos siguen la regla de mes calendario: el aviso del día exacto cae el día siguiente a la fecha impresa.

### 6.3 Avisos

| Qué | Cuándo | A quién |
|---|---|---|
| Centro sin responsable | Inmediato; cada semana hasta designar | RH, Dirección, AEXIS |
| Cambio de TRAMO030 a ≥100 o de TRAMO504 de rango | Inmediato; a la mitad de NOM030_DIAS_AJUSTE_TRAMO; al vencer | RH, Dirección, AEXIS, responsable |
| Diagnóstico Preliminar sin visita | Al completar la captura; cada semana | AEXIS, RH |
| Diagnóstico «Por revisar» | Inmediato | Responsable, AEXIS |
| Revisión anual del diagnóstico (BP) | NOM030_ALERTA_DIAS antes; al iniciar el mes de vencimiento; día exacto | Responsable, AEXIS |
| Programa | NOM030_ALERTA_DIAS antes; al iniciar el mes de vencimiento; día exacto; cada mes si se vence | Responsable, RH, Dirección, AEXIS |
| Acción por vencer o vencida | Siete días antes del término (configurable en la plataforma); al vencer; cada semana mientras siga vencida | Responsable de ejecución; responsable de seguridad y salud |
| Informe anual | Igual que el programa | Responsable, AEXIS |
| Comunicación pendiente | Al vencer NOM030_DIAS_COMUNICACION sin todos los acuses de la comisión | Responsable, RH |
| Riesgo grave e inminente | Inmediato, sin restricción de turno | NOM030_RI_PUESTOS_AVISO, responsable, AEXIS |
| Riesgo grave sin reanudación autorizada ni cierre | Cada día | Responsable, RH |
| Medicina del trabajo sin modalidad | Inmediato | RH, AEXIS |
| Contratista sin evidencia (N030-25) | Antes del inicio de los trabajos | RH |
| (v1.2) Análisis de EPP firmado: DX «Por revisar» | Inmediato | Responsable, AEXIS |
| (v1.2) Acción con ACC_EPP_REF concluida o vencida | Al concluir; al vencer y cada semana mientras siga vencida | Responsable de la NOM-017 (además de los avisos de acción de la fila anterior) |
| (v1.2) Bloque de exámenes con filas «Por determinar» | Al firmar el DX; cada mes mientras sigan así | Responsable, AEXIS |

Los avisos a personas trabajadoras se envían dentro de su turno (regla de la plataforma), salvo el de riesgo grave.

---

## 7. Plan anual de cumplimiento (encargo del 02/12/2026)

El plan es común a todo el software y lo diseña Axia Plataforma. Esta sección define qué aporta la NOM-030, que además es la dueña de la matriz.

### 7.1 Reglas

1. Entran al plan las filas de la instancia de la matriz del centro (de **cualquier** NOM) en estado Pendiente, Por determinar, Vencida, Incumplida o Declarada sin evidencia, y los ajustes por cambio de TRAMO030 y TRAMO504.
2. **No entran:**
   - las acciones del programa: tienen sus propias fechas en el programa y se reprograman ahí o en el informe anual (nueva fecha propuesta);
   - las periodicidades que se cumplen a tiempo.
3. El cliente elige libremente el mes de regularización de cada pendiente (MATRIZ_MES_REGULARIZACION, por fila de la instancia).
4. Si el mes elegido rebasa la referencia de la tabla 7.2, el sistema advierte sin bloquear: «El mes elegido rebasa el plazo que fija la norma; mientras tanto hay incumplimiento sancionable».
5. El plan no cambia el estado de la fila ni detiene los avisos. La fila solo pasa a «Cumple» con evidencia vigente.
6. El plan es interno: no se imprime en ningún documento de la NOM-030 ni en EXP-030.
7. Para las filas de otras NOMs, la referencia de la advertencia la define cada módulo (NOM-019, sección 7.2). Si un módulo no existe todavía, la referencia es «vigente: cualquier mes genera la advertencia».

### 7.2 Pendientes de la NOM-030 y referencia para la advertencia

| Fila | Pendiente | Referencia para advertir |
|---|---|---|
| N030-01 | Centro sin responsable | Vigente desde el evento: cualquier mes genera la advertencia |
| N030-04 / N030-05 | Centro sin diagnóstico | Vigente: cualquier mes genera la advertencia. La revisión anual (BP) no genera advertencia |
| N030-06 | Programa inexistente o vencido | Vencimiento por mes calendario (6.2). Sin programa: vigente |
| N030-07 | Acciones sin responsable al pasar a ≥100 | La NOM no fija plazo; se advierte contra el interno NOM030_DIAS_AJUSTE_TRAMO desde el cambio de tramo |
| Ajuste de TRAMO030 | Designar a otro responsable si era el patrón; diagnóstico completo; responsables por acción | Igual que N030-07 |
| N030-10 | Sin procedimiento de respuesta inmediata | Vigente |
| N030-12 | Comunicación pendiente | La NOM no fija plazo; se advierte contra el interno NOM030_DIAS_COMUNICACION |
| N030-14 | Informe vencido | Vencimiento por mes calendario |
| N030-16 | Responsable interno sin capacitación | Vigente |
| N030-21 | Sin modalidad de medicina del trabajo | Vigente |
| N030-22 | Botiquín o personal adiestrado | Vigente |
| N030-23 / ajuste de TRAMO504 | Enfermería, hospital o convenio (LFT 504, fr. II a IV) | La LFT no fija plazo; se advierte contra NOM030_DIAS_AJUSTE_TRAMO desde el cambio |
| N030-25 | Contratista sin evidencia | Fecha de inicio de los trabajos del contratista. (v1.2) Con la NOM-017 activa en el centro, la evidencia es la de la NOM-017 (sección 11) |
| N030-19, N030-20, N030-26 | Opcionales o estratégicas | No entran al plan |

---

## 8. Integraciones

| Con | Qué recibe la NOM-030 | Qué entrega |
|---|---|---|
| Axia RH | CENTRO_PLANTILLA_NUM, PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL (bajas y cambios de centro), CT_DOMICILIO y lugar de tipo «Instalación de cliente» (v1.2, N3.1), organigrama (puestos, áreas y actividades), alta (persona, turno, contacto, TELETRABAJO_ACTIVO), INC-1 | Nada que capturar en Axia RH |
| NOM-019 | CSH_INTEGRANTES (derivan CSH_INTEGRANTE_NOMBRE, CSH_INTEGRANTE_REPRESENTACION y CSH_CONSTITUIDA); hallazgos de las actas de recorrido (insumo del inciso a); medidas «Aceptada» o «Alternativa» (CSH_MEDIDA), que crean ACC con origen «Comisión» y comparten estado; reportes QR de riesgo grave | NOM030_DIAG_FECHA; aspectos del diagnóstico por área para la lista del recorrido; NOM030_RI_PUESTOS_AVISO; acuses de la comisión dentro de DX y PR; ligas visita–recorrido (P12). (v1.3) Una propuesta de la comisión sobre pausas o rotaciones llega como CSH_MEDIDA, igual que las demás; si se acepta, el sistema propone actualizar el bloque de tareas de riesgo |
| NOM-035 | NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, distribución por nivel del centro (NOM035_NIVEL, NOM035_PROPORCION) con NOM035_GRUPO_MIN; NOM035_PROGRAMA_VIGENTE y NOM035_PROGRAMA_FECHA | Nada. El responsable de la NOM-030 nunca ve datos individuales |
| NOM-002 (por diseñar) | Plan de atención a emergencias y directorio del centro (los cita RI); acciones de emergencia para EM_* | Peligros circundantes (PC_*) |
| NOM-017 (v1.2, encargo del 06/12/2026; C25) | Al firmarse NOM017-AR: aspectos con DX_ORIGEN «Análisis de EPP» (DX «Por revisar»); acciones definitivas creadas en línea para el uso T (ACC_EPP_REF); NOM017_CALZADO_PUESTO, que precarga BIP_CALZADO; NOM017_CT y NOM017_SV como evidencia de N030-25 | NOM030_DX_DISPONIBLE (bloquea su paso 3); NOM030_RESPONSABLE (bloquea su paso 4); DX_* y AG_* del área para precargar su análisis; NOM030_VISITA; puestos de pie con BIP_*; aviso de acción concluida o vencida con ACC_EPP_REF; acciones del programa que determinan EPP |
| Grupo C | Filas de la matriz y estudios de terceros | Acciones del programa que determinan estudios |
| Autodiagnóstico | AUTODIAG_RESPUESTAS → PERFIL_SST_CENTRO e instancia de la matriz (nada entra como «Cumple», R13) | — |
| Ficha de trabajo de pie (v1.1; por diseñar en su conversación) | De Axia RH, por la ficha: PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO, HAY_BIPEDESTACION | **Punto 1:** NOM030_BIPEDESTACION_DX_PR = Sí cuando el DX y el PR vigentes están firmados y contienen la fila de trabajo de pie y su acción; con eso la ficha da el punto por cumplido, sin captura doble. **Punto 4:** NOM030_DESTINO_CANALIZACION, el destino de la canalización médica según CENTRO_MEDICINA_MODALIDAD (servicio médico del centro, propio o del proveedor contratado, o la institución pública de seguridad social); sin datos de salud |
| NOM-037 (v1.2, encargo del 07/12/2026) | NOM037_REQUIERE y estado de las filas N037 | Fila única «Teletrabajo» en los requisitos del DX (3.5); acciones de exámenes que alcanzan a las personas en teletrabajo (3.7), evidencia de N037-13 en lo que toca a exámenes |
| Axia Compliance | COMPLIANCE_POLITICA_ADICCIONES (atendido el 15/12/2026: Sí cuando COMP-EM tiene versión vigente emitida y comunicada); (v1.2, encargo, no bloquea) avance de sus exámenes periódicos por puesto, como conteo sin nombres | Remisión en el apartado 3 de PR. (v1.2) MATRIZ_EXAMENES_PUESTO y NOM030_EM_PERIODICIDAD_PUESTO para precargar COMPLIANCE_EM_PERIODICIDAD (8 bis); equivalencia de CENTRO_MEDICINA_MODALIDAD con COMPLIANCE_SERVICIO_MEDICO_TIPO y precarga de COMPLIANCE_SERVICIO_MEDICO_NOMBRE (3.1). (v1.3) NOM030_PAUSAS_PUESTO y NOM030_PAUSAS_DX para precargar COMPLIANCE_PF_DIAGNOSTICO (ver abajo) |
| Axia CYA | Constancias de capacitación del responsable interno, suplente y enlace (4.7) | Asignación del curso al designar (encargo) |
| Axia Plataforma | Firma electrónica, perfiles, notificaciones, calendario común, membrete, plan anual, bitácora | Tipos de documento y firmantes (9.3); (v1.2) catálogo MATRIZ_EXAMENES_NOM y equivalencia de PL-7 |

**Pausas y COMPLIANCE_PF_DIAGNOSTICO (v1.3).** Esa variable es de Axia Compliance y es por empresa; este módulo solo la precarga y Axia Compliance puede corregirla:
- «Sí», cuando todos los centros con tareas de riesgo tienen NOM030_PAUSAS_DX = Sí; con la fecha del DX firmado más reciente entre ellos y el enlace a cada uno;
- «En proceso», cuando al menos un centro está en «Sí» o «En proceso» y no se cumple lo anterior;
- «No», cuando ninguno lo ha empezado;
- sin precarga, cuando ningún centro tiene tareas de riesgo.
- (25/12/2026) Los centros con NOM030_PAUSAS_DX = No aplica no cuentan en ninguno de esos valores.
- (25/12/2026) Si Axia Compliance corrigió el valor, la precarga no lo sobrescribe: Axia Compliance muestra la diferencia y pregunta. Sin corrección, el valor se actualiza solo.

COMP-PF y COMP-VH vigentes se pueden citar como medidas preventivas de esas tareas (3.7). Citar la política no sustituye el registro de las pausas en el diagnóstico.

**INC-1 para las pruebas por accidente (respuesta al encargo de Axia Compliance del 16/12/2026).** El aviso de accidente INC-1 **no es de Axia NOMs: es de Axia RH** (módulo de permisos y licencias), igual que se resolvió para la DNC de Axia CYA (decisión del usuario del 06/12/2026; `interfaz-con-axia-cya.md`, sección 2). La NOM-030 solo lo lee (revalidación del motor, 12.3) y la NOM-019 abre con él su investigación, sin copiar datos sensibles. Por eso:
- Axia Compliance debe leer INC-1 directamente de Axia RH; el Cerebro redirige esa parte del encargo a Axia RH.
- Axia NOMs no expone las personas que intervinieron en un accidente: la investigación de la comisión (CSH_INVESTIGACION) no se comparte para fines disciplinarios ni de pruebas. Que la comisión cree una prueba de alcohol y drogas es decisión de Axia Compliance y no cambia nada en este módulo.
- Los eventos de riesgo grave de la NOM-030 (NOM030_RIESGO_GRAVE) no registran personas, así que tampoco sirven de origen de una prueba.

---

## 8 bis. Exámenes médicos que exigen las NOMs, por puesto (v1.2; encargos de Axia Compliance del 15/12/2026 y del 16/12/2026)

La NOM-030 es la dueña de la matriz de obligaciones, así que aquí vive la relación entre cada NOM y los exámenes médicos que exige. Tiene la misma forma que MATRIZ_CAPACITACION_NOM (`interfaz-con-axia-cya.md`, sección 1).

**Lo que la NOM-030 no hace:** no programa exámenes, no registra resultados ni aptitudes y no ve datos de salud (sección 10). Los exámenes por persona los lleva Axia Compliance (COMP-EM, COMP-EA) o, sin Axia Compliance, el servicio médico fuera de la plataforma. Aquí solo se dice **qué exámenes exige una NOM a qué puestos y con qué periodicidad**.

### 8 bis.1 Catálogo MATRIZ_EXAMENES_NOM (plataforma, con versión y vigencia; lo administra AEXIS)

| Campo | Regla |
|---|---|
| EXN_ID | `EXN-<NOM>-<nn>`; estable: no cambia entre versiones ni se reutiliza |
| EXN_NOM, EXN_NUMERAL | Solo numerales cotejados |
| EXN_FILA_ID | Fila de MATRIZ_OBLIGACIONES que acredita (cuando exista) |
| EXN_POBLACION | Texto: a quiénes aplica según la norma |
| EXN_DISPARADOR | Agente (AG_AGENTE del catálogo) o actividad (respuesta del cuestionario); determina la precarga del bloque de exámenes del DX |
| EXN_EXAMEN | Texto: qué examen (sin pruebas que la norma no pida) |
| EXN_MOMENTO | Inicial · Periódico · Inicial y periódico |
| EXN_PERIODICIDAD | Clave de la tabla de plazos (6.1), o «Sin periodicidad en la norma» |
| EXN_TIPO | Obligación (NOM) / Buena práctica |
| EXN_VERIFICACION | «Cotejado [fecha] [fuente]». **Sin cotejo no se carga la fila** |
| EXN_VIGENCIA_DESDE / HASTA | Vigencia de la fila |

**Carga inicial (cotejada el 18/12/2026; ver la nota de cotejo al principio):**

| EXN_ID | NOM y numeral | Población | Disparador | Examen | Momento | Periodicidad | Tipo |
|---|---|---|---|---|---|---|---|
| EXN-009-01 | NOM-009-STPS-2011, 5.10 y 14.1 | Personas que realizarán trabajos en altura | Actividad: trabajos en altura | Exámenes médicos para trabajos en altura | Inicial y periódico | PERIODICIDAD_NOM009_EXAMEN | Obligación |
| EXN-011-01 | NOM-011-STPS-2001, 5.7 y 8.6 | Personas expuestas a 85 dB(A) o más | Agente: ruido | Exámenes médicos específicos (vigilancia de la salud auditiva) | Periódico | PERIODICIDAD_NOM011_EXAMEN | Obligación |
| EXN-011-02 | NOM-011-STPS-2001, Guía de referencia I | Las mismas | Agente: ruido | Audiometría inicial de referencia y de seguimiento | Inicial y periódico | PERIODICIDAD_NOM011_AUDIOMETRIA_GUIA | Buena práctica |
| EXN-036-01 | NOM-036-1-STPS-2018, 5.3 y 9.2 a) y b) | Personal ocupacionalmente expuesto al manejo manual de cargas | Actividad: manejo manual de cargas | Exámenes médicos iniciales y seguimiento clínico | Inicial y periódico | PERIODICIDAD_NOM036_1_EXAMEN | Obligación |

**Por cargar cuando se coteje cada NOM** (sin numerales aquí, porque no están cotejados): NOM-010, NOM-012, NOM-013, NOM-014, NOM-015, NOM-024 y cualquier otra de los grupos B y C que exija exámenes. Cada conversación que diseñe una NOM entrega sus filas EXN con su especificación, como las de MATRIZ_CAPACITACION_NOM.

### 8 bis.2 Lo que se expone

- **MATRIZ_EXAMENES_PUESTO** (derivada, por centro y puesto): las filas EXN que le corresponden según el bloque de exámenes del **DX firmado vigente**, con su estado (Determinado / Por determinar), su periodicidad y el número de personas del puesto adscritas al centro, incluidas las de teletrabajo. **Sin nombres.** Se recalcula al firmarse cada DX y con cada nueva versión del catálogo.
- **NOM030_EM_PERIODICIDAD_PUESTO** (derivada, por puesto, nivel empresa): la que precarga COMPLIANCE_EM_PERIODICIDAD, que es por puesto.
  - Valor: la periodicidad **más corta**, en meses, entre las filas de **obligación** con periodicidad que alcanzan al puesto en cualquier centro.
  - Si el puesto solo tiene filas sin periodicidad en la norma: «Sin periodicidad fijada por las NOMs; la define el servicio médico».
  - Si no tiene filas: vacío (no hay precarga).
  - Las filas de buena práctica no entran a la precarga (decisión del usuario del 18/12/2026): se muestran a Axia Compliance como información, marcadas «Recomendación, no obligación».
  - Si alguna fila del puesto está «Por determinar», se marca así para que Compliance avise.
- **Recomendación para Axia Compliance (no se decide aquí):** que el sistema advierta, sin bloquear, si el servicio médico captura una periodicidad más larga que NOM030_EM_PERIODICIDAD_PUESTO, porque la norma fija un máximo.

### 8 bis.3 Casos de borde

- **Instalación de cliente (N3.1):** no tiene DX de la NOM-030. Si el puesto también existe en un centro de la Empresa, la precarga por puesto ya lo cubre. Si el puesto solo existe en instalaciones de clientes, no hay precarga: el servicio médico la captura con la información de riesgos que dé el cliente (la misma que usa el análisis de la NOM-017 de la instalación).
- **Centro sin DX firmado:** no hay precarga; Compliance usa su regla («el servicio médico captura la periodicidad»).
- **Cambio de catálogo** (por ejemplo, la modificación de la NOM-011): la fila se versiona con vigencia; el DX vigente pasa a «Por revisar» si la fila nueva cambia la población o el disparador, y se avisa a Compliance del cambio de periodicidad.

---

## 9. Documentos

### 9.1 Catálogo

| Clave | Documento | Variantes | Se genera | Membrete | Conservación |
|---|---|---|---|---|---|
| NOM030-D1 | Constancia de asunción por la Empresa | Con o sin apoyo externo | NOM030_DESIGNACION | No | Mientras esté vigente y CONSERVACION_NOM030 después |
| NOM030-D2 | Nombramiento de responsable interno | Con o sin suplente | NOM030_DESIGNACION | No | Igual |
| NOM030-D3 | Designación de responsable externo | Externo / Mixto | NOM030_DESIGNACION | No | Igual |
| NOM030-DX | Diagnóstico | Por tramo y NOM030_DIAG_COMPLETO; integral / por área | NOM030_DIAGNOSTICO | No | Igual |
| NOM030-PR | Programa | Con o sin remisión a la NOM-035 | NOM030_PROGRAMA | No | Igual |
| NOM030-RI | Respuesta inmediata | — | NOM030_RI | No | Igual |
| NOM030-IA | Informe anual | Con o sin riesgos graves | NOM030_INFORME | **AEXIS_MEMBRETE** solo si el titular del responsable es de tipo AEXIS (C15); versión guardada en NOM030_IA_MEMBRETE_VERSION | CONSERVACION_NOM030 |
| NOM030-CO2 | Comunicado a las personas trabajadoras | Mixto / otra modalidad | NOM030_COMUNICACION | No | CONSERVACION_NOM030, con sus acuses |
| EXP-030 | Índice del expediente | — | A petición | No | No se conserva; se genera cada vez |

La conservación es mínima. El sistema no borra automáticamente: marca «Conservación cumplida» y deja la depuración a decisión de la Empresa. Todas las versiones de DX y PR se conservan mientras exista el centro (recomendación del diseño).

### 9.2 Orden de EXP-030 (orden de revisión del 9.2 de la NOM)

1. Designación vigente (D-1, D-2 o D-3).
2. Diagnóstico vigente con su bloque de acuses.
3. Programa vigente con su bloque de acuses.
4. Constancia de envío de CO-2 y relación de acuses.
5. Registro de seguimiento por acción (reporte de avance).
6. Informe anual vigente.
7. Constancias de capacitación del personal de los servicios preventivos.
8. Procedimiento RI.
9. Versiones anteriores dentro de CONSERVACION_NOM030.
10. Si los hay: reconocimiento PASST o acreditación SAST; dictamen de unidad de verificación.

Ningún documento del expediente cita a la autoridad por variable. Si hace falta, se usa el texto fijo «la Inspección del Trabajo competente» (registro, sección 2).

### 9.3 Firmas (encargo a Axia Plataforma, firma electrónica)

| Clave | Firmantes | Nota |
|---|---|---|
| NOM030-D1 | Representante | Ya en la sección 11 de la especificación de firma |
| NOM030-D2 | Representante; titular; **suplente, si lo hay** | Agregar el suplente (encargo) |
| NOM030-D3 | Representante; titular del externo; **enlace interno en modalidad Mixta** | Agregar el enlace (encargo). Si el externo es AEXIS, su titular es usuario verificado de la plataforma y firma con FES; otro externo firma con e.firma o de forma autógrafa |
| NOM030-DX, NOM030-PR, NOM030-RI, NOM030-IA | Responsable (titular, o suplente en su ausencia) y representante | Nuevos (encargo). Con modalidad Patrón, el representante firma una sola vez en ambas calidades |
| Bloque de acuses de DX y PR | Integrantes vigentes de la comisión (acuse, no firma) | Se imprime como hoja final sin alterar el contenido sellado |
| NOM030-CO2 | Acuse de cada persona; impreso digitalizado como respaldo | — |

Si un firmante firma de forma autógrafa, el documento completo se firma así: un documento no mezcla firma electrónica y autógrafa (regla propuesta en la plataforma).

---

## 10. Privacidad y accesos

| Perfil | Ve | Hace |
|---|---|---|
| Administración AEXIS / Consultoría AEXIS | Todo el módulo de sus clientes | Configura, captura, visita, elabora, firma como responsable cuando lo es |
| RH (Empresa) | Todo el módulo del centro | Configura, captura, envía comunicaciones, genera EXP-030 |
| Dirección (Empresa) | Tablero, documentos, matriz, plan anual | Firma como representante; aprueba el programa; elige meses del plan |
| Responsable de la NOM-030 (titular o suplente; interno o de un externo distinto de AEXIS) | Configuración NOM-030, cuestionario, matriz, diagnóstico, programa, seguimiento, riesgos graves, informe y agregados de la NOM-035 del centro | Elabora y firma DX, PR, RI e IA; valida evidencia |
| Enlace interno (Mixto) | Igual que el responsable, sin firmar DX, PR ni IA | Coordina la ejecución, registra riesgos graves, acompaña la visita |
| Responsable de ejecución | Solo sus acciones | Registra avance y evidencia |
| INTEGRANTE_CSH | DX y PR vigentes del centro | Acusa recibo y deja observaciones |
| Puestos de RI | Eventos de riesgo grave del centro | Suspende y autoriza la reanudación |
| Persona trabajadora | CO-2 y RI | Acusa recibo; reporta riesgos (QR de la NOM-019) |
| Axia Compliance (lectura entre líneas, v1.2) | MATRIZ_EXAMENES_PUESTO y NOM030_EM_PERIODICIDAD_PUESTO, sin nombres; CENTRO_MEDICINA_MODALIDAD con su subtipo y proveedor; (v1.3) NOM030_PAUSAS_PUESTO y NOM030_PAUSAS_DX, sin nombres | Nada en este módulo |

**Ningún perfil de este módulo ve:** expediente clínico, resultados individuales de exámenes ni de la NOM-035, salarios ni expediente laboral.
- La opinión médica del RFSST 49, fr. II es sobre programas, no sobre personas, así que no es dato sensible.
- Los eventos de riesgo grave no registran datos de salud de personas lesionadas: remiten a INC-1.
- Los accesos al módulo quedan en la bitácora de la plataforma.

---

## 11. Matriz de obligaciones (carga inicial de la NOM-030)

Estructura de MATRIZ_OBLIGACIONES: registro, sección 2, y «NOM-030 - Diagnóstico y diseño», 4.1. Campos: FILA_ID, NOM_CLAVE, NUMERAL, FUENTE, CORRELATIVOS, TIPO, TEXTO_CORTO, CONDICION, RESPONSABLE_ROL, PERIODICIDAD, PLAZO (clave de la tabla 6.1), DISPARADOR, EVIDENCIA, ELABORA_VALIDA, VERIFICACION, CONSERVACION, ALERTA, OBLIGATORIA_P6 (marca para las respuestas a medidas de la NOM-019) y VIGENCIA_DESDE/HASTA.

La instancia por centro agrega: ESTADO, EVIDENCIAS, FECHAS, RESPONSABLE_ASIGNADO, BITACORA y MATRIZ_MES_REGULARIZACION.

Las filas N030-01 a N030-26 son las de «NOM-030 - Diagnóstico y diseño», 4.3, con estos cambios:

| Fila | Cambio |
|---|---|
| N030-04 | Revisión: PERIODICIDAD_NOM030_REVISION_DIAG por mes calendario (BP); el estado obligatorio depende de que exista un diagnóstico firmado |
| N030-06 | PERIODICIDAD_NOM030_PROGRAMA por mes calendario; alerta con NOM030_ALERTA_DIAS y el día exacto |
| N030-10 | Revisión: PERIODICIDAD_NOM030_REVISION_RI (BP) |
| N030-12 | Evidencia: bloque de acuses de la comisión en DX y PR, y acuses CO-2 (ya no hay acta) |
| N030-14 | PERIODICIDAD_NOM030_INFORME por mes calendario |
| N030-17 | CONSERVACION_NOM030 por mes calendario |
| N030-20 | VIGENCIA_NOM030_DICTAMEN_UV por mes calendario |
| N030-21 | Modalidades: Interna (personal propio o proveedor privado) / Externa (institución pública de seguridad social); con Interna se activan las fr. II, III y VI del RFSST 49 |
| N030-23 | Condición: TRAMO504 (por empresa) |
| N030-01, N030-07, N030-10, N030-25 | OBLIGATORIA_P6 = Sí |
| N030-25 (v1.2) | Evidencia por contratista: con la NOM-017 activa en el centro, NOM017-CT acusada por el contratista (comunicación de riesgos y equipo) y NOM017-SV del periodo de sus trabajos (supervisión); con las dos, «Cumple» para ese contrato. Sin la NOM-017 en el centro, la evidencia se carga como hasta ahora. No hay doble captura |
| Todas (v1.2; N3.1) | Ninguna fila N030 se instancia en una instalación de cliente |

---

## 12. Motor de aplicabilidad

### 12.1 Catálogo
- CUESTIONARIO_APLICABILIDAD = bloque 1 de BANCO_AUTODIAGNOSTICO (registro, sección 2). Cada pregunta indica las NOMs y filas que activa y su regla.
- Los umbrales salen de UMBRALES_NOM.
- Lo que sabe Axia RH no se pregunta.
- (v1.2; N3.1) En las instalaciones de clientes, la NOM-030 no entra al motor: solo se activan las filas de la NOM-017 (P21 y P06 a P15).
- Bloques: procesos y maquinaria; sustancias; agentes físicos; EPP (derivado de las acciones); personas; organización; entorno («NOM-030 - Diagnóstico y diseño», 4.2).

### 12.2 Reglas
- Las NOMs del grupo A se activan siempre; las de los grupos B y C, por respuesta.
- «No sé» deja la NOM o la fila en «Por determinar», con alerta al responsable; nunca equivale a «No aplica».
- Cada «No» guarda quién respondió y cuándo.
- Desde el autodiagnóstico, nada entra como «Cumple»: queda «Declarada sin evidencia» o «Por determinar» hasta la visita (R13).

### 12.3 Revalidación
- Con cada revisión anual del diagnóstico.
- **Por evento:** cambio de domicilio del centro; alta de un proceso, maquinaria o sustancia; riesgo grave; INC-1; cambio de TRAMO030; nueva versión de una fila del catálogo; (v1.1) cambio de BIPEDESTACION_CENTRO o de la lista de puestos de pie del centro; (v1.2) firma de un análisis de riesgos de la NOM-017 del centro; nueva versión de una fila de MATRIZ_EXAMENES_NOM que cambie su población o disparador; cambio de puesto o de actividades en el organigrama que toque el bloque de exámenes; (v1.3) puesto nuevo del centro con tareas de riesgo, o que deja de tenerlas. Un cambio en los valores de COMP-PF no pone el diagnóstico en «Por revisar»: solo se muestra la comparación.

Cualquier cambio de respuesta pone el diagnóstico en «Por revisar».

### 12.4 Salida
- Filas activas e inactivas de la instancia.
- Tramos de cada NOM.
- REQ_* y NA_* del diagnóstico.
- Lista de NOMs activas para CSH_PUNTOS_VERIFICACION (NOM-019).

---

## 13. Diccionario de variables

### 13.1 Reutilizadas (Axia RH, base común y plataforma)
PATRON_RAZON_SOCIAL, PATRON_TIPO_PERSONA, REP_NOMBRE, PUESTO_BIPEDESTACION, PUESTO_ASIENTO_EN_PUESTO (v1.1), CENTRO_NOMBRE, CENTRO_DOMICILIO, CENTRO_PLANTILLA_NUM, PLANTILLA_NUM, PERSONA_CENTRO_HISTORIAL, PUESTO, AREA, JORNADA_ID, TRAB_NOMBRE, TRAB_EMAIL, TRAB_TELEFONO, TELETRABAJO, INC-1, LUGAR_FIRMA, FECHA_FIRMA, AEXIS_MEMBRETE, UMBRALES_NOM.

(v1.2) Además: CT_DOMICILIO y REPSE_LUGAR_TIPO (centro de adscripción e instalación de cliente, N3.1), TELETRABAJO_ACTIVO (personas en teletrabajo) y ACTIVIDADES_PRINCIPALES (precarga del bloque de exámenes), de Axia RH. No se pide ninguna variable nueva a Axia RH.

(v1.3) Además: PUESTO_CRITICO_SEGURIDAD, del organigrama de Axia RH.

No se usa AUTORIDAD_INSPECCION.

### 13.2 De otras líneas y módulos
- RESPONSABLES_NOMS y MATRIZ_OBLIGACIONES (comunes).
- CSH_INTEGRANTES, CSH_MEDIDA y CSH_RECORRIDO (NOM-019).
- NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, NOM035_NIVEL, NOM035_PROPORCION, NOM035_GRUPO_MIN, NOM035_PROGRAMA_VIGENTE y NOM035_PROGRAMA_FECHA (NOM-035).
- BANCO_AUTODIAGNOSTICO y AUTODIAG_RESPUESTAS (autodiagnóstico).
- COMPLIANCE_POLITICA_ADICCIONES (Axia Compliance; definida el 15/12/2026).
- (v1.2) NOM017_CALZADO_PUESTO, NOM017-AR (AR_REQUIERE, AR_CONSECUENCIA, uso T/C/R), NOM017_CT y NOM017_SV (NOM-017).
- (v1.2) NOM037_REQUIERE y estado de las filas N037 (NOM-037).
- (v1.3) De Axia Compliance: COMPLIANCE_PF_PUESTOS, COMPLIANCE_PF_HORAS_CONTINUAS, COMPLIANCE_PF_MINUTOS_CONDUCCION, COMPLIANCE_PF_MINUTOS_PAUSA y COMPLIANCE_VH_ROL (solo los puestos); hacia Axia Compliance, COMPLIANCE_PF_DIAGNOSTICO (la precarga este módulo).
- (v1.2) Hacia Axia Compliance: COMPLIANCE_EM_PERIODICIDAD, COMPLIANCE_SERVICIO_MEDICO_TIPO y COMPLIANCE_SERVICIO_MEDICO_NOMBRE (las precarga este módulo; son de Compliance).

### 13.3 Del módulo
Definición completa (nivel, tipo y validación) en el apartado «Impacto en el sistema» de cada documento de diseño:

| Grupo | Variables | Documento |
|---|---|---|
| Sistema | TRAMO030, TRAMO504, BIPEDESTACION_CENTRO (v1.1), NOM030_RUTA_PASO y NOM030_DX_DISPONIBLE (v1.2) | Esta especificación, 1 |
| Exámenes por puesto (v1.2) | MATRIZ_EXAMENES_NOM (catálogo de plataforma, con vigencia; campos EXN_*); EXP_EXN, EXP_PUESTOS, EXP_ESTADO, EXP_FUENTE (evento del diagnóstico, por fila del catálogo); MATRIZ_EXAMENES_PUESTO (derivada, centro y puesto, sin nombres); NOM030_EM_PERIODICIDAD_PUESTO (derivada, puesto, nivel empresa: meses, «Sin periodicidad fijada por las NOMs» o vacío) | Esta especificación, 3.5 y 8 bis |
| Diagnóstico, trabajo de pie (v1.1) | BIP_TIEMPO_PIE, BIP_PISO, BIP_ESPACIO, BIP_CALZADO (evento del diagnóstico, por puesto de pie; texto o catálogo editable; los captura la Empresa y se confirman en la visita) | Esta especificación, 3.5 |
| Diagnóstico, tareas de riesgo (v1.3) | PAU_PUESTO, PAU_TAREA, PAU_TIEMPO_MAX, PAU_DURACION, PAU_ESTADO, PAU_FUENTE (evento del diagnóstico, por puesto y tarea); NOM030_PAUSAS_PUESTO (derivada, centro, puesto y tarea, sin nombres); NOM030_PAUSAS_DX (sistema, centro: Sí / En proceso / No / No aplica) | Esta especificación, 1 y 3.5 |
| Hacia la ficha de trabajo de pie (v1.1) | NOM030_BIPEDESTACION_DX_PR (sistema, centro: Sí/No), NOM030_DESTINO_CANALIZACION (derivada, centro: texto) | Esta especificación, 8 |
| Configuración (empresa) | NOM030_ALERTA_DIAS, NOM030_DIAS_AJUSTE_TRAMO, NOM030_DIAS_COMUNICACION | Diagnóstico y diseño, 10 |
| Configuración (centro) | NOM030_MODALIDAD, NOM030_RESPONSABLE, NOM030_CONTRATO_FECHA, NOM030_APOYO_EXTERNO, NOM030_EJECUCION_EXTERNO (nueva, Sí/No, No por omisión; aprobada el 02/12/2026), NOM030_DIAGNOSTICO_ALCANCE, NOM030_DIAG_COMPLETO, PERFIL_SST_CENTRO, CENTRO_PASST_SAST, CENTRO_RECIBE_CONTRATISTAS, CENTRO_MEDICINA_MODALIDAD, (v1.2, nombres de campos que ya existían) CENTRO_MEDICINA_SUBTIPO, CENTRO_MEDICINA_PROVEEDOR, CENTRO_MEDICINA_MEDICO y CENTRO_MEDICINA_CONTRATO, NOM030_RI_PUESTOS_AUTORIZADOS, NOM030_RI_PUESTOS_AVISO, CO2_CONSULTA | Diagnóstico y diseño, 10; modelos |
| Designación | NOM030_DESIGNACION, NOM030_FECHA_INICIO; derivadas NOM030_TITULAR_*, NOM030_SUPLENTE_*, NOM030_ENLACE_*, NOM030_EXTERNO_* | Modelos de designación |
| Diagnóstico | NOM030_DIAGNOSTICO, NOM030_DIAG_VERSION, NOM030_DIAG_FECHA, NOM030_DIAG_CORTE_INFO, DX_*, AG_*, PC_*, REQ_*, NA_*, NOM030_DIAG_AREAS, NOM030_FUENTE_RECORRIDOS, NOM030_FUENTE_ESTUDIOS, NOM030_RESPONSABLE_NOMBRE | Modelo de diagnóstico |
| Visita | NOM030_VISITA, NOM030_VISITA_FECHA, NOM030_VISITA_AREAS, NOM030_VISITA_RECORRIDO (nueva: referencia opcional a CSH_RECORRIDO) | Diagnóstico y diseño; esta especificación, 3.6 |
| Programa | NOM030_PROGRAMA, NOM030_PROG_VERSION, NOM030_PROG_INICIO, NOM030_PROG_FIN, ACC_* (con ACC_ORIGEN y, v1.2, ACC_EPP_REF: referencia opcional a la fila del NOM017-AR con uso T), SAL_*, EM_*, PROC_*, NOM030_OPINION_MEDICA_FECHA | Modelo de programa |
| Seguimiento e informe | NOM030_SEGUIMIENTO, NOM030_INFORME, NOM030_INF_INICIO, NOM030_INF_FIN, NOM030_INF_VALORACION, INF_*, RG_*, AJ_*, NOM030_IA_MEMBRETE_VERSION (nueva) | Modelos RI, IA y CO-2 |
| Respuesta inmediata | NOM030_RI, NOM030_RI_VERSION, NOM030_RI_FECHA, NOM030_RIESGO_GRAVE | Modelos RI, IA y CO-2 |
| Comunicación | CSH_ACUSE_FECHA, CSH_ACUSE_OBSERVA, CO2_RIESGOS, CO2_ACCIONES, CO2_FECHA_ACUSE | Modelos de diagnóstico, programa y CO-2 |
| Plan anual | MATRIZ_MES_REGULARIZACION (nueva, por fila de la instancia) | Esta especificación, 7 |
| Catálogos de plataforma | MATRIZ_OBLIGACIONES, CUESTIONARIO_APLICABILIDAD, ACCIONES_AUTORIDAD_SALUD, CATALOGO_PELIGROS_EXTERNOS, MATRIZ_EXAMENES_NOM (v1.2) | Diagnóstico y diseño; modelos; esta especificación, 8 bis |
| Catálogo de DX_ORIGEN (v1.2) | Declarado por la Empresa · Visita de confirmación · Recorrido de la comisión · Estudio de tercero · Riesgo grave · Puestos de pie (Axia RH) · Análisis de EPP · **Tareas de riesgo** (v1.3) | Esta especificación, 3.5 |
| Tabla de plazos | Claves de la sección 6.1 | Esta especificación |

### 13.4 Eliminadas (no programar)
- CO_FECHA, CO_MEDIO, CO_INCLUYE_DIAGNOSTICO, CO_INCLUYE_PROGRAMA y CO_OBSERVACIONES: se eliminó el acta CO-1 (27/11/2026).
- Captura provisional de los integrantes de la comisión en la configuración NOMs: sustituida por CSH_INTEGRANTES.
- NOMS_DIAS_AJUSTE_TRAMO: descartada (C18).

---

## 14. Dependencias

| Destino | Encargo | Bloquea |
|---|---|---|
| Axia Plataforma | Firmas de la sección 9.3 (nuevos NOM030-DX, -PR, -RI, -IA; suplente en D2; enlace en D3; AEXIS con FES); hoja final de acuses sin alterar el sello; perfiles de la sección 10 (responsable, suplente, enlace, responsable de ejecución, puestos de RI); aviso de riesgo grave sin restricción de turno; calendario común con la visita de confirmación; AEXIS_MEMBRETE en IA; plan anual con las reglas de la sección 7 y MATRIZ_MES_REGULARIZACION; captura móvil sin conexión para la visita | Firmas y perfiles: sí. Lo demás, no |
| NOM-035 | Atendido (C22, especificación de la NOM-035 v1.1, 10.1): expone NOM035_EVALUACION_VIGENTE, NOM035_FECHA_EVALUACION, NOM035_NIVEL y NOM035_PROPORCION con NOM035_GRUPO_MIN | — |
| Axia Plataforma (v1.2) | Registrar las variables de 13.3 marcadas v1.2; catálogo MATRIZ_EXAMENES_NOM con su carga inicial (8 bis.1) y su administración por AEXIS; equivalencia de PL-7 (3.1); aviso de cambio de precarga hacia Axia Compliance | No |
| NOM-017 (v1.2) | Confirmar en su v1.2: la acción en línea del uso T se crea en el borrador del programa con ACC_EPP_REF; recibe el aviso de acción concluida o vencida; lee NOM030_DX_DISPONIBLE para su paso 3 | No |
| Axia Compliance (v1.2) | **Atendido el 21/12/2026** (exámenes médicos v1.1, 9.2). Leer MATRIZ_EXAMENES_PUESTO y NOM030_EM_PERIODICIDAD_PUESTO; leer INC-1 de Axia RH, no de Axia NOMs; (opcional) exponer el avance de sus exámenes periódicos por puesto, sin nombres, como evidencia de las acciones SAL de exámenes; considerar la advertencia de 8 bis.2 | No |
| Axia Compliance (v1.3) | **Atendido el 23/12/2026** (política de fatiga v1.2, 9.3; vehículos v1.3). Leer NOM030_PAUSAS_PUESTO y NOM030_PAUSAS_DX con la regla de la sección 8; exponer COMPLIANCE_PF_PUESTOS, los valores de COMP-PF, el estado de COMP-PF y COMP-VH, y los puestos (no las personas) que conducen según COMPLIANCE_VH_ROL | No (sin ellos, el bloque se captura a mano) |
| Axia Plataforma (v1.3) | **Atendido el 23/12/2026** (diccionario v1.35, 15). Registrar PAU_*, NOM030_PAUSAS_PUESTO y NOM030_PAUSAS_DX, y el valor «Tareas de riesgo» de DX_ORIGEN | No |
| Axia RH (v1.2, por conducto del Cerebro) | La parte del encargo de Axia Compliance sobre INC-1 para pruebas por accidente: que Axia RH exponga el aviso a Axia Compliance | No |
| Conversaciones de cada NOM de los grupos B y C | Entregar sus filas de MATRIZ_EXAMENES_NOM, cotejadas, con su especificación | No |
| Ficha de trabajo de pie (v1.1) | Leer NOM030_BIPEDESTACION_DX_PR (punto 1) y NOM030_DESTINO_CANALIZACION (punto 4); no repetir el aspecto ni la acción | No |
| NOM-002 | Plan de atención a emergencias, directorio del centro y acciones de emergencia | No (mientras tanto, EM_* se captura a mano y RI remite al plan que tenga la Empresa) |
| Axia Compliance | COMPLIANCE_POLITICA_ADICCIONES | No (sin ella no se imprime la remisión) |
| Axia CYA | Curso de funciones de la NOM-030 para responsable interno, suplente y enlace; constancias | No (se cargan constancias externas) |
| Contrato AEXIS–cliente | Contenido del 6.5 de «Diagnóstico y diseño»; marca NOM030_EJECUCION_EXTERNO si el contrato incluye la ejecución | No |

---

## 15. Pendientes que no bloquean

1. **No verificado:** vigencia de los módulos informáticos de la STPS que cita el 9.2. Ningún texto los cita.
2. (v1.2) **Filas de exámenes por cotejar:** NOM-010, NOM-012, NOM-013, NOM-014, NOM-015, NOM-024 y las demás de los grupos B y C. Mientras no se carguen, esas NOMs no precargan periodicidad: el servicio médico la captura.
3. (v1.2) **Cotejo con lectura asistida:** las filas de 8 bis.1 se cotejaron sobre los PDF del Catálogo Mexicano de Normas (Secretaría de Economía), no sobre el DOF. Conviene que AEXIS confirme la redacción literal de los numerales antes de la carga en producción.
4. (v1.2) **Riesgo de la decisión de instalaciones de clientes** (ya explicado al usuario el 09/12/2026 en la NOM-019; no se vuelve a plantear): la NOM-030 no fija un criterio para contratistas y un inspector podría pedir el diagnóstico en la instalación; el usuario decidió que no aplica porque las instalaciones no son de la Empresa.

---

## 16. Textos de los documentos

Se programan **literalmente** desde los modelos aprobados, sin corregir la redacción:

| Documentos | Fuente |
|---|---|
| NOM030-D1, D2, D3 | «NOM-030 - Modelos de designación del responsable» |
| NOM030-DX | «NOM-030 - Modelo de diagnóstico», apartado 3 |
| NOM030-PR | «NOM-030 - Modelo de programa», apartado 3 |
| NOM030-RI, NOM030-IA, NOM030-CO2 | «NOM-030 - Modelos de respuesta inmediata, informe y comunicación» |

Las tablas de depuración y las notas de redacción de esos documentos no se programan.

Para el repositorio: el Cerebro copia esos documentos junto con esta especificación, como anexos de textos.

---

## 17. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Centro de 12 personas, modalidad Patrón | TRAMO030 = <100; D-1 disponible; DX con apartados 3 a 5 (NOM030_DIAG_COMPLETO = Sí); PR con responsables opcionales |
| 2 | Centro de 96 que pasa a 104 con modalidad Patrón | Alerta inmediata; D-1 sigue vigente hasta la nueva designación; N030-07 exige responsables; plazo NOM030_DIAS_AJUSTE_TRAMO; entra al plan anual |
| 3 | Persona suspendida en un centro de 100 | Cuenta en CENTRO_PLANTILLA_NUM: TRAMO030 = ≥100 |
| 4 | Empresa con 3 centros de 40 personas | TRAMO030 = <100 en cada centro; TRAMO504 = 101-300; N030-23 activa en todos |
| 5 | Intento de firmar DX sin visita | Bloqueado; estado Preliminar |
| 6 | Visita que encuentra una condición no declarada | Nueva fila DX con origen «Visita de confirmación»; PR sugiere una acción |
| 7 | Intento de emitir PR con un aspecto sin acción | «Emitir» desactivado; el indicador de cobertura muestra el aspecto |
| 8 | Centro de 120 con una acción sin responsable | Bloqueado |
| 9 | Acción asignada a AEXIS como responsable externo | Bloqueado, salvo NOM030_EJECUCION_EXTERNO = Sí |
| 10 | Programa firmado el 15/03/2026 | NOM030_PROG_FIN impreso = 14/03/2027; aviso del día exacto el 15/03/2027; «Vencido» desde el 01/04/2027 |
| 11 | Medida aceptada en un acta de recorrido | Acción ACC con origen «Comisión», sin DX_REF; estado compartido con CSH_MEDIDA |
| 12 | Reporte QR de riesgo grave a las 3:00, fuera de turno | Aviso inmediato a los puestos de RI; fila DX y acción con origen «Riesgo grave» al cierre |
| 13 | DX firmado; dos de cuatro integrantes acusan | N030-12 «Pendiente»; aviso al vencer NOM030_DIAS_COMUNICACION; bloque con dos acuses |
| 14 | Responsable AEXIS: generar IA | PDF con AEXIS_MEMBRETE y su versión guardada; DX, PR y RI sin membrete |
| 15 | Responsable interno: generar IA | Sin membrete |
| 16 | IA sin valoración | No se firma |
| 17 | D-3 con externo distinto de AEXIS que firma de forma autógrafa | Todo el documento se firma de forma autógrafa |
| 18 | Cliente pone la designación de un centro sin responsable en un mes posterior | Advertencia sin bloqueo; la fila sigue «Pendiente» y los avisos continúan |
| 19 | Respuesta «No sé» en sustancias químicas | NOM-005 y relacionadas en «Por determinar»; aparecen en REQ_* y exigen una acción en el programa |
| 20 | Medicina del trabajo con proveedor privado | Modalidad Interna; NOM030_OPINION_MEDICA_FECHA obligatoria en el programa |
| 21 | Generar EXP-030 | PDF en el orden de 9.2; sin datos individuales de salud ni de la NOM-035 |
| 22 | Alta de una persona en el centro | Envío de CO-2 y RI con acuse dentro de su turno |
| 23 | Centro de 30 personas con un puesto de cajero de pie (estática, sin asiento) y NOM030_DIAG_COMPLETO = No | El sistema cambia NOM030_DIAG_COMPLETO a Sí y lo bloquea; DX con fila de trabajo de pie (origen «Puestos de pie (Axia RH)») y campos BIP_* del puesto por capturar; PR con la acción sugerida |
| 24 | DX y PR firmados con la fila y la acción de trabajo de pie | NOM030_BIPEDESTACION_DX_PR = Sí; la ficha marca el punto 1 |
| 25 | Se elimina el último puesto de pie del centro | BIPEDESTACION_CENTRO = No; DX «Por revisar»; NOM030_DIAG_COMPLETO vuelve a ser editable; la fila y su acción se pueden cerrar en la siguiente versión |
| 26 | Centro con medicina del trabajo externa | NOM030_DESTINO_CANALIZACION = institución pública de seguridad social; sin datos de salud en la ficha |
| 27 | Centro de 90 personas propias más 15 adscritas que prestan servicios en una instalación de cliente | TRAMO030 = ≥100 en el centro de adscripción; la instalación no tiene tarjeta, responsable, DX ni filas N030 |
| 28 | Persona que pasa de un centro propio a una instalación de cliente, con el mismo CT_DOMICILIO | TRAMO030 del centro no cambia; BIPEDESTACION_CENTRO se recalcula sin ella |
| 29 | Cuestionario de una instalación de cliente | Solo P21 y P06 a P15; ninguna pregunta de la NOM-030 |
| 30 | NOM-017 firma un análisis con dos riesgos que requieren EPP, uno con uso T | Dos filas DX «Análisis de EPP» (la del T con prioridad sugerida Alta); DX «Por revisar»; la acción definitiva del T en el borrador del programa con ACC_EPP_REF; PR «Por actualizar» |
| 31 | Intento de borrar la acción con ACC_EPP_REF mientras el uso T sigue vigente | Bloqueado; solo se edita |
| 32 | La acción definitiva pasa a «Concluida» | Aviso a la NOM-017 para revisar el análisis; la NOM-030 no cambia el AR |
| 33 | Visita cerrada en el área de almacén, DX sin firmar | NOM030_DX_DISPONIBLE = Sí en almacén; la NOM-017 puede empezar su paso 3; el paso 4 de la NOM-030 sigue «En curso» |
| 34 | Contratista con NOM017-CT acusada y NOM017-SV del periodo | N030-25 «Cumple» para ese contrato, sin captura en la NOM-030 |
| 35 | Centro con 3 personas en teletrabajo adscritas | Una sola fila REQ «Teletrabajo» con el peor estado de las filas N037; ninguna fila DX por persona; la visita no incluye domicilios |
| 36 | Puesto con ruido de 88 dB(A) en el estudio y trabajos en altura | Bloque de exámenes: EXN-011-01, EXN-011-02 y EXN-009-01 con el puesto; acciones SAL con fuente; NOM030_EM_PERIODICIDAD_PUESTO = 12 (la buena práctica de 6 meses no entra) |
| 37 | Agente ruido «Por determinar» | Fila EXN-011-01 «Por determinar»; el DX se firma; pendiente «Indica qué puestos están expuestos»; la precarga a Compliance sale marcada «Por determinar» |
| 38 | Persona en teletrabajo con un puesto de manejo manual de cargas | Cuenta en MATRIZ_EXAMENES_PUESTO del puesto; la acción SAL la alcanza |
| 39 | Interna con proveedor privado «Clínica X» | COMPLIANCE_SERVICIO_MEDICO_TIPO precargado «Proveedor privado» y COMPLIANCE_SERVICIO_MEDICO_NOMBRE «Clínica X», editables en Compliance |
| 40 | Axia Compliance pide las personas de un INC-1 | Axia NOMs no las expone; Compliance las lee de Axia RH |
| 41 | Empresa con Axia Compliance: un puesto de chofer en COMPLIANCE_PF_PUESTOS (Conducir) y uno con PUESTO_CRITICO_SEGURIDAD = Sí (v1.3) | El bloque propone los dos puestos con su tarea y los valores de COMP-PF, editables; al firmar, una fila DX «Tareas de riesgo» y una acción sugerida que cita la política de prevención de la fatiga y la de vehículos |
| 42 | Cliente sin Axia Compliance con un puesto crítico (v1.3) | El puesto se propone; los minutos llegan vacíos; sin capturarlos la fila queda «Por determinar» y el DX se firma con advertencia |
| 43 | El responsable captura para el montacargas una pausa más larga que la de COMP-PF (v1.3) | NOM030_PAUSAS_PUESTO la expone y Axia Compliance muestra que rige la del diagnóstico; la acción del programa no cita la política de vehículos |
| 44 | Captura una pausa más corta que la de COMP-PF (v1.3) | Advertencia sin bloqueo: se aplica la política |
| 45 | Empresa con dos centros con tareas de riesgo; uno con DX firmado y pausas determinadas, el otro sin empezar (v1.3) | NOM030_PAUSAS_DX = Sí y No; COMPLIANCE_PF_DIAGNOSTICO se precarga «En proceso» |
| 46 | Centro de 30 personas con un puesto de chofer y NOM030_DIAG_COMPLETO = No (v1.3) | El sistema propone cambiar a Sí; si el responsable mantiene No, el DX se firma, la fila no se imprime y NOM030_PAUSAS_DX = No |
| 47 | Centro sin puestos con tareas de riesgo (v1.3) | NOM030_PAUSAS_DX = No aplica; sin pendiente ni fila |
| 48 | Se agrega al organigrama un puesto que opera maquinaria y el responsable lo confirma (v1.3) | DX «Por revisar»; NOM030_PAUSAS_DX pasa a «En proceso» hasta firmar la versión nueva |
| 49 | Empresa con tres centros: uno con NOM030_PAUSAS_DX = Sí y dos en «No aplica»; después Consultoría AEXIS corrige el valor en Axia Compliance y cambia el diagnóstico (25/12/2026) | COMPLIANCE_PF_DIAGNOSTICO se precarga «Sí»; tras la corrección no se sobrescribe: Axia Compliance muestra la diferencia y pregunta |
