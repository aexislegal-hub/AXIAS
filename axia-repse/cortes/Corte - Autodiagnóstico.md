# Corte - Autodiagnóstico

Fecha: 19/12/2026 · Hilo del autodiagnóstico de Axia REPSE (F7; decisión D6: público y gratuito, separado de la línea) · Estado: **función decidida: el usuario aprobó AD-1 a AD-4 el 19/12/2026, todas como se recomendaron («Todas, como se recomiendan»), provisionales hasta la revisión final (instrucciones, sección 12).** La sección VI contiene las reglas decididas: base de la especificación para programación, que se redacta cuando el Cerebro integre este corte y el usuario la pida. Los nombres de datos son propuestas al Cerebro; no se crean variables.

**Decisiones del usuario (19/12/2026).** AD-1 tres rutas (prestadora, orientación, contratante) · AD-2 mismo esquema de resultado, informe y aviso que Axia NOMs · AD-3 solo cifras verificadas (1004-C) · AD-4 plan de arranque al contratar; nada entra como «Cuenta». Las recomendaciones R1 a R10 se integran a las reglas. **Hecho confirmado por el usuario (19/12/2026):** el portal del REPSE valida la afiliación de la Empresa al Instituto FONACOT (I.8; pregunta A7).

**Convenciones de este corte** (las mismas de los cortes del hilo 1 y de F1 a F6).

- Carácter: **[H]** hallazgo jurídico · **[R]** recomendación · **[E]** decisión estratégica para el usuario.
- Verificación: **✔** fuente oficial (SIDOF, Protocolo, texto publicado por la Cámara de Diputados) · **◐** solo en parte, en fuente secundaria o por interpretación · **✘** por verificar. Nada marcado ◐ o ✘ entra al banco de preguntas ni al informe como afirmación sin cerrarse antes (VII). Las cifras viven en REPSE_TABLA_CONSECUENCIAS y REPSE_TABLA_PLAZOS, no en el texto.
- «La Empresa» es la prestadora; «el Cliente», la beneficiaria. En el autodiagnóstico, quien responde es «el prospecto»; el texto público le habla de «usted» y de «su empresa».

---

## 0. Lo que aplica del registro, del mapa y de los cortes anteriores

- **D6:** producto público y gratuito, separado de la línea, construido sobre la matriz del hilo 1 (O1 a O25) y el Protocolo (hilo 1, VI.3); si el prospecto contrata, sus respuestas pasan sin recaptura.
- **D1:** la línea se diseñó para la prestadora; la posición de contratante (F3) es de segunda etapa. El autodiagnóstico no depende de F3 para preguntar, porque lo que se le pregunta a la contratante son obligaciones legales ya verificadas en el hilo 1 (LISR 27 fr. V y LIVA 5o. fr. II ✔); sí depende de F3 para que esas respuestas pasen a la línea.
- **D4 y D5:** el autodiagnóstico no valida ni bloquea nada: no revisa documentos ni consulta el padrón. Es un diagnóstico declarado.
- **F1:** ventana de renovación de tres meses calendario previos al mes de vencimiento ✔ (F1-3: renovar en el primer mes); D8 (renovación presentada y sin resolver al vencer).
- **F2:** contenido que revisa la inspección (hilo 1, II.3), verificación del objeto y la actividad preponderante del Cliente (F2-3), tercero en la ejecución (F2-4: en la plataforma, solo alerta; **no se replantea**; el autodiagnóstico solo lo describe como riesgo).
- **F4:** entregas legales al Cliente por cada pago (F2-8, F4-2), ICSOE y SISUB con acuse.
- **F5:** asignación con actividad, evidencia con fecha del hecho, factores de riesgo de F5-2 (mismo grupo, resultado que no queda en un bien del Cliente, CFDI o cobro anticipado, requerimiento o visita).
- **F6:** los diecinueve indicadores del tablero de preparación (VI.3) y lo que revelan las entrevistas (II.4). **El tablero es interno y nunca se usa como guion para el personal** (F6, III); el autodiagnóstico hereda esa regla.
- **Precedente de Axia NOMs** (`axia-noms/autodiagnostico/` y su corte, aprobados por el usuario el 19/12/2026, provisional): pregunta por evidencia y no por conducta; opciones «Sí, y lo puedo mostrar · Sí, pero no tengo el documento · No · No sé»; «No sé» nunca cuenta como cumplimiento; resultado gratuito sin datos (color general y conteo); informe por correo con membrete de AEXIS; AEXIS responsable del aviso; finalidad comercial que se puede rechazar; conservación de 12 meses (CONSERVACION_AUTODIAG_PROSPECTO); respuestas guardadas con la versión del banco; al contratar, nada entra como «Cumple».
- **Plataforma, ya resuelto para este producto:** datos de AEXIS para el aviso (AEXIS_RAZON_SOCIAL, AEXIS_DOMICILIO, AEXIS_CORREO_DATOS) y buzón de respuestas (AEXIS_CORREO_RESPUESTAS) registrados para «Autodiagnóstico de Axia NOMs y de Axia REPSE» (diccionario v1.26, 11) ✔; correo a nombre de AEXIS (notificaciones 8.5, regla 7) ✔; fila de conservación «AEXIS: autodiagnósticos para prospectos» (bitácora y conservación v1.5, 4.3) ✔.

---

## I. Diagnóstico ejecutivo

1. **[H] La pregunta del autodiagnóstico es la del Protocolo:** «si mañana llega la STPS o el SAT revisa a su cliente, ¿qué no podría acreditar?». Lo que la STPS revisa a la prestadora está cerrado y documentado (hilo 1, VI.3; F6, VI.3) ✔, de modo que el banco no inventa requisitos: cada pregunta remite a una obligación O1 a O25 o a un indicador del tablero de F6.
2. **[H] El riesgo que más mueve a un prospecto no es la multa, es perder el registro o que su cliente pierda la deducción.** La cancelación procede por prestar actividades no registradas, por prestar servicios que forman parte del objeto o la actividad preponderante del Cliente, por créditos firmes o por no renovar (Décimo Quinto) ✔; y sin la documentación de cada pago, el Cliente no deduce ni acredita (LISR 27 fr. V; LIVA 5o. fr. II) ✔. El informe se ordena por esas consecuencias.
3. **[H] Hay tres públicos distintos que llegan al mismo enlace:** la prestadora con registro, la empresa que no sabe si necesita registro y la contratante. Los enlaces que ya existen en Axia NOMs (pregunta I-T-1 del autodiagnóstico de NOMs y NOM-017, contratistas de tipo «Servicios u obras especializadas») traen **contratantes**, no prestadoras. Un cuestionario solo para prestadoras los deja sin respuesta (decisión AD-1).
4. **[H] La subcontratación de personal está prohibida aunque exista registro** (LFT 12) ✔. El autodiagnóstico debe detectar las señales (instrucciones del Cliente al personal, tercero que ejecuta el mismo servicio, servicio dentro de la actividad del Cliente) y decirlo sin rodeos, sin sugerir cómo disimularlo.
5. **[H] Las entrevistas prueban los hechos, no los papeles** (anexo 5; F6, II.4) ✔. El autodiagnóstico pregunta a la Empresa por esos hechos (quién da las instrucciones, de quién es el equipo, dónde trabaja el personal) y nunca entrega respuestas «correctas» para el personal.
6. **[R] El producto reutiliza el motor, las pantallas, el informe y el aviso del autodiagnóstico de Axia NOMs.** Cambian el banco, las reglas del resultado y los textos. Así no se duplica la captura del prospecto, la conservación ni el envío, y el usuario ya aprobó ese esquema (AD-2).
7. **[E] Cuatro decisiones, aprobadas el 19/12/2026:** rutas del cuestionario (AD-1); mismo esquema de resultado, informe y aviso que Axia NOMs (AD-2); qué consecuencias y cifras muestra el informe (AD-3); qué pasa con las respuestas al contratar (AD-4).
8. **[H] Hecho nuevo para F1, fuera de este hilo:** según IDC (23/07/2026), el portal del REPSE valida la afiliación de la Empresa al Instituto FONACOT, permite la cancelación en línea con escrito libre, muestra el historial de trámites y ya no recibe la aclaración de no adeudos ante el IMSS y el INFONAVIT como adjunto, sino por correo. No está en el repositorio. **La validación del FONACOT la confirmó el usuario el 19/12/2026** por su práctica en el portal: entra al banco como pregunta A7. Los demás cambios siguen ◐. Se señala al Cerebro para F1 (V y VII.2).

---

## II. Análisis jurídico

### II.1 Fuentes revisadas en este hilo

| Fuente | Qué se usó | Estado |
|---|---|---|
| LFT, art. 1004-C (decreto DOF 23/04/2021, SIDOF docFuente 5616745) | Multa de 2,000 a 50,000 UMA a quien subcontrate personal (art. 12) o preste servicios sin registro, y a quien se beneficie de subcontratación contraria a los arts. 12 a 15; vista a otras autoridades | ✔ en contenido (cierra el ◐ de T1 en lo que hace al monto y a los sujetos); sin reforma posterior según el índice de la Cámara (hilo 1) |
| LFT, art. 15 (mismo decreto) | Resolución en 20 días; requerimiento y tres días; afirmativa ficta | ✔ (ya en F1) |
| Hilo 1, VI.1 a VI.6; cortes F1 a F6 | Matriz O1 a O25, entregas al Cliente, qué revisa cada acción, escenarios, tabla de consecuencias, indicadores y entrevistas | Según cada corte |
| Autodiagnóstico de Axia NOMs (`axia-noms/autodiagnostico/`; corte, actualización 3) | Esquema de opciones, resultado, informe, aviso del prospecto y conservación | Aprobado por el usuario (provisional) |
| IDC, «Actualización en portal REPSE» (23/07/2026) | Validación de afiliación al Instituto FONACOT y otros cambios del portal | Validación del FONACOT confirmada por el usuario (19/12/2026); lo demás ◐ (fuente secundaria; sin instrumento identificado) |
| LFT, art. 132, fr. XXVI | Obligación de afiliar el centro de trabajo al Instituto FONACOT | ◐ (fuentes secundarias; literal por cotejar, VII.2) |
| IDC, «Renovación REPSE se simplifica para empresas de hasta 10 trabajadores» (11/09/2026) | Coincide con el acuerdo de 09/06/2026 (un trámite, 5 días hábiles, datos de SAT, IMSS e INFONAVIT) | ◐; no aporta un instrumento nuevo |

### II.2 Qué puede afirmar un autodiagnóstico

- **[H]** El autodiagnóstico se basa en lo que declara el prospecto: no revisa documentos, no consulta el padrón y no ve las instalaciones. Por eso: (a) no puede concluir que algo «cumple», solo que el prospecto dice poder mostrarlo; (b) no puede calcular multas, porque la autoridad las individualiza (gravedad, capacidad económica, reincidencia); (c) no es un dictamen ni una opinión legal, y debe decirlo.
- **[H]** Lo que no se exhibe en la visita se asienta bajo protesta (anexos 1 y 2) ✔ y, en la práctica, «no cuenta» (F6, I.2). Una respuesta «Sí, pero no tengo el documento» a una pregunta que el inspector revisa primero se califica como si faltara.
- **[H]** Para la contratante, la obligación de verificar el registro y obtener la documentación de cada pago es requisito de la deducción y del acreditamiento (LISR 27 fr. V, tercer párrafo; LIVA 5o. fr. II, segundo párrafo) ✔; si no obtiene la documentación del IVA, presenta complementaria disminuyendo el acreditamiento ✔. La frecuencia de la verificación del registro durante el contrato no la fija la ley (◐): el banco la trata como buena práctica (peso 2), no como obligación.
- **[H]** Para la empresa sin registro, el autodiagnóstico solo puede orientar: si con personal propio presta servicios a otra empresa, que no forman parte del objeto ni de la actividad preponderante de esta y que tienen carácter especializado, necesita registro antes de prestarlos (LFT 13 y 15; disposiciones, Octavo y Décimo Tercero) ✔. Si el personal trabaja bajo las instrucciones del Cliente, la figura es subcontratación de personal, que el registro no corrige (LFT 12) ✔.

### II.3 Consecuencias que el informe puede mostrar

| Clave (REPSE_TABLA_CONSECUENCIAS) | Qué dice el informe | Cifra en el informe |
|---|---|---|
| T1 (LFT 1004-C) ✔ | Multa a quien subcontrata personal o presta sin registro, y al Cliente que se beneficia | Sí: rango en UMA y su equivalente en pesos al valor vigente, sin calcular nada |
| T6 (Décimo Cuarto y Décimo Quinto) ✔ | Negativa o cancelación del registro; con la cancelación, el servicio queda sin registro | Sin cifra |
| T8 (LISR 27 fr. V; LIVA 5o. fr. II) ✔ | El Cliente no deduce ni acredita sin la documentación | Sin cifra |
| T2 (LFT 1004-A) ✔ | Negarse a la inspección: multa y presunción de no tener la información | Sí, si la pregunta aplica (no aplica en el banco v0.1) |
| T5 (CFF 81 fr. XLV y 82 fr. XLI) | No entregar al Cliente la información de LISR y LIVA es infracción de la prestadora | **Sin cifra** mientras no se confirme el monto actualizado vigente (VII.3) |
| T3 (LSS 304-A fr. XXII y 304-B fr. V) ◐ · T4 (SISUB) ✘ | No presentar el ICSOE o el SISUB | Sin cifra (VII.4) |
| T9 (CFF 29-A fr. IX y 49 Bis) ✔ | CFDI que no ampara una operación real: suspensión de la emisión de CFDI | Sin cifra; solo en el hallazgo de evidencia del servicio |

**[R]** La advertencia de «una sanción por cada persona afectada» que aprobó Axia NOMs (LFT 992) **no se replica** para T1: su aplicación a la multa del 1004-C no está verificada (VII.5) y, con un rango de hasta 50,000 UMA, una advertencia sin fuente exagera el riesgo.

### II.4 Datos personales del prospecto

- **[H]** AEXIS es responsable: el prospecto no es cliente (precedente de Axia NOMs, aviso 3) ✔. Los datos de contacto son los mismos (nombre, empresa, correo, teléfono).
- **[H]** A diferencia del de Axia NOMs, este cuestionario pregunta por la situación fiscal y de seguridad social de la empresa (opiniones de cumplimiento, cuotas pagadas). En una persona moral no son datos personales. **En una persona física con actividad empresarial sí lo son, de carácter patrimonial.** La LFPDPPP anterior exigía consentimiento expreso para datos patrimoniales o financieros; si la ley de 2025 lo conserva no está verificado (VII.1).
- **[R]** Mientras se verifica: (a) ninguna pregunta pide montos, adeudos ni números de crédito, solo Sí, No o No sé; (b) si el prospecto es persona física, la pantalla de datos agrega una casilla de aceptación expresa (sin marcar y obligatoria para enviar el informe) del tratamiento de sus respuestas sobre su situación fiscal y de seguridad social. El resultado gratuito no la requiere, porque no se guarda con datos de identificación.
- **[H]** El cuestionario no pide datos de personas trabajadoras: ni nombres, ni NSS, ni salarios, ni personas por sexo.

---

## III. Depuración

Lo que el autodiagnóstico **no** pide, y por qué:

| No se pide | Razón |
|---|---|
| Folio REPSE, número de aviso, RFC, registro patronal | No cambian el resultado; el autodiagnóstico no consulta el padrón (D4). Al contratar, F1 los toma del aviso (F1-1) |
| Carga de documentos (aviso, contratos, acuses) | Revisarlos es el servicio, no el diagnóstico gratuito; además obligaría a tratar datos de terceros |
| Personas por sexo, nombres, NSS, salarios | El Protocolo los revisa, pero el diagnóstico solo necesita saber si existen; pedirlos violaría la minimización (II.4) |
| Montos de facturación, adeudos o créditos | Riesgo de datos patrimoniales (II.4) sin cambiar el resultado. El umbral de Reforzado (F5-2) se aproxima con una pregunta de concentración, no con cifras |
| PTU, accidentes de trabajo, seguridad e higiene | El inspector los pregunta en la entrevista (anexo 5, 17 y 18), pero son de Axia RH y de Axia NOMs; el informe remite al autodiagnóstico de NOMs en lugar de duplicarlo |
| Número exacto de contratos y de clientes | Basta un rango para la prioridad del informe |
| Preguntas a las personas trabajadoras | El autodiagnóstico pregunta a la Empresa por hechos; nunca produce un guion para el personal (F6, III) |
| Umbral de diez personas para requisitos del trámite | El criterio de conteo no está cerrado (hilo 1, VII.11); no se usa en ninguna regla |

---

## IV. Decisiones y recomendaciones

### IV.1 Decisiones del usuario (aprobadas el 19/12/2026, todas como se recomendaron)

| # | Problema | Opciones | Recomendación |
|---|---|---|---|
| **AD-1** ✔ aprobada | **Quién puede responder.** Llegan al mismo enlace prestadoras con registro, empresas que no saben si lo necesitan y contratantes (las que envían los enlaces de Axia NOMs) | (a) Solo prestadoras con registro; las demás ven un mensaje de salida. (b) **Tres rutas desde la primera pregunta:** prestadora (cuestionario completo, unas 30 preguntas), «no sé si necesito registro» (5 preguntas de orientación) y contratante (8 preguntas sobre sus proveedores); «ambas» responde la de prestadora y la de contratante. (c) Las tres rutas completas, con la de contratante del tamaño de la de prestadora | **(b).** Por qué: cubre a quien ya llega por Axia NOMs sin adelantar F3; la ruta de contratante solo pregunta obligaciones legales verificadas. Riesgo de (a): se pierde al prospecto que más busca este diagnóstico (el que quiere deducir). Riesgo de (c): diseñar ahora la verificación de proveedores sin que F3 esté decidida. Obligatorio: no; estratégico |
| **AD-2** ✔ aprobada | **Resultado, informe y aviso.** Axia NOMs ya tiene un esquema aprobado | (a) **El mismo esquema de Axia NOMs:** resultado gratuito con color general y conteo de áreas por color, sin datos; informe en PDF por correo con membrete de AEXIS, hallazgos y lo que pediría el inspector; AEXIS responsable del aviso; finalidad comercial que se puede rechazar; conservación de 12 meses. (b) Mostrar el informe completo en pantalla, sin pedir datos | **(a).** Un solo motor y una sola experiencia para los dos autodiagnósticos; el informe es el motivo para dejar datos. Diferencias propias: casilla de aceptación expresa para persona física (II.4) y la ventana de renovación en el informe. Recomendable |
| **AD-3** ✔ aprobada | **Qué consecuencias muestra el informe.** Las multas de subcontratación son altas, pero solo una está verificada con su monto | (a) **Solo cifras verificadas:** rango en UMA y en pesos del 1004-C (T1); cancelación del registro (T6) y pérdida de la deducción y el acreditamiento del Cliente (T8) sin cifra; T5, T3 y T4 sin cifra hasta verificarlas; sin advertencia de multa por persona. (b) Mostrar todas las cifras de la tabla semilla con la leyenda «por confirmar». (c) No mostrar cifras | **(a).** Regla de la línea: nada ◐ o ✘ pasa a un texto (convenciones). La pérdida de la deducción del Cliente pesa más en la decisión del prospecto que una multa que rara vez se impone en su máximo. Obligatorio, en lo que hace a no publicar cifras no verificadas |
| **AD-4** ✔ aprobada | **Qué pasa con las respuestas al contratar** (D6 decidió que pasan sin recaptura; falta decir cómo) | (a) **Plan de arranque:** cada respuesta distinta de «Sí, y lo puedo mostrar» se vuelve un pendiente inicial de la función que corresponda (F1, F2, F4, F5, F6), con estado «Declarado sin evidencia» o «Por revisar»; nada entra como «Cuenta» ni cambia un semáforo de la línea, que se calcula con los datos reales. El perfil (personas, lugar, clientes, mes de vencimiento) se muestra como dato sugerido en la captura inicial y se sustituye por el aviso, los contratos y el alta de Axia RH. (b) Solo se conserva el informe como antecedente, sin efectos en la línea | **(a).** Cumple D6 sin dar por acreditado lo que solo se declaró (mismo criterio que Axia NOMs, R13). Las respuestas de la ruta de contratante se guardan y pasan a F3 cuando exista. Si el prospecto contrata después de los 12 meses de conservación, sus respuestas ya se suprimieron y no pasa nada. Recomendable |

### IV.2 Recomendaciones que no requieren decisión

| # | Recomendación | Por qué |
|---|---|---|
| R1 | **Una razón social por cuestionario.** Si el prospecto tiene varias (grupo), responde por cada una | El registro, los contratos y los informes son por razón social |
| R2 | **Opciones de evidencia de Axia NOMs** en las preguntas de prueba; Sí / No / No sé en el perfil, la orientación y las señales | Coherencia entre productos; «No sé» nunca cuenta como cumplimiento |
| R3 | **Reglas del resultado propias** (VI.4): peso 3 = lo que el inspector revisa primero o causa de cancelación; cualquier respuesta distinta de «Sí, y lo puedo mostrar» en peso 3 es rojo | Lo que no se exhibe queda asentado (F6, I.2) |
| R4 | **Señales rojas que fijan el resultado general en rojo:** registro vencido o cancelado sin renovación en trámite; actividad prestada sin registrar; servicio dentro del objeto o la actividad del Cliente; instrucciones del Cliente al personal; tercero que ejecuta el mismo servicio | Son causas de cancelación o subcontratación de personal (LFT 12 y 13; Décimo Quinto) ✔. La de tercero es coherente con F2-4: en la plataforma es alerta; en el diagnóstico es un riesgo que se describe, sin replantear la decisión |
| R5 | **Ventana de renovación en el informe**, calculada con el mes de vencimiento declarado y REPSE_TABLA_PLAZOS, con el plazo interno de F1-3 (presentar en el primer mes) | Dato concreto y útil que el prospecto no suele tener claro |
| R6 | **Sección «Lo que se comprueba en las entrevistas»** en el informe, redactada como hechos que deben ser ciertos, con la advertencia expresa de no preparar respuestas para el personal | Anexo 5 ✔; F6, III |
| R7 | **Sin consejo para encubrir.** Si el resultado revela subcontratación de personal, el informe dice que la ley la prohíbe aunque haya registro y que la salida es reorganizar la relación (contratación directa por el Cliente o un servicio especializado real), nunca cambiar los papeles | Filosofía de la línea (sección 2): protección jurídicamente sostenible |
| R8 | **Enlaces de Axia NOMs con la ruta preseleccionada** (contratante) | Quien llega desde I-T-1 o desde la NOM-017 es contratante |
| R9 | **Respuesta guardada con la versión del banco** (REPSE_AUTODIAG_BANCO_VERSION) y el informe como PDF con huella, que no se regenera | Mismo criterio que Axia NOMs (R15) |
| R10 | **Remisión al autodiagnóstico de Axia NOMs** desde el informe cuando el personal trabaja en instalaciones del Cliente (seguridad en la instalación, NOM-017) | Evita duplicar preguntas de otra línea |

### IV.3 Escenarios

| # | Escenario | Qué hace el autodiagnóstico |
|---|---|---|
| EA1 | El prospecto responde «Sí, y lo puedo mostrar» a todo | Verde, con el texto fijo «lo que no se ve sin revisión»; al contratar, nada entra como «Cuenta» (AD-4) |
| EA2 | Registro vencido sin renovación presentada | Rojo general; primer hallazgo: «Hoy presta sin registro»; T1 y T8 en el informe |
| EA3 | Registro vencido con la renovación presentada en la ventana | No es rojo por eso: ámbar con la explicación de D8 (requerir la resolución al vencer su plazo) |
| EA4 | Prospecto que no sabe si necesita registro y ya presta el servicio | Ruta de orientación; si las respuestas apuntan a registro necesario, rojo: «Probablemente presta hoy un servicio que requiere registro» |
| EA5 | Prospecto cuyo personal recibe instrucciones del Cliente | Rojo; el informe explica la subcontratación de personal y la salida lícita (R7) |
| EA6 | Contratante que no obtiene la documentación de cada pago | Rojo en la ruta de contratante: pierde la deducción y el acreditamiento (T8) |
| EA7 | Persona física con actividad empresarial | Casilla de aceptación expresa antes de enviar el informe (II.4) |
| EA8 | Grupo con varias razones sociales | Un cuestionario por cada una (R1); el informe lo recuerda |
| EA9 | Cambia una tabla (plazos, UMA, consecuencias) o el banco | Los informes ya enviados no cambian (R9); los nuevos usan la versión vigente |
| EA10 | El prospecto contrata a los 14 meses | Sus datos ya se suprimieron (12 meses); la línea empieza sin plan de arranque |
| EA11 | El prospecto pide que no se le contacte después de recibir el informe | AUTODIAG_CONTACTO_COMERCIAL pasa a «No»; el informe y la conservación siguen |

---

## V. Integración con las líneas

| Línea | Qué toma o qué cambia | Acción |
|---|---|---|
| **Axia REPSE (esta línea)** | Banco basado en O1 a O25 y en el tablero de F6; ventana de F1 (REPSE_TABLA_PLAZOS); consecuencias de REPSE_TABLA_CONSECUENCIAS; al contratar, plan de arranque (AD-4) | Ningún cambio a otro corte. **Señalado al Cerebro:** hallazgo ◐ de la validación de afiliación al Instituto FONACOT y demás cambios del portal (I.8), que tocan F1 (requisitos y revisión mensual F1-4) |
| **Axia Plataforma** | Motor del autodiagnóstico de Axia NOMs (pantallas, captura del prospecto, envío del informe, aviso, conservación) | **Encargo propuesto:** (1) el registro del prospecto y de sus respuestas es común a los dos autodiagnósticos y lleva AUTODIAG_PRODUCTO (NOMs · REPSE); (2) agregar el informe del autodiagnóstico REPSE a la lista de documentos con membrete de AEXIS (reglas de pantallas y documentos, 1.x; C15); (3) registrar los nombres de VI.6. La fila de conservación y los datos de AEXIS ya cubren este producto ✔ |
| **Axia NOMs** | Pregunta I-T-1 y NOM-017 (contratistas de tipo «Servicios u obras especializadas») enlazan aquí | **Encargo propuesto:** que esos enlaces abran la ruta de contratante (R8). El informe REPSE remite al autodiagnóstico de NOMs cuando el personal trabaja en instalaciones del Cliente (R10) |
| **Axia RH** | Al contratar, el conteo de personas y el lugar de trabajo salen del alta y de REPSE_LUGAR_TIPO y sustituyen lo declarado | Ninguna |
| **Axia CYA** | La pregunta de capacitación acorde con la actividad remite a sus constancias | Ninguna |
| **Axia Compliance** | Sin relación directa | Ninguna |

Contradicciones con otras líneas: **ninguna.** La diferencia con Axia NOMs en la advertencia del art. 992 (II.3) no es contradicción: es otra conducta y otra base, y se explica en el informe de cada producto por separado.

---

## VI. Reglas decididas (base de la especificación)

### VI.1 Flujo y pantallas

Igual que el autodiagnóstico de Axia NOMs (pantallas 1.1 a 1.7), con estos cambios: *Nota de Cerebro (21/12/2026, C-8): esas pantallas son hoy las secciones 3.1 a 3.7 de la especificación del autodiagnóstico NOMs v1.0. Las respuestas no se guardan si no se pide el informe.*

**Inicio.**
- **Título:** Si mañana llegara la STPS a revisar su registro REPSE, o el SAT a revisar a su cliente, ¿qué no podría acreditar?
- **Texto:** Este autodiagnóstico revisa lo que la autoridad pide a una empresa que presta o contrata servicios u obras especializados y le pregunta, en cada punto, si tiene la evidencia. Le toma unos diez minutos. No necesita crear una cuenta. Al terminar verá, sin dar ningún dato, su resultado general. Si quiere el informe con los hallazgos y lo que pediría la autoridad, se lo enviamos por correo.
- Responda por **una sola razón social**. Si su grupo tiene varias, evalúe cada una por separado.
- «No sé» es una respuesta válida. Cuenta como algo que hay que revisar, nunca como cumplimiento.

**Bloques por ruta** (AD-1, opción b):

| Ruta (RP01) | Bloques |
|---|---|
| Prestadora | 1 Perfil → 2 Prueba de la autoridad (áreas A a F) → 3 Señales |
| No sé si necesito registro | 1 Perfil (RP01 a RP05) → Orientación (OR1 a OR5) → si el resultado es «necesita registro» y ya presta el servicio, se ofrece continuar con la ruta de prestadora |
| Contratante | RP01, RP02 → Proveedores (K1 a K8) |
| Ambas | Ruta de prestadora y, al final, K1 a K8; un solo informe con dos partes |

**Resultado gratuito.** Títulos según REPSE_AUTODIAG_SEMAFORO general:
- Rojo: **Hay puntos que hoy no podría acreditar ante la autoridad.**
- Ámbar: **Cumple en parte, pero le falta evidencia.**
- Verde: **Podría acreditar lo que revisamos.**

Debajo: Revisamos {{REPSE_AUTODIAG_AREAS}} áreas: {{REPSE_AUTODIAG_AREAS_ROJO}} en rojo, {{REPSE_AUTODIAG_AREAS_AMBAR}} en ámbar y {{REPSE_AUTODIAG_AREAS_VERDE}} en verde. [SI hay señal roja] Nos dijo algo que, por sí solo, pone en riesgo su registro o la deducción de su cliente; por eso el resultado general es rojo. [FIN SI] [SI ruta Orientación] Mismo esquema con el resultado de la orientación (VI.4, regla RR8). [FIN SI]

**Datos para el informe.** Los de Axia NOMs (nombre, empresa, correo, teléfono; casilla sin marcar «No deseo que AEXIS me contacte para ofrecerme sus servicios»), y [SI RP02 = Persona física] casilla obligatoria, sin marcar: «☐ Acepto que AEXIS trate mis respuestas sobre mi situación fiscal y de seguridad social para preparar mi informe, conforme al aviso de privacidad.» [FIN SI]

### VI.2 Banco de preguntas v0.1 (REPSE_AUTODIAG_BANCO)

Columnas: clave · texto para el prospecto · opciones · se muestra si · peso (3 = lo que la autoridad revisa primero o causa de cancelación; 2 = revisado en la inspección o requisito fiscal; 1 = refuerza la prueba) · fundamento y estado · evidencia que pediría la autoridad · hallazgo en el informe si falta · pasa a (AD-4). Opciones de evidencia (OE): «Sí, y lo puedo mostrar · Sí, pero no tengo el documento · No · No sé».

**Bloque 1 — Perfil**

| Clave | Pregunta | Opciones | Se muestra si | Uso |
|---|---|---|---|---|
| RP01 | ¿Qué describe mejor a su empresa? | Presta servicios u obras especializados a otras empresas con su propio personal · Contrata servicios u obras especializados de otras empresas · Las dos cosas · No sé si lo que hago requiere registro | Siempre | Ruta (AD-1) |
| RP02 | ¿Su empresa es persona moral o persona física? | Persona moral · Persona física con actividad empresarial | Siempre | Casilla de aceptación expresa (II.4) |
| RP03 | ¿Cuántas personas trabajadoras tiene en total? | Número entero mayor que cero | Prestadora, Ambas, Orientación | Informe (muestra de entrevistas); al contratar, lo sustituye el alta de Axia RH |
| RP04 | ¿Cuántas de ellas prestan servicios a sus clientes? | Número entero, no mayor que RP03 | Ídem | Muestra de entrevistas del Protocolo (1 a 50: todas; 51 a 100: la mitad; más de 100: 40 %), desde REPSE_TABLA_PLAZOS |
| RP05 | ¿Dónde trabaja ese personal? | En instalaciones de los clientes · En instalaciones de su empresa · En ambas | Ídem | Activa E4 y F3; remisión a Axia NOMs (R10) |
| RP06 | ¿Con cuántos clientes tiene hoy contratos de servicios? | 1 · 2 a 5 · 6 a 20 · Más de 20 | Prestadora, Ambas | Prioridad del informe |
| RP07 | ¿Algún cliente representa más de la mitad de lo que factura? | Sí · No · No sé | Prestadora, Ambas | Materialidad reforzada (F5-2, por concentración) |
| RP08 | ¿Su empresa tiene registro REPSE? | Sí, vigente · Venció, pero presenté la renovación a tiempo · Venció o lo cancelaron · Lo solicité por primera vez y está en trámite · No · No sé | Prestadora, Ambas | «No» y «No sé» llevan a la Orientación; «Venció o lo cancelaron» es señal roja (RR5) |
| RP09 | ¿En qué mes y año vence su registro? | Mes y año; «No sé» | RP08 = Sí, vigente | Ventana de renovación (R5); si la ventana está abierta, activa A5 |

**Orientación — ¿necesita registro?** (Sí / No / No sé)

| Clave | Pregunta | Fundamento | Uso |
|---|---|---|---|
| OR1 | ¿Su personal trabaja para otra empresa, en sus instalaciones o a distancia, prestándole un servicio o haciéndole una obra? | LFT 13 ✔ | Sin «Sí», no hay servicio a terceros |
| OR2 | Mientras trabaja para esa empresa, ¿su personal recibe las instrucciones del día a día de personas de esa empresa? | LFT 12 ✔ | «Sí» o «No sé»: resultado de subcontratación de personal (RR8) |
| OR3 | ¿Ese servicio forma parte de lo que hace la otra empresa como actividad principal, o de su objeto social? | LFT 13 ✔; Décimo Quinto ✔ | «Sí»: no puede prestarse como servicio especializado |
| OR4 | ¿El servicio requiere capacitación, equipo, certificaciones o experiencia propios de su empresa? | Disposiciones, Octavo (carácter especializado) ✔ | Orienta si es especializado |
| OR5 | ¿Ya presta hoy ese servicio a alguna empresa? | LFT 15 y 1004-C ✔ | Con registro necesario: rojo si ya presta |

**Bloque 2 — La prueba de la autoridad (prestadora)**

*Área A · Registro (F1)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| A1 | ¿Tiene a la mano su aviso de registro vigente, con su código QR, y la lista de actividades registradas? | OE | RP08 = Sí, vigente | 3 | LFT 13 y 15; Décimo Segundo y Décimo Tercero ✔; Protocolo, anexos 1 y 2 ✔ | Aviso con QR; consulta del padrón | No tiene a la mano el aviso de registro: es lo primero que se revisa en cualquier visita | F1 |
| A2 | ¿Cada servicio que presta hoy corresponde a una actividad registrada en su aviso? | Sí, todos · Algunos no · No sé | RP08 = Sí, vigente | 3 | Octavo y Décimo Quinto ✔ | Aviso y contratos con el folio de la actividad | Presta servicios que no están registrados: es causa de cancelación (señal roja RR5) | F1, F2 |
| A3 | ¿Las actividades registradas están en su objeto social vigente (o en su constancia de situación fiscal, si es persona física)? | OE | RP08 = Sí, vigente | 2 | Octavo, numeral 3 (mod. 2024) ✔ | Acta y reformas; constancia | Sus actividades registradas no constan en su objeto social | F1 |
| A4 | ¿Hoy sus opiniones de cumplimiento ante el SAT, el IMSS y el INFONAVIT son positivas? | Sí, las tres, y las puedo mostrar · Alguna no es positiva · No las he revisado este mes · No sé | RP08 ≠ No | 3 | LFT 15; Octavo 2 y Décimo Quinto ✔ | Opiniones con fecha | Una opinión negativa impide renovar y, con créditos firmes, es causa de cancelación | F1 (F1-4) |
| A5 | ¿Ya presentó la renovación y tiene su folio de ingreso? | OE | La ventana calculada con RP09 está abierta o RP08 = Venció, pero presenté… | 3 | Décimo Sexto (mod. 2024) ✔; D8 | Folio de ingreso | Su ventana de renovación está abierta y no ha presentado: si vence sin presentar, el registro se cancela | F1 |
| A7 | ¿Su empresa está afiliada al Instituto FONACOT y puede mostrar la constancia? | OE | RP08 ≠ No | 3 | Validación del portal del REPSE, confirmada por el usuario (19/12/2026); LFT 132 fr. XXVI ◐ | Constancia de afiliación | Sin afiliación al Instituto FONACOT, el portal del REPSE no deja avanzar el trámite | F1 |
| A6 | Cuando renovó su registro, ¿avisó a sus clientes y puede probarlo? | OE; «Todavía no he renovado» | RP08 = Sí, vigente | 1 | Décimo Octavo, segundo párrafo (mod. 2024) ✔ | Correo o constancia de entrega | No puede probar que avisó a sus clientes la renovación | F1 (F1-5) |

*Área B · Contratos (F2)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| B1 | ¿Tiene contrato de servicios por escrito, firmado por las dos partes, con cada cliente al que presta servicios hoy? | OE | Prestadora, Ambas | 3 | LFT 14 ✔; Protocolo ✔ | Contratos firmados | Presta servicios sin contrato firmado con algún cliente | F2 |
| B2 | ¿Sus contratos dicen el objeto, el número aproximado de personas, los domicilios donde se presta el servicio, el inicio y el término, y su registro con el folio de cada actividad? | OE | B1 ≠ No | 3 | LFT 14; Décimo Octavo ✔; Protocolo, anexos 1, 2 y 4 ✔ | Contrato con esos datos | A sus contratos les falta contenido que revisa la inspección | F2 (vía b, Anexo REPSE) |
| B3 | Al firmar cada contrato, ¿dejó constancia de que revisó que el servicio no forma parte del objeto social ni de la actividad principal del cliente? | OE | B1 ≠ No | 2 | LFT 13 ✔; Décimo Quinto ✔ | Constancia de situación fiscal u objeto social del cliente, con fecha | No puede probar que revisó la actividad de su cliente | F2 (F2-3) |
| B4 | ¿El número de personas que hoy atiende a cada cliente se parece al que dice su contrato? | Sí · En algún contrato no · No sé | B1 ≠ No | 2 | LFT 14 ✔; Protocolo (número aproximado) ✔ | Asignación frente al contrato | El personal asignado no coincide con el contrato | F2 (F2-7) |
| B5 | ¿Todos los contratos en los que sigue prestando el servicio están vigentes o prorrogados por escrito? | Sí · Alguno venció · No sé | B1 ≠ No | 2 | LFT 14 ✔ (contrato por escrito) | Contrato o convenio de prórroga | Presta servicios con contratos vencidos | F2 (F2-6) |

*Área C · Informes al IMSS y al INFONAVIT (F4)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| C1 | ¿Tiene los acuses del ICSOE (IMSS) de los últimos tres cuatrimestres? | OE | RP08 ≠ No | 3 | LSS 15-A ✔; Protocolo (últimos tres acuses) ✔ | Acuses | Le faltan acuses del ICSOE; la constatación pide los tres últimos | F4 |
| C2 | ¿Tiene los acuses del SISUB (INFONAVIT) de los últimos tres cuatrimestres? | OE | RP08 ≠ No | 3 | Ley del INFONAVIT 29 Bis ✔; Protocolo ✔ | Acuses | Le faltan acuses del SISUB | F4 |
| C3 | ¿Los contratos y personas que informa en el ICSOE y el SISUB coinciden con su SUA y su nómina? | Sí · No · No lo he comparado | C1 o C2 ≠ No | 2 | Quinto de las disposiciones (intercambio con IMSS, SAT e INFONAVIT) ✔ | Acuses, cédula del SUA, CFDI de nómina | Lo que informa no coincide con su SUA o su nómina: la STPS cruza esa información | F4 |

*Área D · Lo que su cliente necesita para deducir (F4)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| D1 | Por cada pago de su cliente, ¿le entrega los CFDI de nómina del personal que le prestó el servicio, el entero de retenciones y los pagos de cuotas al IMSS y de aportaciones al INFONAVIT? | OE | Prestadora, Ambas | 3 | LISR 27 fr. V ✔; CFF 81 fr. XLV ✔ | Paquete por pago con acuse | Sin esta documentación, su cliente no puede deducir el pago | F4 (F4-2) |
| D2 | ¿Le entrega la declaración y el pago del IVA a más tardar el último día del mes siguiente a aquel en que le pagó? | OE | Ídem | 3 | LIVA 5o. fr. II ✔ | Declaración y acuse de pago, con fecha de entrega | Sin esta documentación a tiempo, su cliente pierde el acreditamiento del IVA | F4 (F4-2, F4-3) |
| D3 | ¿Puede probar qué entregó y cuándo (correo con acuse o constancia firmada)? | Sí · No · No sé | D1 o D2 ≠ No | 2 | CFF 81 fr. XLV ✔ (la infracción es no entregar) | Bitácora o acuses de envío | No puede probar las entregas a su cliente | F4 |
| D4 | Al entregar la nómina, ¿incluye solo a las personas que atendieron a ese cliente en ese periodo? | Sí · No, envío toda la nómina · No sé | D1 ≠ No | 1 | LISR 27 fr. V ✔ («personal que le proporcionó el servicio»); LFPDPPP 2025 (minimización) ◐ | Paquete filtrado | Entrega datos personales de más | F4 |

*Área E · Personal y evidencia del servicio (F5 y Axia RH)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| E1 | ¿Sabe, mes por mes, qué personas atendieron cada contrato y en qué actividad registrada? | OE | Prestadora, Ambas | 3 | LFT 13 y 14 ✔; Protocolo (personal que realiza el objeto) ✔ | Asignación por contrato y periodo | No puede probar quién prestó cada servicio | F5 (asignación, P2) |
| E2 | ¿Tiene, cada mes y por contrato, evidencia de que el servicio se prestó (órdenes de servicio, reportes, entregables, actas), fechada cuando ocurrió? | OE | Ídem | 2 (3 si RP07 = Sí) | Materialidad (c); CFF 29-A fr. IX y 49 Bis ✔ | Expediente por contrato y mes | No tiene evidencia de que el servicio existió; el SAT puede desconocer el CFDI | F5 |
| E3 | ¿Todo su personal tiene contrato individual firmado, está dado de alta en el IMSS y recibe su CFDI de nómina en cada periodo de pago? | OE | Ídem | 3 | LFT 24 y 25 ✔; LSS ✔; Protocolo (indicadores 9, 12 y 13 de F6) ✔ | Contratos, altas, CFDI | Hay personal sin contrato, sin alta o sin recibo | Axia RH; F6 |
| E4 | En las instalaciones de sus clientes, ¿su personal lleva una identificación de su empresa (credencial o gafete)? | OE | RP05 incluye clientes | 1 | Décimo Séptimo ✔ | Registro de credenciales | Su personal no está identificado en las instalaciones del cliente | F5; Axia RH (P11) |
| E5 | ¿Tiene constancias de capacitación de su personal, de los últimos doce meses, relacionadas con la actividad que presta? | OE | Prestadora, Ambas | 2 | LFT 153-A ✔; Protocolo ✔ | Constancias | Falta capacitación acorde con la actividad | Axia CYA |
| E6 | ¿Las instrucciones del día a día las da una persona de su empresa (coordinador o supervisor), y no personal del cliente? | Sí, siempre · A veces el cliente · No, las da el cliente · No sé | Ídem | 3 | LFT 12 ✔; anexo 5, pregunta 15 ✔ | Coordinador designado; órdenes dirigidas a él | El cliente dirige a su personal: es la señal principal de subcontratación de personal (señal roja si no es «Sí, siempre») | F2 (coordinador), F5 |
| E7 | ¿El equipo y las herramientas que usa su personal son de su empresa? | Sí · Parte es del cliente · No · No sé | Ídem | 1 | Anexo 5, pregunta 19 ✔; Octavo (equipamiento propio) ✔ | Inventario y resguardos | Su personal trabaja con equipo del cliente | F5 |

*Área F · Preparación para una visita (F6)*

| Clave | Pregunta | Opciones | Se muestra si | Peso | Fundamento | Evidencia que pediría | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|---|---|---|
| F1 | Si hoy llegara una visita, ¿podría reunir en una hora el aviso, los contratos vigentes, los últimos tres acuses del ICSOE y del SISUB, la última cédula del SUA y los recibos de nómina del último mes? | Sí · Parte · No · No sé | Prestadora, Ambas | 2 | Protocolo, anexos 1 y 2 ✔; RGITAS 29 (extraordinaria sin aviso) ✔ | Expediente de constatación | No podría exhibir a tiempo lo que pide una visita; lo que no se exhibe queda asentado | F6 |
| F2 | ¿Tiene una persona, y un suplente, designados para atender una visita de la STPS en cada domicilio? | Sí · No · No sé | Ídem | 1 | Protocolo ✔; F6, R3 | Designación con facultades | Nadie está designado para atender una visita | F6 |
| F3 | Si inspeccionan a su cliente, ¿podría enviarle el mismo día la lista del personal asignado a esa instalación con sus constancias de alta en el IMSS? | Sí · No · No sé | RP05 incluye clientes | 1 | Protocolo, anexo 3 ✔ | Carpeta del Cliente (F6-4) | Su cliente no podría acreditar en su inspección al personal que usted le asigna | F6 |

**Bloque 3 — Señales** (Sí / No / No sé; prestadora y ambas)

| Clave | Pregunta | Efecto | Fundamento |
|---|---|---|---|
| S1 | ¿Personas que no son trabajadoras de su empresa ejecutan, junto con su personal, el mismo servicio que usted presta a algún cliente? | «Sí» o «No sé»: señal roja (RR5) | LFT 12 ✔; F2-4 (en la plataforma, alerta) |
| S2 | ¿Alguno de los servicios que presta forma parte de la actividad principal de su cliente o de su objeto social? | «Sí» o «No sé»: señal roja | LFT 13 ✔; Décimo Quinto ✔ |
| S3 | ¿Alguno de sus clientes es de su mismo grupo (mismos socios o administración)? | Prioridad de E2; nota de materialidad reforzada | LFT 13, segundo párrafo ✔; F5-2 |
| S4 | ¿Factura servicios antes de prestarlos, o servicios cuyo resultado no queda en manos del cliente? | Prioridad de E2 | F5-2 (factores); CFF 29-A fr. IX ✔ |
| S5 | En los últimos doce meses, ¿recibió una visita, notificación o requerimiento de la STPS, el IMSS, el INFONAVIT o el SAT sobre subcontratación? | Primer hallazgo del informe: revisar si hay plazos abiertos | Décimo Quinto ✔; RGITAS 36 ✔ |

**Ruta de contratante — Sus proveedores** (OE salvo que se indique)

| Clave | Pregunta | Peso | Fundamento | Hallazgo si falta | Pasa a |
|---|---|---|---|---|---|
| K1 | Antes de contratar, ¿verifica en el padrón público que el proveedor tenga registro vigente con la actividad que le va a prestar? | 3 | LISR 27 fr. V; LIVA 5o. fr. II ✔ | Sin esa verificación, el pago no es deducible ni el IVA acreditable | F3 |
| K2 | ¿Vuelve a verificar el registro mientras dura el contrato (por ejemplo, antes de cada pago)? | 2 | Buena práctica ◐ (la ley no fija frecuencia) | Un registro cancelado a media relación no se detectaría | F3 |
| K3 | ¿El servicio que contrata queda fuera de su objeto social y de su actividad principal? (Sí / No / No sé) | 3; «No» o «No sé» es señal roja | LFT 13 ✔; CFF 15-D ✔ | El servicio puede ser subcontratación prohibida: sin efectos fiscales y con multa al beneficiario (T1) | F3 |
| K4 | Por cada pago, ¿obtiene del proveedor los CFDI de nómina del personal que le prestó el servicio, el entero de retenciones y los pagos al IMSS y al INFONAVIT? | 3 | LISR 27 fr. V ✔ | Ese pago no es deducible | F3 |
| K5 | ¿Obtiene la declaración y el pago del IVA del proveedor a más tardar el último día del mes siguiente a su pago? | 3 | LIVA 5o. fr. II ✔ | Debe presentar complementaria y disminuir el acreditamiento | F3 |
| K6 | ¿Tiene contrato por escrito con cada proveedor, con objeto, número aproximado de personas y registro y folio de la actividad? | 2 | LFT 14 ✔; Décimo Octavo ✔ | Contrato sin el contenido legal | F3 |
| K7 | ¿Puede probar que recibió el servicio (entregables, órdenes, actas)? | 2 | Materialidad (c) | La deducción no se sostiene sin prueba del servicio | F3 |
| K8 | ¿El personal del proveedor recibe instrucciones solo de su propio coordinador? (Sí / A veces de nosotros / No / No sé) | 3 | LFT 12 y 14 ✔ (responsabilidad solidaria) | Si lo dirige usted, el personal puede considerarse suyo | F3 |

### VI.3 Informe (estructura)

PDF con membrete de AEXIS, generado con las respuestas guardadas y la versión del banco (R9). Correo con asunto «Su autodiagnóstico de servicios especializados (REPSE)», a nombre de AEXIS (notificaciones 8.5, regla 7).

1. **Cómo leer este informe** (texto fijo, el de Axia NOMs adaptado: se basa en sus respuestas, no revisa documentos ni consulta el padrón, no es un dictamen ni una opinión legal; significado de los colores). [SI RP01 = Las dos cosas] El informe tiene dos partes: como prestadora y como contratante. [FIN SI] Recordatorio de R1 (una razón social).
2. **Resultado general** (mismo texto de la pantalla).
3. **Resultado por área**: Registro · Contratos · Informes al IMSS y al INFONAVIT · Lo que su cliente necesita para deducir · Personal y evidencia del servicio · Preparación para una visita [· Sus proveedores]. Orden: rojo, ámbar, verde.
4. **Sus principales hallazgos** (3 a 5, regla RR6): título (lo que falta), por qué importa, lo que pediría la autoridad, fundamento; con las notas de Axia NOMs para «Sí, pero no tengo el documento» y «No sé».
5. [SI RP09 con mes] **Su renovación:** Su registro vence en {{REPSE_AUTODIAG_VENCIMIENTO}}. Puede presentar la renovación de {{REPSE_AUTODIAG_VENTANA_INICIO}} a {{REPSE_AUTODIAG_VENTANA_FIN}}; le recomendamos hacerlo en el primer mes, para que la resolución llegue antes del vencimiento. Si no la presenta en ese plazo, el registro se cancela y tendría que inscribirse de nuevo. [FIN SI]
6. **Lo que se comprueba en las entrevistas** (texto fijo, R6): En una inspección, la autoridad entrevista por separado a una parte de su personal; con {{RP04}} personas, la muestra puede ser de {{REPSE_AUTODIAG_MUESTRA}}. Pregunta quién le paga y cuántos recibos recibe, quién le da instrucciones, de quién es el equipo que usa, dónde trabaja y si ha firmado con otras empresas. Las respuestas deben coincidir con sus contratos, su nómina y la asignación de cada persona. **No prepare respuestas para su personal:** la autoridad lo lee como influencia en la diligencia y, si lo dicho no coincide con los hechos, como indicio de simulación. Lo que hay que corregir son los hechos.
7. [SI señal de subcontratación de personal: E6, OR2, S1 o K8] **Subcontratación de personal** (texto fijo, R7): la ley prohíbe poner personal a disposición de otra empresa para que trabaje bajo su dirección, aunque se tenga registro. No se corrige cambiando los contratos: la salida es que el cliente contrate directamente a ese personal, o que su empresa preste un servicio especializado real, con su propia dirección, su equipo y su responsabilidad sobre el resultado. [FIN SI]
8. **Lo que puede costar** (AD-3): «Prestar servicios sin registro, o poner personal a disposición de otra empresa, se sanciona con una multa de {{T1_MIN_UMA}} a {{T1_MAX_UMA}} veces la UMA; con el valor vigente al {{UMA_FECHA}}, de {{T1_MIN_PESOS}} a {{T1_MAX_PESOS}}, que también puede imponerse a la empresa que se beneficia. La autoridad fija el monto según la gravedad y las circunstancias; este informe no calcula una multa.» Más, sin cifras: cancelación del registro; pérdida de la deducción y del acreditamiento del cliente; infracción por no entregar la documentación al cliente.
9. **Lo que no se ve sin revisión** (texto fijo): no revisamos el contenido de sus contratos, acuses ni recibos; un documento incompleto o con datos que no coinciden no acredita el cumplimiento. [SI RP05 incluye clientes] Las obligaciones de seguridad de su personal en instalaciones de sus clientes se revisan en el autodiagnóstico de seguridad y salud en el trabajo de AEXIS. [FIN SI]
10. **Siguiente paso** (texto comercial de AEXIS, fijo).

**Pie:** el de Axia NOMs, con REPSE_AUTODIAG_BANCO_VERSION y el enlace al aviso.

### VI.4 Reglas del resultado (RR)

- **RR1. Valor de cada respuesta de evidencia:** «Sí, y lo puedo mostrar» = Acreditable; «Sí, pero no tengo el documento» = Declarado sin evidencia; «No» = Falta; «No sé» = No sabe (se califica como Falta; el texto del informe distingue). En preguntas de opción propia, la primera opción es Acreditable y las demás, Falta.
- **RR2. Peso 3:** cualquier valor distinto de Acreditable pone el área en **rojo**.
- **RR3. Peso 2:** Falta o No sabe ponen el área en **ámbar**; Declarado sin evidencia, también ámbar. **Peso 1:** dos o más respuestas no acreditables de peso 1 en un área la ponen en ámbar.
- **RR4. Área verde** si no cae en RR2 ni RR3.
- **RR5. Señales rojas (resultado general en rojo, aunque todas las áreas estén en verde):** RP08 = Venció o lo cancelaron; A2 = Algunos no o No sé; E6 distinto de «Sí, siempre»; S1 o S2 en Sí o No sé; K3 en No o No sé. RP08 = «Venció, pero presenté la renovación a tiempo» no es señal roja (D8): pone el área A en ámbar.
- **RR6. Hallazgos principales (3 a 5):** primero las señales rojas; luego las preguntas de peso 3 en Falta o No sabe en este orden de áreas: Registro, Personal y evidencia del servicio, Lo que su cliente necesita, Contratos, Informes, Preparación; luego las de peso 3 Declarado sin evidencia; si no se juntan tres, se completan con peso 2; si no hay ninguno, el informe dice que no se encontraron hallazgos graves. Con S5 = Sí, el primer hallazgo es revisar los plazos abiertos de esa actuación. *Nota de Cerebro (21/12/2026, C-8): si aún faltan para llegar a tres, se completan con peso 1; la renovación en trámite también es hallazgo (especificación de F7, RR6).*
- **RR7. Resultado general:** rojo si hay un área roja o una señal roja; ámbar si hay un área ámbar; verde en otro caso.
- **RR8. Orientación:** OR2 en Sí o No sé → «Lo que describe parece subcontratación de personal, que la ley prohíbe aunque haya registro» (rojo, con el texto de R7). Si no, OR1 = Sí, OR3 = No y OR4 = Sí → «Probablemente necesita registro»: rojo si OR5 = Sí, ámbar si OR5 = No. OR3 en Sí → «Ese servicio no puede prestarse como servicio especializado a esa empresa» (rojo si OR5 = Sí). En otro caso → «Con sus respuestas no identificamos que necesite registro; si presta servicios a otras empresas, revíselo con un especialista» (sin color verde: gris).
- **RR9. Ruta Ambas:** dos resultados generales (prestadora y contratante) y uno combinado con RR7.
- **RR10.** Cada respuesta se guarda con REPSE_AUTODIAG_BANCO_VERSION; el informe no se regenera con otra versión.

### VI.5 Aviso de privacidad del prospecto

El de Axia NOMs (`axia-noms/autodiagnostico/`, 3.1 y 3.2) con estos cambios, sin modificar aquel documento: *Nota de Cerebro (21/12/2026, C-8): el simplificado es hoy la sección 3.6 de la especificación del autodiagnóstico NOMs v1.0; el integral sigue en 3.2.*
- Nombre: «aviso de privacidad integral del autodiagnóstico de servicios u obras especializados».
- Apartado 2, b): «Respuestas del autodiagnóstico sobre su empresa, con la fecha y la hora en que se dieron. Si usted es persona física con actividad empresarial, algunas respuestas se refieren a su situación fiscal y de seguridad social; para tratarlas le pedimos su aceptación expresa en el formulario.» Se suprime la frase «se refieren al centro de trabajo y no a personas».
- Apartado 7: «Si su empresa contrata a AEXIS, las respuestas pasan a formar parte del servicio contratado…» (igual).
- Aviso simplificado: «…Sus respuestas sobre su empresa sirven para preparar el informe. No le pedimos datos sensibles ni datos de sus trabajadores…» *Nota de Cerebro (21/12/2026, C-8), por encargo de Axia NOMs: empieza «{{AEXIS_RAZON_SOCIAL}}, con domicilio en {{AEXIS_DOMICILIO}}, usará su nombre, empresa, correo y teléfono para…» (LFPDPPP, arts. 15, fr. I, y 16, fr. II).*
- Fundamento de la casilla expresa: pendiente VII.1; si se confirma que no es necesaria, se retira sin otro cambio.

### VI.6 Impacto en el sistema (nombres propuestos al Cerebro; verificados contra el diccionario v1.27 y los cortes F1 a F6: ninguno existe)

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| REPSE_AUTODIAG_BANCO | Configuración propia de Axia REPSE (administrada por AEXIS) | Tabla de VI.2 con versión y vigencia por fila; columnas: clave, ruta, bloque, área, texto, opciones, se muestra si, peso, fundamento, estado de verificación (solo ✔ o ◐ marcado como buena práctica), evidencia, hallazgo, pasa a | Cuestionario e informe |
| REPSE_AUTODIAG_BANCO_VERSION | Configuración propia | Texto (v0.1 en diseño) | Se guarda con cada respuesta (RR10) |
| AUTODIAG_PRODUCTO | Evento del prospecto (común a los autodiagnósticos; **encargo a Axia Plataforma**) | NOMs · REPSE | Separa conservación, informes y reportes comerciales de cada producto |
| AUTODIAG_PROSPECTO, AUTODIAG_RESPUESTAS, AUTODIAG_CONTACTO_COMERCIAL, AUTODIAG_FECHA, AUTODIAG_NOMBRE, AUTODIAG_EMPRESA, AUTODIAG_CORREO, AUTODIAG_AVISO_VERSION, AUTODIAG_AVISO_URL | Los de Axia NOMs, comunes (encargo: que valgan para los dos productos) | Sin cambio, salvo AUTODIAG_PROSPECTO, que suma la aceptación expresa (Sí / No aplica) con fecha y hora cuando RP02 = Persona física | Envío del informe; prueba del consentimiento |
| REPSE_AUTODIAG_RUTA | Evento del prospecto | Prestadora · Contratante · Ambas · Orientación (de RP01 y RP08) | Bloques que se muestran |
| REPSE_AUTODIAG_SEMAFORO | Sistema | Por área y general; Rojo · Ámbar · Verde · Gris (solo Orientación) | Pantalla de resultado e informe |
| REPSE_AUTODIAG_AREAS, _AREAS_ROJO, _AREAS_AMBAR, _AREAS_VERDE | Sistema | Enteros | Pantalla de resultado e informe |
| REPSE_AUTODIAG_SENALES | Sistema | Lista de señales rojas activas (RR5) | Resultado general; hallazgos |
| REPSE_AUTODIAG_HALLAZGOS | Sistema | Lista ordenada de 0 a 5 claves (RR6) | Informe, 4 |
| REPSE_AUTODIAG_VENCIMIENTO, REPSE_AUTODIAG_VENTANA_INICIO, REPSE_AUTODIAG_VENTANA_FIN | Derivadas de RP09 y REPSE_TABLA_PLAZOS | Mes y año | Informe, 5; activa A5 |
| REPSE_AUTODIAG_MUESTRA | Derivada de RP04 y REPSE_TABLA_PLAZOS (renglón de muestra de entrevistas de F6, VI.4) | Número de personas | Informe, 6 |
| REPSE_AUTODIAG_ORIENTACION | Sistema | Resultado de RR8 | Pantalla e informe de la Orientación |
| T1_MIN_UMA, T1_MAX_UMA y sus pesos | Lectura de REPSE_TABLA_CONSECUENCIAS (renglón T1) y de la tabla de UMA de la base común | Números con vigencia | Informe, 8 |
| CONSERVACION_AUTODIAG_PROSPECTO | Ya existe (bitácora y conservación v1.5, 4.3) | 12 meses desde el envío del informe | Supresión; no alcanza lo que pasó a la línea por AD-4 |

No se crean variables de empresa, organigrama ni alta: RP03 a RP05 son datos del prospecto y, al contratar, los sustituyen el alta de Axia RH y REPSE_LUGAR_TIPO.

**Reglas de plataforma:** el botón «Enviar informe» exige los cuatro datos de contacto, que se haya mostrado el aviso simplificado y, con persona física, la casilla de aceptación expresa. La estimación de REPSE_AUTODIAG_MUESTRA usa el renglón vigente de la tabla; si la tabla cambia, los informes enviados no cambian.

---

## VII. Pendientes de validación

1. **LFPDPPP 2025:** si los datos patrimoniales o financieros de una persona física requieren consentimiento expreso (la ley anterior lo exigía). Mientras tanto rige la casilla de VI.1 (II.4).
2. **Portal del REPSE (IDC, 23/07/2026):** la validación de afiliación al Instituto FONACOT la confirmó el usuario (19/12/2026) y ya está en el banco (A7); falta cotejar el literal de la LFT 132 fr. XXVI. Cancelación en línea, historial de trámites y aclaración de no adeudos por correo siguen ◐. Es hecho nuevo para F1 (requisitos y revisión mensual F1-4): lo decide el Cerebro. *Nota de Cerebro (20/12/2026): decidido en C-2 (registro, sección 3). F1 suma la afiliación a los requisitos del trámite, la verifica con FONACOT_AFILIACION_ESTADO de Axia RH antes de presentar un trámite (alerta roja y tarea, sin bloqueo) y la agrega a la revisión mensual (F1-4); nota de Cerebro en el corte F1, VI.4. A7 se mantiene en el banco como está.*
3. **CFF 82 fr. XLI (T5):** monto actualizado vigente, antes de mostrar su cifra.
4. **LSS 304-A fr. XXII y 304-B fr. V (T3) y sanción del SISUB (T4):** literal y monto (hilo 1, VII.6 y VII.7; corte F4, VII).
5. **LFT 992 frente al 1004-C:** si la multa se impone por cada persona afectada. Hasta confirmarlo, el informe no lo advierte (II.3).
6. **Frecuencia de la verificación del registro por la contratante (K2):** si alguna disposición o criterio la fija; hoy es buena práctica.
7. **Textos definitivos del informe** (secciones 1, 9 y 10) y del aviso integral completo: se redactan con la especificación, con la especificación para programación.

---

## Impacto en el sistema (resumen)

- **Nuevas de esta línea (configuración y sistema):** REPSE_AUTODIAG_BANCO, REPSE_AUTODIAG_BANCO_VERSION, REPSE_AUTODIAG_RUTA, REPSE_AUTODIAG_SEMAFORO, REPSE_AUTODIAG_AREAS (y _ROJO, _AMBAR, _VERDE), REPSE_AUTODIAG_SENALES, REPSE_AUTODIAG_HALLAZGOS, REPSE_AUTODIAG_VENCIMIENTO, REPSE_AUTODIAG_VENTANA_INICIO, REPSE_AUTODIAG_VENTANA_FIN, REPSE_AUTODIAG_MUESTRA, REPSE_AUTODIAG_ORIENTACION.
- **Comunes con Axia NOMs (encargo a Axia Plataforma):** AUTODIAG_PRODUCTO nueva; AUTODIAG_PROSPECTO con la aceptación expresa; el resto de las AUTODIAG_ del prospecto valen para los dos productos; el informe REPSE entra a la lista de documentos con membrete de AEXIS.
- **Encargo a Axia NOMs:** enlaces de I-T-1 y de la NOM-017 a la ruta de contratante.
- **Tablas que se leen:** REPSE_TABLA_PLAZOS (ventana de renovación; muestra de entrevistas), REPSE_TABLA_CONSECUENCIAS (T1, T6, T8; T5, T3 y T4 sin cifra), tabla de UMA de la base común.
- **Sin variables de empresa, organigrama ni alta.** Sin bloqueos. Sin cambios a otros cortes de esta línea.
