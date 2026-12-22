# Corte — Política de registro de jornada

Hilo 5 de Axia Compliance (punto 4 del mapa, orden D5) · Corte 4, versión final · 18/12/2026 · Estado: **aprobado por el usuario en revisión final el 18/12/2026** (J1 a J5 y texto de VII.1, sin el apartado 2.5 eliminado en la revisión).

**Nota de cierre (18/12/2026):** la contradicción que este corte numeró C10 se registró como **C11**, porque el hilo 6 ya usaba C10; aquí se renombró.

**Revisión final (18/12/2026):** el usuario eliminó el apartado 2.5 (teléfono personal voluntario); el 2.6 pasa a ser 2.5.

**Cambios del corte 3 (17/12/2026):** el usuario aprobó J1 con la ventana de 15 minutos también a la salida y J2 con la recomendación. Sobre J5 decidió que lo resuelve cada cliente y que lo más probable es que aplique solo a algunas personas. Por eso la exención se marca **por persona** (`REGISTRO_JORNADA_EXENTO`, nivel alta, que decide Axia RH) y no por empresa. Se elimina `COMPLIANCE_RJ_CONFIANZA_REGISTRA` y se ajusta el apartado 1.2 de COMP-RJ.

**Cambios del corte 2 (17/12/2026):**
1. **Disposiciones de la STPS publicadas** (DOF 16/12/2026, «Disposiciones de carácter general que determinan el ámbito de aplicación y excepción del Registro Electrónico de la Jornada Laboral»), leídas en dof.gob.mx [V]. Análisis en la sección II.4. No regulan registros anticipados ni ventanas, así que J1 sigue en pie.
2. **J3 y J4 aprobadas** por el usuario el 16/12/2026.
3. **J1:** el usuario propone una ventana de 15 minutos antes de la entrada. Se ajusta el texto para que ese tiempo sea **libre**, y no tiempo para «organizarse y prepararse» (II.4, punto 6).
4. **C11 nueva:** el plazo de aclaración del art. 13.5 del RIT es más corto que los 15 días de la Disposición Sexta.
5. **J5 nueva:** el personal de confianza y las jefaturas no están obligados a registrar electrónicamente (Disposición Quinta, fr. XV).
6. La capacitación en el uso del sistema pasa a ser obligatoria (Disposición Décima Primera, fr. III), y se ajustan los encargos RH-13, PL-11 y CYA-4.
7. Texto de COMP-RJ ajustado: apartados 1.2, 2.6 (nuevo), 3, 5.2, 6.3 (nuevo) y 9.

**Encargo:** la política que pidió el módulo 9 de Axia RH (`axia-rh/especificaciones/modulo-9-jornada-prenomina.md`, sección 15; `axia-rh/mapa-del-pmv.md`, línea 511): «limitar las entradas anticipadas y regular el uso del checador, porque la jornada cuenta desde la marca de entrada (art. 9 del RIT)». El catálogo de `registro-de-decisiones.md` (sección 1) la tiene «Por diseñar».

**Alcance (documento corto).** El módulo 9 ya programa la importación del checador, el análisis de jornada, las incidencias PN-01 a PN-18, las aclaraciones, las correcciones y la prenómina. El contrato (cláusula 6.5), el Anexo 3 y el aviso de privacidad ya resuelven el sistema designado, la ubicación y el consentimiento biométrico (`BIOMETRICO_JORNADA_CONSENT`). El RIT ya fija el registro personal, el medio alterno, el registro manual, las correcciones y las aclaraciones (art. 13). **Esta política no repite nada de eso:** regula cuándo y cómo se registra, qué pasa con los registros anticipados o tardíos, qué deben hacer las jefaturas y cómo se resuelven los casos que hoy el módulo 9 deja como «tiempo extra sin orden previa».

**Fuentes leídas:** `mapa.md` (secciones 3, 7 y 8); `registro-de-decisiones.md` v1.9 (secciones 1 y 2); módulo 9 de Axia RH v1.1 con sus notas de Cerebro (secciones 0 a 17); RIT de Axia RH (arts. 4, 8 a 18, 43, 47, 52, 74, transitorio quinto y Anexo C); paquete de contratación (cláusula sexta, 6.5 y párrafos de ubicación y biométricos; aviso de privacidad, apartados 2 f) y g), 3 d) y 5); `base-comun/diccionario-variables.md`; COMP-TI (apartados 1 y 7); COMP-EM (como modelo de formato).

**Nomenclatura de este corte:** RJ-1 a RJ-12 son propuestas; J1 a J4, decisiones que pido al usuario; C9, contradicción nueva que propongo al Cerebro; E1 a E14, escenarios. No se usan P, Q, K, D, T ni M.

**Marcas:** [OBL] requisito legal o condición para que el mecanismo valga; [REC] recomendación; [EST] decisión estratégica; [V] verificado hoy en fuente oficial (copia almacenada del decreto en diputados.gob.mx, leída de forma indirecta; sin cotejo literal); [S] fuente secundaria; [PV] por verificar.

---

## I. Diagnóstico ejecutivo

1. **El problema no es el checador, es el art. 9 del RIT combinado con el método del módulo 9.** El art. 9 dice que «la jornada inicia con el registro de entrada», y el módulo 9 (4.1 y 4.2) cuenta el tiempo desde esa marca «aunque sea anterior a la hora pactada», con método neto y sin redondeo. Resultado: quien marca a las 8:50 para un turno de 9:00 y sale a su hora genera 10 minutos de tiempo extra sin orden (PN-09) **todos los días**. El art. 18 del RIT obliga a pagarlo («el tiempo efectivamente laborado y registrado se paga siempre») salvo que Recursos Humanos lo corrija con soporte. Hoy no existe ese soporte: la Empresa no tiene una regla que diga cuándo se debe marcar ni cómo se acredita que la persona no estaba trabajando.

2. **Desde el 1 de enero de 2027 el registro pesa más en juicio.** La reforma de 40 horas (DOF 01/05/2026) agregó la fr. XXXIV al art. 132 de la LFT: registrar electrónicamente la jornada de cada persona trabajadora, entregarlo a la autoridad cuando lo pida, y el registro hace prueba plena si se acredita que fue acordado [V]. Las disposiciones generales de la STPS se publicaron en el DOF el 16/12/2026 y rigen desde el 1/01/2027, con obligatoriedad escalonada por tamaño de empresa [V] (II.4). Un registro con marcas anticipadas sin explicación juega contra la Empresa: la prueba plena le servirá a la persona trabajadora para reclamar esos minutos.

3. **Lo que la política puede y no puede hacer.** Una política no puede contradecir el RIT (art. 4). Mientras el art. 9 diga lo que dice, cualquier marca anticipada es jornada y la política solo puede: (a) fijar cuándo se registra; (b) prohibir iniciar labores antes; (c) dar a Recursos Humanos un soporte legítimo para corregir, y (d) atender por vía disciplinaria la reiteración. Para eliminar de raíz los minutos de cortesía (llegar unos minutos antes, marcar y esperar) hace falta **ajustar el art. 9 del RIT** con una ventana de registro (J1). Es un cambio que corresponde a Axia RH y que se propone por encargo.

4. **El fundamento de fondo existe.** La LFT define la jornada como el tiempo durante el cual la persona trabajadora está a disposición de la Empresa para prestar su trabajo (art. 58) [S]. Quien llega antes, marca y espera en el comedor no está a disposición si la Empresa no le asigna ni le permite trabajo. La ventana de registro es sostenible **solo** si la Empresa acredita que nadie labora en ella: por eso la política prohíbe a las jefaturas asignar tareas antes de la hora y deja a salvo, siempre, el derecho de la persona a aclarar que sí trabajó.

5. **El riesgo inverso es más grave que el que se quiere resolver.** Una política mal diseñada empuja a marcar la salida y seguir trabajando, o a trabajar antes de marcar. Eso es trabajo no registrado: con la fr. XXXIV es la contingencia más cara (horas extra a cargo de la Empresa sin registro que la defienda, multa por incumplir la obligación de registro y posible conducta muy grave 45 de quien lo propicie). La política lo prohíbe expresamente y lo conecta con el canal de denuncias.

6. **Una contradicción entre instrumentos de Axia RH (C9).** El art. 10 del RIT obliga a «todas las personas trabajadoras, sin excepción» a registrar el inicio y término de la comida y los reposos, pero el módulo 9 admite `CHECADOR_REGISTRA_COMIDA` = No (se presume el reposo pactado). Con No, la Empresa incumple su propio RIT y la conducta 3 o 21 no puede aplicarse a quien no registra la comida. Se propone al Cerebro (sección VI.3).

---

## II. Análisis jurídico

### II.1 Fuentes

| Fuente | Qué aporta | Marca |
| --- | --- | --- |
| LFT, art. 58 | Jornada: tiempo a disposición de la Empresa para prestar el trabajo. Fundamento de la ventana de registro | [S] |
| LFT, art. 132, fr. XXXIV (DOF 01/05/2026) | Registro electrónico de inicio y término de la jornada de cada persona; entrega a la autoridad; prueba plena si se acredita que fue acordado; disposiciones generales de la STPS sobre ámbito y excepciones | [V] |
| Decreto DOF 01/05/2026, transitorio quinto | Las disposiciones de la STPS entran en vigor el 1/01/2027 | [V] |
| Disposiciones de la STPS (fr. XXXIV), DOF 16/12/2026 | Datos mínimos, excepciones, aclaración en 15 días, requisitos del sistema, registro alternativo, conservación, biométricos, capacitación, calendario por tamaño de empresa. Ver II.4 | [V] |
| LFT, arts. 66 a 68 | Tiempo extraordinario solo por circunstancias extraordinarias, con límites; pago doble y triple | [V] |
| LFT, art. 784, fr. VIII, y art. 804, fr. III | Carga de la Empresa de probar la duración de la jornada y obligación de conservar controles de asistencia cuando se lleven | [PV] (cita de fracción por cotejar) |
| LFT, art. 33 | Nulidad de la renuncia a salarios devengados: la confirmación de la persona sobre si laboró es una manifestación de hechos, no una renuncia, y nunca impide aclarar después | [S] |
| RIT, arts. 9, 10, 13, 14, 16 a 18, 47 y 52 | Inicio de jornada, reposos, registro, tolerancia, salidas, tiempo extra con orden previa, pago del tiempo laborado sin orden, limpieza dentro de la jornada, permanencia fuera de horario solo con autorización | Axia RH |
| RIT, Anexo C, conductas 3, 5, 21, 26 y 45 | No registrar; laborar u ordenar tiempo extra sin orden; incumplir política con acuse; desobedecer; registrar por otra persona o alterar registros | Axia RH |
| Contrato, cláusula 6.5 | La persona acepta registrar en el sistema designado; el registro refleja la jornada efectivamente laborada, salvo aclaración. Es la base del «acordado» de la fr. XXXIV | Axia RH |

### II.2 Requisitos para que la política valga y se pueda acreditar

- [OBL] Comunicada con acuse para que sea obligatoria y para que proceda la conducta 21 (RIT, art. 4). Dentro de `DIAS_EMISION_POLITICAS` (transitorio quinto del RIT).
- [OBL] No contradecir el art. 9 del RIT: mientras no se reforme, las marcas anticipadas siguen contando y solo se corrigen con soporte (art. 13.4).
- [OBL] No condicionar el pago del tiempo efectivamente laborado (RIT, art. 18; LFT, arts. 67 y 68) ni pedir manifestaciones que equivalgan a renuncia (LFT, art. 33).
- [REC] Acuse con firma (J4): refuerza que el sistema de registro y sus reglas «fueron acordados» (fr. XXXIV), además de la cláusula 6.5.
- [REC] Que la regla de la ventana viva en el RIT y no solo en la política (J1): el RIT se deposita y se fija; la política solo se acusa.

### II.3 Lo que la ley no exige y la política propone

La ventana de registro, la confirmación de la persona sobre si laboró, el aviso no disciplinario y el umbral para la conducta 21 son diseño de la Empresa, no requisitos legales. Se proponen porque convierten un costo silencioso (minutos de cortesía pagados como extra o, peor, controvertidos en juicio) en una regla clara y acreditable.

---

### II.4 Disposiciones de la STPS (DOF 16/12/2026) y su efecto en este documento

Leídas el 17/12/2026 en dof.gob.mx (nota 5807804) [V]. Vigentes desde el 1/01/2027. El registro electrónico es obligatorio por tamaño de empresa: desde el 1/05/2027 con 251 o más personas trabajadoras, desde el 1/01/2029 con 51 a 250 y desde el 1/01/2030 con 11 a 50 (transitorio segundo).

> **Nota de Cerebro (22/12/2026, encargos de Axia RH; decisión del usuario del mismo día, J7).** El tamaño que fija la fecha se cuenta **por centro de trabajo**, no por empresa; los centros de 1 a 10 personas quedan exceptuados. Además, se recomienda a la Empresa llevar el registro en todos sus centros desde la fecha que le tocaría por su total de personas. Esta nota rige donde el corte dice «por tamaño de empresa». Sustento y riesgo, en el módulo 9 de Axia RH (v1.5, 16, puntos 7 y 9). El texto de la política no cambia.

| Disposición | Qué dice (paráfrasis) | Efecto |
| --- | --- | --- |
| Cuarta | El registro identifica la fecha, las horas de inicio y de fin, las horas ordinarias y extraordinarias, las incidencias y, en su caso, los descansos; también los datos de la Empresa (razón social, RFC o registro patronal) y de la persona (nombre, CURP, puesto) | Encargo al módulo 9 (RH-13 h). La política no cambia |
| Quinta | Exceptúa a los centros de 1 a 10 personas, a ciertos trabajos especiales y a los agentes y vendedores que trabajan fuera de la Empresa. La fr. XV dice que el personal de confianza y las jefaturas (dirección, gerencia, jefatura de departamento, supervisión de área) «no están obligados» a registrar electrónicamente, por su autonomía para organizar su tiempo. La excepción no modifica los límites de jornada, los descansos ni el tiempo extra | **J5.** Además, la regla de la política vale aunque el registro no sea electrónico: el RIT y el contrato exigen registrar |
| Sexta | La persona puede consultar sus registros y pedir aclaración o corrección dentro de los 15 días siguientes a la fecha del registro, conforme al contrato o al RIT | **C11** (VI.3). El apartado 5 de la política se remite al plazo del RIT, que debe ajustarse |
| Séptima, VI | El registro alternativo debe incorporarse al sistema conservando la fecha y hora en que se generó | Encargo al módulo 9 (RH-13 h). La política solo pide avisar el mismo día |
| Séptima, II, d) | Los dispositivos móviles son un medio válido de identificación | Confirma J3 (voluntario, con otro medio para quien no lo use) |
| Octava | Conservación: durante el último año de la relación y un año después | Coincide con `REGISTRO_CONSERVACION_ANIOS` (mínimo 1) del módulo 9 |
| Novena | Integridad y no repudio: toda modificación queda registrada y es atribuible a quien la hizo | Coincide con RIT 13.4 y módulo 9, 7.3. La corrección con la respuesta de la persona (J2) cumple esta exigencia porque la respuesta queda firmada en la Plataforma |
| Décima | Los biométricos se usan solo si son estrictamente necesarios, como datos sensibles, con aviso de privacidad previo y sin otros fines | El diseño del paquete (consentimiento expreso y medio alterno) es más protector. Sin cambio |
| Décima Primera | I: los contratos se adecuan para incorporar el uso del sistema. II: el sistema registra jornada presencial y teletrabajo. III: todas las personas se capacitan para registrar, generar incidencias y consultar | I ya lo cubre la cláusula 6.5. III vuelve **obligatoria** la capacitación (CYA-4) |
| — | Las disposiciones **no** regulan ventanas, registros anticipados, tolerancias ni la entrega a la autoridad más allá de la Tercera | J1 se decide con base en la LFT (art. 58) y el RIT. La Disposición Sexta remite al RIT, lo que confirma que la regla de la ventana debe vivir en él |

**6. Sobre la propuesta del usuario para J1 (16/12/2026).** El usuario propone que la entrada pueda registrarse hasta 15 minutos antes y que ese tiempo sirva para «organizarse y prepararse». Se acepta la ventana, pero no ese propósito. La jornada es el tiempo en que la persona está a disposición de la Empresa para prestar su trabajo (LFT, art. 58). Si la Empresa destina esos minutos a preparar el trabajo, como encender equipo o revisar pendientes, son jornada y la ventana deja de proteger. El texto los define como tiempo libre: la persona puede esperar, tomar un café o conversar, pero no realiza labores ni preparativos de su puesto. Colocarse el uniforme o el equipo de protección sigue siendo jornada (RIT, art. 9).

## III. Depuración: lo que no va en la política

| Contenido | Dónde ya está | Por qué no se repite |
| --- | --- | --- |
| Registro personal, prohibición de registrar por otro | RIT, art. 13.1; conducta 45 | Se remite en una línea |
| Medio alterno y registro manual | RIT, art. 13.2 y 13.3; contrato 6.5 | Se remite; la política solo agrega el aviso el mismo día |
| Aclaraciones y plazos | RIT, art. 13.5; módulo 9, 7.1 y 7.2 | Se remite |
| Correcciones de Recursos Humanos | RIT, art. 13.4; módulo 9, 7.3 | La política solo dice qué soporte vale para un registro fuera de la ventana |
| Ubicación y biométricos | Contrato 6.5; aviso de privacidad, 2 f), 2 g) y 5 | Se remite; repetirlo crearía dos textos que deben cambiar juntos |
| Orden de tiempo extra | RIT, art. 17; módulo 9, `TE_ORDEN` | Se remite; la política solo aclara que la orden cubre también el inicio anticipado |
| Conservación | RIT, art. 43; módulo 9, sección 11 | Se remite |
| Cálculo de tiempo extra, prenómina | Módulo 9 | Fuera del alcance de una política |
| Desconexión digital | Reforma en trámite; NOM037-PT | No corresponde a este documento |

---

## IV. Matriz de propuestas

| # | Problema | Riesgo si no se corrige | Propuesta | Carácter |
| --- | --- | --- | --- | --- |
| RJ-1 | No hay momento definido para registrar la entrada | Minutos de cortesía diarios como PN-09; prueba plena a favor de la persona | Ventana de registro de entrada: no antes de `COMPLIANCE_RJ_VENTANA_MIN` minutos previos a la hora pactada (J1) | [EST] |
| RJ-2 | El art. 9 del RIT cuenta toda marca como jornada | La política sola no puede quitar los minutos de la ventana | Encargo a Axia RH: segundo párrafo del art. 9 con la ventana, y módulo 9 inicia el cómputo a la hora pactada si la marca cae en la ventana (J1) | [EST] |
| RJ-3 | Igual problema a la salida | Minutos tras la hora de salida como PN-09 | Ventana de registro de salida con la misma variable (J1) | [EST] |
| RJ-4 | Nadie dice qué hace quien llega antes | Se acerca al puesto y empieza a trabajar | Espera en áreas comunes sin realizar labores; autorización general del art. 52 del RIT para esa permanencia | [REC] |
| RJ-5 | Registros fuera de la ventana sin soporte para corregir | Pago automático o corrección sin respaldo | Confirmación de la persona en la Plataforma, con la jefatura como segunda fuente; sin respuesta, se paga (J2) | [EST] |
| RJ-6 | Reiteración de registros fuera de ventana | Costo recurrente, sin consecuencia | Primer y segundo registro: aviso no disciplinario; desde el tercero en 30 días, expediente sugerido por la conducta 21 (J2) | [EST] |
| RJ-7 | Marcar la salida y seguir trabajando, o trabajar antes de marcar | Trabajo no registrado: la contingencia más cara con la fr. XXXIV | Prohibición expresa para personas y jefaturas; conducta 5 y, si se buscó que el registro no reflejara lo laborado, conducta 45; denuncia por el canal sin represalias | [OBL] (art. 132, fr. XXXIV) |
| RJ-8 | Uniforme y equipo de protección | Disputa sobre si el cambio es jornada | Se registra la entrada antes de cambiarse y la salida después; congruente con el art. 9 | [REC] |
| RJ-9 | Inicio anticipado por necesidad operativa | Jefaturas piden «llegar antes» de palabra | La orden de tiempo extra previa cubre el inicio anticipado; sin orden no se pide | [OBL] (RIT, art. 17) |
| RJ-10 | Registro con teléfono personal | Choque con COMP-TI, 7.1 (nadie está obligado a usar su teléfono) | Voluntario; quien no lo use registra en el dispositivo o medio que asigne la Empresa (J3) | [OBL] |
| RJ-11 | Olvido y falla | Registro incompleto (PN-02) sin aviso | Aviso a la jefatura el mismo día; corrección de Recursos Humanos con soporte | [REC] |
| RJ-12 | Acuse | Política sin acuse no es sancionable | Acuse con firma, versión por versión; capacitación breve a jefaturas (J4) | [OBL]/[REC] |

---

## V. Escenarios

| # | Escenario | Qué pasa con la política |
| --- | --- | --- |
| E1 | Llega 40 minutos antes por el transporte | Espera en áreas comunes; registra dentro de la ventana. Si marca al llegar: registro fuera de ventana; confirma en la Plataforma que no laboró y Recursos Humanos corrige; aviso no disciplinario |
| E2 | La jefatura le pide «adelantarse» sin orden | Prohibido. Si lo hace, el tiempo se paga (RIT, art. 18) y la conducta 5 se atiende respecto de la jefatura |
| E3 | La jefatura le pide marcar la salida y seguir | Prohibido. Tiempo laborado se paga con la aclaración de la persona; jefatura: conducta 5 y, en su caso, 45; denuncia por el canal |
| E4 | La persona marca fuera de ventana y dice que sí laboró | Se paga; la jefatura confirma o explica; si no hubo orden, conducta 5 a quien la omitió |
| E5 | La persona no contesta la confirmación | No hay soporte: se paga como hoy (PN-09). La falta de respuesta no es falta |
| E6 | Marca 15 minutos tarde a la salida por fila en el checador | Dentro de la ventana (con J1 a): no genera tiempo extra. Sin reforma: se resuelve con la confirmación |
| E7 | Persona menor de 18 años llega antes | Igual que E1; la jefatura vigila que no labore, porque no puede tener tiempo extra (RIT, art. 17; LFT, art. 178) |
| E8 | Se cambia de uniforme | Marca antes de cambiarse; el cambio es jornada (art. 9) |
| E9 | Falla del checador | Medio alterno o registro manual (art. 13); PN-07 en el módulo 9 |
| E10 | Revoca el consentimiento biométrico | Medio alterno sin consecuencia (contrato 6.5) |
| E11 | Comisión, campo, instalación de cliente (REPSE) o día en casa | Registra donde inicia y termina la jornada según el art. 9 y el medio de campo o remoto; la ventana aplica igual |
| E12 | Inspección o requerimiento de la STPS | Exportación del módulo 9 (11); la política y los acuses acreditan que el registro y sus reglas fueron acordados |
| E13 | Juicio por horas extra tras la renuncia | La Empresa presenta registro, correcciones con la confirmación de la persona, acuse de la política y ausencia de órdenes; la persona conserva su derecho a probar lo contrario |
| E14 | La STPS publica disposiciones con otros datos mínimos o reglas del medio alterno | Revisión de la política (apartado 9 del texto) junto con la sección 16 del módulo 9 |

---

## VI. Estrategia documental

### VI.1 Qué regula cada instrumento

- **RIT (Axia RH):** que la jornada inicia y termina con el registro; con J1, la ventana. Medio alterno, correcciones, aclaraciones, sanciones.
- **Contrato y Anexo 3 (Axia RH):** sistema designado, aceptación del registro, ubicación y biométricos.
- **Política COMP-RJ (esta línea):** cuándo y cómo se registra, qué hacen las jefaturas, cómo se resuelven los registros fuera de ventana, trabajo no registrado.
- **Módulo 9 (Axia RH):** ejecuta todo lo anterior.
- **COMP-TI (esta línea):** el teléfono personal. J3 propone una precisión (VI.4).
- **Canal de denuncias (COMP-CD):** recibe denuncias de trabajo no registrado o de presiones para no registrar.

### VI.2 Encargos que propongo al Cerebro (los escribe él)

**Para Axia RH (RH-13), si el usuario aprueba J1 a J4 con la recomendación:**

(a) **RIT, art. 9, párrafo nuevo** (después del primero):
> Cuando el registro de entrada se haga dentro de los {{COMPLIANCE_RJ_VENTANA_MIN}} minutos anteriores a la hora de entrada pactada, o el de salida dentro de los {{COMPLIANCE_RJ_VENTANA_MIN}} minutos posteriores a la hora de salida pactada, la jornada se computa desde la hora de entrada o hasta la hora de salida pactadas, salvo que exista orden de tiempo extraordinario o que la persona trabajadora haya laborado ese tiempo, lo que podrá aclarar conforme al artículo 13.

Implica modificar y depositar el RIT. Conviene hacerlo en el mismo depósito que ya exige el art. 54 (bipedestación, antes del 3/03/2027). Mientras no se deposite, la política opera con la versión sin ventana (texto condicionado).

(b) **Variable de sistema** `RIT_VENTANA_REGISTRO` (S, Sí/No): la versión vigente y depositada del RIT contiene el párrafo de (a). Condiciona el apartado 3 de COMP-RJ.

(c) **Módulo 9, 4.1:** con `RIT_VENTANA_REGISTRO` = Sí, una marca de entrada dentro de la ventana se computa desde la hora pactada y una de salida dentro de la ventana, hasta la hora pactada, salvo `TE_ORDEN` que las cubra. Las marcas originales se conservan.

(d) **Módulo 9, incidencia nueva o subtipo de PN-09, «Registro fuera de la ventana»:** marca de entrada anterior a la ventana o de salida posterior a ella, sin `TE_ORDEN`. Flujo: (1) la Plataforma pregunta a la persona en «Mis registros»: «El [fecha] registró su entrada a las [hora]. ¿Inició labores a esa hora?» con respuestas «Sí, laboré desde esa hora» y «No, inicié labores a la hora de mi turno», y la leyenda «Su respuesta no afecta su derecho a aclarar sus registros ni a reclamar el tiempo que haya laborado»; (2) con «No», Recursos Humanos puede corregir con tipo «permanencia sin labor acreditada» y la respuesta como soporte; (3) con «Sí» o sin respuesta antes de «Validado», sigue el flujo actual de PN-09 (la jefatura confirma o Recursos Humanos corrige con otro soporte; lo no corregido se paga). Plazo para contestar: el de `DIAS_ACLARACION_REGISTRO`.

(e) **Conteo para la conducta 21:** con la política acusada, desde el `COMPLIANCE_RJ_REGISTROS_EXPEDIENTE`-ésimo registro fuera de la ventana en 30 días naturales con respuesta «No», expediente sugerido por la conducta 21. Los anteriores generan un aviso no disciplinario a la persona en la Plataforma. Sin acuse de COMP-RJ, nunca expediente.

(f) **C9 y C11** (VI.3).

(h) **Disposiciones de la STPS (módulo 9, sección 16):** (1) agregar a la exportación las horas ordinarias y extraordinarias, las incidencias y el puesto (Disposición Cuarta); (2) exportar en JSON o CSV y en PDF (Séptima, V); (3) al capturar el registro manual del art. 13.3 del RIT, guardar la fecha y hora en que se generó, además de la de captura (Séptima, VI); (4) calendario de obligatoriedad por tamaño de empresa (transitorio segundo), y (5) para las personas con `REGISTRO_JORNADA_EXENTO` = Sí, no generar PN-01, PN-02 ni PN-03 por falta de registro.

(i) **Personas exentas (J5):** `REGISTRO_JORNADA_EXENTO` en el alta, que la Empresa marca solo para personas de confianza o con puestos de la fr. XV de la Disposición Quinta (la pantalla lo valida con el puesto), con una comunicación escrita a la persona con acuse. Art. 13 del RIT, salvedad: «salvo las personas a quienes la Empresa exima por escrito conforme a las disposiciones de la Secretaría del Trabajo y Previsión Social».

(g) **Registro de políticas:** COMP-RJ con acuse con firma, versión por versión; fecha de acuse en el expediente.

**Para Axia Plataforma (PL-11):** registrar `COMPLIANCE_RJ_VERSION`, `COMPLIANCE_RJ_FECHA`, `COMPLIANCE_RJ_VENTANA_MIN`, `COMPLIANCE_RJ_REGISTROS_EXPEDIENTE` y `RIT_VENTANA_REGISTRO` (este a nombre de Axia RH), y la pregunta de confirmación de (d) en el portal.

**Para Axia CYA (CYA-4), obligatorio por la Disposición Décima Primera, fr. III:** inducción de 10 minutos para registrar, reportar incidencias y consultar los registros, y además para todas las personas (cuándo se registra, qué hacer si llegan antes, olvido y falla) y módulo para jefaturas (no asignar trabajo fuera de ventana sin orden, nunca pedir marcar y seguir, orden previa para inicio anticipado), al ingreso y con cada versión.

### VI.3 Contradicciones C9 y C11 (propuestas al Cerebro)

**RIT, art. 10, última frase, contra módulo 9, `CHECADOR_REGISTRA_COMIDA` = No.** El RIT obliga a todas las personas, sin excepción, a registrar la comida y los reposos; el módulo 9 permite a la Empresa no registrarlos y presumir el reposo pactado.

- **Efecto:** con No, la Empresa no hace cumplir su propio RIT; si un día quiere sancionar a quien excede su comida (conducta 4) no tendrá registro, y la persona podrá alegar que el RIT exigía un registro que la Empresa no habilitó.
- **Propuesta:** condicionar en el RIT la última frase del art. 10: «[SI CHECADOR_REGISTRA_COMIDA = Sí]Todas las personas trabajadoras registran el inicio y el término de estos reposos por los medios que designe la Empresa.[FIN SI]». COMP-RJ ya está redactada así (apartado 2.2).
- **Alternativa:** dejar el RIT y fijar `CHECADOR_REGISTRA_COMIDA` = Sí para todos. Más carga operativa y más marcas impares (PN-02); no lo recomiendo.

**C11. RIT, art. 13.5, contra la Disposición Sexta de la STPS (nueva, 17/12/2026).** El RIT da `DIAS_ACLARACION_REGISTRO` días hábiles (5 por omisión) desde el cierre del periodo de pago. La Disposición Sexta da 15 días desde la fecha de cada registro.

- **Efecto:** en un periodo semanal, el registro del lunes vence a los 13 días naturales con el RIT, antes que los 15 de la STPS. Una aclaración presentada el día 14 no podría rechazarse por extemporánea, y el «se tiene por conforme» del RIT sería impugnable.
- **Propuesta:** art. 13.5 del RIT: «dentro de los 15 días naturales siguientes a la fecha del registro o, si vence después, dentro de los {{DIAS_ACLARACION_REGISTRO}} días hábiles siguientes al cierre del periodo de pago». La disposición no dice si los días son naturales o hábiles, y se toman naturales por ser la lectura más segura [PV]. El módulo 9 calcula el vencimiento por registro y no por periodo, y el efecto «conforme» para la nómina se mantiene sin cerrar la aclaración del registro.

### VI.4 Precisión a COMP-TI (no la modifico; la señalo)

COMP-TI, 7.1, dice que nadie está obligado a usar su teléfono para el trabajo, y 7.2 exige autorización con COMP-TD para acceder a herramientas digitales desde un dispositivo personal. Si el sistema designado es una aplicación móvil (`SISTEMA_REGISTRO_TIPO` = Aplicación móvil), COMP-RJ dice que su uso en el teléfono personal es voluntario y que la Empresa da otro medio a quien no lo use (J3). Queda por decidir si esa aplicación necesita COMP-TD. Recomiendo que **no**: la aplicación de registro solo envía las marcas de la propia persona y no da acceso a información de la Empresa, que es lo que protege 7.2. El usuario aprobó J3 el 16/12/2026, así que el Cerebro puede asentarlo con una Nota de Cerebro en COMP-TI. La Disposición Séptima, fr. II, d), confirma que el dispositivo móvil es un medio válido de identificación.

---

## VII. Redacción propuesta

### VII.1 Política de registro de jornada (COMP-RJ)

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Los nombres de variables nuevas se piden a Axia Plataforma (PL-11) y pueden cambiar al registrarse.

**Acuse:** firma, versión por versión (J4). Obligatoria desde el acuse (RIT, art. 4). **Folio:** sin folio. **Formatos:** ninguno; la confirmación del apartado 5 es una pregunta de la Plataforma. **Capacitación:** CYA-4.

---

**POLÍTICA DE REGISTRO DE JORNADA DE {{PATRON_RAZON_SOCIAL}}**

Versión {{COMPLIANCE_RJ_VERSION}} · Vigente desde el {{COMPLIANCE_RJ_FECHA}}

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece cuándo y cómo se registran la entrada, la salida y los demás eventos de la jornada, qué hacen las jefaturas para que el registro refleje el tiempo realmente trabajado y cómo se aclaran los registros que no coinciden con el horario. Desarrolla los artículos del Reglamento Interior de Trabajo sobre inicio y término de la jornada, registro, tolerancia y tiempo extraordinario, y no los contradice.

1.2. Aplica a todas las personas trabajadoras que registran su jornada, en los centros de trabajo, en los lugares donde realicen comisiones, en las instalaciones de clientes y en los días en casa.[SI alguna persona de la Empresa tiene REGISTRO_JORNADA_EXENTO = Sí] No están obligadas a registrar su jornada las personas de confianza o con puestos de dirección, gerencia, jefatura o supervisión a quienes la Empresa se lo comunique por escrito, salvo que decidan hacerlo. Respecto de ellas rigen los apartados 4 y 7.2.[FIN SI]

1.3. El registro de jornada es la prueba del tiempo trabajado, para la Empresa y para cada persona. Por eso debe reflejar exactamente cuándo se empieza y cuándo se termina de trabajar: ni tiempo trabajado sin registrar, ni tiempo registrado sin trabajar.

#### 2. Qué se registra

2.1. Cada persona registra personalmente su entrada y su salida en {{SISTEMA_REGISTRO_NOMBRE}}, conforme al Reglamento Interior de Trabajo.

[SI CHECADOR_REGISTRA_COMIDA = Sí]
2.2. También registra el inicio y el término de su tiempo de comida y de sus reposos, y la salida y el regreso cuando tenga autorización para ausentarse durante la jornada.
[FIN SI]
[SI CHECADOR_REGISTRA_COMIDA = No]
2.2. También registra la salida y el regreso cuando tenga autorización para ausentarse durante la jornada.
[FIN SI]

2.3. Quien deba colocarse uniforme o equipo de protección personal registra su entrada antes de hacerlo y su salida después de retirárselo. Ese tiempo forma parte de la jornada.

2.4. Quien inicie o termine su jornada fuera del centro de trabajo, en una comisión, en la instalación de un cliente o en su domicilio, la registra en el lugar y por el medio que corresponden a ese caso según el Reglamento Interior de Trabajo y su contrato.

2.5. Al ingresar y con cada cambio del sistema, la Empresa capacita a cada persona para registrar su entrada y su salida, reportar incidencias y consultar sus registros.

#### 3. Cuándo se registra

[SI RIT_VENTANA_REGISTRO = Sí]
3.1. La entrada se registra dentro de los {{COMPLIANCE_RJ_VENTANA_MIN}} minutos anteriores a la hora de entrada del turno y, a más tardar, al terminar la tolerancia. La salida se registra al terminar la jornada y dentro de los {{COMPLIANCE_RJ_VENTANA_MIN}} minutos posteriores a la hora de salida.

3.2. Conforme al Reglamento Interior de Trabajo, el tiempo entre un registro hecho dentro de esos minutos y la hora del turno no es tiempo de trabajo. Es tiempo libre: la persona puede esperar, tomar alimentos o conversar, pero no realiza labores ni preparativos de su puesto, y nadie puede pedírselo. Si la persona sí laboró ese tiempo, puede aclararlo y se le paga.
[FIN SI]
[SI RIT_VENTANA_REGISTRO = No]
3.1. La entrada se registra a partir de la hora de entrada del turno y, a más tardar, al terminar la tolerancia. La salida se registra al terminar la jornada, a la hora de salida del turno.

3.2. Conforme al Reglamento Interior de Trabajo, la jornada inicia con el registro de entrada y termina con el de salida. Por eso nadie registra antes ni después de esas horas, salvo que tenga una orden de tiempo extraordinario.
[FIN SI]

3.3. Quien llegue antes puede esperar en las áreas comunes sin realizar labores ni presentarse en su puesto. Esta política es la autorización de la Empresa para esa permanencia. Fuera de ese tiempo, la permanencia en las instalaciones sigue requiriendo autorización de la jefatura.

3.4. Cuando la operación requiera iniciar antes o terminar después, la jefatura emite la orden de tiempo extraordinario antes de que inicie ese tiempo, por la Plataforma o por escrito. Con esa orden, el registro se hace a la hora indicada en ella.

#### 4. Lo que nadie puede hacer

4.1. Trabajar antes de registrar la entrada o después de registrar la salida.

4.2. Pedir, sugerir o permitir que otra persona registre su salida y siga trabajando, o que trabaje antes de registrar su entrada.

4.3. Asignar tareas, reuniones o capacitaciones fuera del horario sin orden de tiempo extraordinario o sin el acuerdo y el pago que prevé el Reglamento Interior de Trabajo.

4.4. Registrar la asistencia de otra persona o alterar un registro, en los términos del Reglamento Interior de Trabajo.

4.5. Quien sea presionado para trabajar sin registrar puede denunciarlo por {{CANAL_DENUNCIAS}}. La Empresa prohíbe cualquier represalia. El tiempo que se haya trabajado se paga, aunque no se haya registrado, una vez aclarado.

#### 5. Registros fuera del horario

5.1. Cuando un registro de entrada sea anterior[SI RIT_VENTANA_REGISTRO = Sí] a los minutos del apartado 3.1[FIN SI][SI RIT_VENTANA_REGISTRO = No] a la hora de entrada[FIN SI], o uno de salida sea posterior[SI RIT_VENTANA_REGISTRO = Sí] a esos minutos[FIN SI][SI RIT_VENTANA_REGISTRO = No] a la hora de salida[FIN SI], sin orden de tiempo extraordinario, la Plataforma le preguntará a la persona si laboró ese tiempo.

5.2. La persona responde con la verdad dentro del plazo para aclarar registros que fija el Reglamento Interior de Trabajo, que nunca es menor de 15 días contados desde el registro.
- Si laboró, el tiempo se paga. La jefatura explica por qué se laboró sin orden y la falta de orden se atiende respecto de quien la omitió.
- Si no laboró, Recursos Humanos corrige el registro con su respuesta como soporte, sin borrar la marca original.
- Si no responde, el tiempo se trata como laborado mientras no exista otro soporte.

5.3. La respuesta no afecta el derecho de la persona a aclarar sus registros ni a reclamar el tiempo que haya laborado.

5.4. Un registro fuera del horario sin trabajo genera solo un recordatorio en la Plataforma. Cuando en un periodo de 30 días naturales una persona acumule {{COMPLIANCE_RJ_REGISTROS_EXPEDIENTE}} o más, el incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo.

#### 6. Olvidos y fallas

6.1. Quien olvide registrar un evento avisa a su jefatura el mismo día, por la Plataforma o por el medio que esta tenga. Recursos Humanos corrige el registro con el soporte que corresponda.

6.2. Si el sistema falla o no reconoce a la persona, se usa el medio alterno o el registro manual que prevé el Reglamento Interior de Trabajo.

6.3. Lo registrado por el medio alterno o en el registro manual se incorpora al sistema con la fecha y hora en que se hizo originalmente.

#### 7. Responsabilidades

7.1. **Personas trabajadoras:** registrar en los momentos de esta política, no laborar fuera del registro y responder con la verdad las confirmaciones.

7.2. **Jefaturas:** no asignar trabajo fuera del horario sin orden previa; verificar que nadie labore antes de registrar su entrada o después de registrar su salida; responder en la Plataforma las explicaciones del apartado 5.2.

7.3. **Recursos Humanos:** corregir registros solo con soporte; revisar cada periodo los registros fuera del horario por área y avisar a la dirección del área cuando se repitan en un mismo equipo.

#### 8. Datos personales

Los registros, la ubicación de cada registro y los datos biométricos se tratan conforme al aviso de privacidad para personas trabajadoras y a su contrato. Los registros solo los consultan la persona, su jefatura respecto de su equipo y Recursos Humanos, y se conservan durante los plazos que fija el Reglamento Interior de Trabajo.

#### 9. Revisión

La Empresa revisa esta política cuando cambien la Ley, las disposiciones de carácter general de la Secretaría del Trabajo y Previsión Social sobre el registro electrónico de la jornada laboral, el Reglamento Interior de Trabajo o el sistema de registro. Cada versión se comunica con acuse.

---

[Nota de diseño, no se imprime: el apartado 5.4 remite a la conducta 21 del catálogo del RIT sin nombrarla, como COMP-TI y COMP-EM.]

---

## VIII. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
| --- | --- | --- | --- | --- |
| COMPLIANCE_RJ_VERSION | Configuración propia de Axia Compliance | Texto | Obligatoria; cambia con cada versión | Encabezado; acuse versión por versión |
| COMPLIANCE_RJ_FECHA | Configuración propia de Axia Compliance | Fecha | Obligatoria | Encabezado |
| COMPLIANCE_RJ_VENTANA_MIN | Configuración propia de Axia Compliance (la lee el RIT y el módulo 9) | Entero, minutos | 0 a 30; por omisión 15 (J1) | Apartados 3.1, 3.2 y 5.1; párrafo nuevo del art. 9 del RIT; módulo 9, 4.1 |
| COMPLIANCE_RJ_REGISTROS_EXPEDIENTE | Configuración propia de Axia Compliance | Entero | ≥ 2; por omisión 3 (J2) | Apartado 5.4; expediente sugerido de RH-13 (e) |
| REGISTRO_JORNADA_EXENTO | Alta (lo decide Axia RH) | Sí/No, con fecha | Sin valor por omisión; con Sí, solo si el puesto es de confianza o de los de la Disposición Quinta, fr. XV; genera la comunicación escrita a la persona con acuse | Apartado 1.2; art. 13 del RIT; módulo 9, RH-13 h (5) |
| RIT_VENTANA_REGISTRO | Sistema (Axia RH) | Sí/No | Sí solo si la versión depositada del RIT contiene el párrafo de RH-13 (a) | Texto condicionado de los apartados 3 y 5.1 |
| CHECADOR_REGISTRA_COMIDA | Empresa (existente, módulo 9) | Sí/No | Sin cambio | Apartado 2.2 |
| SISTEMA_REGISTRO_NOMBRE, SISTEMA_REGISTRO_TIPO | Empresa (existentes, paquete) | Texto / lista | Sin cambio | Apartado 2.1 |
| CANAL_DENUNCIAS, PATRON_RAZON_SOCIAL | Existentes | Texto | Sin cambio | Apartado 4.5; título |

Ningún nombre nuevo coincide con uno existente del diccionario único (búsqueda del 15/12/2026). `CHECADOR_VENTANA_HORAS` (módulo 9) es otra cosa: la ventana para asignar marcas a un turno.

---

## IX. Decisiones que pido al usuario

**J1. Ventana de registro.** **Aprobada el 17/12/2026: opción (a), con 15 minutos a la entrada y a la salida; el tiempo previo a la entrada es tiempo libre (II.4, punto 6).** ¿Cómo se tratan los minutos entre una marca anticipada y la hora del turno?
- (a) **Reformar el art. 9 del RIT** con una ventana de `COMPLIANCE_RJ_VENTANA_MIN` minutos (15 por omisión) a la entrada y a la salida, en la que el tiempo no se computa salvo orden o trabajo acreditado. Requiere depósito del RIT (aprovechar el del art. 54). **Recomendada.**
- (b) Sin reforma: registrar solo desde la hora del turno. Sin costo legal, pero obliga a esperar junto al checador y hace llegar al puesto unos minutos después de la hora.
- (c) Sin reforma ni regla: los minutos anticipados se pagan salvo corrección. Es el estado actual.
- *Riesgo de (a):* si una jefatura permite trabajar en la ventana, el tiempo se debe y la reforma no lo protege; la mitigan las prohibiciones del apartado 4 y la capacitación. Con (a) la política funciona con el texto (b) mientras el RIT reformado no esté depositado.

**J2. Registros fuera del horario.** **Aprobada el 17/12/2026 con la recomendación.** Confirmación de la persona en la Plataforma como soporte de la corrección; sin respuesta, se paga; recordatorio no disciplinario en los dos primeros y conducta 21 desde el tercero en 30 días. **Recomendada.** Alternativa: solo la jefatura y Recursos Humanos corrigen con otro soporte (más débil en juicio, porque es la palabra de la Empresa).

**J3. Teléfono personal.** **Aprobada el 16/12/2026. En la revisión final (18/12/2026) el usuario eliminó el apartado 2.5 de COMP-RJ: la voluntariedad del teléfono personal queda solo en COMP-TI, 7.1, que ya la prevé para todas las herramientas de trabajo.** Registro con la aplicación en el teléfono personal voluntario, otro medio para quien no lo use, y sin COMP-TD para esa aplicación (Nota de Cerebro en COMP-TI). **Recomendada.**

**J4. Acuse con firma** versión por versión, como COMP-TI y COMP-EM. **Aprobada el 16/12/2026.**

**J5. Personal de confianza y jefaturas (Disposición Quinta, fr. XV).** **Decisión del usuario (17/12/2026): lo decide cada cliente.** Lo más probable es que solo aplique a algunas personas, así que se marca por persona (`REGISTRO_JORNADA_EXENTO`, en el alta), con una comunicación escrita. La pantalla muestra a RH el riesgo de (a) (sin registro en un juicio por tiempo extra) antes de marcar la exención. La STPS dice que «no están obligados» a registrar electrónicamente.
- (a) **No obligadas; pueden registrar si quieren** (`REGISTRO_JORNADA_EXENTO` = Sí). Es la lectura literal y evita que una sanción por no registrar se impugne con la disposición. **Recomendada.** Riesgo: en un juicio por tiempo extra de una jefatura, la Empresa no tendrá registro. Ese riesgo ya existe hoy, y la LFT limita el tiempo extra del personal de confianza.
- (b) Mantener la obligación para todos, como dice hoy el art. 13 del RIT. Es mejor prueba, pero la persona podría alegar que la STPS la exceptúa, y la conducta 3 sería discutible.
- Encargo RH-13: el art. 13 del RIT lleva la misma salvedad condicionada a la variable.

---

## X. Pendientes de validación

1. Disposiciones de la STPS: publicadas en el DOF el 16/12/2026 y analizadas (II.4) [V]. Queda por ver si la STPS emite criterios de interpretación (Disposición Décima Segunda), en particular si los «15 días» son naturales o hábiles y si la fr. XV permite a la Empresa exigir el registro.
2. Cotejo literal de la fr. XXXIV, del transitorio quinto (DOF 01/05/2026) y de los arts. 58, 784 y 804 [V]/[S]/[PV].
3. Si la ventana de 15 minutos por omisión se ajusta a la operación típica de los clientes (transporte de personal, turnos con fila en el checador).
4. Que Axia RH acepte la reforma del art. 9 (RH-13) y la resolución de C9.
5. Revisión final del texto en Word, como en los hilos 3 y 4 (`/mnt/project-files/hilo-5/revision/`).
