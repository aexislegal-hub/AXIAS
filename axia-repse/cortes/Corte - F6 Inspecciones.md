# Corte - F6 Inspecciones

Fecha: 18/12/2026 · Hilo de F6 de Axia REPSE: «Preparación para inspecciones y revisiones» · Estado: **función decidida: el usuario aprobó F6-1 a F6-5 el 19/12/2026, todas como se recomendaron («Todas, como se recomiendan»), provisionales hasta la revisión final (instrucciones, sección 12).** La sección VI contiene las reglas decididas: base de la especificación para programación, que se redacta cuando el Cerebro integre este corte y el usuario la pida.

**Decisiones del usuario (19/12/2026).** F6-1 cuatro variantes del expediente (constatación, inspección de subcontratación, inspección en un lugar, revisión fiscal o de seguridad social) · F6-2 tablero de preparación interno, nunca en el exhibible, sin tarea periódica · F6-3 diligencia como tipo de REPSE_NOTIFICACIONES, con retención propuesta y confirmada y contratos a Reforzado · F6-4 carpeta para la inspección del Cliente a petición, con NSS solo si informa una inspección · F6-5 filas de conservación C1 a C8. Las recomendaciones R1 a R10 se integran a las reglas. Los nombres de datos son propuestas al Cerebro; no se crean variables.

**Convenciones de este corte** (las mismas de los cortes del hilo 1, F1, F2, F4 y F5).

- Carácter: **[H]** hallazgo jurídico · **[R]** recomendación · **[E]** decisión estratégica para el usuario.
- Verificación: **✔** fuente oficial (SIDOF, texto publicado por la Cámara de Diputados, Protocolo) · **◐** solo en parte, en fuente secundaria o por interpretación · **✘** por verificar. Nada marcado ◐ o ✘ pasa a una regla sin cerrarse (VII); los plazos de autoridad viven en REPSE_TABLA_PLAZOS, no en el texto.
- Acciones de vigilancia del Protocolo: **C** = visita de constatación REPSE · **IS** = inspección en materia de subcontratación a la contratista · **IT** = inspección de condiciones generales de trabajo, seguridad e higiene o capacitación con enfoque transversal (en un centro de la Empresa o en la instalación del Cliente).
- «La Empresa» es la prestadora; «el Cliente», la beneficiaria.

---

## 0. Lo que aplica del registro, del mapa y de los cortes anteriores

- **D1:** F6 se diseña desde la posición de la prestadora. Lo que el Protocolo revisa a la beneficiaria (anexo 3) entra solo como lo que el Cliente pedirá a la Empresa cuando lo inspeccionen; la preparación de la contratante es de la segunda etapa (F3).
- **D2 y D3:** los documentos laborales individuales son de Axia RH; el Cliente no entra a la plataforma y recibe por correo con acuse. **D4:** validación manual con bitácora. **D5:** F6 no bloquea nada: lee el estado de las demás funciones y lo muestra.
- **C-1:** REPSE_NOTIFICACIONES es el único registro de plazos de autoridad de la línea; F6 no abre otro.
- **F1:** aviso vigente, trámites, revisión mensual del padrón y de las opiniones (REPSE_AVISOS, REPSE_TRAMITES, REPSE_REVISIONES, REPSE_ESTADO); notificación de inicio de cancelación con cinco días hábiles (F1-9).
- **F2:** contrato con su contenido de inspección, firmas, lugares, Anexo B y margen (REPSE_CONTRATOS, REPSE_CONTRATO_DOCUMENTOS, REPSE_CONTRATO_LUGARES, REPSE_MARGEN_PERSONAS), verificación del objeto y la actividad del Cliente (F2-3) y tercero en la ejecución (F2-4, solo alerta: **no se replantea**).
- **F4:** carga mensual (nómina, SUA, cuotas, CFDI), informes con acuse (REPSE_INFORMES), paquetes enviados (REPSE_PAQUETES).
- **F5:** expediente por contrato y mes, evidencias con fecha del hecho y fecha de carga, marca «cargado después del cierre», ficha por persona y contrato (R6), versión para el Cliente sin nómina, NSS, CURP ni salario (F5-5), factor de riesgo (6) por requerimiento o visita del SAT.
- **Hilo 1:** VI.3 (qué revisa cada acción), O8, O25, P7, P8, P11, E10, E11; pendientes VII.10 (anexo 6) y VII.12 (conservación). **F2, VII.7** y **F5, VII.5** dejaron la conservación del contrato y del expediente a F6.
- **Plataforma:** expedientes para inspección en PDF único con índice o ZIP, con folio, fecha y huella por documento, como fotografía a la fecha (reglas de pantallas y documentos, 1.12); bitácora inalterable, huellas, «Verificar un documento», tabla única de conservación, retención por litigio que registra la Empresa (bitácora y conservación v1.4, 2 a 5). Precedente: el expediente único para inspección de Axia CYA (autodiagnóstico separado del exhibible, registro de la visita, expediente de la persona entrevistada).

---

## I. Diagnóstico ejecutivo

1. **[H] El Protocolo no pide documentos nuevos: pide los que la línea ya produce, en el momento y en orden.** De los doce indicadores de la visita de constatación y los del anexo 2, todos salen de F1, F2, F4, F5 o Axia RH: aviso y actividades, contratos con su contenido, últimos tres acuses del ICSOE y del SISUB, cédula del SUA, personas por sexo, recibos de nómina, capacitación, contratos individuales ✔. **F6 no debe pedir captura: debe ordenar, mostrar lo que falta y entregar.**
2. **[H] Lo que no se exhibe queda asentado.** Si un documento no se anexa, el inspector «circunstancia bajo protesta de decir verdad la razón por la cual no se anexa» (anexos 1 y 2) ✔. No es por sí mismo un incumplimiento, pero la minuta o el acta es lo que la DGIFT revisa después para iniciar la cancelación o el procedimiento sancionador (Protocolo, sección IV) ✔. En la práctica, lo que no se mostró en la visita «no cuenta» (acta real de capacitación, `axia-cya/referencias/`).
3. **[H] Tres acciones distintas, tres momentos de riesgo.** La constatación llega con oficio, se desahoga con minuta y admite recibir por vía electrónica lo que esté en otro domicilio ✔; la inspección ordinaria llega con citatorio de veinticuatro horas y la extraordinaria sin aviso (RGITAS 29) ✔; la transversal agrega «invariablemente» los indicadores de subcontratación a una inspección de capacitación, condiciones generales o seguridad ✔, incluida la que se practica **en la instalación del Cliente**, donde la Empresa no controla el archivo.
4. **[H] Después de la visita corre un plazo corto.** En la inspección, cinco días para formular observaciones y ofrecer pruebas sobre los hechos del acta (RGITAS 36, reformado en 2022) ✔; tras la constatación, la DGIFT revisa la minuta y, si encuentra incumplimientos, notifica el inicio de la cancelación con cinco días hábiles para manifestar (Décimo Quinto; F1-9) ✔. **La respuesta se arma con lo que ya existía, nunca con documentos hechos después** (F5, R1).
5. **[H] El Cliente inspeccionado depende de la Empresa.** El anexo 3 le pide enlistar a las personas puestas a disposición con nombre, puesto, actividad, persona empleadora y «número de seguridad social y/o fecha de nacimiento», el contrato con registro y folio, y la inscripción de esas personas al IMSS ✔. Es la situación más frecuente en que la Empresa tiene que responder en horas, y la que más datos personales mueve (F6-4).
6. **[H] Las entrevistas prueban lo que los documentos afirman.** Las veintiuna preguntas del anexo 5 cruzan pago, recibos, razón social, contratos sucesivos, instrucciones, capacitación, utilidades, accidentes, equipo, lugar y jornada ✔. El sistema ya conoce casi todas esas respuestas en los registros: puede mostrar dónde sus propios datos contradicen lo que una persona declararía. **[R]** Lo hace como revisión interna, nunca como guion para el personal (III).
7. **[H] Las revisiones fiscales y de seguridad social piden el expediente por contrato y periodo,** no por visita: el procedimiento del CFF 49 Bis da cinco días hábiles y suspende la emisión de CFDI ✔ (corte F5); el IMSS y el INFONAVIT requieren corrección o aclaración de informes (corte F4). Cada requerimiento fija su propio plazo.
8. **[E] Cinco decisiones, aprobadas el 19/12/2026:** cuántos expedientes y para qué acción (F6-1); el tablero de preparación (F6-2); el registro de la diligencia y sus efectos (F6-3); la carpeta para la inspección del Cliente con NSS (F6-4); y los plazos de conservación de la línea (F6-5).
9. **[H] Contradicción con Axia CYA (C3).** El expediente único de capacitación atribuye a Axia Compliance los rubros de subcontratación y contrato de servicios especializados; desde la D4 de Axia Compliance y la decisión 41 de Axia Plataforma son de esta línea (V).

---

## II. Análisis jurídico

### II.1 Fuentes revisadas en este hilo

| Fuente | Qué se tomó | Verificación |
|---|---|---|
| Protocolo de Inspección en Materia de Subcontratación, STPS, septiembre de 2025 (`axia-repse/referencias/`) | Leído completo por reconocimiento de texto, página por página (76 páginas): secciones I a IV y anexos 1 a 5 | ✔. El anexo 6 (uso de la información del IMSS, el SAT y el INFONAVIT) se cita en la sección I, i, y no viene en el archivo |
| RGITAS (DOF 17/06/2014, SIDOF docFuente 5348879) y decreto de reforma de 2022 (SIDOF docFuente 5662150) | Art. 29: citatorio con veinticuatro horas para la ordinaria; extraordinaria sin citatorio; orden con teléfonos para verificarla y guía de derechos. Art. 30: acceso, documentos, acta con dos testigos propuestos por el patrón. Art. 35: derecho a observaciones y pruebas. Art. 36 (2022): cinco días, sin prórroga, para observaciones y pruebas en materias distintas de seguridad y salud; emplazamiento documental con plazo. Art. 2, fr. III (2022): inspección presencial, por tecnologías de la información o por requerimientos documentales | ✔ en el texto del SIDOF; si los cinco días son hábiles, por la LFPA (art. 28) ◐ |
| Disposiciones del registro, Décimo Quinto | Cinco días hábiles en el procedimiento de cancelación | ✔ (hilo 1 y F1) |
| LFT 1004-A | Multa y presunción por no permitir la inspección (T2) | ✔ (hilo 1) |
| CFF 49 Bis y 29-A fr. IX | Cinco días hábiles para pruebas; suspensión de CFDI | ✔ (corte F5) |
| CFF 30, LSS 15, LFT 804 y 805 | Conservación: cinco años de contabilidad y documentación desde la declaración (con efectos prolongados y medios de defensa); nóminas cinco años; contratos y nóminas en juicio | LFT ✔ (Axia RH); CFF 30 y LSS 15 ◐ (paráfrasis de fuentes secundarias; la copia del CFF de la Cámara consultada se corta antes del art. 30) |
| Código de Comercio, art. 49 | Diez años para los mensajes de datos de contratos entre comerciantes | ◐ (lo cita la especificación de bitácora y conservación de la plataforma; no se cotejó aquí) |
| CFF 53 | Plazos para exhibir documentos en una revisión del SAT | ✘. No se usa en ninguna regla: el plazo se toma del requerimiento |
| Especificaciones de Axia Plataforma y de Axia CYA citadas en la sección 0 | Mecanismos que F6 usa sin redefinir | ✔ (repositorio) |

### II.2 Qué distingue a cada acción de vigilancia

| | Visita de constatación REPSE (C) | Inspección de subcontratación a la contratista (IS) | Inspección transversal (IT) |
|---|---|---|---|
| Inicio | Oficio de constatación con el folio de ingreso del registro | Orden; ordinaria con citatorio de 24 horas, extraordinaria sin aviso; se entrega guía de derechos y «listado anexo de información» | Igual que IS, con la materia de CGT, SH o CyA |
| Dónde | Domicilio de la Empresa | Centros de la contratista y de la beneficiaria, y cualquier centro con personas puestas a disposición | Cualquier centro, incluida la instalación del Cliente |
| Documentos | Anexo 1. **Si están en otro domicilio, pueden recibirse por vía electrónica** de quien atiende la visita | Anexo 2: además, datos generales amplios (acta constitutiva, constancia de situación fiscal, tarjeta patronal, clase y prima de riesgo, SCIAN, plantilla desglosada por tipo, edad y sexo), proceso productivo, altas al IMSS, pagos del SUA, CFDI de cuotas; el aviso de registro se verifica con el QR o en el padrón | Anexo 4: contratos con registro y folio; que el personal realice el objeto, en número aproximado, sin actividades del Cliente, identificado |
| Entrevistas | Solo a quien presta el servicio; si no está, por videollamada con identificación oficial o CURP, o cierre parcial y presentación el día hábil siguiente | Interrogatorios al personal puesto a disposición, con muestra: 1 a 50 personas, todas; 51 a 100, 50 %; más de 100, 40 % | Las de la materia; si se advierten incumplimientos de subcontratación, las más posibles |
| Cierre | Minuta entregada sin anexos | Acta con testigos | Acta |
| Después | DGIFT revisa; si hay incumplimientos, procedimiento de cancelación (Décimo Quinto) y baja del padrón | Archivo o procedimiento administrativo sancionador (LFPA, RGITAS) y, además, cancelación | Ídem |

**[H]** El Protocolo clasifica lo que busca: subcontratación **prohibida** (actividades del objeto o de la actividad preponderante del Cliente), **irregular** (sin registro u otros requisitos), **simulada** (en papel lícita, en los hechos el personal hace lo del Cliente) y violaciones a las condiciones de trabajo (seguridad social, aportaciones, salarios) (sección I, c) ✔. La simulada solo se descubre por entrevistas y recorridos: es la razón de la revisión de VI.4.

### II.3 La inspección en la instalación del Cliente (anexos 3 y 4)

- **[H]** Al Cliente se le pide enlistar e identificar **a todas** las personas puestas a disposición en su centro, con nombre, puesto, actividad, persona empleadora y NSS «y/o» fecha de nacimiento; exhibir el contrato con número de personas, vigencia, registro REPSE, folio de actividad, objetos y firmas; y acreditar la inscripción al IMSS de esas personas con altas, pagos del SUA o CFDI de cuotas ✔. El Cliente no tiene esos documentos salvo los que la Empresa le entregó (paquete de F4) y los pedirá con urgencia.
- **[H]** El «y/o» permite cumplir con uno solo de los dos datos ✔. **[R]** El NSS basta y ya viaja en el CFDI de nómina del paquete de LISR; la fecha de nacimiento no aporta nada y no se entrega (minimización).
- **[H]** En la instalación del Cliente el inspector también verifica la identificación del personal (Décimo Séptimo) y entrevista a la muestra. El supervisor de la Empresa puede no estar presente: lo que no se tenga a la vista se resuelve, en IS e IT, con el emplazamiento documental que fije la autoridad (RGITAS 36) ✔.

### II.4 Entrevistas: qué revela cada pregunta y qué sabe el sistema

| Pregunta (anexo 5) | Riesgo que revela | Dato del sistema que la contrasta |
|---|---|---|
| Nombre, puesto, actividad (1 a 3) | Actividad distinta de la registrada o del contrato | Asignación con actividad registrada (F5, R5) frente a las actividades del contrato |
| Salario, forma de pago, cuánto de cada forma (4, 8, 8.1) | Pagos fuera de nómina o esquemas mixtos | CFDI de nómina del mes (F4-1); el sistema no conoce pagos fuera del CFDI |
| Antigüedad, quién le paga (5, 6) | Rotación entre empresas del grupo | Fecha de ingreso (Axia RH); RFC emisor de su CFDI de nómina |
| Periodicidad y recibos (7, 9, 10) | Recibos que no corresponden a la periodicidad | Número de CFDI de nómina en el mes frente a la periodicidad de pago (Axia RH) |
| Contrato firmado, copia, cada cuánto firma, otras razones sociales (11 a 14) | Contratos sucesivos, simulación | Contrato firmado y su entrega (Axia RH); número de contratos de la persona en doce meses; reingresos |
| De quién recibe instrucciones (15) | Subordinación al Cliente | Coordinador del contrato (F5, R10) y órdenes de servicio dirigidas a él |
| Capacitación en doce meses, de quién y dónde (16) | Capacitación ajena o inexistente | Constancias (Axia CYA) |
| Utilidades en tres años (17) | PTU no pagada | Kit de PTU (Axia RH) |
| Accidentes y envío al IMSS (18) | Riesgos no reportados | Incapacidades y riesgos (Axia RH) |
| Equipo (19) | Equipo del Cliente | Carta responsiva e inventario (Axia RH) |
| Empresa y domicilio, jornada completa (20, 21) | Lugar distinto del contrato; jornada compartida | Lugar de la asignación y del contrato; ubicación del registro de jornada (Axia RH, M9), si existe |

**[H]** Las preguntas se hacen «en sentido positivo», separando a las partes para evitar influencia, y los datos de quien declara quedan reservados hasta la calificación ✔. **[R]** Cualquier material que la Empresa entregue al personal para «preparar» respuestas es un riesgo propio: se lee como influencia en la diligencia y, si las respuestas no coinciden con los hechos, como indicio de simulación (III).

### II.5 Revisiones del SAT, el IMSS y el INFONAVIT

- **[H]** El SAT revisa la operación por contrato y periodo: CFDI de ingreso, cobro, evidencia de la ejecución y personal (corte F5). En el procedimiento del art. 49 Bis, cinco días hábiles ✔; en las demás facultades, el plazo lo fija el requerimiento (CFF 53 ✘, no se usa).
- **[H]** El IMSS y el INFONAVIT revisan los informes y su congruencia con cuotas y aportaciones; el aviso de actualización del ICSOE y los requerimientos de corrección ya viven en F4 y en REPSE_NOTIFICACIONES ✔ (corte F4).
- **[R]** Para las tres autoridades basta una variante del expediente por contratos y periodos que lea F4 y F5, con las huellas y las marcas de carga tardía visibles (F5, R1).

### II.6 Datos personales en lo que se exhibe

- **[H]** Exhibir a la autoridad contratos, nóminas y cédulas es obligación legal (LFT 1004-A; RGITAS 30) ✔, y la LFPDPPP 2025 exime de consentimiento el tratamiento previsto en ley (arts. 9 fr. I y 36 fr. I, corte F4) ✔.
- **[R]** Cada emisión contiene solo lo que su variante exige y la emite un usuario con acceso a esos datos (reglas 1.12). Las copias que no se exhibieron en una diligencia se conservan poco (F6-5), para que no se acumulen expedientes con nómina.
- **[R]** Al Cliente, el NSS solo cuando informa una inspección o un requerimiento de autoridad, con confirmación del responsable (F6-4). La versión ordinaria para el Cliente sigue sin NSS (F5-5).

### II.7 Conservación (cierra F2, VII.7; F5, VII.5; hilo 1, VII.12)

- **[H]** La plataforma pone el mecanismo y cada línea fija el plazo de sus documentos, con la fuente más larga (bitácora y conservación, 4.2) ✔. Nada se elimina solo; una inspección o un requerimiento retienen lo que abarcan (5.4) ✔.
- **[H]** Axia RH ya usa el régimen **RF**: cinco años desde el cierre fiscal del ejercicio (30 de abril del año siguiente), nunca antes de un año después de la baja ✔ (repositorio). **[R]** F6 lo reutiliza para los documentos fiscales y de seguridad social de la línea, en lugar de inventar otro.
- **[H]** Los contratos entre comerciantes conservados como mensajes de datos tienen un plazo mínimo de diez años (Código de Comercio, 49) ◐, más largo que el fiscal. **[E]** F6-5.
- **[H]** Los avisos de registro prueban que el registro estaba vigente en cada fecha; sin ellos no se defiende ningún contrato pasado ni la deducción del Cliente. Son pocos y sin datos de personas.

---

## III. Depuración

| Lo que no se diseña | Por qué | Qué se hace en su lugar |
|---|---|---|
| Guion o capacitación para que el personal «responda bien» las entrevistas | Influencia en la diligencia; si las respuestas no coinciden con los hechos, indicio de simulación (II.4) | Revisión interna de lo que dicen los registros (VI.4); el personal conoce sus documentos por el portal de Axia RH |
| Manifestaciones o razones de no exhibición prellenadas | Se rinden bajo protesta de decir verdad; una razón genérica falsa agrava | Hoja interna de la diligencia con lo que falta y su estado real (VI.2); quien atiende manifiesta lo que es |
| Un expediente de materialidad propio de F6 | Ya existe por contrato y mes (F5) | F6 lo exporta |
| Un registro de visitas separado de REPSE_NOTIFICACIONES | Contradice C-1 y duplica semáforos | La diligencia es un tipo de notificación con su detalle (F6-3) |
| Simulacro periódico obligatorio | El tablero es continuo; una tarea más satura (criterio de F4 y F5) | El tablero se revisa cuando algo pasa a rojo y antes de una diligencia anunciada |
| Formatos de minuta o acta de la autoridad | Los proporciona la DGIFT (Protocolo, II.b) | Se carga el que entregó el inspector |
| Fecha de nacimiento del personal para el Cliente | El NSS basta («y/o», II.3) | NSS solo con inspección reportada (F6-4) |
| Opiniones de cumplimiento en los expedientes de la STPS | El Protocolo no las pide en ninguna acción | Solo en la variante de revisión fiscal y de seguridad social, desde F1 |
| Copias certificadas o cotejos notariales por anticipado | El Protocolo acepta copias y verifica el aviso con el QR o el padrón | Índice con huella por documento y «Verificar un documento» de la plataforma |
| Indicadores de proceso productivo, recipientes y sustancias | Son de Axia NOMs | «Fuera de Axia REPSE · Axia NOMs» en el tablero |

---

## IV. Matriz de propuestas y escenarios

### IV.1 Decisiones del usuario (aprobadas el 19/12/2026, todas como se recomendaron)

| # | Problema | Riesgo | Cambio propuesto | Carácter | Recomendación |
|---|---|---|---|---|---|
| **F6-1** [E] | Cada acción pide cosas distintas y en orden distinto | Un expediente único expone nómina donde no se pide y tarda; sin expediente, se busca en la visita | **Cuatro variantes generadas de lo que existe**, como fotografía con folio y huella por documento, en PDF o ZIP (reglas 1.12): (1) **constatación** (anexo 1); (2) **inspección de subcontratación** (anexo 2); (3) **inspección en un lugar** (anexo 4: centro de la Empresa o instalación del Cliente, con sus contratos y personas); (4) **revisión fiscal o de seguridad social** por contratos y periodos (F4 y F5). Se genera también desde el teléfono | Recomendable | Sí |
| **F6-2** [E] | La Empresa no sabe qué le faltaría hoy | Enterarse en la visita | **Tablero «Preparación para inspección»** con cada indicador del Protocolo calculado solo (Cuenta · No cuenta · Manifestación · Fuera de Axia REPSE) y la revisión de lo que dicen los registros frente a las preguntas de la entrevista. **Interno: nada de él entra a un expediente.** Sin tarea periódica; los rojos van al tablero general de compliance | Recomendable | Sí |
| **F6-3** [E] | Después de la visita corren cinco días y nadie sabe qué se exhibió | Observaciones fuera de plazo; documentos borrados durante el procedimiento | **La diligencia se registra como tipo de REPSE_NOTIFICACIONES** (C-1) con su detalle: quién atendió, testigos, emisión exhibida, lo que no se exhibió y la razón asentada, personas entrevistadas con su ficha, acta o minuta, plazo de observaciones de la tabla y escrito con acuse. Al registrarla, el sistema **propone la retención** de lo que abarca y el responsable la confirma; los contratos involucrados pasan a **Reforzado** (amplía el factor 6 de F5-2 a la STPS, el IMSS y el INFONAVIT) | Obligatorio (operación) | Sí |
| **F6-4** [E] | El Cliente inspeccionado pide en horas la lista del personal con NSS y la prueba del IMSS | Sin respuesta, el Cliente queda «no cuenta» y culpa a la Empresa; con todo siempre, se expone NSS sin necesidad | **Carpeta para la inspección del Cliente, a petición:** aviso vigente, contrato y Anexo B, lista de las personas asignadas a esa instalación (nombre, puesto, actividad, persona empleadora y **NSS**), constancias de alta y SUA pagado del último mes, y credenciales. **El NSS solo si el Cliente informa una inspección o requerimiento**, que se registra; confirmación del responsable; correo con acuse (D3). Alternativas: siempre con NSS en el paquete mensual (expone sin necesidad) o nunca (el Cliente no cumple el anexo 3) | Recomendable | Sí, a petición |
| **F6-5** [E] | Ninguna fila de conservación de la línea | Borrar antes de tiempo pierde la defensa; conservar todo sin plazo contradice la LFPDPPP | **Filas de conservación (VI.7):** avisos y trámites del registro, mientras exista la Empresa; contratos de servicios y sus convenios, **diez años desde su término** (Código de Comercio, 49); informes, paquetes, CFDI, carga mensual y expediente de materialidad, **régimen RF** de Axia RH (cinco años desde el cierre fiscal del ejercicio); diligencias, cinco años desde su conclusión; emisiones que no se exhibieron, **un año** | Obligatorio | Sí |

### IV.2 Recomendaciones que no requieren decisión

| # | Recomendación | Por qué |
|---|---|---|
| R1 | **Orden del Protocolo.** Cada variante sigue el orden de los indicadores del anexo que le corresponde, con el nombre del indicador como separador, para que el inspector encuentre cada documento | Menos tiempo de diligencia y menos «no se tuvo a la vista» |
| R2 | **Hoja interna de la diligencia** (no se exhibe): lo que falta, su estado real (por ejemplo, «renovación presentada, folio de ingreso …») y dónde está; nunca una razón redactada de antemano | Quien atiende manifiesta con verdad (III) |
| R3 | **Quién atiende las visitas:** por cada domicilio de la Empresa, una persona designada y un suplente, con su facultad (PODER de la entrevista inicial o carta poder cargada) y acceso al expediente desde el teléfono. Al registrar una diligencia, aviso inmediato a REPSE_RESPONSABLE y al Administrador | En la extraordinaria no hay aviso (RGITAS 29); la constatación admite envío electrónico desde otro domicilio |
| R4 | **Verificar la orden** antes de atender: la guía en pantalla recuerda pedir la credencial del inspector y la orden con sus teléfonos de verificación (RGITAS 29), proponer dos testigos (RGITAS 30) y asentar manifestaciones | Formalidades que la propia norma da a la Empresa |
| R5 | **Envío a la autoridad desde la plataforma** (constatación, o cuando la autoridad lo pida en un requerimiento): correo con acuse, confirmado por el responsable; o descarga y entrega. La emisión enviada queda ligada a la diligencia | Prueba de qué se entregó y cuándo |
| R6 | **Muestra de entrevistas estimada** por lugar: con la tabla del Protocolo (en REPSE_TABLA_PLAZOS) el tablero dice cuántas personas podrían entrevistarse en cada instalación y lista a las asignadas, para convocar al día hábil siguiente si la autoridad lo pide | Criterio de la constatación (cierre parcial) |
| R7 | **Datos generales de la Empresa** (anexo 2): una ficha que lee la entrevista inicial (ACTA, CSF, PODER) y Axia RH (registro patronal por centro, plantilla y sexo de la CURP); lo que falte se marca y se pide a su línea. La constancia de situación fiscal con antigüedad mayor a la de la tabla, amarillo | «Solo se pregunta lo que el sistema no sabe» (reglas 2.4) |
| R8 | **El aviso con su QR** se exhibe tal como se descargó; el tablero exige que la verificación en el padrón del mes (F1-4) esté hecha | El inspector puede escanearlo o consultar el padrón (anexo 2) |
| R9 | **Ficha de la persona entrevistada** (vista de F5, R6, sin dato nuevo): se emite al registrar a cada persona entrevistada y se liga a la diligencia | Respaldo para observaciones sobre lo que declaró |
| R10 | **Contradicción C3 con Axia CYA** (V): encargo para que los rubros de subcontratación del expediente de capacitación remitan a Axia REPSE y lean el resultado del tablero cuando la Empresa la contrate | Una inspección de capacitación revisa subcontratación |

### IV.3 Escenarios

| # | Escenario | Qué pasa jurídicamente | Qué hace el sistema |
|---|---|---|---|
| E1 | Oficio de constatación en el domicilio de la Empresa | Se revisa el anexo 1; lo que esté en otro domicilio puede enviarse por vía electrónica | Quien atiende genera la variante 1 desde el teléfono y la envía (R5); registra la diligencia (F6-3) |
| E2 | Inspección extraordinaria sin aviso en la instalación del Cliente, sin supervisor de la Empresa | Se interroga al personal; el Cliente exhibe lo que tenga; puede emplazarse documentalmente | El Cliente informa; carpeta F6-4 con NSS; la Empresa registra la diligencia con autoridad STPS y el lugar; variante 3 para responder al emplazamiento |
| E3 | Inspección de capacitación en un centro de la Empresa | Los indicadores de subcontratación se agregan «invariablemente» | Variante 3 del centro; el expediente de Axia CYA remite a F6 (C3) |
| E4 | Falta un documento (contrato sin firma del Cliente) | Se asienta la razón bajo protesta | Hoja interna (R2): estado real; el contrato ya estaba en rojo en F2; nada se fecha hacia atrás |
| E5 | Registro vencido con renovación en trámite el día de la visita | La vigencia está en discusión (D8) | La variante incluye el aviso anterior y el acuse del trámite con su folio de ingreso; el tablero marca «Manifestación» |
| E6 | El inspector pregunta si se subcontrata personal y un contrato tiene tercero en el mismo servicio | Se asienta lo manifestado bajo protesta y se corrobora con entrevistas | El indicador sale «No cuenta» con la alerta de F2-4 (sin replantearla); el sistema no genera ninguna manifestación |
| E7 | Una persona declara que recibe instrucciones del Cliente | Indicio de subcontratación de personal o simulada | Se registra en la diligencia; el contrato pasa a Reforzado; tarea de revisar la dirección del servicio con F5 |
| E8 | Acta con hechos que la Empresa considera inexactos | Cinco días para observaciones y pruebas (RGITAS 36) | Plazo en REPSE_NOTIFICACIONES con alertas; la prueba sale de la emisión exhibida y de F5 |
| E9 | Tras la minuta, notificación de inicio de cancelación | Cinco días hábiles para manifestar (Décimo Quinto) | Nueva notificación (F1-9) ligada a la diligencia; variante 1 más los expedientes de F5 de los contratos señalados |
| E10 | Visita del SAT por el art. 49 Bis | Cinco días hábiles para pruebas; CFDI suspendidos | Diligencia con autoridad SAT; variante 4 por contratos y periodos; retención confirmada |
| E11 | Requerimiento del IMSS sobre el ICSOE | Plazo del requerimiento | Diligencia con autoridad IMSS; variante 4 con informes, SUA y personas por contrato |
| E12 | Cambia un documento después de exhibir | La autoridad tiene la versión exhibida | La emisión no cambia; se genera otra con folio nuevo; ambas quedan |
| E13 | Vence el plazo de conservación de algo que abarca una diligencia abierta | Borrarlo puede leerse como destrucción de prueba | La retención confirmada lo detiene (plataforma 5.4) |
| E14 | El Cliente pide la carpeta sin decir que hay inspección | No hay base para el NSS | Carpeta sin NSS; si el Cliente informa después la inspección, se agrega con nueva confirmación |

---

## V. Integración con las líneas

| Línea o función | Qué decide F6 | Qué toma o pide | Ajuste propuesto |
|---|---|---|---|
| **F1** | Qué se exhibe del registro y cómo se registra una diligencia | REPSE_AVISOS, REPSE_TRAMITES, REPSE_REVISIONES, REPSE_ESTADO, REPSE_NOTIFICACIONES | **Para el Cerebro (aplicación directa con nota):** REPSE_NOTIFICACIONES suma los tipos de diligencia de VI.5 y la liga a REPSE_DILIGENCIAS |
| **F2** | — | Contratos, documentos, lugares, Anexo B, verificación del Cliente, tercero | Sin cambio; F2, VII.7 queda cerrado con la fila C2 de VI.7 |
| **F4** | — | Carga mensual, REPSE_INFORMES, REPSE_PAQUETES | Sin cambio |
| **F5** | — | Expedientes, evidencias, ficha por persona, versión para el Cliente | **Para el Cerebro:** el factor de riesgo (6) de F5-2 pasa a «requerimiento, visita o inspección de cualquier autoridad sobre el Cliente o el contrato» (F6-3); F5, VII.5 queda cerrado con la fila C5 |
| **Axia RH** | Nada | Contratos individuales firmados, sexo de la CURP, registro patronal por centro, credenciales (P11), asignación con actividad (P2), historial de contratos, PTU, incapacidades, carta responsiva, registro de jornada | Sin encargo nuevo: P2 y P11 siguen abiertos y F6 los lee cuando existan; mientras tanto, la asignación provisional de F4 |
| **Axia CYA** | — | Constancias por actividad registrada (encargo del hilo 1, pendiente) | **Contradicción C3 y encargo (por el Cerebro):** en el expediente único para inspección, los rubros 2 y 3 («Subcontratación» y «Contrato de servicios especializados») remiten a **Axia REPSE**, no a Axia Compliance (D4 de Axia Compliance; decisión 41 de Axia Plataforma). Con Axia REPSE contratada, esos rubros leen el resultado de los indicadores 4, 10, 14 a 17 del tablero (VI.3) y el expediente de capacitación puede insertar la variante 3 del centro |
| **Axia NOMs** | — | Proceso productivo, recipientes y sustancias (anexo 2) | Informativo: el tablero los muestra «Fuera de Axia REPSE · Axia NOMs» |
| **Axia Compliance** | — | — | Sin ajuste; solo se le informa C3 porque su nombre aparece en el expediente de capacitación |
| **Axia Plataforma** | — | Expedientes 1.12, DOC_FOLIO, bitácora, huellas, «Verificar un documento», tabla de conservación, retención, envío con acuse, tablero general de compliance | **Encargo (por el Cerebro):** (1) nombres para el diccionario (VI.8); (2) tipo de DOC_FOLIO de las emisiones de F6, con subtipos por variante; (3) filas de TABLA_CONSERVACION (VI.7); (4) **retención propuesta** por una línea y confirmada por el usuario (hoy solo la registra la Empresa); (5) generación de un expediente desde el teléfono, con el índice en segundos; (6) documentos de la entrevista inicial: comprobante de domicilio por domicilio y tarjeta patronal del IMSS por registro patronal (anexos 1 y 2), si no existen ya |

**Contradicción con otra línea:** C3 (Axia CYA), arriba. **Sin contradicción** con Axia RH ni con decisiones previas de esta línea; F6-3 amplía el factor 6 de F5-2 y por eso se presenta como decisión.

---

## VI. Reglas decididas (base de la especificación)

### VI.1 Pantalla «Inspecciones»

Tres pestañas. **Preparación:** el tablero (VI.3), con arriba lo que hay que hacer («Firma pendiente del Cliente en 2 contratos», «Falta el acuse del SISUB de septiembre», «Verifica el padrón de este mes»). **Generar expediente:** variante, alcance y formato (VI.2). **Diligencias:** las registradas, con su plazo (VI.5) y el botón «Registrar visita o requerimiento». Botón «Carpeta para un Cliente» en la ficha de cada contrato (VI.6). Guía breve de cómo atender una visita (R3, R4), visible solo si se abre.

### VI.2 Variantes del expediente (F6-1)

| Contenido, en el orden del Protocolo | 1 Constatación | 2 Inspección de subcontratación | 3 Inspección en un lugar | 4 Revisión fiscal o de SS | De dónde sale |
|---|---|---|---|---|---|
| Ficha de datos generales; acta constitutiva; constancia de situación fiscal; comprobante de domicilio | ✔ | ✔, más tarjeta patronal, clase y prima de riesgo y plantilla desglosada | — | Constancia | Entrevista inicial; Axia RH (R7) |
| Aviso de registro vigente con QR y, si lo hay, trámite en curso con su acuse | ✔ | ✔ | ✔ | ✔ | F1 |
| Contratos de servicios vigentes firmados, con Anexo REPSE, convenios y Anexo B vigente | ✔ todos | ✔ todos | Los que tienen ese lugar | Los del alcance, con sus versiones | F2 |
| Últimos tres acuses del ICSOE y del SISUB | ✔ | ✔ | — | Los del periodo | F4 |
| Cédula del SUA y su pago del último mes; CFDI de cuotas; constancias de alta de las personas asignadas | Cédula | ✔ todo | Constancias de alta de las personas del lugar | Los del periodo | F4-1; Axia RH |
| Personas que prestan los servicios, por sexo y por contrato | ✔ | ✔ | Las del lugar, con actividad y credencial | Por contrato y mes | Axia RH (P2) o asignación provisional (F4) |
| CFDI de nómina del último mes de esas personas | ✔ | ✔ | — | Los del periodo | F4-1 |
| Constancias de capacitación de esas personas, doce meses | ✔ | ✔ | — | — | Axia CYA |
| Contratos individuales firmados de esas personas | ✔ | ✔ | — | — | Axia RH |
| Verificación del objeto y la actividad del Cliente | — | ✔ | ✔ | ✔ | F2-3 |
| Expediente de materialidad por contrato y mes, con huellas y marcas de carga tardía | — | — | — | ✔ | F5 |
| CFDI de ingreso, cobros y paquetes enviados con acuse | — | — | — | ✔ | F4 |
| Opiniones de cumplimiento del periodo | — | — | — | ✔ | F1-4 |

- **Alcance:** fecha de corte (hoy por omisión); en la 3, el lugar (centro de la Empresa o instalación del Cliente); en la 4, contratos y meses. «Último mes» = último mes con carga mensual cerrada a la fecha de corte.
- **Índice** (reglas 1.12): orden, indicador, documento, folio, fecha, estado de firma y huella. **El índice no lista faltantes;** si una sección no tiene documento, no aparece. Los faltantes van a la hoja interna (R2), que se genera junto y nunca entra al archivo exhibible.
- **Fotografía:** la emisión no cambia; si algo cambia, se genera otra (E12). Los documentos firmados entran tal como se firmaron.
- **Quién emite:** REPSE_RESPONSABLE, el Administrador o quien la Empresa autorice con acceso a nómina; la persona designada para visitas (R3) puede emitir las variantes 1 y 3. Cada emisión queda en bitácora con variante, alcance, archivos y huellas.
- **Velocidad:** el índice y la primera sección en segundos; las demás conforme terminan (criterio del expediente de Axia CYA).

### VI.3 Tablero de preparación (F6-2)

Un renglón por indicador; resultado **Cuenta · No cuenta · Manifestación** (depende de lo que se declare, con el estado real) **· Fuera de Axia REPSE** (con la línea que lo cubre). Cada «No cuenta» enlaza al faltante en su función. Se recalcula con cada cambio de sus fuentes.

| # | Indicador (acciones) | Cuenta si | No cuenta o Manifestación |
|---|---|---|---|
| 1 | Aviso de registro y actividades (C, IS, IT) | REPSE_ESTADO Vigente y padrón verificado en el mes (F1-4) | Vencido o Cancelado: No cuenta. Vencido con renovación en trámite: Manifestación. Padrón sin verificar: amarillo |
| 2 | Datos generales y documentos de la Empresa (C, IS) | ACTA, CSF dentro de la antigüedad de la tabla, PODER y comprobante de domicilio cargados | Falta o CSF antigua |
| 3 | Quién atiende las visitas (C, IS, IT) | Persona y suplente designados en cada domicilio, con facultad cargada (R3) | Domicilio sin designación |
| 4 | Contratos con el contenido que revisa la inspección (C, IS, IT) | Todo contrato Vigente firmado por ambas partes, con lugares, número de personas, inicio y término, objetos, registro y folio | Lista de contratos con faltante (F2) |
| 5 | Últimos tres acuses del ICSOE (C) | Los tres periodos vencidos más recientes con acuse | Periodo sin acuse |
| 6 | Últimos tres acuses del SISUB (C) | Ídem | Ídem |
| 7 | Cédula del SUA y pago del último mes (C, IS) | Cargados en la carga mensual | Faltan |
| 8 | Personas por sexo (C, IS) | Toda persona asignada tiene sexo derivado de la CURP | Personas sin dato |
| 9 | Recibos de nómina del último mes (C, IS) | Toda persona asignada tiene CFDI de nómina en el mes | Personas sin CFDI. Dato informativo: CFDI en el mes distintos de la periodicidad |
| 10 | Subcontratación de personal (C, IS) | Ningún contrato con tercero (F2-4) | «Servicio distinto»: Manifestación (se exhibe el contrato con el tercero). «Mismo servicio»: No cuenta, con la alerta de F2-4 |
| 11 | Capacitación acorde a la actividad (C, IS) | Toda persona asignada con al menos una constancia en doce meses (relacionada con su actividad cuando Axia CYA lo permita) | Personas sin constancia. Sin Axia CYA: Fuera de Axia REPSE · Axia CYA |
| 12 | Contratos individuales (C, IS) | Toda persona asignada con contrato firmado | Personas sin contrato firmado |
| 13 | Inscripción al IMSS de las personas asignadas (IS, IT) | Personas asignadas del mes ≤ personas de la cédula (cruce de F5) y constancias de alta disponibles | Diferencia |
| 14 | Número aproximado de personas (IS, IT) | Todos los lugares dentro del margen (F2-7) | Lugares fuera del margen |
| 15 | El personal realiza el objeto del contrato (IS, IT) | Toda persona asignada con una actividad del contrato y sin rojos de congruencia abiertos en F5 | Personas sin actividad o con actividad ajena |
| 16 | No realiza actividades del objeto o la actividad preponderante del Cliente (IS, IT) | Verificación de F2-3 registrada y vigente en todo contrato | Contrato sin verificación o con cambio avisado sin repetirla |
| 17 | Identificación del personal (IS, IT) | Credencial entregada a toda persona con lugar Cliente (P11) | Personas sin credencial. Mientras Axia RH no atienda P11: Fuera de Axia REPSE · Axia RH |
| 18 | Proceso productivo, recipientes y sustancias (IS) | — | Fuera de Axia REPSE · Axia NOMs |
| 19 | Prestadoras que la Empresa contrata (IS) | — | Fuera de Axia REPSE hasta F3; lee el catálogo único (D7) si tiene datos *Nota de Cerebro (20/12/2026, F3): calculado: «Cuenta» si todo contrato en posición Contratante está Vigente, con verificación del mes y sin documentación vencida (corte F3, R10).* |

**Lo que dicen los registros** (debajo, por contrato): cada pregunta del anexo 5 con el dato que la contrasta (II.4) y el resultado **Coincide · Revisar · Sin dato**. Ejemplos de «Revisar»: persona con más de un contrato determinado en doce meses; lugar del registro de jornada distinto del asignado; contrato sin coordinador designado; persona sin PTU pagada con antigüedad suficiente. Es informativo: no genera alertas propias.

**Separación:** ninguna variable del tablero ni de «lo que dicen los registros» llega a una plantilla exhibible; la separación se implementa en el código (criterio del expediente de Axia CYA, regla 4). **Sin tarea periódica:** los faltantes ya tienen alerta en su función; el tablero envía al tablero general de compliance los indicadores en «No cuenta».

### VI.4 Muestra de entrevistas (R6)

Por lugar: personas asignadas a la fecha de corte y muestra estimada con la tabla del Protocolo (REPSE_TABLA_PLAZOS). Lista de esas personas para convocarlas si la autoridad lo pide; sin teléfonos en ningún exhibible.

### VI.5 Diligencias (F6-3)

- **Registro:** «Registrar visita o requerimiento» crea una notificación (REPSE_NOTIFICACIONES) con autoridad y uno de estos tipos: Oficio de constatación · Orden de inspección de subcontratación · Orden de inspección transversal · Emplazamiento o requerimiento documental · Visita o requerimiento del SAT (incluido el art. 49 Bis) · Requerimiento del IMSS · Requerimiento del INFONAVIT. Su detalle va a REPSE_DILIGENCIAS: fecha y hora, número de oficio u orden, lugar, alcance (contratos y periodo), quién atendió y testigos, emisiones exhibidas o enviadas, documentos no exhibidos con la razón asentada, personas entrevistadas (con su ficha, R9), archivo de la minuta o el acta (se puede cargar después), manifestaciones relevantes.
- **Estados:** Registrada → En plazo (si la tabla o el documento fijan uno) → Respondida (escrito y acuse) · Plazo vencido → Concluida (archivo · procedimiento sancionador · procedimiento de cancelación, que se registra como notificación nueva ligada, F1-9). La constatación pasa de Registrada a «En revisión de la autoridad» sin plazo, hasta que llegue algo o el responsable la concluya.
- **Plazo:** el que diga el documento; si no lo dice, el de REPSE_TABLA_PLAZOS para el tipo (cinco días para observaciones tras el acta de inspección, RGITAS 36; cinco días hábiles del art. 49 Bis). Alertas al registrar, a la mitad y el día hábil anterior al vencimiento, con el calendario de días inhábiles de la autoridad.
- **Retención:** al registrar, el sistema propone una retención (plataforma 5.4) con el alcance de la diligencia y las personas entrevistadas; el responsable la confirma o la ajusta. Al concluir, tarea para decidir si se levanta.
- **Efectos:** los contratos del alcance pasan a Reforzado en F5 desde el mes en curso (factor 6 ampliado); la diligencia aparece en el tablero general de compliance mientras esté abierta.

### VI.6 Carpeta para la inspección del Cliente (F6-4)

- **Solicitud:** desde el contrato, el responsable indica el lugar y si el Cliente informó una inspección o requerimiento (fecha, autoridad, número de orden si lo tiene). Ese dato queda registrado.
- **Contenido:** aviso vigente con QR; contrato y Anexo B vigente; lista de las personas asignadas al lugar con nombre, puesto, actividad y persona empleadora, **y NSS solo si se informó la inspección**; constancias de alta y SUA pagado del último mes **de esas personas**; credenciales (cuando existan, P11). Sin salario, CURP ni fecha de nacimiento. *Nota de Cerebro (21/12/2026, C-11): las constancias de alta van solo con inspección o requerimiento informado; en lugar del SUA completo, que muestra el salario, el comprobante de pago de las cuotas; sin inspección informada, la lista solo lleva a quien autorizó su entrega (especificación de F6, 6).*
- **Envío:** correo al contacto del contrato con acuse (D3), solo con la confirmación del responsable; nunca automático. La emisión queda en REPSE_EMISIONES con destino Cliente.

### VI.7 Conservación (F6-5; filas para TABLA_CONSERVACION)

| # | Axia REPSE · documento o dato | Plazo | Evento de inicio | Fuente | Acción al cumplirse |
|---|---|---|---|---|---|
| C1 | Avisos de registro, trámites, acuses, requerimientos y resoluciones del registro (F1) | Mientras exista la Empresa | — | Criterio probatorio: acreditan el registro vigente en cada fecha (LFT 15; responsabilidad solidaria y deducción del Cliente) | Conservar mientras exista la Empresa |
| C2 | Contratos de servicios, Anexo REPSE, convenios, Anexo B, terminación y verificación del Cliente (F2) | 10 años | Término del contrato | Código de Comercio 49 ◐; nunca menos que la fila C4 del último CFDI del contrato | Revisar y eliminar |
| C3 | Revisiones mensuales: padrón y opiniones (F1-4) | RF (Axia RH) | Cierre fiscal del ejercicio de la revisión | CFF 30 ◐ | Revisar y eliminar |
| C4 | Carga mensual, CFDI de ingreso y complementos, informes ICSOE y SISUB con acuses, paquetes y acuses de envío (F4) | RF | Cierre fiscal del ejercicio del periodo o del cobro | CFF 30 ◐; LSS 15 ◐ | Revisar y eliminar |
| C5 | Expediente de materialidad: evidencias, confirmaciones y cierres (F5) | RF | Cierre fiscal del ejercicio del mes | CFF 30 ◐ (soporte de la operación facturada) | Revisar y eliminar |
| C6 | Diligencias: registro, minuta o acta, escritos, acuses y resolución (F6) | 5 años | Conclusión de la diligencia o resolución firme | Criterio probatorio; CFF 30 para las del SAT ◐ | Revisar y eliminar |
| C7 | Emisiones de F6 exhibidas o enviadas (a la autoridad o al Cliente) | Igual que la diligencia o, sin ella, que C4 | — | Prueba de lo entregado | Revisar y eliminar |
| C8 | Emisiones de F6 que no se exhibieron ni se enviaron | 1 año | Fecha de emisión | Minimización (LFPDPPP): son copias de documentos que se conservan en su origen | Eliminar *Nota de Cerebro (20/12/2026, F3): se agregan C9 (verificaciones de proveedores y de la Empresa en posición Contratante, RF desde el cierre fiscal del ejercicio del último pago), C10 (CFDI recibidos, pagos, visto bueno, documentación y solicitudes, RF desde el cierre fiscal del ejercicio del pago) y C11 (carpetas del beneficiario emitidas, como C7 y C8), según el corte F3, VI.8. La carpeta del beneficiario por centro (anexo 3) es una variante más de F6-1 (corte F3, VI.7).* |

Las evidencias de cada documento lo siguen (plataforma 4.2, regla 2). Los documentos de Axia RH, Axia CYA y Axia NOMs que entran a un expediente siguen su propia fila. Mientras haya una diligencia o una notificación abierta, la retención confirmada detiene todo lo que abarca.

### VI.8 Impacto en el sistema (nombres propuestos al Cerebro; verificados contra el diccionario v1.25 y los cortes F1, F2, F4 y F5: ninguno existe)

**Variables nuevas de Axia REPSE**

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| REPSE_DILIGENCIAS | Evento (ligado a REPSE_NOTIFICACIONES) | Registro de VI.5: tipo, oficio u orden, fecha y hora, lugar, alcance, quién atendió, testigos, emisiones, no exhibidos con razón, personas entrevistadas, acta, estado, resultado, retención | Autoridad, tipo y fecha obligatorios; fecha ≤ hoy; acta cargable después; razón obligatoria por cada documento no exhibido | Plazo y alertas; retención propuesta; factor 6 de F5; tablero general de compliance |
| REPSE_EMISIONES | Evento | Registro: DOC_FOLIO, variante (1 a 4 o Carpeta del Cliente), alcance, fecha de corte, formato, archivos con huella, quién, destino (descarga · autoridad · Cliente) con acuse, diligencia ligada, inspección informada por el Cliente (para el NSS) | No se edita; NSS solo con inspección informada | Diligencias; conservación C7 y C8; bitácora |
| REPSE_PREPARACION | Calculada | Resultado por indicador de VI.3 con motivo y enlace, y «lo que dicen los registros» por contrato | Nunca disponible para plantillas exhibibles | Tablero; tablero general de compliance; rubros 2 y 3 del expediente de Axia CYA (C3) |
| REPSE_ATIENDE_VISITAS | Configuración propia de Axia REPSE | Por domicilio de la Empresa: persona designada, suplente y documento de facultades | Persona y facultad obligatorias por domicilio con personal | Indicador 3; avisos de diligencia; permiso para emitir variantes 1 y 3 |

**Cambios a datos existentes de la línea**

| Dato | Cambio | Quién lo aplica |
|---|---|---|
| REPSE_NOTIFICACIONES (F1) | Suma los tipos de diligencia de VI.5 y la liga a REPSE_DILIGENCIAS | Cerebro, con nota en el corte F1 |
| REPSE_CONTRATO_NIVEL (F5) | Factor 6: «requerimiento, visita o inspección de cualquier autoridad sobre el Cliente o el contrato» | Cerebro, con nota en el corte F5 |
| REPSE_TABLA_PLAZOS | Filas: observaciones tras el acta de inspección (5 días, RGITAS 36); muestra de entrevistas (1 a 50: 100 %; 51 a 100: 50 %; más de 100: 40 %, Protocolo, tabla 1); antigüedad máxima de la constancia de situación fiscal (interno, 3 meses por omisión) | AEXIS, con vigencia |
| TABLA_CONSERVACION (plataforma) | Filas C1 a C8 | Axia Plataforma, por encargo |

**De la plataforma:** un tipo de DOC_FOLIO para las emisiones de F6 con subtipos por variante (nombre a elección del Cerebro de Axia Plataforma).

---

## VII. Pendientes de validación

1. **Anexo 6 del Protocolo** (hilo 1, VII.10): no viene en el archivo ni se localizó publicado. Sin él, los cruces de congruencia de F5 son la mejor aproximación a lo que la DGIFT recibe del IMSS, el SAT y el INFONAVIT.
2. **RGITAS 36:** si los cinco días son hábiles (LFPA 28 ◐) y si la reforma de 2022 tiene modificaciones posteriores. Mientras tanto, la tabla los cuenta como hábiles con los días inhábiles de la autoridad.
3. **CFF 30 y LSS 15:** texto literal en la publicación oficial vigente (la copia consultada se corta antes del art. 30). Afecta solo la fuente de C3 a C6, no el plazo (cinco años).
4. **Código de Comercio 49:** cotejar el texto vigente; si no aplica a los contratos de servicios conservados en la plataforma, C2 baja al régimen RF desde el término del contrato.
5. **CFF 53 y plazos de revisión del IMSS y el INFONAVIT:** no se usan en reglas (el plazo se toma del documento); verificarlos solo si se quiere un valor por omisión en la tabla.
6. **Constatación:** el Protocolo no da plazo de observaciones tras la minuta; confirmar en la práctica de la DGIFT. Mientras tanto, «En revisión de la autoridad» sin plazo.
7. **Datos de la entrevista inicial:** si la plataforma ya guarda comprobante de domicilio y tarjeta patronal (encargo 6 de V).
8. **Reglamento de la LFPDPPP 2025:** si al publicarse cambia la minimización de las emisiones no exhibidas (C8).

---

## Impacto en el sistema (resumen)

- **Nuevas:** REPSE_DILIGENCIAS, REPSE_EMISIONES, REPSE_PREPARACION y REPSE_ATIENDE_VISITAS (VI.8).
- **Cambian:** REPSE_NOTIFICACIONES (tipos de diligencia), REPSE_CONTRATO_NIVEL (factor 6), REPSE_TABLA_PLAZOS (tres filas), TABLA_CONSERVACION (filas C1 a C8), DOC_FOLIO_TIPO (tipo de F6).
- **Encargos propuestos (los escribe el Cerebro):** Axia Plataforma (V, seis puntos) y Axia CYA (contradicción C3).
- **Cierra:** F2, VII.7; F5, VII.5; hilo 1, VII.12 (con fuentes ◐ en VII.3 y VII.4). **Sigue abierto:** hilo 1, VII.10 (anexo 6).
