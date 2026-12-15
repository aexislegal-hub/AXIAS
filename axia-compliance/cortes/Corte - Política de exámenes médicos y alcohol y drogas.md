# Corte — Política de exámenes médicos y de pruebas de alcohol y drogas

Hilo 4 de Axia Compliance · Corte 3, versión final · 15/12/2026 · Estado: **aprobado por el usuario en revisión final el 15/12/2026** (M1 a M6 y texto de VII.1 a VII.3).

**Cambios del corte 3 (15/12/2026):** el usuario aprobó en revisión final el texto de COMP-EM, COMP-ES y COMP-EA tal como está en VII.1 a VII.3 («aprobados», sobre las versiones en Word de `/mnt/project-files/hilo-4/revision/`). Sin cambios de texto.

**Cambios del corte 2 (15/12/2026):** el usuario aprobó M1 a M6 con la recomendación (sección X). El texto de VII ya las recogía y no cambia. Valores por omisión que quedan fijos: un solo documento (COMP-EM, con COMP-ES y COMP-EA); COMPLIANCE_AD_ALEATORIAS_PERIODICIDAD = mes; COMPLIANCE_AD_ALEATORIAS_PORCENTAJE = 25; COMPLIANCE_AD_DIAS_CONTRAANALISIS = 2, a cargo de la Empresa; autodeclaración sin sanción (11.1); COMPLIANCE_EM_EGRESO = Sí. Por M2, el encargo RH-10 (ajuste del art. 60.3 para confirmar alcohol) queda firme; mientras Axia RH no lo atienda, rige la nota de redacción de 8.4. Los encargos de IX quedan firmes para que el Cerebro los escriba.

**Encargo:** la política a la que remiten el RIT (arts. 59 a 61, conductas 33, 34, 49 y 50 del Anexo C), el aviso de privacidad para personas trabajadoras (datos de salud, finalidad e) y el programa de la NOM-030 de Axia NOMs (apartado 3: «Las medidas de prevención del consumo de alcohol y drogas se rigen por la política de la Empresa en la materia», condicionado a COMPLIANCE_POLITICA_ADICCIONES). Mapa, sección 8, punto 4; registro, sección 1 («Políticas de exámenes médicos y de alcohol y drogas», por diseñar).

**División del punto 4 del mapa.** El mapa agrupa en el punto 4 cuatro documentos: exámenes médicos y alcohol y drogas, registro de jornada, trabajo híbrido y cláusula con contratistas (NOM-017). Con la regla «un documento por hilo» (D5), **este hilo solo trabaja la política de exámenes médicos y de alcohol y drogas**. Propongo al Cerebro abrir un hilo para cada uno de los otros tres, en este orden: registro de jornada (las disposiciones de la STPS del registro electrónico rigen desde el 01/01/2027, según el RIT, 11.3), trabajo híbrido (congruente con el 6.4 de NOM037-PT) y cláusula con contratistas. La cláusula con contratistas debe recoger además lo que señala el escenario E13 de este corte (ingreso de personal de contratistas con signos de intoxicación).

**Fuentes leídas:** `mapa.md` (secciones 3, 7 y 8); `registro-de-decisiones.md` v1.7 (secciones 1, 2 y 4); `encargos-para-axia-noms.md`; `axia-noms/encargos-para-axia-compliance.md`; `axia-rh/encargos-para-axia-compliance.md`; `axia-plataforma/encargos-para-axia-compliance.md`; RIT (especificación de Axia RH, v1.9: arts. 4, 5, 55 a 63, 76 a 86; Anexo C; 8.4; 11.2 y 11.3); registro de Axia RH (decisiones de los arts. 59 a 61, 4.3 bis y tabla 5.6); `axia-rh/especificaciones/parametros/conservacion-axia-rh.md` (fila 19); paquete de contratación, versión final (aviso de privacidad para personas trabajadoras, apartados 5, 6, 7 y 10; aviso para candidatos); NOM-030 de Axia NOMs (diagnóstico y diseño, secciones 1.3, 2, 8, 9 y 10; modelo de programa, apartado 3 y variables); diccionario de variables v1.24 (PUESTO_CRITICO_SEGURIDAD, PUESTOS_CRITICOS_SEGURIDAD, DATOS_SENSIBLES_ACCESO, prefijo COMPLIANCE_, COMPLIANCE_POLITICA_ADICCIONES); modelos COMP-TI y COMP-CI (estructura y estilo).

**Nomenclatura de este corte:** AD-1 a AD-16 son propuestas; M1 a M6, decisiones que pido al usuario; C7 y C8, contradicciones nuevas que propongo al Cerebro; E1 a E16, escenarios. No se usan P, Q, K, D ni T.

**Marcas:** [OBL] requisito legal o condición para que el mecanismo valga; [REC] recomendación; [EST] decisión estratégica; [V] verificado hoy en fuente oficial; [S] fuente secundaria; [PV] por verificar.

---

## I. Diagnóstico ejecutivo

1. **El RIT ya tiene la regla; le falta el procedimiento.** Los arts. 59 a 61 dicen qué se puede hacer (exámenes periódicos, pruebas en tres supuestos, confirmación en laboratorio, datos de salud separados), pero no dicen cómo. Hoy la Empresa no podría acreditar ante un tribunal quién decidió practicar una prueba, con qué signos, cómo se tomó y custodió la muestra, ni por qué Recursos Humanos supo lo que supo. Sin eso, la conducta 34 (positivo confirmado en puesto crítico) y la 50 (presentarse bajo los efectos) son muy difíciles de sostener, y la prueba misma puede volverse en contra de la Empresa como trato discriminatorio o como tratamiento ilícito de datos sensibles.

2. **El art. 59 quedó corto a propósito, y la política debe llenarlo sin contradecirlo.** Axia RH quitó del art. 59 los tipos de examen y las variables de periodicidad (RIT, 11.2, fila 59). La política los recupera: tipos de examen, quién fija la periodicidad (el servicio médico según el riesgo del puesto y las normas oficiales aplicables) y qué nunca se pide. La LFT limita el objeto del examen obligatorio: comprobar que la persona «no padece alguna incapacidad o enfermedad de trabajo, contagiosa o incurable» (art. 134, fr. X) [S, cotejado en dos compilaciones; la copia oficial de la Cámara solo se pudo leer hasta el art. 134, fr. V]. Todo lo que exceda ese objeto (chequeos generales, bienestar) solo puede ser voluntario.

3. **Una prueba positiva no es, por sí sola, la causal de rescisión.** La LFT sanciona «concurrir… a sus labores en estado de embriaguez o bajo la influencia de algún narcótico o droga enervante», salvo prescripción médica avisada antes de iniciar el servicio (art. 47, fr. XIII; art. 135, fr. IV y V) [S]. Un análisis de orina puede salir positivo días después del consumo, sin que la persona esté «bajo la influencia» en el trabajo. El RIT ya lo reconoce: el positivo confirmado solo es falta autónoma en un puesto crítico (conducta 34, grave), y la medida «se determina por los hechos» (art. 60.4). La política lo respeta: fuera de los puestos críticos, el positivo sin signos no es falta; lo que se sanciona es la conducta (49 o 50), probada por los hechos.

4. **El diseño de los datos es la mitad de la política.** El RIT ya decidió que Recursos Humanos solo recibe el dictamen de aptitud y el resultado confirmado (art. 61). La política convierte esa regla en un flujo: el servicio médico emite una constancia con categorías cerradas (COMP-EA) y nada más sale de él; la jefatura solo conoce si la persona puede trabajar y con qué restricciones funcionales; el resultado preliminar nunca llega a Recursos Humanos. Además, el positivo justificado por prescripción médica se reporta junto con el negativo, para que Recursos Humanos no se entere de qué medicamento o tratamiento usa la persona (AD-11, [EST]).

5. **Hay dos contradicciones que no deben resolverse en silencio.**
   - **C7.** El RIT, art. 60.3, exige confirmar en laboratorio todo resultado preliminar positivo. Para alcohol eso es poco práctico: el alcohol se elimina en horas y la confirmación usual es una segunda prueba en aire espirado con equipo de mayor precisión o una prueba en sangre. Propongo pedir a Axia RH un ajuste y, mientras tanto, aplicar la regla más favorable (M2).
   - **C8.** El aviso de privacidad para personas trabajadoras trata los datos de salud de los exámenes y pruebas sin consentimiento expreso. La LFPDPPP 2025 exige consentimiento «expreso y por escrito» para datos sensibles (art. 8) y exime del consentimiento cuando una disposición jurídica lo disponga o para cumplir obligaciones de la relación jurídica (art. 9, fr. I y IV) [V]. La ley no dice expresamente si esas excepciones alcanzan a los datos sensibles. Propongo no depender de esa lectura: el aviso debe citar la base legal y, además, cada prueba lleva la firma de la persona (AD-14).

6. **Lo que sale para otras líneas:** ajuste del art. 60.3 y del aviso de privacidad, registro de la política y formatos ligados al expediente disciplinario (Axia RH); sorteo de pruebas aleatorias, constancias con campos cerrados, acceso, bitácora y conservación (Axia Plataforma); COMPLIANCE_POLITICA_ADICCIONES y los exámenes que exige cada NOM por puesto (Axia NOMs); capacitación de jefaturas en sospecha razonable (Axia CYA). Sección IX.

---

## II. Análisis jurídico (Etapa 1)

### II.1 Fuentes y lo que exigen

| Fuente | Lo que exige o permite | Consecuencia para la política | Marca |
|---|---|---|---|
| LFT, art. 134, fr. X | Obligación de la persona trabajadora de someterse a los reconocimientos médicos «previstos en el reglamento interior y demás normas vigentes en la empresa», para comprobar que no padece incapacidad o enfermedad de trabajo, contagiosa o incurable | Base de los exámenes obligatorios (RIT, art. 59). **Límite de objeto:** lo que no sirva a ese fin es voluntario. La política es «norma vigente en la empresa» una vez comunicada con acuse (RIT, art. 4) | [S] |
| LFT, art. 134, fr. XI | Avisar al patrón de las enfermedades contagiosas en cuanto se conozcan | Ya en el RIT, art. 63. La política lo canaliza al servicio médico, no a la jefatura | [S] |
| LFT, art. 135, fr. IV y V | Prohibido presentarse al trabajo en estado de embriaguez o bajo la influencia de un narcótico o droga enervante, salvo prescripción médica; antes de iniciar el servicio, la persona debe poner el hecho en conocimiento del patrón y presentar la prescripción | Regla de conducta y regla de aviso de medicamentos (AD-8). El aviso se da al servicio médico, que actúa por la Empresa, para no exponer el tratamiento a Recursos Humanos ([PV]: lectura propia; no conozco criterio sobre si el aviso al servicio médico basta) | [S] |
| LFT, art. 47, fr. XIII | Causa de rescisión: concurrir a las labores en estado de embriaguez o bajo la influencia de narcótico o droga enervante, salvo prescripción médica avisada | La rescisión exige la concurrencia **en el trabajo** bajo los efectos, no solo un resultado positivo. La prueba es un medio, no la causal | [S] (texto oficial de la Cámara leído solo hasta «droga enervante») |
| LFT, art. 133, fr. XIV | Prohibido al patrón exigir certificados médicos de no embarazo para el ingreso, permanencia o ascenso | Prohibición expresa en la política (AD-4) | [V] |
| LFT, art. 133, fr. XI | Prohibido al patrón (y a sus representantes) presentarse en estado de embriaguez o bajo la influencia de un narcótico | La regla de conducta aplica también a jefaturas; la política lo dice | [V] |
| LFT, art. 42, fr. I | La enfermedad contagiosa suspende la relación | El dictamen «No apto temporal» por enfermedad contagiosa se liga a la suspensión, no a sanción | [V] |
| LFT, arts. 505 y 506 | Los médicos de la empresa los designa el patrón; las personas trabajadoras pueden oponerse con causa y, sin acuerdo, resuelve el Tribunal. Los médicos certifican la aptitud | Derecho de oposición en la política (AD-5) | [S] (citado por Axia NOMs, verificado el 26/11/2026) |
| LFT, arts. 53, fr. IV, y 54 | Terminación por incapacidad física o mental o inhabilidad manifiesta que haga imposible la prestación, con las prestaciones que fija la Ley | El dictamen «No apto» definitivo no es sanción; la terminación es una decisión aparte de la Empresa, con asesoría | [PV] (no cotejado hoy) |
| LFT, art. 517, fr. I; RIT, art. 83 | Un mes para despedir; el RIT da 30 días naturales desde que la jefatura conoció la falta | La confirmación debe llegar pronto: plazo contratado con el laboratorio (COMPLIANCE_AD_DIAS_CONFIRMACION, AD-10) | [V] (verificado por el hilo 1) |
| RFSST, arts. 49, fr. IV y V, y 50 | Servicios de medicina del trabajo: acciones de promoción de la salud y prevención de adicciones; plena autonomía del médico para certificar la aptitud; el médico comunica al patrón la aptitud respetando la confidencialidad | Fundamento del flujo «el servicio médico decide la aptitud y solo comunica la aptitud» (COMP-EA) | [S] (cotejado por Axia NOMs el 26/11/2026) |
| NOM-030-STPS-2009, 5.4 y 7.1 b) | Acciones de promoción de la salud y prevención integral de adicciones que recomienden o dicten las autoridades, dentro del programa | La política no copia el programa: remite a él para las acciones de prevención; el programa remite a la política para las reglas (COMPLIANCE_POLITICA_ADICCIONES) | [S] (cotejado por Axia NOMs) |
| NOM-004-SSA3-2012, 5.4 | El expediente clínico es del prestador que lo genera; se conserva al menos cinco años desde el último acto médico | Ya resuelto en el RIT, art. 61, y en la tabla de conservación de Axia RH (C5 de Axia NOMs). La política solo lo aplica | [S] (cotejado por Axia NOMs) |
| LFPDPPP (DOF 20/03/2025), arts. 2, fr. VI; 5; 8; 9; 12; 18 y 19 | Datos de salud son sensibles; consentimiento expreso y por escrito (8); excepciones al consentimiento, entre ellas disposición jurídica (9, I), obligaciones de la relación jurídica (9, IV) y mandato de autoridad (9, VII); proporcionalidad (5 y 12: «necesario, adecuado y relevante» y periodo mínimo para datos sensibles); medidas de seguridad (18) y aviso de vulneraciones (19). No se pueden crear bases de datos sensibles sin finalidad legítima y concreta (8) | Acceso mínimo, categorías cerradas, separación del expediente laboral, firma por prueba (C8, AD-14) | [V] |
| LFPDPPP, reglamento | No se identificó un reglamento nuevo publicado | Sigue pendiente (instrucciones, sección 13) | [PV] |
| Ley Federal para Prevenir y Eliminar la Discriminación; LFT, arts. 2 y 3 | Prohibida la discriminación por condiciones de salud | La adicción es una condición de salud: la política sanciona conductas, no la condición; ofrece canalización | [S] (no cotejado hoy artículo por artículo) |
| NOM-010-SSA2-2010 (VIH) | Según fuentes secundarias, prohíbe exigir la prueba de detección del VIH como requisito de empleo | Prohibición expresa en la política (AD-4) | [PV] |
| Criterios judiciales sobre pruebas de alcohol y drogas, valor del examen toxicológico y prueba del estado de embriaguez | No localicé en fuente oficial criterios publicados que pueda citar con número y rubro | La política no se apoya en ningún criterio. Se diseña para que el positivo nunca sea la única prueba de la conducta 50 | [PV] |

### II.2 Lo que debe poder probarse para que una medida resista un juicio

Para la **conducta 50** (presentarse bajo los efectos) o la causal del art. 47, fr. XIII:
1. Que la persona estaba en el trabajo o por iniciarlo (hora y lugar).
2. Signos observables descritos por dos personas, de forma concreta y en el momento (COMP-ES), no conclusiones («estaba drogado»).
3. Que la prueba la practicó personal médico o un laboratorio, en privado, con identificación de la persona y de la muestra, cadena de custodia y declaración previa de medicamentos.
4. Resultado confirmado y, si la persona lo pidió, el contraanálisis.
5. Que no había prescripción avisada antes de iniciar el servicio, o que la prescripción no explica los signos.
6. Audiencia previa conforme al RIT, art. 81, y notificación dentro del art. 83.

Para la **conducta 34** (positivo confirmado en puesto crítico): el puesto debe estar marcado como crítico en el organigrama **antes** de la prueba (PUESTO_CRITICO_SEGURIDAD), el motivo de la prueba (sorteo, sospecha o accidente) debe estar registrado y, si fue aleatoria, el sorteo debe ser verificable.

Para la **conducta 33** (negativa): que se le pidió la prueba en un supuesto válido del art. 60, que se le explicó que negarse es falta grave, y que la negativa consta con dos testigos.

### II.3 Diferencias entre lo que declaran los instrumentos y lo que debe ejecutarse

| Instrumento | Lo que dice | Lo que falta para ejecutarlo |
|---|---|---|
| RIT, art. 59 | Exámenes periódicos, por el médico o institución que la Empresa designe; uso solo para verificar la capacidad | Tipos de examen, periodicidad, qué no se pide, costo y tiempo, qué recibe la Empresa, qué pasa con un «No apto» |
| RIT, art. 60.1 b) | Sospecha razonable «documentada por dos personas con signos observables» | Quiénes pueden ser esas dos personas, qué signos cuentan, en qué formato y quién ordena la prueba |
| RIT, art. 60.1 a) | Aleatorias en puestos críticos | Cómo se sortea, con qué frecuencia, quién lo verifica |
| RIT, art. 60.1 c) | Después de un accidente o incidente grave | A quién se aplica (no a todos los presentes) y en qué plazo |
| RIT, art. 60.3 | Confirmación en laboratorio; si hay signos, no labora ese día; si la confirmación es negativa, se paga | Confirmación de alcohol (C7); qué pasa con el día si la persona se niega; plazo de entrega del laboratorio; contraanálisis |
| RIT, art. 60.4 | Retiro de funciones críticas hasta valoración de aptitud; canalización | Quién valora, con qué salario mientras tanto, a dónde se canaliza |
| RIT, art. 61 | RH solo recibe dictamen y resultado confirmado | Formato cerrado de lo que recibe, quién más ve qué, bitácora |
| Aviso de privacidad, finalidad e) | Verificar aptitud y aplicar pruebas | Base de legitimación de datos sensibles (C8) |
| Programa NOM-030, apartado 3 | Remite a «la política de la Empresa en la materia» | Que la política exista, esté vigente y lo exponga (COMPLIANCE_POLITICA_ADICCIONES) |

---

## III. Depuración (Etapa 2)

| Tema | Situación | Propuesta |
|---|---|---|
| Declaración de «tolerancia cero» | Es la fórmula habitual de las políticas de alcohol y drogas | **No incluirla.** No añade ninguna regla a las conductas 49 y 50, y sugiere que la condición de salud se sanciona, lo que choca con la no discriminación y con el art. 60.4 (canalización). La política dice qué está prohibido y qué pasa |
| Listas de sustancias y puntos de corte | Frecuentes en modelos | **Fuera del texto.** Los puntos de corte y el panel de sustancias los fija el laboratorio conforme a su método y se registran en la constancia; cambian con la técnica y no deben fijarse en la política (instrucciones, sección 10) |
| Definiciones de «droga», «narcótico», «enervante» | Frecuentes | Una sola definición funcional («sustancias que pueden alterar la capacidad para trabajar con seguridad») y remisión a la ley. Evita contradecir la LFT |
| Repetir los arts. 59 a 61 | Riesgo de duplicar | Se citan; la política solo desarrolla el cómo. Si el RIT cambia, la política no queda desfasada |
| Sanciones propias | Muchas políticas fijan «suspensión de X días por positivo» | **No.** Las medidas solo salen del Anexo C (instrucciones, sección 5). La política dice qué conducta puede actualizarse, no qué medida corresponde |
| Prevención de adicciones (campañas, pláticas) | Podría escribirse en la política | **Remisión al programa de la NOM-030** (acciones que dicten o recomienden las autoridades, catálogo ACCIONES_AUTORIDAD_SALUD). La política conserva solo el compromiso y la canalización |
| Revisión de pertenencias y casilleros | Suele acompañar a la política de drogas | **Fuera.** No está prevista en el RIT; su legalidad depende de reglas propias de acceso y seguridad. Si la Empresa la quiere, va en otro instrumento y con análisis propio |
| Examen de ingreso | Es anterior a la relación de trabajo | Se regula en una frase y remite al aviso de privacidad para candidatos, que ya prevé el dictamen solo «en la etapa final del proceso y cuando el puesto lo requiera» |
| Menores de 18 años | El RIT (régimen de menores) ya exige certificado y exámenes periódicos | Remisión, sin repetir |

---

## IV. Matriz de propuestas (Etapa 3)

### AD-1. Un solo documento para exámenes y pruebas (M1) [EST]

- **Problema:** el registro habla de «políticas» en plural; Axia NOMs pide una «política de adicciones».
- **Por qué importa:** exámenes y pruebas comparten el servicio médico, la constancia de aptitud, el flujo de datos, la conducta 33 y el acuse. Dos documentos duplicarían el apartado de datos y el de responsables, y el sistema tendría dos registros de acuse para el mismo flujo.
- **Cambio:** una política, **COMP-EM, «Política de exámenes médicos y de prevención del consumo de alcohol y drogas»**, con dos formatos: COMP-ES (registro de sospecha razonable y orden de prueba) y COMP-EA (constancia de aptitud y de resultado). COMPLIANCE_POLITICA_ADICCIONES = Sí cuando COMP-EM está vigente.
- **Alternativa:** dos políticas (exámenes; alcohol y drogas). Solo conviene si se quiere comunicar la de alcohol y drogas a contratistas o visitantes; no es el caso, porque a ellos se les aplica la cláusula con contratistas (D4).
- **Recomendación:** un solo documento.

### AD-2. Objeto y jerarquía [OBL]

La política desarrolla los arts. 59 a 61 del RIT y no los contradice; es obligatoria desde el acuse (art. 4). Los exámenes obligatorios se limitan al objeto del art. 134, fr. X, de la LFT y del art. 59 del RIT (aptitud para las labores). Lo demás es voluntario.

### AD-3. Tipos de examen [OBL en su límite; REC en su detalle]

Ingreso (candidatos, solo cuando el puesto lo requiera), periódicos (según el riesgo del puesto y las normas oficiales aplicables, con la periodicidad que fije el servicio médico), de retorno (después de una incapacidad o ausencia que pueda afectar la aptitud), específicos (cambio de puesto o exposición nueva; o cuando existan hechos objetivos que hagan dudar de la aptitud, con motivo escrito) y de egreso (voluntario, M6). La periodicidad no se fija en el texto: el servicio médico la define por puesto y el sistema la toma de la matriz de Axia NOMs cuando una NOM la exige.

### AD-4. Lo que nunca se pide [OBL]

Prueba o certificado de no embarazo (LFT, 133, XIV) [V]; prueba de VIH ([PV]); pruebas genéticas; información sobre orientación sexual, vida sexual o creencias; pruebas psicológicas o psicométricas como examen médico obligatorio (las evaluaciones de la NOM-035 son otro instrumento). Tampoco se pide a la persona el diagnóstico de una incapacidad: basta el certificado del IMSS en los términos del RIT, art. 62.

### AD-5. Garantías del examen [OBL y REC]

A cargo de la Empresa, dentro de la jornada o como tiempo de trabajo, con aviso previo (salvo los de retorno y los específicos urgentes); la persona recibe sus resultados completos directamente del servicio médico; puede oponerse con causa al médico designado (LFT, 505) [S]; el servicio médico decide con autonomía (RFSST, 49, fr. V) [S].

### AD-6. Constancia de aptitud con categorías cerradas [OBL: RIT 61; LFPDPPP 12]

Cuatro categorías: **Apto**; **Apto con restricciones** (descritas en términos funcionales: «no operar maquinaria», «no trabajar en alturas», nunca el diagnóstico); **No apto temporal** (con fecha de nueva valoración); **No apto para el puesto**. Es lo único que sale del servicio médico hacia la Empresa. La jefatura solo ve la categoría y las restricciones funcionales; Recursos Humanos con DATOS_SENSIBLES_ACCESO ve la constancia completa (que tampoco tiene diagnóstico).

### AD-7. Efectos del «No apto» [OBL: no discriminación]

Nunca es sanción. La Empresa busca primero ajustes razonables o una reasignación compatible sin reducir el salario; si hay incapacidad del IMSS, se suspende la relación conforme a la ley; si el «No apto para el puesto» es definitivo y no hay alternativa, la Empresa decide con asesoría jurídica si procede la terminación prevista en la ley. La política no automatiza esa decisión.

### AD-8. Medicamentos y aviso previo [OBL: LFT 135, V]

Quien tome un medicamento con prescripción que pueda afectar su capacidad para trabajar con seguridad lo avisa **al servicio médico** antes de iniciar su servicio y le presenta la prescripción. El servicio médico decide la aptitud y solo comunica la categoría. Si la Empresa no tiene servicio médico en el centro, el aviso se hace por el medio confidencial que indique la política ({{COMPLIANCE_SERVICIO_MEDICO_CONTACTO}}). Lectura propia: el servicio médico actúa por cuenta de la Empresa, así que el aviso a él es aviso al patrón [PV].

### AD-9. Supuestos de prueba: solo los tres del RIT [OBL]

Aleatorias solo en puestos críticos; sospecha razonable; después de un accidente o incidente grave. **No** pruebas de ingreso de drogas como regla general, ni masivas, ni a petición de cualquier jefatura sin signos. Detalle:
- **Aleatorias (M3):** el sorteo lo hace la plataforma entre las personas en puestos con PUESTO_CRITICO_SEGURIDAD = Sí, con la frecuencia y la proporción configuradas, y deja registro del sorteo (fecha, universo, semilla o mecanismo, personas seleccionadas). La Empresa no elige a quién. La persona seleccionada se presenta ese día, sin aviso anticipado.
- **Sospecha razonable:** dos personas, al menos una con mando sobre la persona o de Recursos Humanos, describen en COMP-ES los signos observados en ese momento. Si la persona señalada es la jefatura, la documenta otra persona con mando o Recursos Humanos. Nunca la ordena quien tenga un conflicto con la persona.
- **Accidente o incidente grave:** solo a quienes, por su intervención directa, pudieron contribuir al hecho, tan pronto como sea posible y sin retrasar la atención médica de nadie. Las personas lesionadas solo si el médico que las atiende lo permite.

### AD-10. Cómo se practica la prueba [OBL para que valga]

Personal médico o laboratorio, lugar privado, identificación, información a la persona de qué se analiza y para qué, declaración de medicamentos antes de la prueba, firma de la persona en la constancia del laboratorio (AD-14), muestra dividida y cadena de custodia. El preliminar positivo se confirma; el laboratorio entrega la confirmación en el plazo contratado (COMPLIANCE_AD_DIAS_CONFIRMACION). Si la cadena de custodia se rompe, la prueba no vale y así se registra.

### AD-11. Qué recibe la Empresa del resultado [EST, desarrollo del RIT 61]

El resultado confirmado se reporta en tres categorías: **«Negativo o justificado por prescripción médica»**, **«Positivo confirmado sin prescripción médica»** y **«Sin resultado válido»** (muestra insuficiente, cadena rota). El positivo con prescripción se reporta junto con el negativo, para que Recursos Humanos no conozca el tratamiento; la aptitud se informa aparte con la constancia de aptitud. El preliminar nunca se reporta: si hay signos, el servicio médico solo emite «No apto temporal» por ese día.
- **Riesgo de esta lectura:** el RIT dice que RH recibe el resultado «positivo o negativo». La categoría combinada es más protectora para la persona y no priva a la Empresa de nada que necesite (el positivo con prescripción no tiene consecuencia disciplinaria, art. 60.4). Por el art. 4 del RIT prevalece lo más favorable. Lo señalo para que Axia RH lo sepa (RH-11).

### AD-12. Retiro el día de la prueba y salario [OBL: RIT 60.3 y 82]

- Con signos de intoxicación: la persona no labora ese día y se le retira con seguridad (sin conducir; con acompañamiento a su domicilio o con quien designe). Si la confirmación es negativa, ese día se paga (RIT 60.3).
- Sin signos, en puesto crítico, con preliminar positivo: se le asignan funciones no críticas o se le separa con goce de salario hasta la confirmación (medida provisional, art. 82). Nunca sin salario.
- **Si la persona se niega a la prueba y había signos:** se le retira ese día por seguridad; el salario de ese día depende del resultado del procedimiento: si el Comité no tiene por acreditada la conducta 50, se paga. Esto llena un hueco del art. 60.3 sin perjudicar a la persona más allá de lo que el RIT prevé.

### AD-13. Contraanálisis (M4) [REC]

La persona puede pedir, dentro de COMPLIANCE_AD_DIAS_CONTRAANALISIS días hábiles desde que se le notifica el positivo confirmado, que la otra parte de la muestra se analice en un laboratorio distinto. Lo paga la Empresa. El procedimiento disciplinario sigue corriendo (art. 83) y el contraanálisis se agrega al expediente; si contradice la confirmación, prevalece el resultado más favorable.

### AD-14. Base de los datos y firma por prueba (C8) [OBL: LFPDPPP 8 y 9]

El aviso de privacidad cita la base: LFT, 134, X; RIT, 59 a 61; LFPDPPP, 9, fr. I y IV. Además, cada examen y cada prueba llevan la firma de la persona en la constancia del servicio médico o del laboratorio, que informa qué se analiza, para qué y quién recibirá qué. Si la persona no firma, se trata como negativa (conducta 33) solo en los supuestos obligatorios; en el egreso o en los voluntarios no tiene consecuencia.

### AD-15. Ayuda y autodeclaración (M5) [EST]

Quien, antes de ser seleccionado para una prueba o de que exista sospecha razonable, pida ayuda por un consumo problemático no es sancionado por esa declaración. El servicio médico valora su aptitud (en puesto crítico, retiro de funciones críticas con goce de salario mientras se valora) y se le canaliza a atención especializada (IMSS o instituciones públicas de salud del catálogo de Axia NOMs). La declaración no borra una conducta ya cometida ni impide aplicar la política después. La información la conoce solo el servicio médico; la Empresa recibe la constancia de aptitud.

### AD-16. Cumplimiento, acuse y capacitación [OBL: RIT 4; REC]

Sin medidas propias: remite al Anexo C (conductas 25, 33, 34, 49, 50 y, solo por incumplimiento de deberes de esta política no previstos en otro punto, la 21). Acuse con firma, como COMP-TI (T4). Capacitación: todas las personas al ingreso y cuando cambie la política; jefaturas, en sospecha razonable antes de poder documentarla (CYA-3).

---

## V. Escenarios (Etapa 4)

| # | Escenario | Qué pasa conforme a la propuesta |
|---|---|---|
| E1 | La persona llega con aliento alcohólico y marcha inestable | Dos personas llenan COMP-ES; se la lleva al servicio médico o laboratorio; prueba en privado; si el preliminar es positivo, «No apto temporal» por el día y retiro seguro; confirmación; si es positiva sin prescripción, la jefatura ya reportó al Comité (art. 81.1) y sigue la ruta de faltas muy graves (conducta 50) |
| E2 | Mismo caso, pero la persona se niega | Se le explica que es falta grave (33); dos testigos firman la negativa en COMP-ES; se la retira por seguridad; se reportan las conductas 33 y, por los signos, 50. El salario del día depende de lo que resuelva el Comité (AD-12) |
| E3 | Positivo confirmado en puesto no crítico, sin signos, en una prueba posterior a un accidente | No hay conducta 34 (no es puesto crítico) ni 50 (no hay signos ni prueba de que estaba bajo los efectos). Valoración de aptitud y ofrecimiento de canalización. Si la investigación del accidente aporta otros hechos, se valoran por separado |
| E4 | Positivo con prescripción avisada al servicio médico | RH recibe «Negativo o justificado por prescripción médica» y, si el medicamento afecta la seguridad, «Apto con restricciones». Sin consecuencia disciplinaria |
| E5 | Positivo con prescripción **no** avisada antes de iniciar el servicio | La LFT exige el aviso previo (135, V). Si hay signos, puede actualizarse la 50; si no, el servicio médico valora la prescripción y, si es auténtica, el resultado se reporta como justificado. Recomendación: no perseguir la falta de aviso cuando la prescripción es auténtica y no hubo riesgo; si el puesto es crítico, la falta de aviso puede encuadrar en la 21 (incumplir la política) |
| E6 | La persona que documenta la sospecha tiene un conflicto con la señalada | Se excusa; documenta otra persona con mando o RH. Si no hay dos personas sin conflicto, no hay sospecha razonable válida: se valora solo la seguridad inmediata (retiro con goce) |
| E7 | La persona señalada es la jefatura o un directivo | La documentan otra persona con mando y RH; el reporte al Comité sigue el art. 81 y el COMP-CI (excusas) |
| E8 | La persona señalada es del servicio médico | La prueba la practica el laboratorio externo; la constancia no la firma su propio servicio |
| E9 | La persona renuncia antes de la confirmación | La confirmación se registra; el procedimiento disciplinario se cierra por terminación; el resultado se conserva conforme a la fila 19 de la tabla de conservación |
| E10 | El laboratorio no entrega la confirmación a tiempo | Alerta a COMPLIANCE_AD_DIAS_CONFIRMACION; RH sabe que el plazo del art. 83 corre desde que la jefatura conoció los hechos (si hubo signos) o desde la confirmación (conducta 34, que solo se conoce con ella) [PV: el inicio del cómputo para la 34 es interpretación] |
| E11 | Denuncia en el canal: «X consume en el trabajo» | La atiende AEXIS conforme al canal. No se puede ordenar una prueba por la denuncia sola, porque no hay signos actuales. AEXIS puede investigar los hechos (49 o 50) con otras pruebas; si la persona está en puesto crítico, entra al universo del sorteo como cualquier otra. La denuncia nunca se usa para «sortear» a una persona |
| E12 | Persona en teletrabajo o en día en casa | No se practican pruebas en el domicilio. Si en una videollamada hay signos que hacen inseguro el trabajo (conducir, operar), la jefatura le pide suspender la tarea, informa a RH y se valora con el servicio médico; la conducta se prueba con lo observado |
| E13 | Personal de un contratista se presenta con signos | No es persona trabajadora de la Empresa: no se le hace prueba. Se le niega o suspende el acceso conforme a la cláusula con contratistas (D4), que debe incluirlo, y se avisa al contratista |
| E14 | Inspección de la STPS (NOM-030) | El programa del centro remite a COMP-EM; se exhiben la política vigente, los acuses y las acciones de prevención del programa. No se exhiben resultados individuales |
| E15 | Requerimiento del ministerio público o de un tribunal por los resultados | Solo con mandato fundado y motivado de autoridad competente (LFPDPPP, 9, VII); responde el servicio médico respecto del expediente clínico; RH entrega solo lo que tiene (constancias) y registra la entrega |
| E16 | Persona embarazada o en lactancia, o menor de 18 años | El servicio médico considera su condición al elegir el método y valorar medicamentos; nunca se le pide prueba de embarazo. Para menores rige además el régimen del RIT |

---

## VI. Estrategia documental (Etapa 5)

| Instrumento | Qué regula | Relación con COMP-EM |
|---|---|---|
| RIT, arts. 59 a 61 y 63 | Obligación de examen, supuestos de prueba, datos de salud | COMP-EM los desarrolla; no los repite |
| RIT, Anexo C (25, 33, 34, 49, 50, 21) | Conductas y nivel | Única fuente de medidas |
| RIT, arts. 81 a 83 | Ruta de faltas graves, medidas provisionales, plazo | COMP-ES es la evidencia de la sospecha y del reporte (art. 81.1) |
| COMP-CI | Funcionamiento del Comité | El Comité resuelve con la constancia de resultado (COMP-EA), nunca con el expediente clínico |
| COMP-CD (canal) | Denuncias | E11: el canal no dispara pruebas |
| Aviso de privacidad para personas trabajadoras y para candidatos (Axia RH) | Datos de salud | C8: base legal y firma por prueba |
| Programa de la NOM-030 (Axia NOMs) | Acciones de prevención de adicciones | Remisión mutua; COMPLIANCE_POLITICA_ADICCIONES |
| Diagnóstico de la NOM-030 y matriz de NOMs (Axia NOMs) | Exámenes que exige cada NOM por puesto | Alimentan los periódicos (NOMS-2) |
| Cláusula con contratistas (D4, hilo propio) | Personal de contratistas | E13 |
| Tabla de conservación (Axia RH, fila 19) | Dictamen y resultado: relación laboral + 2 años desde la baja | COMP-ES y COMP-EA siguen la misma fila |
| Capacitación (Axia CYA) | Cursos | CYA-3 |

---

## VII. Redacción propuesta (Etapa 6)

### VII.1 Política (COMP-EM)

**POLÍTICA DE EXÁMENES MÉDICOS Y DE PREVENCIÓN DEL CONSUMO DE ALCOHOL Y DROGAS DE {{PATRON_RAZON_SOCIAL}}**

Versión {{COMPLIANCE_EM_VERSION}} · Vigente desde el {{COMPLIANCE_EM_FECHA}}

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece qué exámenes médicos practica la Empresa, cuándo y cómo se aplican las pruebas de detección de alcohol y drogas, qué información recibe la Empresa de ellos y cómo se protege. Desarrolla los artículos del Reglamento Interior de Trabajo sobre exámenes médicos, pruebas de detección de alcohol y drogas y datos de salud, y no los contradice.

1.2. Aplica a todas las personas trabajadoras de la Empresa, cualquiera que sea su puesto o nivel, en los centros de trabajo, en los lugares donde realicen comisiones y en las instalaciones de clientes.

1.3. Los exámenes y las pruebas tienen un solo propósito: verificar que cada persona puede realizar sus labores con seguridad para ella y para los demás. Sus resultados son confidenciales y nunca se usan para discriminar.

1.4. Para esta política:
- **Servicio médico** es {{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}}, que practica los exámenes, valora la aptitud y conserva el expediente clínico.
- **Laboratorio** es {{COMPLIANCE_LABORATORIO_NOMBRE}}, que analiza las muestras de las pruebas de alcohol y drogas y practica las pruebas de confirmación.
- **Sustancias** son el alcohol y las drogas, narcóticos o enervantes, así como cualquier medicamento que pueda alterar la capacidad para trabajar con seguridad.
- **Puesto crítico para la seguridad** es el que la Empresa ha identificado así porque un error en él puede causar daños graves a personas o instalaciones. Los puestos críticos vigentes son: {{PUESTOS_CRITICOS_SEGURIDAD}}.

#### 2. Responsables y confidencialidad

2.1. El servicio médico decide con autonomía sobre la aptitud de cada persona. La Empresa no puede pedirle que cambie una valoración ni que le entregue información clínica.

2.2. Del servicio médico y del laboratorio, la Empresa solo recibe la constancia de aptitud y de resultado, con las categorías que establecen los apartados 5 y 9. Nunca recibe diagnósticos, padecimientos, medicamentos, valores de laboratorio ni el resultado de una prueba preliminar.

2.3. Dentro de la Empresa, la constancia completa solo la ven las personas de Recursos Humanos autorizadas para datos sensibles. La jefatura inmediata solo conoce si la persona puede trabajar y, en su caso, las restricciones funcionales que debe respetar al asignarle tareas. El Comité de Integridad y Disciplina solo conoce el resultado confirmado cuando es necesario para resolver un procedimiento.

2.4. Toda persona que intervenga en un examen o en una prueba, o que conozca su resultado, guarda confidencialidad. Revelar esa información sin autorización se atiende conforme al Reglamento Interior de Trabajo.

#### 3. Exámenes médicos

3.1. La Empresa practica, a su cargo, los siguientes exámenes:

a) **De ingreso**, a las personas candidatas, solo cuando el puesto lo requiera y en la etapa final del proceso de selección, conforme al aviso de privacidad para candidatos.

b) **Periódicos**, con la frecuencia que el servicio médico determine según los riesgos del puesto y la que exijan las normas oficiales aplicables a él.

c) **De retorno**, cuando la persona regrese de una incapacidad o ausencia por un motivo de salud que pueda afectar su aptitud para el puesto, conforme a la valoración del servicio médico.

d) **Específicos**, cuando la persona cambie a un puesto con riesgos distintos, cuando inicie una exposición nueva o cuando existan hechos objetivos y documentados que hagan dudar de su aptitud para trabajar con seguridad. En este último caso, Recursos Humanos registra por escrito el motivo antes de solicitar el examen.

[SI COMPLIANCE_EM_EGRESO = Sí]
e) **De egreso**, que la Empresa ofrece a quien termine su relación de trabajo. Es voluntario y no negarse a él no tiene consecuencia alguna.
[FIN SI]

3.2. Los exámenes se practican durante la jornada o, si no es posible, el tiempo que la persona dedique a ellos se considera tiempo de trabajo. La Empresa avisa la fecha con anticipación razonable, salvo en los exámenes de retorno y en los específicos que no admitan demora.

3.3. La persona recibe directamente del servicio médico la explicación y la copia de sus resultados, sin costo.

3.4. La persona puede oponerse, por causa justificada, al médico que la Empresa designe, conforme a la Ley Federal del Trabajo. Mientras se resuelve, la Empresa puede designar otro médico.

#### 4. Lo que la Empresa nunca solicita

La Empresa no solicita, ni como parte de un examen ni por separado:
- pruebas o certificados de no embarazo;
- pruebas de detección del VIH;
- pruebas genéticas;
- información sobre la vida sexual, la orientación sexual, las creencias o las opiniones de la persona; ni
- el diagnóstico de una incapacidad, para la que basta el certificado que expida la institución de seguridad social.

Los exámenes obligatorios se limitan a verificar la aptitud para las labores. Cualquier examen o servicio de salud adicional que ofrezca la Empresa es voluntario.

#### 5. Constancia de aptitud y sus efectos

5.1. Después de cada examen, el servicio médico entrega a Recursos Humanos una constancia con una de estas categorías:
- **Apto.**
- **Apto con restricciones**, que se describen en términos de las tareas que la persona no debe realizar, sin indicar diagnóstico.
- **No apto temporal**, con la fecha en que el servicio médico volverá a valorar a la persona.
- **No apto para el puesto.**

5.2. Una constancia distinta de «Apto» nunca es una sanción. La Empresa:
a) respeta las restricciones al asignar las tareas;
b) busca primero ajustes razonables en el puesto o una reasignación compatible, sin reducir el salario;
c) si existe una incapacidad expedida por la institución de seguridad social, o una enfermedad contagiosa, aplica la suspensión que prevé la Ley; y
d) si el servicio médico dictamina que la persona no es apta para el puesto de forma definitiva y no existe una alternativa compatible, analiza la situación con asesoría jurídica conforme a la Ley, después de escuchar a la persona.

#### 6. Reglas sobre alcohol, drogas y medicamentos

6.1. Ninguna persona trabajadora, incluidas las jefaturas y los directivos, puede:
a) presentarse a trabajar o trabajar en estado de embriaguez o bajo los efectos de drogas, narcóticos o enervantes, salvo prescripción médica en los términos de 6.2;
b) introducir, consumir, poseer o distribuir bebidas alcohólicas o drogas en el centro de trabajo, en vehículos de la Empresa o durante la jornada, incluidas las comisiones.
[SI COMPLIANCE_EM_EVENTOS_ALCOHOL = Sí]
Se exceptúa el consumo moderado de bebidas alcohólicas en los eventos que la Empresa organice y autorice por escrito, fuera de la jornada y sin que las personas que participen vuelvan a sus labores ni conduzcan vehículos de la Empresa después de consumirlas.
[FIN SI]

6.2. Quien tome un medicamento con prescripción médica que pueda afectar su capacidad para trabajar con seguridad lo avisa al servicio médico antes de iniciar su servicio y le presenta la prescripción, por {{COMPLIANCE_SERVICIO_MEDICO_CONTACTO}}. El servicio médico valora su aptitud y solo comunica a la Empresa la categoría que corresponda conforme al apartado 5. La persona no tiene que informar a su jefatura ni a Recursos Humanos el medicamento ni su padecimiento.

6.3. Lo que una persona haga fuera de la jornada y fuera de las instalaciones solo es relevante para esta política si afecta su estado al presentarse o durante el trabajo.

#### 7. Cuándo se aplican pruebas de detección de alcohol y drogas

Solo se aplican en los siguientes supuestos:

[SI PUESTOS_CRITICOS_SEGURIDAD ≠ vacío]
7.1. **Aleatorias, en los puestos críticos para la seguridad.** Cada {{COMPLIANCE_AD_ALEATORIAS_PERIODICIDAD}}, el sistema de la Empresa selecciona al azar, entre las personas que ocupan un puesto crítico, a las que presentarán la prueba, hasta cubrir al año cerca del {{COMPLIANCE_AD_ALEATORIAS_PORCENTAJE}} % de ellas. Una persona puede ser seleccionada más de una vez. Nadie en la Empresa elige a las personas seleccionadas; el sistema conserva el registro de cada selección. La persona seleccionada presenta la prueba el día en que se le notifica.
[FIN SI]

7.2. **Por sospecha razonable.** Cuando dos personas, al menos una de ellas con mando sobre la persona trabajadora o de Recursos Humanos, observen en ese momento signos concretos de que puede estar bajo los efectos de alguna sustancia, como aliento alcohólico, dificultad para hablar o caminar, falta de coordinación, somnolencia anormal o una conducta inusual que ponga en riesgo la seguridad. Las dos personas describen lo que vieron en el registro de sospecha razonable (formato COMP-ES), sin hacer diagnósticos. No puede documentar la sospecha quien tenga un conflicto con la persona trabajadora o una relación con los hechos que pueda restarle imparcialidad. Cuando la persona trabajadora sea una jefatura, la sospecha la documentan otra persona con mando y Recursos Humanos.

7.3. **Después de un accidente o incidente grave**, solo a las personas que por su intervención directa pudieron contribuir a que ocurriera, tan pronto como sea posible y sin retrasar la atención médica de nadie. A una persona lesionada solo se le aplica si el personal médico que la atiende lo permite.

7.4. Una denuncia, un rumor o la opinión de una persona no bastan para aplicar una prueba.

#### 8. Cómo se aplican las pruebas

8.1. Las pruebas las practica el servicio médico o el laboratorio, en un lugar privado y con respeto a la dignidad de la persona. Quien tome la muestra no puede ser la jefatura de la persona.

8.2. Antes de la prueba, el personal que la aplica:
a) identifica a la persona;
b) le explica qué se va a analizar, para qué y quién conocerá el resultado;
c) le pregunta si toma algún medicamento con prescripción y, en su caso, lo registra en un documento que solo conserva el servicio médico; y
d) le pide firmar la constancia de la prueba.

8.3. La muestra se identifica, se divide y se resguarda con cadena de custodia. Si la cadena de custodia se rompe o la muestra no es suficiente, la prueba no produce efectos y así se registra.

8.4. Un resultado preliminar positivo se confirma en laboratorio. El laboratorio entrega la confirmación dentro de los {{COMPLIANCE_AD_DIAS_CONFIRMACION}} días hábiles siguientes a la toma de la muestra.

[Nota de redacción (no se imprime): 8.4 recoge el RIT, art. 60.3, tal como está. Si Axia RH acepta el ajuste de C7 (M2), se agrega: «Tratándose de alcohol, la confirmación puede hacerse también con una segunda prueba en aire espirado, practicada por personal médico con un equipo de medición de precisión, dentro de los quince a treinta minutos siguientes a la primera, o con una prueba en sangre.» Mientras tanto, la segunda prueba en aire espirado puede practicarse como apoyo, pero no sustituye la confirmación de laboratorio.]

8.5. Dentro de los {{COMPLIANCE_AD_DIAS_CONTRAANALISIS}} días hábiles siguientes a que se le notifique un resultado positivo confirmado, la persona puede pedir a Recursos Humanos que la parte resguardada de su muestra se analice en un laboratorio distinto. La Empresa cubre el costo. Si los resultados no coinciden, prevalece el más favorable a la persona.

#### 9. Resultados y sus efectos

9.1. Recursos Humanos solo recibe el resultado confirmado, con una de estas categorías:
- **Negativo o justificado por prescripción médica.**
- **Positivo confirmado sin prescripción médica.**
- **Sin resultado válido.**

9.2. El día de la prueba:
a) Si la persona presenta signos de estar bajo los efectos de alguna sustancia, el servicio médico la declara no apta temporalmente para ese día, no labora y la Empresa la retira con seguridad: no se le permite conducir y se le acompaña o se avisa a quien ella designe. Si la confirmación resulta negativa o justificada, ese día se le paga.
b) Si no presenta signos, ocupa un puesto crítico y el resultado preliminar es positivo, mientras llega la confirmación realiza funciones que no sean críticas o queda separada del centro de trabajo con goce de salario.
c) En cualquier otro caso, sigue trabajando normalmente.

9.3. Un resultado positivo confirmado sin prescripción médica implica:
a) en un puesto crítico, el retiro de funciones críticas hasta que el servicio médico emita una constancia de aptitud; y
b) en todos los casos, el ofrecimiento de canalización a atención especializada conforme al apartado 11.

9.4. La medida disciplinaria, si procede, se determina por los hechos y conforme al catálogo de conductas del Reglamento Interior de Trabajo, siguiendo su procedimiento y con audiencia previa. Fuera de los puestos críticos, un resultado positivo por sí solo no es una falta: lo que puede ser falta es presentarse o trabajar bajo los efectos de una sustancia, o introducirla o consumirla, y eso se acredita con los hechos.

#### 10. Negativa a un examen o a una prueba

10.1. Negarse sin causa justificada a un examen obligatorio o a una prueba en los supuestos del apartado 7 es una falta conforme al Reglamento Interior de Trabajo. Antes de registrar la negativa, se explica a la persona esa consecuencia y se le pregunta el motivo.

10.2. Si la persona se niega, dos testigos firman la negativa en el registro de sospecha razonable o en la constancia de la prueba. Si había signos de que estaba bajo los efectos de alguna sustancia, se le retira ese día conforme a 9.2 a); ese día se le paga si, al terminar el procedimiento, no se tiene por acreditado que se presentó o trabajó bajo esos efectos.

10.3. No es negativa no presentarse a un examen o prueba por una causa justificada, como una incapacidad o un permiso previamente autorizado. En ese caso, se reprograma.

#### 11. Ayuda y prevención

11.1. La Empresa considera el consumo problemático de sustancias como una cuestión de salud. Quien lo reconozca y pida ayuda al servicio médico o a Recursos Humanos antes de haber sido seleccionado para una prueba y antes de que exista una sospecha razonable no es sancionado por esa declaración. El servicio médico valora su aptitud y, si ocupa un puesto crítico, mientras tanto realiza funciones que no sean críticas o queda separado del centro de trabajo con goce de salario. La Empresa le facilita la canalización a la institución de seguridad social o a instituciones públicas de atención especializada, y los permisos para acudir a su tratamiento conforme al Reglamento Interior de Trabajo.

11.2. Esa declaración no deja sin efecto una conducta ya cometida ni impide aplicar esta política después. Solo la conoce el servicio médico, salvo lo que la persona decida compartir; la Empresa recibe únicamente la constancia de aptitud.

11.3. Las acciones de promoción de la salud y de prevención de las adicciones forman parte del programa de seguridad y salud en el trabajo de cada centro, que incluye las que recomiendan o dictan las autoridades competentes.

#### 12. Datos de salud

12.1. Los datos de salud se tratan conforme al aviso de privacidad para personas trabajadoras y a la legislación de protección de datos personales. El expediente clínico lo integra y conserva el servicio médico que lo genera, durante el plazo que fije la norma sanitaria aplicable. Recursos Humanos conserva las constancias de aptitud y de resultado y los registros de sospecha razonable separados del expediente laboral, durante el plazo que fije su tabla de conservación.

12.2. El sistema de la Empresa registra cada consulta de esas constancias y registros.

12.3. La persona trabajadora puede ejercer sus derechos sobre sus datos ante el servicio médico, respecto del expediente clínico, y ante la Empresa por {{AVISO_CORREO_DATOS}}, respecto de las constancias.

12.4. La Empresa solo entrega constancias o resultados a una autoridad cuando exista un mandato fundado y motivado de autoridad competente, y entrega únicamente lo que el mandato pide.

#### 13. Cumplimiento

13.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo, con audiencia previa. Esta política no establece medidas disciplinarias propias.

13.2. Nunca son motivo de sanción:
- tener un padecimiento o una constancia distinta de «Apto»;
- tomar un medicamento con prescripción médica avisado conforme a 6.2;
- pedir ayuda en los términos de 11.1;
- pedir un contraanálisis; ni
- negarse a un examen voluntario.

#### 14. Capacitación, difusión y revisión

14.1. La Empresa capacita en esta política a cada persona al ingresar y cuando la política cambie de forma relevante. Las jefaturas reciben además capacitación para identificar y documentar una sospecha razonable antes de poder documentarla.

14.2. Esta política se publica en {{INTRANET_NOMBRE}} y en el portal de cada persona trabajadora, que la firma como constancia de recibo y conocimiento. Es obligatoria desde ese acuse.

14.3. La Empresa la revisa al menos cada {{COMPLIANCE_EM_REVISION_MESES}} meses, cuando cambie la ley o cuando cambien el servicio médico, el laboratorio o los puestos críticos.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}, {{REP_CARACTER}}
{{FIRMA_SELLO_EMPRESA}}

---

*Notas de redacción (no se imprimen):*
- 1.1 no cita números de artículo del RIT porque la numeración puede variar entre clientes (mismo criterio de COMP-TI).
- COMPLIANCE_EM_EVENTOS_ALCOHOL: decisión de la Empresa en la configuración; por omisión No. Si es Sí, solo exceptúa la conducta 49 en eventos autorizados por escrito; nunca la 50.
- El 11.1 remite a los permisos del RIT; no crea un permiso nuevo. Si Axia RH lo considera conveniente, puede añadir un supuesto de permiso para tratamiento (no lo pido como encargo; lo señalo en RH-12).
- La conducta 21 solo procede por deberes propios de esta política no previstos en otro punto del Anexo C (por ejemplo, no avisar un medicamento en un puesto crítico, E5).

### VII.2 Registro de sospecha razonable y orden de prueba (COMP-ES)

**REGISTRO DE SOSPECHA RAZONABLE Y ORDEN DE PRUEBA**

Folio: {{COMPLIANCE_ES_FOLIO}}

| Dato | Contenido |
|---|---|
| Fecha y hora de la observación | {{COMPLIANCE_ES_FECHA_HORA}} |
| Lugar | {{COMPLIANCE_ES_LUGAR}} |
| Persona trabajadora | {{COMPLIANCE_ES_PERSONA}}, {{COMPLIANCE_ES_PUESTO}} |
| ¿Estaba trabajando o por iniciar su jornada? | {{COMPLIANCE_ES_EN_JORNADA}} |

**1. Signos observados en este momento** (marcar y describir lo que se vio u oyó; no anotar conclusiones ni diagnósticos):

☐ Aliento alcohólico ☐ Dificultad para hablar ☐ Dificultad para caminar o mantener el equilibrio ☐ Falta de coordinación ☐ Somnolencia anormal ☐ Ojos enrojecidos o pupilas alteradas ☐ Conducta inusual que pone en riesgo la seguridad ☐ Otro

Descripción: {{COMPLIANCE_ES_DESCRIPCION}}

**2. Personas que documentan.** Declaramos que observamos personalmente lo anterior y que no tenemos un conflicto con la persona trabajadora ni una relación con los hechos que pueda restarnos imparcialidad.

| Nombre | Puesto | Firma |
|---|---|---|
| {{COMPLIANCE_ES_DOCUMENTA_1}} | {{COMPLIANCE_ES_DOCUMENTA_1_PUESTO}} | |
| {{COMPLIANCE_ES_DOCUMENTA_2}} | {{COMPLIANCE_ES_DOCUMENTA_2_PUESTO}} | |

**3. Orden de prueba.** Con base en lo anterior, se pide al servicio médico o al laboratorio practicar a la persona trabajadora la prueba de detección de alcohol y drogas que prevé la política de exámenes médicos y de prevención del consumo de alcohol y drogas.

Hora en que se le informó a la persona trabajadora: {{COMPLIANCE_ES_HORA_AVISO}} · Hora en que se presentó a la prueba: {{COMPLIANCE_ES_HORA_PRUEBA}}

**4. Manifestación de la persona trabajadora (opcional).** {{COMPLIANCE_ES_MANIFESTACION}}

**5. Negativa (solo si la persona se niega).** Se explicó a la persona trabajadora que negarse sin causa justificada es una falta conforme al Reglamento Interior de Trabajo. Motivo que expresó: {{COMPLIANCE_ES_MOTIVO_NEGATIVA}}

| Testigo | Firma |
|---|---|
| {{COMPLIANCE_ES_TESTIGO_1}} | |
| {{COMPLIANCE_ES_TESTIGO_2}} | |

**6. Retiro por seguridad.** ☐ No aplica ☐ Se retiró a la persona del trabajo por seguridad; forma en que se retiró (sin conducir; acompañada o con aviso a quien designó): {{COMPLIANCE_ES_RETIRO}}

[Regla de generación: este registro no contiene ningún resultado de prueba. Se envía a Recursos Humanos y, si los hechos pueden constituir una falta grave o muy grave, sirve como reporte al Comité (RIT, art. 81.1) en el mismo día. Solo lo ven Recursos Humanos con DATOS_SENSIBLES_ACCESO, el Comité en el procedimiento y la persona trabajadora.]

### VII.3 Constancia de aptitud y de resultado (COMP-EA)

**CONSTANCIA DE APTITUD Y DE RESULTADO**

La emite el servicio médico o el laboratorio. No contiene diagnósticos, padecimientos, medicamentos ni valores de laboratorio.

| Dato | Contenido |
|---|---|
| Persona trabajadora | {{COMPLIANCE_EA_PERSONA}}, {{COMPLIANCE_EA_PUESTO}} |
| Tipo | {{COMPLIANCE_EA_TIPO}} (Examen de ingreso · periódico · de retorno · específico · de egreso · Prueba de alcohol y drogas) |
| Motivo de la prueba (solo pruebas) | {{COMPLIANCE_EA_MOTIVO}} (Aleatoria · Sospecha razonable, folio {{COMPLIANCE_ES_FOLIO}} · Accidente o incidente grave) |
| Fecha | {{COMPLIANCE_EA_FECHA}} |

**Aptitud:** ☐ Apto ☐ Apto con restricciones ☐ No apto temporal ☐ No apto para el puesto

[SI COMPLIANCE_EA_APTITUD = Apto con restricciones] Tareas que no debe realizar: {{COMPLIANCE_EA_RESTRICCIONES}} [FIN SI]
[SI COMPLIANCE_EA_APTITUD = No apto temporal] Nueva valoración: {{COMPLIANCE_EA_REVALORACION}} [FIN SI]

[SI COMPLIANCE_EA_TIPO = Prueba de alcohol y drogas]
**Resultado confirmado:** ☐ Negativo o justificado por prescripción médica ☐ Positivo confirmado sin prescripción médica ☐ Sin resultado válido
Fecha de confirmación: {{COMPLIANCE_EA_FECHA_CONFIRMACION}} · Contraanálisis: {{COMPLIANCE_EA_CONTRAANALISIS}}
[FIN SI]

{{COMPLIANCE_EA_MEDICO}}, cédula profesional {{COMPLIANCE_EA_CEDULA}} · {{COMPLIANCE_SERVICIO_MEDICO_NOMBRE}}[SI COMPLIANCE_EA_TIPO = Prueba de alcohol y drogas] · {{COMPLIANCE_LABORATORIO_NOMBRE}}[FIN SI]

[Regla de generación: la jefatura inmediata solo ve la aptitud y las restricciones, sin el tipo ni el resultado. El resultado confirmado solo lo ven Recursos Humanos con DATOS_SENSIBLES_ACCESO y, en un procedimiento, el Comité.]

### VII.4 Lo que cambia en el texto de otros documentos (no se modifican aquí)

- **RIT, art. 60.3 (C7, Axia RH):** agregar que, tratándose de alcohol, la confirmación puede hacerse con una segunda prueba en aire espirado con equipo de precisión practicada por personal médico, o en sangre (M2).
- **Aviso de privacidad para personas trabajadoras (C8, Axia RH):** en la finalidad e) o en el apartado de datos sensibles, citar como base el art. 134, fr. X, de la LFT, el RIT y el art. 9, fr. I y IV, de la LFPDPPP; decir que cada examen y prueba se firma; que el laboratorio y el servicio médico externo actúan como encargados o responsables propios del expediente clínico; y que la Empresa recibe solo las categorías de COMP-EA.
- **Cláusula con contratistas (D4, hilo propio):** derecho a negar o suspender el acceso al personal del contratista con signos de intoxicación (E13).

---

## VIII. Impacto en el sistema

Todas son variables nuevas con el prefijo reservado COMPLIANCE_; ninguna repite un nombre existente. Antes de proponerlas busqué en el diccionario v1.24: no existen variables de servicio médico ni de laboratorio con nivel de empresa; CENTRO_MEDICINA_MODALIDAD es una propuesta de Axia NOMs sin registro en el diccionario. PERIODICIDAD_EXAMEN_MEDICO, DIAS_INCAPACIDAD_EXAMEN_RETORNO y DIAS_AVISO_EXAMEN_MEDICO están eliminadas (RIT, 8.4) y **no se reutilizan**.

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| COMPLIANCE_POLITICA_ADICCIONES | Configuración propia, calculada | Sí/No. Sí cuando COMP-EM tiene versión vigente emitida y comunicada en el registro de políticas | Remisión del apartado 3 del programa de la NOM-030 (Axia NOMs) |
| COMPLIANCE_EM_VERSION, COMPLIANCE_EM_FECHA | Evento (versión de la política) | Texto; fecha ≤ hoy | Encabezado de COMP-EM; registro de acuses |
| COMPLIANCE_EM_REVISION_MESES | Configuración propia | Entero; 12 por omisión, de 6 a 24 | 14.3; alerta de revisión |
| COMPLIANCE_EM_EGRESO | Configuración propia | Sí/No; Sí por omisión (M6) | 3.1 e) |
| COMPLIANCE_EM_EVENTOS_ALCOHOL | Configuración propia | Sí/No; No por omisión | Párrafo final de 6.1 |
| COMPLIANCE_SERVICIO_MEDICO_NOMBRE, COMPLIANCE_SERVICIO_MEDICO_CONTACTO | Configuración propia, por centro | Nombre o razón social; medio confidencial de contacto (correo, teléfono o portal del servicio médico); obligatorios. Si la Empresa tiene Axia NOMs, se precargan del responsable de medicina del trabajo del centro (CENTRO_MEDICINA_MODALIDAD), y pido a Axia Plataforma definir la equivalencia | 1.4, 6.2, COMP-EA |
| COMPLIANCE_LABORATORIO_NOMBRE | Configuración propia, por empresa | Razón social; obligatoria si existe al menos un puesto crítico o se activa una prueba | 1.4, COMP-EA |
| COMPLIANCE_AD_ALEATORIAS_PERIODICIDAD | Configuración propia | Lista: mes · bimestre · trimestre; mes por omisión. Solo si PUESTOS_CRITICOS_SEGURIDAD ≠ vacío | 7.1; sorteo |
| COMPLIANCE_AD_ALEATORIAS_PORCENTAJE | Configuración propia | Entero; 25 por omisión, de 10 a 100 (M3) | 7.1; tamaño de cada sorteo |
| COMPLIANCE_AD_DIAS_CONFIRMACION | Configuración propia | Entero, días hábiles; 5 por omisión, de 1 a 10 | 8.4; alerta a RH si vence |
| COMPLIANCE_AD_DIAS_CONTRAANALISIS | Configuración propia | Entero, días hábiles; 2 por omisión, de 1 a 5 (M4) | 8.5 |
| COMPLIANCE_AD_SORTEO | Evento, por sorteo | Fecha, periodo, universo (personas con PUESTO_CRITICO_SEGURIDAD = Sí a esa fecha), mecanismo de azar verificable, personas seleccionadas, notificación, presentación | 7.1; evidencia de la conducta 34 |
| COMPLIANCE_ES_* (FOLIO, FECHA_HORA, LUGAR, PERSONA, PUESTO, EN_JORNADA, SIGNOS, DESCRIPCION, DOCUMENTA_1/2 y _PUESTO, HORA_AVISO, HORA_PRUEBA, MANIFESTACION, MOTIVO_NEGATIVA, TESTIGO_1/2, RETIRO) | Evento, por folio | Dos documentantes distintos de la persona; al menos uno con mando sobre ella (organigrama) o de RH; si la persona es jefatura, ninguno puede ser su subordinado; casilla de no conflicto obligatoria | COMP-ES; reporte al Comité (RIT 81.1) |
| COMPLIANCE_EA_* (PERSONA, PUESTO, TIPO, MOTIVO, FECHA, APTITUD, RESTRICCIONES, REVALORACION, RESULTADO, FECHA_CONFIRMACION, CONTRAANALISIS, MEDICO, CEDULA) | Evento, por constancia | Listas cerradas; sin campos de texto libre salvo RESTRICCIONES (funcionales); no admite adjuntos clínicos | COMP-EA; alertas de revaloración y de examen periódico |

**Conservación:** COMP-ES, COMP-EA y COMPLIANCE_AD_SORTEO siguen la fila 19 de la tabla de Axia RH (relación laboral + 2 años desde BAJA_FECHA); si se integraron a un expediente disciplinario, el plazo de ese expediente. El expediente clínico no entra a la plataforma.

---

## IX. Lo que pido al Cerebro (encargos y registro)

**Para Axia RH:**
- **RH-10 (C7).** Art. 60.3: confirmación de alcohol por segunda prueba en aire espirado con equipo de precisión o en sangre (según M2).
- **RH-11 (C8 y AD-11).** Aviso de privacidad para personas trabajadoras: base legal de los datos de salud, firma por examen y prueba, y categorías que recibe RH. Aviso de que la categoría «Negativo o justificado por prescripción médica» desarrolla el «positivo o negativo» del art. 60.3.
- **RH-12.** Registrar COMP-EM en el registro de políticas, con acuse con firma; COMP-ES como evidencia del reporte del art. 81.1 y de la negativa (conducta 33); COMP-EA como única pieza de salud que entra al expediente del Comité. Nota: el 11.1 remite a los permisos del RIT; valorar si conviene un supuesto de permiso para tratamiento.

**Para Axia Plataforma:**
- **PL-7.** Registro de las variables de VIII y definición de la equivalencia de COMPLIANCE_SERVICIO_MEDICO_* con el responsable de medicina del trabajo de Axia NOMs.
- **PL-8.** Sorteo de pruebas aleatorias: mecanismo de azar verificable, registro inmutable del universo y de los seleccionados, notificación el mismo día.
- **PL-9.** COMP-ES y COMP-EA con campos cerrados; sin carga de documentos clínicos; acceso: RH con DATOS_SENSIBLES_ACCESO, el Comité por procedimiento, la jefatura solo aptitud y restricciones; bitácora de consultas; conservación según VIII; alertas de confirmación vencida, revaloración y examen periódico.
- **PL-10.** Calcular COMPLIANCE_POLITICA_ADICCIONES y exponerla a Axia NOMs.

**Para Axia NOMs:**
- **NOMS-1.** Atiende su encargo del 02/12/2026 (COMPLIANCE_POLITICA_ADICCIONES): queda definida en VIII; se marcará atendido cuando el corte se fusione.
- **NOMS-2.** Exponer, por puesto, los exámenes médicos que exigen las NOMs aplicables (y su periodicidad cuando la norma la fije), para alimentar los periódicos de 3.1 b).

**Para Axia CYA:**
- **CYA-3.** Capacitación en COMP-EM para todas las personas (ingreso y cambios relevantes) y, para jefaturas y RH, curso de sospecha razonable: signos observables, cómo describir sin diagnosticar, retiro seguro, confidencialidad. Requisito para documentar COMP-ES.

**Para el mapa:** dividir el punto 4 en cuatro hilos (encabezado de este corte).

---

## X. Decisiones del usuario (15/12/2026, todas con la recomendación)

| # | Decisión | Recomendación | Consecuencia si se elige otra |
|---|---|---|---|
| M1 | ¿Un documento o dos? | **Uno** (COMP-EM con COMP-ES y COMP-EA) | Dos documentos: dos acuses y dos apartados de datos que deben mantenerse iguales |
| M2 | Confirmación de alcohol | **Pedir a Axia RH el ajuste del 60.3** (segunda prueba en aire espirado con equipo de precisión o en sangre); mientras tanto, confirmación de laboratorio | Sin ajuste: la Empresa necesita un laboratorio que tome sangre el mismo día; si no lo consigue, el positivo de alcohol no queda confirmado y solo quedan los hechos (conducta 50) |
| M3 | Pruebas aleatorias: frecuencia y proporción | **Sorteo mensual, cerca del 25 % anual** de las personas en puestos críticos; configurable | Proporciones mayores aumentan el costo y la percepción de vigilancia; menores, pierden efecto disuasivo |
| M4 | Contraanálisis | **Sí, a cargo de la Empresa**, pedido dentro de 2 días hábiles | Sin contraanálisis, la defensa ataca la prueba única; a cargo de la persona, puede verse como obstáculo a su defensa |
| M5 | Autodeclaración sin sanción | **Sí**, en los términos de 11.1 | Sin ella, nadie pide ayuda antes de un incidente; el riesgo de seguridad se queda oculto |
| M6 | Examen de egreso | **Ofrecerlo, voluntario** (COMPLIANCE_EM_EGRESO = Sí por omisión) | Sin egreso, la Empresa pierde una prueba útil ante reclamos de enfermedad de trabajo posteriores |

**Aprobadas por el usuario el 15/12/2026 con la recomendación (M1 a M6).** Acuse con firma y capacitación al ingreso siguen el precedente de COMP-TI (T4). Las aprobaciones son provisionales hasta la revisión final del texto.

---

## XI. Pendientes de validación

1. Cotejo literal de la LFT, arts. 47, fr. XIII; 134, fr. X y XI; 135, fr. IV y V, en la copia oficial (la red del entorno no llega a diputados.gob.mx; la copia almacenada que leí termina en el art. 134, fr. V). Lo leído concuerda en dos compilaciones.
2. LFT, arts. 53, fr. IV, y 54 (terminación por incapacidad no derivada de riesgo de trabajo) y sus prestaciones.
3. NOM-010-SSA2-2010: prohibición de exigir la prueba de VIH como requisito de empleo (numeral exacto).
4. Ley Federal para Prevenir y Eliminar la Discriminación: fracción aplicable a la discriminación por condiciones de salud.
5. Criterios judiciales sobre pruebas de alcohol y drogas en el trabajo y sobre la prueba del estado de embriaguez: no localicé en fuente oficial ninguno citable. La política no depende de ellos.
6. LFPDPPP, art. 9: si sus excepciones alcanzan a los datos sensibles del art. 8 (C8). Mientras no haya reglamento ni criterio, se mantiene la firma por prueba.
7. Acreditación de laboratorios: si conviene exigir laboratorio acreditado (por ejemplo, ante la entidad mexicana de acreditación) como condición del contrato. Es buena práctica; no identifiqué obligación legal.
8. E10: inicio del cómputo del art. 83 para la conducta 34 (¿desde la toma o desde la confirmación?). Lectura propuesta: desde la confirmación, porque antes la falta no se conoce; conviene que Axia RH lo confirme.
