# Corte — Política de trabajo híbrido y jornada flexible

Hilo 6 de Axia Compliance (punto 4 del mapa, orden D5) · Corte 3, versión final · 16/12/2026 · Estado: **aprobado por el usuario en revisión final el 16/12/2026** (H1 a H6 y texto de VII.1 a VII.3).

**Cambios del corte 3 (16/12/2026):** el usuario aprobó en revisión final el texto de COMP-HJ, COMP-HS y COMP-HR tal como está en VII.1 a VII.3 («Aprobados», sobre las versiones en Word de `/mnt/project-files/hilo-6/revision/`). Sin cambios de texto.

**Cambios del corte 2 (16/12/2026):** el usuario aprobó H1 a H6 con la recomendación (sección X). El texto de VII ya las recogía y no cambia. Se agrega la regla transitoria de C10 (VIII, regla 9), por la pregunta del usuario sobre los retardos mientras Axia RH no atienda el encargo. Los encargos de IX quedan firmes para que el Cerebro los escriba.

**Encargo:** la política a la que remite el RIT, art. 22.1: «La solicitud, la autorización, las obligaciones, el cambio y la revocación de los días en casa y de los horarios flexibles se rigen por la política de trabajo híbrido y jornada flexible de la Empresa. Sin autorización conforme a esa política, no se labora en casa ni con horario distinto al pactado.» Registro, sección 1 («Política de trabajo híbrido y jornada flexible», por diseñar, congruente con la de teletrabajo); mapa, sección 8, punto 4; encargo de Axia NOMs del 07/12/2026 (congruencia con el 6.4 de NOM037-PT); alerta del módulo H del paquete de contratación (5.4: «Alertar si el reglamento interior no regula la solicitud, la autorización y el cambio de los días en casa»).

**Alcance (qué no repite).** El contrato ya pacta la modalidad híbrida (módulo H, M-H.1 a M-H.8: modalidad base presencial, días y porcentaje, lugar, equipo, apoyo de gastos, seguridad de la información, seguridad y salud, ajuste y terminación) y la jornada de los días en casa (cláusula CL_DIAS_CASA, 6.7). El módulo 5 de Axia RH ya decide los instrumentos (presencial a híbrido por convenio MOD-1; ajuste o revocación dentro del híbrido por comunicado MOD-2 con TELE_AVISO_DIAS; más del 40 %, convenio de teletrabajo). El RIT, art. 22.2 a 22.6, ya fija registro sin ubicación, contacto y desconexión, herramientas y regreso sin disminución. COMP-TI ya regula el trabajo fuera del centro (apartado 8) y los dispositivos personales (apartado 7). NOM037-PT ya regula el teletrabajo, incluido su horario flexible (6.4). **Esta política regula lo que falta:** quién puede pedir días en casa u horario flexible, con qué criterios se decide, en qué plazo se responde, cómo se documenta, qué pasa con los días ocasionales, los intercambios y las convocatorias presenciales, y cuándo y cómo se ajusta o revoca la modalidad sin convertir la revocación en una sanción fuera del catálogo.

**Fuentes leídas:** `mapa.md` v1.10 (secciones 1 a 8); `registro-de-decisiones.md` v1.10 (secciones 1 a 4); `README.md` de la línea; NOM037-PT (`axia-noms/especificaciones/anexos/nom-037/NOM-037 - Modelo de política de teletrabajo.md`, completa, con sus apartados C a G); `axia-noms/encargos-para-axia-compliance.md`; especificación de la NOM-037 (NOM037_TELETRABAJO_DE_HECHO); RIT de Axia RH (`axia-rh/especificaciones/rit.md`: arts. 4, 8, 9, 13, 14, 17, 20, 22, 40, 62, 68, 70, 71; Anexo C; tabla de variables eliminadas); registro de Axia RH (módulo H, 26/10/2026; art. 22, 31/10 y 12/11/2026; DIAS_EN_CASA_EMPRESA, 18/11/2026; módulo 5, 15/11 y 01/12/2026); paquete de contratación, versión final (cláusula 6.5 y 6.7; módulos T y H completos; carta responsiva); módulo 5 (instrumentos de días en casa y validaciones); módulo 9 (capas de la jornada esperada, 3.1; consulta para la NOM-037); `base-comun/diccionario-variables.md` v1.24 (TELE_*, HIBRIDO_*, DIAS_EN_CASA_*, PERSONA_JEFATURA, prefijo COMPLIANCE_); COMP-TI (apartados 7 y 8); corte 1 del hilo 5 (COMP-RJ, en `/mnt/project-files/hilo-5/`, PR 21 sin fusionar) y corte 3 del hilo 4 (como modelo de formato).

**Nomenclatura de este corte:** HB-1 a HB-16 son propuestas; H1 a H6, decisiones que pido al usuario; C10, contradicción nueva que propongo al Cerebro; E1 a E16, escenarios. No se usan P, Q, K, D, T, M, S, J ni AD o RJ. (C9 la propuso el hilo 5.)

**Documentos de este corte:** política COMP-HJ («Política de trabajo híbrido y jornada flexible», nombre que usa el RIT); formato COMP-HS («Solicitud y respuesta de días en casa o de horario flexible»); formato COMP-HR («Recordatorio de condiciones de la modalidad»).

**Marcas:** [OBL] requisito legal o condición para que el mecanismo valga; [REC] recomendación; [EST] decisión estratégica; [V] verificado hoy en fuente oficial; [S] fuente secundaria o cotejo hecho por otra línea; [PV] por verificar.

---

## I. Diagnóstico ejecutivo

1. **El RIT ya prometió la política y hoy esa promesa está vacía.** El art. 22.1 dice que sin autorización «conforme a esa política» no se labora en casa ni con horario distinto. Mientras la política no exista, no hay procedimiento para autorizar, la conducta 21 no puede aplicarse y cualquier día en casa tolerado por una jefatura queda sin soporte. Además, el módulo H dispara una alerta en cada alta híbrida mientras la Empresa no tenga la política (paquete, 5.4). Es la última pieza que falta para que el híbrido de Axia RH funcione completo.

2. **El trabajo híbrido no tiene régimen legal propio: lo que no pacte la Empresa, lo resolverá un tribunal con reglas generales.** La LFT solo regula el teletrabajo, que existe cuando más del 40 % del tiempo se presta en el domicilio o en el lugar elegido por la persona, y excluye el trabajo «ocasional o esporádico» (art. 330-A) [S: cotejado por Axia RH y Axia NOMs, texto vigente, última reforma DOF 14/05/2026]. Por debajo de ese umbral no aplican los arts. 330-E y 330-F ni la NOM-037 (cerrado por Axia NOMs el 09/12/2026) [S], pero sí las reglas generales: herramientas a cargo de la Empresa (art. 132, fr. III), jornada máxima y registro (arts. 58 a 68 y 132, fr. XXXIV), riesgo de trabajo en cualquier lugar donde se preste el servicio (art. 474) y no discriminación (arts. 3o., 56 y 133, fr. I) [S]. La política debe llenar ese vacío con reglas propias, sin presentarlas como obligación legal.

3. **El mayor riesgo jurídico no es dar días en casa: es quitarlos mal.** Hay dos formas de perder:
   - **Condición adquirida.** Si los días en casa se dan sin constancia de su carácter revocable, la persona puede alegar que ya forman parte de sus condiciones y que su retiro es una modificación unilateral (RIT, art. 40: las condiciones pactadas solo cambian por acuerdo o en los casos de la Ley). El contrato ya lo mitiga (modalidad base presencial y M-H.8); la política debe evitar que la práctica lo desmienta (días ocasionales que se vuelven fijos, horarios tolerados sin documento).
   - **Sanción disfrazada.** Si la Empresa revoca el híbrido «porque la persona no cumple», la revocación puede leerse como una medida disciplinaria que no está en el art. 77 ni en el Anexo C, impuesta sin la ruta de los arts. 80 y 81. La política debe separar las dos vías: la revocación es un ajuste de la modalidad por falta de sus condiciones objetivas, documentado y con oportunidad previa de corregir; la sanción, si procede, solo por el catálogo (HB-11, H5).

4. **«Jornada flexible» necesita definirse, porque hoy la palabra promete más de lo que el sistema puede ejecutar.** La reforma del DOF del 01/05/2026 agregó al art. 58 un párrafo que permite distribuir la jornada «de común acuerdo» [V parcial: nota del DOF leída en resumen, sin cotejo literal]. Pero redistribuir la jornada (semana comprimida, días largos y cortos) cambia la jornada pactada y, en Axia RH, eso es convenio MOD-1 (módulo 5). Lo que una política puede autorizar con agilidad es otra cosa: mover la hora de entrada y salida sin cambiar la duración ni el tipo de jornada. Propongo que la política regule solo eso (horario escalonado y, si la Empresa lo ofrece, banda de entrada) y remita todo lo demás al convenio (HB-6, H2).

5. **El horario flexible choca hoy con el módulo 5 y el módulo 9 (C10).** El módulo 5 exige convenio para cambiar el horario y el módulo 9 calcula la jornada esperada con el turno de la versión de condiciones, sin una capa para un horario autorizado por política. Si la política autoriza un horario distinto y el sistema no lo conoce, la persona acumula retardos que no lo son (conductas 1 y 22). Propongo que el COMP-HS firmado por ambas partes sea el acuerdo escrito temporal (RIT, art. 40) y que Axia RH lo lea como capa de la jornada esperada (C10 y encargos).

6. **El alcance del horario flexible depende de una decisión del usuario (H1).** El art. 22 del RIT solo se genera con DIAS_EN_CASA_EMPRESA = Sí y se dirige a quienes laboran desde su domicilio. Si la Empresa quiere ofrecer horario flexible también al personal presencial, la remisión debe estar fuera del art. 22. Recomiendo que la política lo cubra para todo el personal, activable por la Empresa, y pedir a Axia RH que mueva la remisión de los horarios flexibles al capítulo de jornada.

7. **El riesgo de discriminación está en la decisión, no en el texto.** Una política que dice «no discriminamos» no prueba nada. Lo que se puede probar es: criterios objetivos escritos, respuesta motivada en plazo, la misma regla para casos iguales y una revisión agregada de solicitudes y negativas por sexo y por área. La política lo convierte en mecanismo (HB-4, HB-5 y HB-15). Es congruente con la perspectiva de género que exige NOM037-PT 6.4 para el teletrabajo y con la reforma de igualdad sustantiva (DOF 15/01/2026) [S].

8. **Lo que sale para otras líneas:** ajuste del art. 22 del RIT, capas nuevas del módulo 9 y regla de revocación del módulo 5 (Axia RH); formularios, alertas del umbral del 40 % y tablero de solicitudes (Axia Plataforma); aviso de que los días ocasionales alimentan NOM037_TELETRABAJO_DE_HECHO (Axia NOMs); capacitación de jefaturas y de personas con días en casa (Axia CYA). Sección IX.

---

## II. Análisis jurídico (Etapa 1)

### II.1 Fuentes y lo que exigen

| Fuente | Qué dice (en lo que importa aquí) | Consecuencia para la política | Marca |
|---|---|---|---|
| LFT, art. 330-A | Teletrabajo: más del 40 % del tiempo en el domicilio o en el lugar elegido por la persona; no lo es el ocasional o esporádico | Por debajo del umbral no rige el capítulo XII Bis; los días ocasionales deben seguir siendo ocasionales (HB-8) y el conjunto no puede rebasar el umbral sin convenio de teletrabajo | [S] Axia RH y Axia NOMs, DOF 14/05/2026 |
| LFT, art. 330-G | El cambio a teletrabajo es voluntario y por escrito, salvo fuerza mayor | Si la suma de días en casa rebasa el 40 %, no basta esta política: convenio MOD-1 con módulo T y NOM037-PT | [S] |
| LFT, art. 132, fr. III | La Empresa proporciona útiles, instrumentos y materiales, salvo que la persona se haya comprometido a usar herramienta propia | Ya pactado en M-H.3 y COMP-TI 7; la política solo remite | [S] |
| LFT, arts. 58 (2.º párrafo nuevo), 59, 61, 66 y 68 (DOF 01/05/2026) | Distribución de la jornada de común acuerdo; máximo semanal decreciente de 48 a 40 h hasta 2030; diaria de 8, 7 y 7.5 h; tiempo extra con nuevos topes | El horario flexible nunca cambia la duración ni el tipo de jornada; redistribuir la jornada es convenio (HB-6). El RIT, art. 8, ya ajusta horarios por reforma | [V parcial] DOF, nota 5786537, leída en resumen |
| LFT, art. 132, fr. XXXIV (DOF 01/05/2026) | Registro electrónico de inicio y término de la jornada; disposiciones de la STPS desde el 01/01/2027 | El registro se hace igual en días en casa y con horario flexible (RIT 22.2; COMP-RJ). El horario autorizado debe estar en el sistema para que el registro haga prueba coherente | [V parcial] |
| LFT, arts. 3o., 56 y 133, fr. I; reforma de igualdad sustantiva (DOF 15/01/2026) | Igualdad de trato y prohibición de discriminar | Criterios objetivos, respuesta motivada y revisión agregada (HB-4, HB-5, HB-15) | [S] |
| LFPED, art. 1, fr. III | Definición de discriminación; incluye, entre otros motivos, la situación familiar y las responsabilidades familiares | Negar por tener hijos o por cuidar a alguien es discriminación; valorarlo a favor es una medida legítima | [PV] cotejo literal pendiente |
| LFT, art. 170, fr. IV | Reposos o reducción de jornada por lactancia | Aplica igual en días en casa; el módulo 9 ya los considera (capa 7). La política solo remite | [S] |
| LFT, art. 474 | Accidente de trabajo: el ocurrido en ejercicio o con motivo del trabajo, «cualquiera que sea el lugar y el tiempo en que se preste» | Un accidente en casa en jornada puede ser riesgo de trabajo; aviso inmediato y registro de jornada como prueba (HB-13). La política no puede excluirlo | [S] |
| LFT, art. 39-A | Periodo de prueba para evaluar si la persona tiene los conocimientos y aptitudes | Permite pedir que la modalidad empiece después del periodo de prueba (H4), sin que sea una condición inferior | [S] |
| LFT, art. 57 y criterios sobre modificación de condiciones (ius variandi, condición adquirida) | La modificación de condiciones se pide al tribunal cuando hay causas que la justifiquen; la jurisprudencia admite cambios no sustanciales justificados | Base del riesgo de III.3: la revocabilidad debe estar pactada (M-H.8) y la revocación, motivada y documentada | [PV] no identifiqué hoy un criterio vigente; no cito registro |
| Reforma de desconexión digital (arts. 3o. Ter y 132) | Diputados la aprobó en marzo de 2026; la Comisión de Trabajo del Senado aprobó el 15/10/2026 un dictamen con cambios (incluye pausas acordadas en teletrabajo con horario flexible, si constan en el CCT o el RIT); vigencia 180 días después de publicarse | **No publicada** al 16/12/2026 según las fuentes consultadas. La política ya reconoce la desconexión (RIT 22.3) y la extiende al horario flexible: fuera del horario autorizado no hay obligación de responder. Revisar al publicarse | [S] prensa (UnoTV, 15/10/2026; Expansión, 05/03/2026) |
| NOM-037-STPS-2023 | Aplica solo al teletrabajo | No aplica al híbrido (Axia NOMs, 09/12/2026). La política no copia sus obligaciones; adopta solo lo útil como buena práctica (autodeclaración del espacio, sin fotografías) | [S] |
| NOM037-PT, 6.4 | Horario flexible para teletrabajo: solicitud en el portal, respuesta escrita en NOM037_DIAS_RESPUESTA_FLEX días naturales (5), motivo de la negativa, perspectiva de género | La política usa el mismo procedimiento, el mismo plazo y el mismo criterio (HB-5 y HB-6) | Modelo aprobado (Axia NOMs, 07/12/2026) |
| NOM-035-STPS-2018 | Entre los factores de riesgo psicosocial está la interferencia en la relación trabajo-familia | El horario flexible y los días en casa son medidas de prevención que la Empresa puede acreditar; no son obligación de la norma | [S] |
| LFPDPPP (2025) | Minimización y finalidad; consentimiento expreso para datos sensibles | El motivo de la solicitud es opcional; nunca se piden datos de salud ni de terceros en este formato; la razón de salud va por la ruta del art. 68 del RIT (HB-5) | [S] por el hilo 4 |

### II.2 Lo que debe poder probarse

Para que una negativa, un ajuste o una revocación resistan una demanda o una queja por discriminación, la Empresa debe poder mostrar:

1. **La solicitud y su fecha**, con lo que la persona pidió.
2. **Los criterios** que se aplicaron, escritos antes de la decisión (la política, con acuse).
3. **La respuesta motivada**, en plazo, con quién decidió.
4. **Que casos iguales se decidieron igual** (revisión agregada de RH; HB-15).
5. **En una revocación:** el pacto de revocabilidad (M-H.8), el hecho que la motiva, el recordatorio previo y la explicación de la persona, y el comunicado MOD-2 con su aviso.
6. **En un horario flexible:** el acuerdo escrito con su vigencia, y que el registro de jornada se midió contra ese horario.

Hoy no existe ninguno de los seis en un formato acreditable. COMP-HS cubre 1, 3 y 6; COMP-HR cubre 5; el tablero de RH, 4; la política con acuse, 2.

### II.3 Diferencias entre lo que declaran los instrumentos y lo que debe ejecutarse

| Instrumento | Declara | Falta para ejecutarlo |
|---|---|---|
| RIT, art. 22.1 | La política regula solicitud, autorización, obligaciones, cambio y revocación | Todo el procedimiento |
| RIT, art. 22 (condición) | Solo existe con DIAS_EN_CASA_EMPRESA = Sí | Si la Empresa ofrece horario flexible a personal presencial, no hay remisión (H1) |
| Contrato, M-H.1 | Los días pueden modificarse por acuerdo escrito, incluso electrónico | Cómo se pide y se registra un intercambio de un día (HB-9) |
| Contrato, M-H.8 | Revocación por «causas justificadas de la operación» o porque «no se cumplan las condiciones de este módulo» | Qué causas son justificadas y cómo se acredita el incumplimiento (HB-11) |
| Módulo 5 | Cambio de horario solo por convenio | Horario flexible temporal (C10) |
| Módulo 9 | Jornada esperada desde el turno de la versión | Capa de horario flexible, de día en casa ocasional y de intercambio (encargos) |
| Paquete, 4.1 | El trabajo a distancia ocasional no requiere módulo; «basta la política de TI» | La política de TI regula la seguridad, no la autorización ni el tope de días (HB-8) |
| NOM037-PT, E.7 | La política de híbrido debe ser congruente con el 6.4 | Mismo plazo y criterio (HB-6) |

---

## III. Depuración (Etapa 2)

Lo que **no** va en la política, y por qué:

| Contenido | Dónde ya está | Decisión |
|---|---|---|
| Porcentaje, días pactados, lugar, equipo y apoyo de gastos | Contrato, M-H.1 a M-H.4 | Remitir |
| Horario, canales, registro y desconexión de los días en casa | Contrato, 6.7; RIT, 22.2 y 22.3 | Remitir; solo se agrega lo del horario flexible y los días ocasionales, que el contrato no cubre |
| Conexión segura, pantallas, impresiones, dispositivos personales | COMP-TI, 7 y 8; carta responsiva | Remitir; repetirlo crearía dos versiones que divergen |
| Teletrabajo, lista de verificación, fotografías, comisión | NOM037-PT y módulo T | Excluir expresamente |
| Lactancia, ajustes razonables | RIT, arts. 66 y 68; módulo 9 | Remitir |
| Instrumentos de cambio (MOD-1, MOD-2) | Módulo 5 | Remitir por su efecto, sin nombrar códigos internos |
| Declaraciones de «cultura de flexibilidad», «confianza», «bienestar» | — | Fuera: sin consecuencia verificable |
| Reuniones periódicas contra el aislamiento con cifra | NOM037-PT, G.1: el usuario las sacó del software | Fuera; solo convocatoria presencial «con anticipación razonable» |
| Monitoreo de productividad en casa | COMP-TI, 8.2 y 9 | Remitir; la política no crea monitoreo nuevo |

Lo que **sí** se conserva aunque parezca repetido: la regla de que el regreso a lo presencial no disminuye salario ni condiciones (RIT 22.5; M-H.8). Se repite una línea porque es la respuesta a la pregunta más frecuente de la persona y porque refuerza que la revocación no es sanción.

---

## IV. Matriz de propuestas (Etapa 3)

### HB-1. Objeto, jerarquía y a quién aplica [OBL]
- **Problema:** la política debe desarrollar el RIT sin contradecirlo (RIT, art. 4) y dejar claro que no regula el teletrabajo.
- **Cambio:** apartado 1: desarrolla el art. 22 del RIT; aplica a quienes tienen o piden días en casa u horario flexible y a sus jefaturas; el teletrabajo se rige por su propia política.
- **Beneficio:** evita que una persona en teletrabajo invoque dos procedimientos distintos.

### HB-2. Definiciones operativas [OBL para que la política se aplique]
- **Cambio:** cuatro términos y solo cuatro: **días en casa pactados** (los del contrato), **día en casa ocasional**, **intercambio** y **horario flexible** (escalonado o banda de entrada).
- **Riesgo si no:** «trabajo remoto», «home office» y «flexibilidad» se usan como sinónimos y una jefatura autoriza de hecho lo que la política no permite.

### HB-3. Quién decide [OBL: responsables identificables]
- **Cambio:** decide la jefatura inmediata (PERSONA_JEFATURA) con visto bueno de RH. RH puede revocar una negativa que no aplique los criterios. Si la jefatura tiene conflicto con la persona (queja o denuncia pendiente entre ellas), decide la dirección del área con RH.
- **Por qué:** la jefatura conoce la operación; RH asegura la igualdad de criterio. El conflicto por denuncia evita represalias (RIT, art. 74).

### HB-4. Criterios de decisión [OBL para acreditar no discriminación]
- **Cambio:** lista cerrada de criterios objetivos (funciones, seguridad de la información, espacio y conexión, cobertura presencial del equipo, periodo de prueba según H4) y lista cerrada de lo que **nunca** se considera (sexo, embarazo, estado civil, responsabilidades familiares en contra de la persona, edad, salud, discapacidad, afiliación sindical, haber presentado una queja o denuncia). Las responsabilidades familiares y de cuidado pueden valorarse **a favor** de la persona.
- **Riesgo si no:** una negativa sin criterio escrito es indefendible ante una queja por discriminación.
- **Nota:** respeta la decisión de Axia RH de no exigir que el puesto «admita» días en casa (TELE_APTO eliminada, 13/11/2026). No hay catálogo por puesto; hay criterios que se aplican caso por caso.

### HB-5. Solicitud y respuesta (formato COMP-HS) [OBL y REC]
- **Cambio:** la solicitud se hace en la Plataforma; el motivo es opcional y nunca se piden datos de salud ni de terceros; la Empresa responde por escrito en DIAS_RESPUESTA_DIAS_EN_CASA días naturales (5 por omisión, igual que NOM037-PT 6.4); la negativa dice qué criterio no se cumple y si puede volver a pedirse antes de COMPLIANCE_HIB_MESES_NUEVA_SOLICITUD. Sin respuesta en plazo **no hay autorización tácita** (el art. 22.1 exige autorización), pero el caso escala a RH, que responde en 3 días hábiles. Una razón de salud o discapacidad se canaliza a la ruta de ajustes razonables del RIT, art. 68, que da preferencia en la flexibilidad.
- **Alternativa descartada:** silencio positivo. Protege a la persona, pero choca con el art. 22.1 y crea días en casa sin convenio ni carta responsiva.

### HB-6. Horario flexible: qué es y qué no es (H2) [EST]
- **Cambio:** la política autoriza solo:
  - **horario escalonado:** entrada y salida fijas distintas del turno, con la misma duración, pausas y tipo de jornada;
  - **banda de entrada** (si la Empresa la ofrece): la persona entra a cualquier hora dentro de una banda de COMPLIANCE_HIB_FLEX_BANDA_MIN minutos y sale al cumplir su jornada; la tolerancia empieza al terminar la banda.
- **No es horario flexible** y va por convenio: cambiar la duración, redistribuir la jornada en la semana (art. 58, 2.º párrafo; semana comprimida), cambiar el tipo de jornada (por ejemplo, de diurna a mixta por terminar después de las 20:00) o los días de descanso.
- **Vigencia:** hasta COMPLIANCE_HIB_FLEX_VIGENCIA_MESES (6 por omisión), renovable con una nueva solicitud. Si la persona lo quiere de forma permanente, se pacta por convenio.
- **Por qué temporal:** un horario distinto sin fecha de término se convierte en condición adquirida y el módulo 5 lo trataría como cambio de jornada sin convenio (C10).

### HB-7. Días en casa pactados: cómo se piden y se formalizan [OBL]
- **Cambio:** solicitud COMP-HS; si se autoriza, el cambio se formaliza por convenio antes de empezar (módulo 5), con la carta responsiva si hay equipo; sin convenio firmado no hay días en casa. Se indica el porcentaje y se recuerda que más del 40 % es teletrabajo, que tiene su propia política y requisitos.
- **Por qué:** el art. 22.1 exige autorización y el módulo 5 exige convenio para pasar de presencial a híbrido. La política solo ordena la secuencia.

### HB-8. Días en casa ocasionales (H3) [EST]
- **Cambio:** hasta COMPLIANCE_HIB_OCASIONALES_MES días por mes calendario (2 por omisión; 0 los desactiva), con autorización previa de la jefatura en la Plataforma, por causa concreta (cita, trámite, falla de transporte, cuidado de un familiar, contingencia local). Reglas: mismo horario y registro; aplican COMP-TI 8 y la desconexión; sin apoyo de gastos; no se acumulan ni se vuelven fijos. Tope conjunto: los días pactados más los ocasionales no rebasan el 40 % en el mes. Si en tres semanas seguidas se pide el mismo día de la semana, la Plataforma avisa a RH para valorar pactar el híbrido.
- **Riesgo si no se regula:** el paquete dice que el ocasional no requiere módulo, pero el RIT dice que sin autorización no se labora en casa. Hoy no hay forma de autorizarlo, y si las jefaturas lo toleran, Axia NOMs lo cuenta en NOM037_TELETRABAJO_DE_HECHO.

### HB-9. Intercambio de días [REC]
- **Cambio:** la persona con días en casa puede cambiar un día en casa por uno presencial de la misma semana, por acuerdo con su jefatura en la Plataforma (M-H.1 lo permite por medios electrónicos). No cambia sus días pactados.
- **Beneficio:** flexibilidad real sin convenio y con registro (el módulo 9 debe leerlo: encargo).

### HB-10. Convocatoria presencial en un día en casa [OBL: NOM037-PT 4.3 como referencia; REC para híbrido]
- **Cambio:** la Empresa puede convocar a la persona al centro en un día en casa, para reuniones, capacitación, entrega de equipo o necesidades de la operación, con anticipación razonable, salvo urgencia. Si se le convoca después de iniciada la jornada, el traslado es tiempo de trabajo. Sin cifra fija (congruente con NOM037-PT, G.1).
- **Riesgo si no:** sin esta regla, cada convocatoria podría alegarse como modificación del contrato.

### HB-11. Ajuste y revocación por la Empresa (H5) [OBL para no crear sanción fuera del catálogo]
- **Causas de operación:** cambio de funciones o de equipo, necesidad de presencia documentada, reorganización, o que la evaluación del desempeño, con los mismos criterios que el personal presencial, muestre que la modalidad afecta los resultados del puesto. Se aplican igual a todas las personas en la misma situación.
- **Falta de condiciones:** no registrar la jornada en días en casa, no atender los canales en la jornada, trabajar desde un lugar no autorizado, un incidente de seguridad de la información por descuido, no presentarse a una convocatoria sin causa.
- **Procedimiento por falta de condiciones:** primero, **recordatorio escrito COMP-HR** con el hecho concreto; la persona puede explicar en COMPLIANCE_HIB_DIAS_EXPLICACION días hábiles (3 por omisión). Si el hecho se repite en los COMPLIANCE_HIB_MESES_RECORDATORIO meses siguientes (3 por omisión), la Empresa puede revocar o reducir los días con el aviso de TELE_AVISO_DIAS días (comunicado del módulo 5).
- **Lo que la revocación no es:** no es medida disciplinaria, no se anota como antecedente, no reduce salario ni condiciones. Si el hecho además es una conducta del Anexo C, se sigue por separado la ruta del RIT.
- **Excepción sin recordatorio:** un incidente grave de seguridad de la información o de seguridad de las personas permite suspender los días en casa de inmediato, mientras se aclara (urgencia del M-H.8).

### HB-12. Regreso a lo presencial a petición de la persona [OBL: M-H.8; REC en la urgencia]
- **Cambio:** con el aviso de TELE_AVISO_DIAS días. **Sin aviso** si en el lugar ya no puede trabajar con seguridad o si vive una situación de violencia familiar: la Empresa lo autoriza al día siguiente, sin pedir pruebas, y solo registra la medida y la fecha.
- **Por qué:** la NOM-037 exige esto para teletrabajo (5.13) y no para el híbrido, pero cuesta poco, protege a la persona y evita que la Empresa quede expuesta por mantener a alguien en un lugar inseguro. Mismo criterio que NOM037-PT 13.

### HB-13. Seguridad y salud en casa [REC; OBL el aviso de accidente]
- **Cambio:** al iniciar, la persona hace una autodeclaración breve de que cuenta con espacio, iluminación, instalación eléctrica y conexión adecuados, y recibe una guía de medidas recomendables (M-H.7). Sin fotografías ni visitas, porque la NOM-037 no aplica. Accidente en jornada: aviso inmediato conforme al RIT, art. 62.
- **Por qué:** el art. 474 hace riesgo de trabajo el accidente en casa en jornada; la autodeclaración y el registro de jornada son la única evidencia razonable de las circunstancias.

### HB-14. Lugar distinto del pactado; fuera del país [EST]
- **Cambio:** trabajar desde un lugar distinto del pactado, aunque sea por unos días, requiere autorización previa de la jefatura y RH; fuera del país, además, autorización de la dirección, que verifica antes seguridad social, fiscal, migración y transferencias de datos.
- **Riesgo si no:** una persona que «trabaja una semana desde otro país» puede generar efectos de seguridad social, fiscales y de protección de datos que la Empresa no evaluó.

### HB-15. Revisión agregada de decisiones [REC, sostiene II.2.4]
- **Cambio:** RH revisa cada semestre las solicitudes, autorizaciones, negativas y revocaciones por área y por sexo, sin datos de cada persona en el informe, y corrige criterios desiguales.
- **Por qué:** es la prueba de que casos iguales se deciden igual; también sirve para la política psicosocial (NOM-035) y para el plan de igualdad.

### HB-16. Cumplimiento, acuse y capacitación (H6) [OBL: RIT 4; REC]
- **Cambio:** acuse con firma de quienes tienen días en casa u horario flexible (en el COMP-HS de su autorización) y de las jefaturas; registro de lectura para el resto. Capacitación breve a quien inicia la modalidad y a las jefaturas (encargo a Axia CYA). Incumplir la política se atiende conforme al RIT, separado de la revocación (HB-11). Nunca es motivo de sanción pedir, ejercer la desconexión ni pedir el regreso.

---

## V. Escenarios (Etapa 4)

| # | Escenario | Qué pasa con esta política |
|---|---|---|
| E1 | Una jefatura deja trabajar en casa a una persona «los viernes» sin solicitud | No hay autorización (RIT 22.1). Si se vuelve patrón, la Plataforma lo detecta por el registro remoto sin día pactado; RH regulariza por convenio o lo detiene. La tolerancia de la jefatura se atiende conforme al RIT, no contra la persona |
| E2 | Negativa a una madre y autorización a un compañero con funciones iguales | La persona puede pedir revisión a RH o usar el canal de denuncias. RH revisa con los criterios escritos; la revisión semestral (HB-15) detecta el patrón. Si hay discriminación, conducta 52 por la ruta del protocolo |
| E3 | Sin respuesta en plazo | No hay autorización tácita; escala a RH, que responde en 3 días hábiles; la demora queda registrada |
| E4 | Persona en periodo de prueba pide días en casa | Según H4: se responde que podrá pedirlo al terminar el periodo, con fecha; no es negativa de fondo |
| E5 | Persona con enfermedad o discapacidad pide días en casa | Ruta de ajustes razonables del RIT, art. 68, con preferencia en la flexibilidad; los datos de salud van al servicio médico, no al COMP-HS |
| E6 | Días pactados (2 de 5) más 2 ocasionales en el mes rebasan el 40 % | La Plataforma no deja autorizar el ocasional que rebasa el tope; si la persona lo necesita de forma regular, se valora el teletrabajo por convenio voluntario |
| E7 | Contingencia ambiental, obra o falla en el centro: la Empresa pide a todo el equipo trabajar desde casa | No es día ocasional a petición de la persona: es una medida de la Empresa por causa ajena (RIT, art. 20). Se pide la conformidad de la persona; quien no tenga condiciones queda a disposición sin perder salario. No cuenta para el tope de ocasionales; si se prolonga más de un mes, se valora el régimen de teletrabajo (art. 330-G, fuerza mayor) |
| E8 | Persona en casa no responde mensajes después de su horario flexible | Desconexión: no es falta. Si no respondía dentro de su horario, es falta de condiciones (HB-11), con recordatorio previo |
| E9 | No registra jornada en sus días en casa dos semanas seguidas | Recordatorio COMP-HR; si se repite en 3 meses, revocación con aviso. Por separado, la conducta 3 del Anexo C si la Empresa decide aplicarla |
| E10 | Laptop robada en un café con información de clientes | COMP-TI 12 (incidente). Si fue por descuido grave, suspensión inmediata de días en casa mientras se aclara (HB-11, excepción); revocación solo con el procedimiento. Disciplinaria, si procede, por conductas 20 o 58 y la ruta del RIT |
| E11 | Accidente en la cocina de su casa durante la jornada | Aviso inmediato (RIT 62); puede ser riesgo de trabajo (art. 474). La autodeclaración y el registro muestran las circunstancias; la Empresa no niega el aviso al IMSS |
| E12 | Quiere trabajar un mes desde otro país | Requiere autorización de la dirección con revisión previa (HB-14). Sin ella, es lugar no autorizado (HB-11) |
| E13 | Revocación a una persona que acaba de denunciar a su jefatura | Decide la dirección del área con RH (HB-3); si la revocación sigue a la denuncia sin causa documentada previa, se presume represalia y se revisa (RIT, art. 74; conducta 55) |
| E14 | Persona con horario flexible cuya vigencia vence | Aviso 15 días antes en la Plataforma; si no renueva, vuelve a su horario base al día siguiente del vencimiento, sin que sea revocación |
| E15 | Persona en teletrabajo (más del 40 %) pide horario flexible por esta política | Se rige por NOM037-PT 6.4; la Plataforma lo dirige ahí. Mismo plazo y criterio, sin duplicar el trámite |
| E16 | Violencia familiar en el domicilio donde trabaja | Regreso inmediato a lo presencial o cambio de días, sin pruebas; solo se registra la medida y la fecha (HB-12). Puede además orientarse con la persona de contacto o el canal |

---

## VI. Estrategia documental (Etapa 5)

### VI.1 Qué regula cada instrumento

| Instrumento | Regula | Esta política |
|---|---|---|
| RIT, art. 22 | Regla general y remisión | La desarrolla |
| Contrato, módulo H y cláusula 6.7 | La modalidad pactada con cada persona | Remite; define «causas justificadas» de M-H.8 |
| Módulo 5 | Instrumento de cada cambio (convenio, comunicado) | Remite por su efecto; pide la regla de C10 |
| Módulo 9 | Jornada esperada y registro | Pide capas nuevas (encargo) |
| COMP-TI | Seguridad de la información fuera del centro; dispositivos | Remite |
| COMP-RJ (hilo 5) | Cuándo y cómo se registra | Remite; su ventana se mide contra el horario autorizado |
| NOM037-PT | Teletrabajo y su horario flexible | Excluye el teletrabajo; usa el mismo plazo y criterio |
| Protocolo (COMP-PR) y canal (COMP-CD) | Discriminación, represalias | Remite para quejas sobre negativas y revocaciones |
| Política psicosocial (versión Compliance) | Entorno organizacional | La revisión agregada (HB-15) le aporta evidencia |

### VI.2 Contradicción C10 (propuesta al Cerebro)

**C10. Horario flexible autorizado por política frente al módulo 5 (cambio de horario solo por convenio) y al módulo 9 (jornada esperada solo desde la versión de condiciones).**
- **Dónde:** RIT, art. 22.1 (los horarios flexibles se rigen por la política); módulo 5 («Jornada: convenio si … cambia … el horario»); módulo 9, 3.1 (capas 1 a 10, sin horario por política).
- **Efecto si no se resuelve:** la política autoriza un horario que el sistema no conoce; la persona acumula retardos falsos (conductas 1 y 22) o la Empresa tiene que hacer un convenio por cada horario temporal, que es lo que la política quiere evitar.
- **Propuesta:** el COMP-HS de horario flexible, firmado por ambas partes y con vigencia, es el acuerdo escrito temporal que exige el RIT, art. 40, y no modifica la versión de condiciones; Axia RH lo agrega como capa de la jornada esperada del módulo 9 (entre las capas 2 y 3), con la regla de la banda y la tolerancia. El horario permanente sigue por convenio. Encargo a Axia RH.

### VI.3 Lo que pide el horario flexible a la remisión del RIT (H1)

Si el usuario decide que el horario flexible aplique también al personal presencial (H1, recomendación), la remisión debe salir del art. 22, que solo existe con DIAS_EN_CASA_EMPRESA = Sí. Propuesta a Axia RH: un párrafo nuevo en el art. 8 («Las personas trabajadoras pueden solicitar un horario flexible conforme a la política de trabajo híbrido y jornada flexible de la Empresa. Sin esa autorización se labora en el horario pactado.»), condicionado a COMPLIANCE_HIB_FLEX = Sí, y quitar «y de los horarios flexibles» del 22.1 o dejarlo como remisión cruzada. Es un cambio que exige depósito, por lo que conviene hacerlo junto con otros ajustes del RIT ya pedidos (RH-10, RH-13). Mientras tanto, la política puede aplicarse al personal presencial como acuerdo voluntario por escrito (RIT, art. 40), sin conducta 21 para esa parte hasta que el RIT lo recoja.

---

## VII. Redacción propuesta (Etapa 6)

### VII.1 Política (COMP-HJ)

[Condición de generación, no se imprime: se genera si DIAS_EN_CASA_EMPRESA = Sí o COMPLIANCE_HIB_FLEX = Sí. Los apartados 3 a 7 solo con DIAS_EN_CASA_EMPRESA = Sí; el apartado 8, solo con COMPLIANCE_HIB_FLEX = Sí.]

**POLÍTICA DE TRABAJO HÍBRIDO Y JORNADA FLEXIBLE DE {{PATRON_RAZON_SOCIAL}}**

Versión {{COMPLIANCE_HIB_VERSION}} · Vigente desde el {{COMPLIANCE_HIB_FECHA}}

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece cómo se solicitan, autorizan, cambian y terminan [SI DIAS_EN_CASA_EMPRESA = Sí]los días de trabajo en casa[FIN SI][SI DIAS_EN_CASA_EMPRESA = Sí Y COMPLIANCE_HIB_FLEX = Sí] y [FIN SI][SI COMPLIANCE_HIB_FLEX = Sí]los horarios flexibles[FIN SI], con qué criterios decide la Empresa y qué corresponde a cada parte. Desarrolla el Reglamento Interior de Trabajo y no lo contradice.

1.2. Aplica a las personas trabajadoras que tienen o solicitan [SI DIAS_EN_CASA_EMPRESA = Sí]días en casa[FIN SI][SI DIAS_EN_CASA_EMPRESA = Sí Y COMPLIANCE_HIB_FLEX = Sí] u [FIN SI][SI COMPLIANCE_HIB_FLEX = Sí]horario flexible[FIN SI], y a sus jefaturas.

1.3. No regula el teletrabajo, que existe cuando más del 40 % del tiempo de la jornada se presta fuera del centro de trabajo en el lugar convenido. El teletrabajo se rige por la política de teletrabajo de la Empresa y por su contrato.

1.4. Pedir días en casa u horario flexible es un derecho de toda persona trabajadora. Obtenerlos depende de los criterios de esta política, que se aplican igual a todas las personas.

#### 2. Términos que usa esta política

2.1. **Días en casa pactados:** los días fijos en que la persona trabaja desde su domicilio, o desde el lugar convenido, conforme a su contrato. Su modalidad base sigue siendo la presencial.

[SI DIAS_EN_CASA_EMPRESA = Sí]
2.2. **Día en casa ocasional:** un día suelto de trabajo desde casa, autorizado por una causa concreta, que no forma parte de los días pactados.

2.3. **Intercambio:** el cambio de un día en casa pactado por un día presencial de la misma semana.
[FIN SI]

[SI COMPLIANCE_HIB_FLEX = Sí]
2.4. **Horario flexible:** un horario de entrada y salida distinto del pactado, con la misma duración de la jornada, las mismas pausas y el mismo tipo de jornada, autorizado por un tiempo determinado.
[FIN SI]

#### 3. Quién decide y con qué criterios

3.1. Decide la jefatura inmediata, con el visto bueno de Recursos Humanos. Si entre la persona y su jefatura hay una queja o denuncia en trámite, decide la dirección del área con Recursos Humanos.

3.2. Para decidir se consideran solo estos criterios:
- que las funciones del puesto, o una parte identificable de ellas, puedan realizarse a distancia o en ese horario sin afectar la atención a personas, la operación de equipos ni la seguridad;
- que la Empresa pueda proporcionar el equipo y los accesos seguros que exige la política de uso de tecnologías de la información;
- que la persona cuente con un espacio adecuado y conexión suficiente, conforme a su propia declaración;
- que el equipo de trabajo pueda cubrir las necesidades presenciales de la operación;
[SI COMPLIANCE_HIB_PERIODO_PRUEBA = Sí]- que la persona haya concluido su periodo de prueba o de capacitación inicial, cuando lo tenga.[FIN SI]

3.3. Nunca se considera en contra de la persona su sexo, embarazo, estado civil, responsabilidades familiares o de cuidado, edad, condición de salud o discapacidad, origen, religión, preferencias, afiliación sindical, ni haber presentado una queja o denuncia. Las responsabilidades familiares y de cuidado pueden considerarse a favor de la persona.

3.4. Quien pida días en casa u horario flexible por una condición de salud o una discapacidad puede hacerlo por la vía de ajustes razonables del Reglamento Interior de Trabajo, que da preferencia a las opciones de flexibilidad. En ese caso no necesita explicar su condición en la solicitud.

#### 4. Cómo se solicita y cómo se responde

4.1. La persona presenta su solicitud en la Plataforma. Indica qué pide (días en casa, horario flexible o ambos), desde qué fecha y, si quiere, el motivo. No debe incluir datos de salud ni de otras personas.

4.2. La Empresa responde por escrito dentro de los {{DIAS_RESPUESTA_DIAS_EN_CASA}} días naturales siguientes. La respuesta:
- autoriza lo solicitado;
- autoriza con ajustes, que se explican; o
- lo niega, con el criterio del apartado 3 que no se cumple y la fecha a partir de la cual puede pedirse de nuevo, que no excede de {{COMPLIANCE_HIB_MESES_NUEVA_SOLICITUD}} meses. Si las circunstancias cambian antes, puede pedirse de inmediato.

4.3. Si la Empresa no responde en el plazo, la solicitud pasa a Recursos Humanos, que responde dentro de los 3 días hábiles siguientes. La falta de respuesta no autoriza a trabajar en casa ni en otro horario.

4.4. La persona puede pedir a Recursos Humanos que revise una negativa. Si considera que fue discriminatoria o una represalia, puede además denunciarlo por {{CANAL_DENUNCIAS}}.

[SI DIAS_EN_CASA_EMPRESA = Sí]
#### 5. Días en casa pactados

5.1. Si se autorizan, los días en casa se pactan por escrito antes de empezar, con la entrega del equipo y la firma de la carta responsiva cuando corresponda. Sin ese documento firmado no se trabaja en casa.

5.2. Al iniciar, la persona declara que su espacio de trabajo tiene iluminación, ventilación, instalación eléctrica en buen estado y conexión suficiente, y recibe las recomendaciones de seguridad y salud de la Empresa. No se piden fotografías ni se visita el domicilio.

5.3. En los días en casa rigen el horario, los canales de comunicación, el registro de jornada y la desconexión de su contrato y del Reglamento Interior de Trabajo, y la política de uso de tecnologías de la información. Las horas extra requieren la orden previa del Reglamento.

5.4. Si los días en casa solicitados, solos o con los ocasionales, superan el 40 % del tiempo de la jornada, ya no se trata de trabajo híbrido sino de teletrabajo, que solo procede por acuerdo voluntario y con las condiciones de la política de teletrabajo.

5.5. La persona trabaja solo desde el lugar convenido. Trabajar desde otro lugar, aunque sea por unos días, requiere autorización previa de su jefatura y de Recursos Humanos. Trabajar desde otro país requiere además autorización de la dirección, que se da solo después de revisar sus efectos en seguridad social, impuestos, migración y protección de datos.

#### 6. Días ocasionales, intercambios y convocatorias

[SI COMPLIANCE_HIB_OCASIONALES_MES > 0]
6.1. **Días ocasionales.** La persona puede pedir hasta {{COMPLIANCE_HIB_OCASIONALES_MES}} [SI COMPLIANCE_HIB_OCASIONALES_MES = 1]día[FIN SI][SI COMPLIANCE_HIB_OCASIONALES_MES > 1]días[FIN SI] en casa ocasionales por mes calendario, por una causa concreta, con autorización previa de su jefatura en la Plataforma. Los días ocasionales:
- no se acumulan de un mes a otro ni se convierten en días pactados;
- no generan apoyo de gastos;
- siguen las reglas del apartado 5.3 y la política de uso de tecnologías de la información;
- solo se trabajan con el equipo de la Empresa o con un dispositivo personal autorizado conforme a esa política.

Si la persona necesita trabajar en casa con regularidad, lo pide como días pactados.
[FIN SI]

6.2. **Intercambios.** Quien tenga días en casa pactados puede cambiar uno de ellos por un día presencial de la misma semana, por acuerdo con su jefatura en la Plataforma. El intercambio no modifica sus días pactados.

6.3. **Convocatoria presencial.** La Empresa puede convocar a la persona al centro de trabajo en un día en casa para reuniones, capacitación, entrega o revisión de equipo o necesidades de la operación, con anticipación razonable, salvo urgencia. Si la convocatoria ocurre ya iniciada la jornada, el tiempo de traslado forma parte de ella.

6.4. **Medidas de la Empresa por causas ajenas.** Ante una contingencia, falla de servicios u obra en el centro de trabajo, la Empresa puede pedir trabajar desde casa mientras dure la causa, con la conformidad de la persona. Quien no tenga condiciones para hacerlo queda a disposición de la Empresa conforme al Reglamento Interior de Trabajo, sin afectar su salario. Esos días no cuentan como ocasionales.
[FIN SI]

[SI COMPLIANCE_HIB_FLEX = Sí]
#### 7. Horario flexible

7.1. La persona puede pedir uno de estos horarios:
[SI COMPLIANCE_HIB_FLEX_TIPOS contiene Escalonado]- **escalonado:** una hora de entrada y una de salida fijas, distintas de las de su turno;[FIN SI]
[SI COMPLIANCE_HIB_FLEX_TIPOS contiene Banda de entrada]- **banda de entrada:** la entrada a cualquier hora dentro de los {{COMPLIANCE_HIB_FLEX_BANDA_MIN}} minutos siguientes a la hora de entrada de su turno, y la salida al cumplir su jornada. La tolerancia del Reglamento Interior de Trabajo se cuenta a partir del final de la banda.[FIN SI]

7.2. El horario flexible conserva la duración de la jornada, las pausas y el tipo de jornada pactados, y nunca excede los máximos legales. No puede cambiar los días de descanso ni pasar de una jornada diurna a una mixta o nocturna. Cualquier cambio de ese tipo, la distribución distinta de la jornada en la semana o un horario permanente se pactan por escrito como modificación del contrato.

7.3. El horario flexible se autoriza por escrito hasta por {{COMPLIANCE_HIB_FLEX_VIGENCIA_MESES}} meses y puede renovarse con una nueva solicitud. Al vencer sin renovación, la persona vuelve a su horario pactado al día siguiente. La Plataforma le avisa 15 días antes.

7.4. El registro de jornada, las horas extra y la desconexión se aplican respecto del horario autorizado. Fuera de él, la persona no está obligada a atender comunicaciones de trabajo.

7.5. Si la persona trabaja en teletrabajo, su horario flexible se rige por la política de teletrabajo.
[FIN SI]

[SI DIAS_EN_CASA_EMPRESA = Sí]
#### 8. Ajuste y terminación de los días en casa

8.1. **A petición de la persona.** La persona puede pedir el regreso a la modalidad presencial, o menos días en casa, con {{TELE_AVISO_DIAS}} días de aviso. No necesita aviso si en su lugar de trabajo ya no puede trabajar con seguridad o si vive una situación de violencia familiar: en esos casos la Empresa lo autoriza a más tardar al día siguiente, sin pedirle pruebas ni detalles, y solo registra la medida y su fecha.

8.2. **Por causas de la operación.** La Empresa puede reducir o dejar sin efecto los días en casa, con {{TELE_AVISO_DIAS}} días de aviso, cuando:
- cambian las funciones de la persona o su equipo de trabajo;
- la operación requiere su presencia, por razones que se documentan;
- hay una reorganización del área; o
- la evaluación del desempeño, hecha con los mismos criterios que para el personal presencial, muestra que la modalidad afecta los resultados del puesto.

Estas causas se aplican igual a todas las personas que estén en la misma situación.

8.3. **Por falta de las condiciones de la modalidad.** Son condiciones de la modalidad: registrar la jornada, atender los canales de comunicación durante la jornada, trabajar desde el lugar autorizado, proteger la información conforme a la política de uso de tecnologías de la información y presentarse a las convocatorias del apartado 6.3. Cuando una de ellas no se cumpla:
1. la Empresa envía a la persona un recordatorio escrito con el hecho concreto;
2. la persona puede dar su explicación en la Plataforma dentro de los {{COMPLIANCE_HIB_DIAS_EXPLICACION}} días hábiles siguientes;
3. si el hecho se repite dentro de los {{COMPLIANCE_HIB_MESES_RECORDATORIO}} meses siguientes, la Empresa puede reducir o dejar sin efecto los días en casa con {{TELE_AVISO_DIAS}} días de aviso.

[SI COMPLIANCE_HIB_FLEX = Sí]Las mismas reglas se aplican al horario flexible, cuyas condiciones son cumplir el horario autorizado y registrarlo.[FIN SI]

8.4. Si ocurre un incidente grave de seguridad de la información o de seguridad de las personas, la Empresa puede suspender de inmediato los días en casa mientras lo aclara, y resuelve conforme al apartado 8.3.

8.5. Reducir o dejar sin efecto los días en casa o el horario flexible no es una medida disciplinaria, no se registra como antecedente y no disminuye el salario ni las demás condiciones de trabajo. Si el hecho constituye además una falta del Reglamento Interior de Trabajo, se atiende por separado conforme a este.
[FIN SI]

#### 9. Responsabilidades

9.1. **Jefaturas:** responder en plazo con los criterios del apartado 3; documentar las causas de cualquier ajuste; no tolerar días en casa ni horarios sin autorización; respetar la desconexión.

9.2. **Recursos Humanos:** dar el visto bueno a las respuestas; revisar las negativas que se le pidan; cada semestre, revisar las solicitudes, autorizaciones, negativas y terminaciones por área y por sexo, sin datos de cada persona en el informe, y corregir criterios desiguales.

9.3. **Personas trabajadoras:** cumplir las condiciones de su modalidad u horario; avisar de inmediato cualquier accidente, incidente o cambio en su lugar de trabajo; trabajar en casa o en otro horario solo con autorización.

#### 10. Cumplimiento

10.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo.

10.2. Nunca son motivo de sanción ni de trato distinto: pedir días en casa u horario flexible, recibir una negativa, pedir el regreso a la modalidad presencial, ejercer la desconexión o comunicar una situación de violencia familiar.

#### 11. Difusión y revisión

11.1. Esta política se publica en la Plataforma para todas las personas trabajadoras. Quienes tienen días en casa u horario flexible, y las jefaturas, la firman; las demás confirman su lectura.

11.2. La Empresa la revisa cuando cambie la Ley, el Reglamento Interior de Trabajo o la política de teletrabajo, y cuando la revisión semestral del apartado 9.2 muestre criterios desiguales. Cada versión se comunica con acuse.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}
{{FIRMA_SELLO_EMPRESA}}

---

[Notas de diseño, no se imprimen:
- 10.1 remite a la conducta 21 del Anexo C sin nombrarla, como COMP-TI, COMP-EM y COMP-RJ.
- 4.2 y 7.3 usan el mismo plazo de respuesta que NOM037-PT 6.4; el sistema propone el mismo valor y alerta si difieren (VIII).
- 6.3 no fija anticipación en horas, por congruencia con NOM037-PT, G.1.
- 8.1, segundo supuesto, adopta para el híbrido el criterio de NOM037-PT 13 como buena práctica; no es obligación de la NOM-037 para el híbrido.
- Si el usuario decide H1 en contra, se quitan las condiciones COMPLIANCE_HIB_FLEX del personal presencial y el apartado 7 se limita a quienes tienen días en casa.]

### VII.2 Solicitud y respuesta de días en casa o de horario flexible (COMP-HS)

**SOLICITUD Y RESPUESTA DE DÍAS EN CASA O DE HORARIO FLEXIBLE**

Folio {{COMPLIANCE_HIB_FOLIO}}

**A. Solicitud**

Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}} · Jefatura: {{PERSONA_JEFATURA}}
Fecha de la solicitud: {{COMPLIANCE_HIB_SOLICITUD_FECHA}}

Solicito:
[SI COMPLIANCE_HIB_SOLICITUD_TIPO contiene Días en casa]- Días en casa: {{COMPLIANCE_HIB_SOLICITUD_DIAS}}, a partir del {{COMPLIANCE_HIB_SOLICITUD_INICIO}}. Lugar: {{COMPLIANCE_HIB_SOLICITUD_LUGAR}}.[FIN SI]
[SI COMPLIANCE_HIB_SOLICITUD_TIPO contiene Horario flexible]- Horario flexible: {{COMPLIANCE_HIB_SOLICITUD_HORARIO}}, a partir del {{COMPLIANCE_HIB_SOLICITUD_INICIO}}.[FIN SI]

Motivo (opcional): {{COMPLIANCE_HIB_SOLICITUD_MOTIVO}}

[SI COMPLIANCE_HIB_SOLICITUD_TIPO contiene Días en casa]Declaro que el lugar donde trabajaré tiene iluminación, ventilación, instalación eléctrica en buen estado y conexión suficiente para mi trabajo.[FIN SI]

**B. Respuesta**

Fecha de la respuesta: {{COMPLIANCE_HIB_RESPUESTA_FECHA}} · Decide: {{COMPLIANCE_HIB_RESPUESTA_DECIDE}} · Visto bueno de Recursos Humanos: {{COMPLIANCE_HIB_RESPUESTA_VOBO}}

[SI COMPLIANCE_HIB_RESPUESTA = Autorizada]Se autoriza lo solicitado.[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Autorizada con ajustes]Se autoriza con estos ajustes: {{COMPLIANCE_HIB_RESPUESTA_AJUSTES}}.[FIN SI]
[SI COMPLIANCE_HIB_RESPUESTA = Negada]No se autoriza, porque no se cumple este criterio de la política: {{COMPLIANCE_HIB_RESPUESTA_CRITERIO}}. Explicación: {{COMPLIANCE_HIB_RESPUESTA_MOTIVO}}. Puede solicitarlo de nuevo a partir del {{COMPLIANCE_HIB_NUEVA_SOLICITUD_FECHA}}, o antes si cambian las circunstancias. Puede pedir a Recursos Humanos que revise esta respuesta.[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada Y COMPLIANCE_HIB_SOLICITUD_TIPO contiene Días en casa]Los días en casa inician cuando se firme el convenio correspondiente y, en su caso, la carta responsiva.[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada Y COMPLIANCE_HIB_SOLICITUD_TIPO contiene Horario flexible]
**C. Acuerdo de horario flexible**

Las partes acuerdan que, del {{COMPLIANCE_HIB_FLEX_INICIO}} al {{COMPLIANCE_HIB_FLEX_FIN}}, la Persona Trabajadora laborará en este horario: {{COMPLIANCE_HIB_FLEX_HORARIO}}. Su jornada, sus pausas, su tipo de jornada y sus días de descanso no cambian. Al terminar ese plazo vuelve a su horario pactado, salvo que se renueve. Este acuerdo es temporal y no modifica su contrato. Cualquiera de las partes puede darlo por terminado antes conforme a la política de trabajo híbrido y jornada flexible.
[FIN SI]

[SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]La Persona Trabajadora declara que recibió y conoce la política de trabajo híbrido y jornada flexible, versión {{COMPLIANCE_HIB_VERSION}}.[FIN SI]

{{FIRMA_SELLO_TRAB}} [SI COMPLIANCE_HIB_RESPUESTA ≠ Negada]{{FIRMA_SELLO_EMPRESA}}[FIN SI]

[Regla, no se imprime: la parte A la firma la persona al enviarla; la parte B la emite la Plataforma con el nombre de quien decide; la parte C y la declaración de la política requieren firma de ambas partes. La negativa no requiere firma de la persona: se pone a su disposición en el portal.]

### VII.3 Recordatorio de condiciones de la modalidad (COMP-HR)

**RECORDATORIO DE CONDICIONES DE LA MODALIDAD**

Folio {{COMPLIANCE_HIB_FOLIO}} · Fecha: {{COMPLIANCE_HIB_RECORDATORIO_FECHA}}

{{TRAB_NOMBRE}}:

Conforme a la política de trabajo híbrido y jornada flexible, la Empresa le recuerda que [SI COMPLIANCE_HIB_RECORDATORIO_MODALIDAD = Días en casa]sus días en casa tienen[FIN SI][SI COMPLIANCE_HIB_RECORDATORIO_MODALIDAD = Horario flexible]su horario flexible tiene[FIN SI] como condición {{COMPLIANCE_HIB_RECORDATORIO_CONDICION}}.

Hecho: {{COMPLIANCE_HIB_RECORDATORIO_HECHO}}

Puede dar su explicación en la Plataforma a más tardar el {{COMPLIANCE_HIB_EXPLICACION_LIMITE}}. Si el hecho se repite antes del {{COMPLIANCE_HIB_RECORDATORIO_VENCE}}, la Empresa podrá reducir o dejar sin efecto [SI COMPLIANCE_HIB_RECORDATORIO_MODALIDAD = Días en casa]sus días en casa[FIN SI][SI COMPLIANCE_HIB_RECORDATORIO_MODALIDAD = Horario flexible]su horario flexible[FIN SI], con el aviso que fija la política.

Este recordatorio no es una medida disciplinaria y no se registra como antecedente.

Emite: {{COMPLIANCE_HIB_RECORDATORIO_EMITE}}

[Regla, no se imprime: se pone a disposición de la persona en su portal; no requiere su firma. La explicación queda ligada al folio.]

### VII.4 Lo que cambia en el texto de otros documentos (no se modifican aquí)

| Documento | Cambio que se pide | Quién |
|---|---|---|
| RIT, art. 8 y art. 22.1 | Remisión al horario flexible fuera del art. 22 (si H1 es «todo el personal») | Axia RH (encargo) |
| Módulo 9, 3.1 | Capas: horario flexible (COMP-HS parte C), día ocasional, intercambio, medida de la Empresa por causa ajena | Axia RH (encargo) |
| Módulo 5 | Comunicado de reducción o terminación de días en casa con causa (8.2 u 8.3) y referencia al COMP-HR cuando la causa es 8.3; C10 | Axia RH (encargo) |
| Contrato, M-H.8 | Sin cambio de texto: «causas justificadas» y «condiciones de este módulo» se definen en la política | — |
| NOM037-PT | Sin cambio: E.7 ya pide congruencia | — |

---

## VIII. Impacto en el sistema

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| DIAS_EN_CASA_EMPRESA | Empresa (Axia RH, existente) | Sí/No | Apartados 2.2, 2.3, 5, 6 y 8 |
| COMPLIANCE_HIB_FLEX **nueva** | Configuración propia (empresa) | Sí/No; sin valor por omisión: «¿La Empresa ofrece horario flexible?» | Apartados 2.4 y 7; remisión del RIT (H1) |
| COMPLIANCE_HIB_FLEX_TIPOS **nueva** | Configuración propia | Selección múltiple: Escalonado · Banda de entrada; obligatoria con COMPLIANCE_HIB_FLEX = Sí; por omisión, Escalonado | 7.1 |
| COMPLIANCE_HIB_FLEX_BANDA_MIN **nueva** | Configuración propia | Entero, minutos; 60 por omisión, de 15 a 120; solo con Banda de entrada | 7.1; módulo 9 (retardo desde el fin de la banda más TOLERANCIA_MIN) |
| COMPLIANCE_HIB_FLEX_VIGENCIA_MESES **nueva** | Configuración propia | Entero; 6 por omisión, de 1 a 12 | 7.3; alerta de vencimiento 15 días antes |
| COMPLIANCE_HIB_PERIODO_PRUEBA **nueva** | Configuración propia | Sí/No; Sí por omisión (H4) | 3.2, último criterio |
| DIAS_RESPUESTA_DIAS_EN_CASA (nombre que usó Axia RH; **registro en el diccionario**) | Configuración propia (empresa) | Entero, días naturales; 5 por omisión, de 1 a 15. Si la Empresa tiene NOM037_DIAS_RESPUESTA_FLEX, el sistema propone ese valor y alerta si difieren | 4.2; alerta de respuesta vencida y escalamiento a RH |
| COMPLIANCE_HIB_MESES_NUEVA_SOLICITUD **nueva** | Configuración propia | Entero, meses; 3 por omisión, de 1 a 6 | 4.2 |
| COMPLIANCE_HIB_OCASIONALES_MES **nueva** | Configuración propia | Entero; 2 por omisión, de 0 a 4; 0 desactiva el 6.1 (H3) | 6.1; bloqueo si pactados + ocasionales > 40 % en el mes; aviso a RH si el mismo día de la semana se pide 3 semanas seguidas |
| COMPLIANCE_HIB_DIAS_EXPLICACION **nueva** | Configuración propia | Entero, días hábiles; 3 por omisión, de 2 a 5 | 8.3; COMP-HR |
| COMPLIANCE_HIB_MESES_RECORDATORIO **nueva** | Configuración propia | Entero, meses; 3 por omisión, de 1 a 6 | 8.3; habilita el comunicado de terminación solo con un COMP-HR vigente del mismo tipo de hecho |
| COMPLIANCE_HIB_VERSION / COMPLIANCE_HIB_FECHA **nuevas** | Evento (empresa) | Versión numerada; fecha de vigencia = fecha de firma | Encabezado; acuses |
| COMPLIANCE_HIB_FOLIO **nueva** | Evento (persona) | Folio único por solicitud o recordatorio | COMP-HS, COMP-HR |
| COMPLIANCE_HIB_SOLICITUD_* (_FECHA, _TIPO, _DIAS, _INICIO, _LUGAR, _HORARIO, _MOTIVO) **nuevas** | Evento (persona) | _TIPO: Días en casa · Horario flexible; _DIAS dentro de los días laborados; _MOTIVO opcional, texto con aviso de no incluir datos de salud ni de terceros | COMP-HS A |
| COMPLIANCE_HIB_RESPUESTA y _FECHA, _DECIDE, _VOBO, _AJUSTES, _CRITERIO, _MOTIVO **nuevas**; COMPLIANCE_HIB_NUEVA_SOLICITUD_FECHA (calculada) | Evento (persona) | _RESPUESTA: Autorizada · Autorizada con ajustes · Negada; _CRITERIO, lista cerrada del 3.2, obligatoria con Negada; _DECIDE ≠ la jefatura cuando hay queja o denuncia en trámite entre ambas (la Plataforma solo sabe que existe, sin contenido) | COMP-HS B |
| COMPLIANCE_HIB_FLEX_INICIO, _FIN, _HORARIO **nuevas** | Evento (persona) | _FIN ≤ _INICIO + COMPLIANCE_HIB_FLEX_VIGENCIA_MESES; _HORARIO valida duración, pausas, tipo de jornada y descanso iguales a la versión de condiciones (bloqueo si cambian: se propone convenio) | COMP-HS C; capa del módulo 9 |
| COMPLIANCE_HIB_OCASIONAL **nueva** | Evento (persona y día) | Fecha, causa (lista: cita, trámite, transporte, cuidado, contingencia local, otra), autorización de la jefatura | 6.1; módulo 9; NOM037_TELETRABAJO_DE_HECHO |
| COMPLIANCE_HIB_INTERCAMBIO **nueva** | Evento (persona) | Día en casa que se cambia y día presencial, misma semana; acuerdo de la jefatura | 6.2; módulo 9 |
| COMPLIANCE_HIB_MEDIDA_EMPRESA **nueva** | Evento (centro o área) | Causa, fechas, personas; no cuenta como ocasional | 6.4; módulo 9 |
| COMPLIANCE_HIB_RECORDATORIO_* (_FECHA, _MODALIDAD, _CONDICION, _HECHO, _EMITE) y COMPLIANCE_HIB_EXPLICACION_LIMITE, COMPLIANCE_HIB_RECORDATORIO_VENCE (calculadas) **nuevas** | Evento (persona) | _CONDICION, lista cerrada del 8.3 | COMP-HR; 8.3 |
| COMPLIANCE_HIB_URGENTE **nueva** | Evento (persona); acceso restringido a RH | Solo medida (regreso presencial o cambio de días) y fecha; sin causa visible para la jefatura cuando sea violencia familiar | 8.1 |
| TELE_AVISO_DIAS, TELE_DIAS, TELE_DOMICILIO, PORC_TIEMPO_DOMICILIO, HIBRIDO_ACTIVO, TELETRABAJO_ACTIVO, PERSONA_JEFATURA, TOLERANCIA_MIN, CANAL_DENUNCIAS, TRAB_NOMBRE, PUESTO, AREA, PATRON_RAZON_SOCIAL, REP_NOMBRE, FIRMA_SELLO_*, LUGAR_FIRMA, FECHA_FIRMA | Existentes | Sin cambio | Reutilizadas |

**Reglas del sistema:**
1. **Generación:** COMP-HJ con DIAS_EN_CASA_EMPRESA = Sí o COMPLIANCE_HIB_FLEX = Sí. Al publicarse, la alerta del módulo H (paquete, 5.4) se apaga.
2. **Acuse (H6):** tarea «Lee y confirma» con registro de lectura para todo el personal; firma de las jefaturas y de quien tenga días en casa u horario flexible (en el COMP-HS). Nueva versión, nueva firma.
3. **Solicitud:** formulario en el portal; plazo con alerta a la jefatura al 60 % del plazo y escalamiento automático a RH al vencer; nunca autorización tácita.
4. **Días en casa autorizados:** generan la tarea de convenio en el módulo 5 (MOD-1, módulo H) y, si hay equipo, la carta responsiva. Sin convenio firmado no se habilita el registro de origen remoto como día pactado.
5. **Tope del 40 %:** por persona y mes calendario, días pactados + ocasionales ≤ 40 % de los días laborables esperados; el formulario de ocasionales bloquea el exceso. Las medidas de la Empresa (6.4) se muestran aparte.
6. **Revocación por 8.3:** el comunicado del módulo 5 solo se habilita si existe un COMP-HR del mismo tipo de condición dentro de COMPLIANCE_HIB_MESES_RECORDATORIO meses y venció el plazo de explicación; con la causa 8.4, sin COMP-HR, marcada como suspensión inmediata.
7. **Tablero de RH (HB-15):** por semestre, por área y por sexo (TRAB_SEXO): solicitudes, autorizaciones, negativas por criterio, revocaciones por causa. Sin nombres.
8. **Conservación:** COMP-HS, COMP-HR y eventos, con el expediente laboral (fila nueva en la tabla de conservación por el plazo del expediente; [PV] confirmar el plazo con Axia Plataforma).
9. **Regla transitoria de C10 (mientras Axia RH no agregue la capa del horario flexible al módulo 9):** la Plataforma marca en la prenómina a las personas con un acuerdo de horario flexible vigente (COMP-HS C) y sus incidencias de retardo y de registro fuera de horario quedan en «revisión de RH» en lugar de aplicarse. RH las compara con el horario autorizado y descarta las que no lo son antes de cerrar el periodo. Ningún retardo de esas personas cuenta para las conductas 1 y 22 del Anexo C sin esa revisión. Al atenderse el encargo, la regla desaparece y el cálculo es automático.

---

## IX. Lo que pido al Cerebro (encargos y registro)

Los escribe el Cerebro en los archivos de encargos al cerrar el hilo; aquí solo se proponen.

**Axia RH**
1. **RIT, arts. 8 y 22.1** (si H1 = todo el personal): remisión del horario flexible en el art. 8 condicionada a COMPLIANCE_HIB_FLEX = Sí; ajuste del 22.1. Depósito junto con otros cambios pendientes.
2. **Módulo 9, 3.1:** capas nuevas, en este orden de prioridad: horario flexible autorizado (COMP-HS C, con banda y tolerancia desde el fin de la banda), intercambio, día ocasional (se espera registro remoto sin ubicación), medida de la Empresa por causa ajena. Las cuatro se exponen en la consulta para la NOM-037 con su tipo.
3. **Módulo 5:** C10 (el COMP-HS C es acuerdo temporal que no cambia la versión de condiciones); comunicado de reducción o terminación de días en casa con causa (8.2 u 8.3) y regla 6 de VIII; la terminación del horario flexible no requiere comunicado (vence o la termina una parte con la Plataforma).
4. **Variable:** confirmar que DIAS_RESPUESTA_DIAS_EN_CASA pasa a configuración propia de Axia Compliance con el mismo nombre.

**Axia Plataforma**
5. Registro de las variables de VIII en el diccionario (prefijo COMPLIANCE_HIB_ y DIAS_RESPUESTA_DIAS_EN_CASA).
6. Formularios: solicitud COMP-HS, respuesta, acuerdo de horario flexible con firma, día ocasional, intercambio, recordatorio COMP-HR con explicación, regreso urgente (acceso restringido).
7. Alertas: respuesta por vencer y vencida; vigencia del horario flexible; tope del 40 %; mismo día de la semana tres semanas seguidas; días con registro remoto sin autorización.
8. Tablero semestral de HB-15 y fila de conservación.

**Axia NOMs** (aviso)
9. Los días ocasionales y las medidas de la Empresa llegan del módulo 9 con su tipo; NOM037_TELETRABAJO_DE_HECHO puede distinguirlos. Plazo de respuesta igual al de NOM037_DIAS_RESPUESTA_FLEX.

**Axia CYA**
10. Capacitación: (a) jefaturas, al asumir el puesto y cada año: criterios del apartado 3, respuesta motivada, no discriminación, desconexión y gestión de equipos híbridos; (b) personas que inician días en casa u horario flexible: condiciones de la modalidad, registro, seguridad de la información en casa y medidas de seguridad y salud recomendables. Preguntas de comprobación en el corte final.

**Registro**
11. C10 (sección 4) y decisiones H1 a H6 cuando el usuario las resuelva.

---

## X. Decisiones del usuario (16/12/2026, todas con la recomendación)

Aprobadas por el usuario el 16/12/2026 («aprobados»), provisionales hasta su revisión final del texto. Valores que quedan fijos: COMPLIANCE_HIB_FLEX para todo el personal cuando la Empresa lo active (H1, con el encargo del art. 8 del RIT); COMPLIANCE_HIB_FLEX_VIGENCIA_MESES = 6, solo escalonado o banda de entrada (H2); COMPLIANCE_HIB_OCASIONALES_MES = 2 (H3); COMPLIANCE_HIB_PERIODO_PRUEBA = Sí (H4); COMPLIANCE_HIB_MESES_RECORDATORIO = 3, con suspensión inmediata por incidente grave (H5); firma de quien usa la modalidad y de las jefaturas, lectura del resto (H6).

| # | Decisión | Opciones | Recomendación |
|---|---|---|---|
| **H1** | ¿A quién se ofrece el horario flexible? | (a) A todo el personal, si la Empresa lo activa; (b) solo a quien tiene días en casa | **(a).** Es donde más se usa (cuidados, traslados) y es la medida más barata de igualdad. Exige mover la remisión del RIT (VI.3); mientras tanto vale como acuerdo voluntario |
| **H2** | ¿Cómo se autoriza el horario flexible? | (a) Acuerdo temporal en el COMP-HS, hasta 6 meses renovables, solo escalonado o banda de entrada; (b) siempre por convenio de modificación | **(a).** Ágil y sin condición adquirida, porque vence. Lo permanente y la semana comprimida van por convenio. Requiere C10 |
| **H3** | ¿Se permiten días en casa ocasionales? | (a) Sí, hasta 2 por mes con autorización previa y tope conjunto del 40 %; (b) no, solo días pactados | **(a).** Ya ocurren de hecho; regularlos evita que se vuelvan teletrabajo o condición adquirida sin control |
| **H4** | ¿Puede pedirse durante el periodo de prueba? | (a) Sí, desde el ingreso; (b) solo al terminar el periodo de prueba o de capacitación inicial | **(b),** configurable. El periodo existe para evaluar a la persona en el puesto; no es condición inferior porque la regla es igual para todas |
| **H5** | ¿Cómo se revoca por incumplimiento? | (a) Recordatorio escrito, explicación y revocación solo si se repite en 3 meses; (b) revocación directa con aviso | **(a).** La revocación directa por «no cumplir» parece sanción fuera del catálogo. El recordatorio es la prueba de que se dio oportunidad. Incidente grave: suspensión inmediata |
| **H6** | ¿Cómo se acusa la política? | (a) Firma de quien tiene días en casa u horario flexible y de las jefaturas; lectura del resto; (b) firma de todo el personal | **(a).** La conducta 21 solo importa a quien puede incumplirla; firmar sin tener la modalidad agrega trámite sin efecto |

---

## XI. Pendientes de validación

1. **Texto literal de la reforma del DOF del 01/05/2026** (art. 58, segundo párrafo): leído en resumen del DOF y de despachos; falta cotejo literal antes de la versión final.
2. **Reforma de desconexión digital:** no publicada al 16/12/2026 según prensa; si se publica, revisar 7.4 y la remisión del RIT, sobre todo las «pausas acordadas» con horario flexible, que el dictamen del Senado ligaría al CCT o al RIT.
3. **Criterios sobre condición adquirida y modificación de condiciones (art. 57; ius variandi):** no cité registro; buscar criterio vigente para el apoyo de III.3 y HB-11.
4. **LFPED, art. 1, fr. III:** cotejo de «responsabilidades familiares» como motivo de discriminación.
5. **Trabajo desde el extranjero (5.5):** efectos de seguridad social y fiscales; la política solo exige revisión previa y no da reglas, porque dependen de cada caso.
6. **Plazo de conservación** de las solicitudes (VIII, regla 8).
7. **Valor por omisión de COMPLIANCE_HIB_FLEX_BANDA_MIN** (60 minutos): propuesta del hilo, sin fuente.
