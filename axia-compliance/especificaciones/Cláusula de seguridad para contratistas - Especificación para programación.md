# AXIA COMPLIANCE — CLÁUSULA DE SEGURIDAD PARA CONTRATISTAS

**Especificación para programación v1.0.1** · 27/12/2026 · Hilo «Especificar cláusula para contratistas para programación», con autorización del Cerebro de Axia Compliance

**Estado.** La aprobó el usuario el 27/12/2026 (tarjeta, «Sí, aprobar y fusionar»; PR 213). El texto de la cláusula (COMP-CN v1.0) lo aprobó el usuario en revisión final el 21/12/2026 y **no cambia**. Con ella quedaron aprobados los puntos CN1 a CN4 (sección 9), con la recomendación, y los textos de pantalla (sección 7).

**Cambio de la v1.0.1 (27/12/2026, Nota de Cerebro).** Axia Plataforma y Axia NOMs atendieron los encargos de la sección 8: el enlace del contratista sigue activo hasta CT_FIN y X1 queda resuelta. Nada más cambia.

**Qué cubre:** cómo se ofrece, se firma y se acredita COMP-CN, y el registro de las veces que la Empresa impide la entrada o detiene el trabajo.

**Qué no cubre:** la comunicación de riesgos, la lista del personal y las rondas (NOM-017 de Axia NOMs, 3.11 y 3.12); los contratos CC-1 y CC-2 (Axia REPSE, F3, 10); penas, rescisión y accidentes, que la cláusula deja fuera.

**Precedencia.** Firma, accesos, bitácora y conservación: Axia Plataforma. Alta del contratista y su comunicación: NOM-017. Texto: `modelos/Cláusula de seguridad para contratistas (COMP-CN).md`. En lo demás manda esta especificación. Si algo choca, el programador no elige: lo reporta a AEXIS.

**Fuentes.** NOM-017-STPS-2024, 5.8 y 5.10 b), y RFSST, art. 7, fr. XX (cotejo de Axia NOMs del 04/12/2026; no se repitió). Verificadas en la Cámara de Diputados el 27/12/2026: Código de Comercio, arts. 49 y 1047; Código Civil Federal, art. 1159; LFPDPPP, arts. 2, fr. VI, 8 y 9 (última reforma DOF 14/11/2025).

**La cláusula es una medida contractual recomendable, no una obligación legal.** Por eso nada de lo que sigue bloquea la comunicación de riesgos, el ingreso ni los trabajos, y no cuenta en el semáforo de cumplimiento ni en el plan anual.

---

## 1. Cuándo se ofrece

| Situación | Qué hace el sistema |
|---|---|
| Axia Compliance y Axia NOMs activas, CENTRO_RECIBE_CONTRATISTAS = Sí | Tarjeta «Cláusula de seguridad» de la NOM-017 (3.11), al guardar el alta del contratista |
| Solo Axia Compliance (CN2) | Pantalla «Contratistas» de esta línea, con «Agregar contratista»: centro, CT_TIPO, razón social, CT_TRABAJOS y fechas de inicio y término (CT_INICIO y CT_FIN). Se guardan en los mismos campos de la NOM-017 para no recapturarlos si después se contrata Axia NOMs. Muestra TXT-CN-RIESGOS |
| Contratista de servicios u obras especializadas | Se elige de REPSE_PROVEEDORES o se captura ahí, con la regla de la NOM-017, 3.11 |
| Contrato CC-1 o CC-2 de Axia REPSE, firmado y cargado | Queda «Firmada en el contrato» sin otra captura (F3, 10), solo para los centros que nombra ese contrato (REPSE_CONTRATO_LUGARES) |
| Instalación de un cliente | No se ofrece: ahí las reglas las pone el cliente |

Mientras CC-1 y CC-2 sigan en la segunda etapa de Axia REPSE, sus contratistas usan las mismas opciones que los demás.

## 2. Cómo se firma

Las hacen quien contrata o RH. La tarjeta tiene las tres acciones que ya fijó la NOM-017.

### 2.1 «Generar la hoja para firma»

1. Precarga razón social, trabajos y centro. Pide quién firma por el contratista (COMPLIANCE_CN_FIRMANTE_NOMBRE; propone CT_REPRESENTANTE_NOMBRE) y muestra TXT-CN-FIRMANTE: quien recibe la comunicación de riesgos no siempre puede obligar a la empresa contratista.
2. Si hay varios representantes de la Empresa, se elige uno (REP_NOMBRE y REP_CARACTER).
3. Vista previa, impresión y firma en papel de las dos partes. No imprime folio (reglas de pantallas, 1.11).
4. Se carga el escaneo y la fecha de la última firma. COMPLIANCE_CN_FORMA pasa a «Hoja».

La misma pantalla ofrece **«Copiar el texto para tu contrato»**: los puntos 1 a 5, sin el encabezado ni las firmas de la hoja, con TXT-CN-COPIAR.

### 2.2 «Ya está en el contrato»

1. Se carga el contrato firmado y su fecha.
2. Quien captura confirma TXT-CN-CONFIRMA (CN4). Sin esa confirmación, no se guarda como firmada y se ofrece la hoja. No se pide a quien usa CC-1 o CC-2.
3. COMPLIANCE_CN_FORMA pasa a «Contrato».

También sirve cuando el contratista negoció otro texto: si el resultado conserva los dos efectos de la confirmación, se carga como contrato. Lo que pida cambiar lo revisa Consultoría caso por caso.

### 2.3 «Ahora no»

Queda «Sin firmar». El único aviso es el de la NOM-017, 6.3: uno por comunicación, a quien contrata.

### 2.4 Qué trabajos cubre una firma

La hoja dice «para estos trabajos». Una firma no cubre trabajos distintos.

| Al emitir otra comunicación al mismo contratista en el mismo centro | Resultado |
|---|---|
| Hoja firmada y mismos trabajos (renovación o prórroga) | La firma sigue y se agrega la nueva comunicación a COMPLIANCE_CN_CUBRE |
| Hoja firmada y CT_TRABAJOS distinto | «Sin firmar» para los trabajos nuevos; se ofrece otra hoja. La anterior se conserva |
| Firmada en el contrato | Pregunta TXT-CN-MISMO-CONTRATO. Con «Sí», sigue; con «No», «Sin firmar» |

Si un trabajo tiene hoja y contrato, se muestra el de fecha más reciente y se conservan los dos.

### 2.5 Correcciones

- **Archivo equivocado:** «Corregir», con motivo. El archivo anterior queda en la bitácora.
- **Versión nueva de COMP-CN:** aplica a las hojas que se generen después. Las firmadas conservan su texto y su versión.

## 3. Registro de medidas (CN1)

La cláusula, punto 4, obliga a la Empresa a avisar de inmediato y a registrar fecha, hora y causa. La ronda de la NOM-017 es semanal y solo ve el equipo de protección; no recoge las otras tres causas ni el aviso.

**Botón «Registrar una medida»,** en la ficha del contratista. Lo usan quien contrata, RH y el supervisor del área (NOM-017). Se registra después de actuar: **el sistema nunca condiciona impedir la entrada o detener un trabajo.**

| Dato | Regla |
|---|---|
| Qué se hizo | Se impidió el ingreso · Se suspendió la actividad |
| Inicio | Fecha y hora; propone la actual; no admite futura |
| Causa | Una de las cuatro del punto 4: a) equipo de protección · b) no está en la lista · c) signos de alcohol o drogas · d) violencia o riesgo para otras personas. No hay «Otra» |
| Personas | Número, 1 o más |
| Nombre | Opcional y solo en a) y d), elegido de la lista del contratista. En c) **no existe el campo** |
| Qué se observó | Hasta 300 caracteres; obligatorio en c) y d). Ayuda: TXT-CN-OBSERVADO |
| Quién lo observó | En c), dos personas, una de ellas jefatura, supervisor o RH (como en COMP-EM 7.2). Con una sola se guarda y queda «Falta la segunda persona» |
| Aviso al contratista | A quién, hora y medio (Llamada · Mensaje · Correo · En persona). Se puede guardar sin él; queda «Falta avisar al contratista» |
| Fin | Fecha y hora, no anterior al inicio, y cómo terminó: Se corrigió · Entró otra persona · El contratista la retiró · Terminaron los trabajos |

**Reglas**
- **Estados:** Abierta (sin fin), Cerrada (con aviso y fin). La abierta se muestra en la ficha y en la ronda.
- **Avisos:** al terminar el día, uno a quien la registró y a quien contrata si falta el aviso al contratista. No hay otros.
- **Sin cláusula firmada** también se puede registrar; muestra TXT-CN-SIN-CLAUSULA. Si la medida empezó antes de la fecha de la firma, se trata igual.
- **Causa de la Empresa** (por ejemplo, un área cerrada por ella): no se registra aquí, porque el punto 5 no aplica.
- **No son causa de esta cláusula** una constancia de capacitación que falta ni un registro REPSE vencido. Tienen su propio trámite en la NOM-017 y en Axia REPSE.
- **Sin pruebas** de alcohol o drogas al personal del contratista. No se abre COMP-ES.
- **Sin efectos disciplinarios:** no hay botón de expediente. Qué hacer con su trabajador lo decide el contratista.
- **Canal de denuncias.** En d) se muestra TXT-CN-CANAL. El registro no pide quién fue la persona afectada ni un folio del canal. Las restricciones de acceso que resulten de una denuncia (COMP-PR 7.9) **no se registran aquí**: revelarían que existe.
- **Exportación:** «Descargar registro» en PDF, por contratista y fechas, sin nombres salvo que RH los incluya. El sistema muestra la duración; no calcula importes.

## 4. Accesos

| Quién | Ve y hace |
|---|---|
| Quien contrata, RH | Todo, de los contratistas de sus centros |
| Supervisor del área (NOM-017) | Si está firmada; registra y ve las medidas de su área. No ve el contrato |
| Administrador de la Empresa | Estado por contratista y número de medidas por causa |
| Consultoría AEXIS | Estado y configuración; el contrato y las medidas, solo por soporte y con bitácora |
| Contratista | Sin usuario. Recibe la hoja por el medio que use la Empresa |

**Datos personales.** El aviso de privacidad para el personal de contratistas (NOM-017, 3 bis) ya informa del registro de fecha, hora y causa y de que se comunica a su patrón, y dice que no se piden datos sensibles. Por eso c) no lleva nombre: ligado a una persona, puede revelar su estado de salud (LFPDPPP, arts. 2, fr. VI, y 8). Con solo Axia Compliance, la Empresa entrega su propio aviso (TXT-CN-RIESGOS).

## 5. Conservación (CN3)

| Documento | Plazo | Desde |
|---|---|---|
| Hoja firmada o contrato cargado | COMPLIANCE_CN_ANIOS_CONSERVACION (10 años) | CT_FIN de los últimos trabajos que cubre |
| Registro de medidas, sin nombres | Igual | Igual |
| Nombres en el registro de medidas | CONSERVACION_NOM017 | CT_FIN |
| Hoja generada que no se firmó | Se elimina con los datos del contratista | CONSERVACION_NOM017 desde CT_FIN |

- **Por qué 10 años:** los comerciantes deben conservar al menos diez años los originales de los documentos en que consten convenios (Código de Comercio, art. 49), y ese es también el plazo general para reclamar en materia mercantil (art. 1047) y civil federal (Código Civil Federal, art. 1159). Con los 12 meses de la NOM-017, la Empresa perdería la prueba antes de que venza la reclamación. El punto de partida, CT_FIN, es criterio de esta línea; la ley no lo precisa.
- **El original en papel** lo guarda la Empresa: el escaneo no lo sustituye por sí solo (TXT-CN-ORIGINAL).
- Lo que forme parte del expediente del Proveedor de Axia REPSE sigue el plazo que sea mayor. Una reclamación abierta retiene todo (bitácora y conservación, 5.4).

## 6. Validaciones y tabla de marcas

| # | Regla | Efecto |
|---|---|---|
| V1 | «Hoja» o «Contrato» sin archivo o sin fecha | No se guarda |
| V2 | COMPLIANCE_CN_FECHA futura | No se guarda |
| V3 | COMPLIANCE_CN_FECHA posterior a CT_INICIO | Se guarda; muestra TXT-CN-TARDE |
| V4 | «Contrato» sin la confirmación de 2.2 (salvo CC-1 y CC-2) | No se guarda; ofrece la hoja |
| V5 | Hoja sin razón social, trabajos, centro, representante de la Empresa o firmante | No se genera; lleva al dato que falta |
| V6 | Medida con causa c) y una sola persona observadora | Se guarda; pendiente «Falta la segunda persona» |
| V7 | Fin de la medida anterior a su inicio | No se guarda |
| V8 | Estado «Sin firmar» | Nunca bloquea la comunicación, el acuse ni el ingreso |

**Tabla de marcas** (regla común de cambios del cliente: COMP-CN admite «Solo opciones»; aquí, usar la hoja o el contrato).

| Clave | Punto | Marca | Motivo que ve la Empresa |
|---|---|---|---|
| CN-INF | 1 | Fijo | Describe la comunicación de riesgos que la Empresa debe entregar |
| CN-EPP | 2 | Fijo | Deja claro que el contratista es el patrón de su personal |
| CN-LIS | 3 | Fijo | Sin la lista no se puede controlar la entrada |
| CN-ACC | 4 | Fijo | Fija las causas y los límites de la medida |
| CN-EFE | 5 | Fijo | Evita que la Empresa parezca patrón del personal ajeno |
| CN-HOJ | Encabezado y firmas | Con opciones | — (se imprime solo con «Hoja») |

## 7. Textos de pantalla (aprobados por el usuario el 27/12/2026)

| Clave | Texto |
|---|---|
| TXT-CN-FIRMANTE | «Debe firmar alguien que pueda celebrar contratos por el contratista. Si no estás seguro, pregúntale.» |
| TXT-CN-COPIAR | «Pega estos cinco puntos en tu contrato, con la numeración que corresponda. Si tu contrato llama de otra forma a "la Empresa" o a "el Contratista", cambia solo esos nombres.» |
| TXT-CN-CONFIRMA | «Revisé el contrato y dice dos cosas: que la Empresa puede impedir la entrada o suspender la actividad de quien no cumpla las reglas de seguridad, y que ese tiempo no se paga ni es incumplimiento de la Empresa.» Opciones: «Sí, dice las dos» · «No, o no estoy seguro» |
| TXT-CN-MISMO-CONTRATO | «¿Estos trabajos son parte del contrato firmado el {{COMPLIANCE_CN_FECHA}}?» |
| TXT-CN-TARDE | «La cláusula cubre desde el {{COMPLIANCE_CN_FECHA}}. No cubre lo que pasó antes.» |
| TXT-CN-ORIGINAL | «Guarda también la hoja original en papel. En un juicio pueden pedirla.» |
| TXT-CN-RIESGOS | «Esta cláusula no sustituye dos documentos que debes entregar al contratista antes de que empiece: la comunicación escrita de riesgos y el aviso de privacidad para su personal.» |
| TXT-CN-OBSERVADO | «Describe lo que viste. No escribas nombres, diagnósticos ni suposiciones. Si la persona se ve mal, pide primero atención médica.» |
| TXT-CN-SIN-CLAUSULA | «Tu medida de seguridad queda registrada. Como no había cláusula firmada, el contratista puede reclamar el tiempo detenido.» |
| TXT-CN-CANAL | «Si hubo violencia, acoso u hostigamiento contra una persona, usa también el canal de denuncias: {{CANAL_DENUNCIAS}}. No escribas aquí quién fue la persona afectada.» |

## 8. Integraciones

| Línea | Recibe de COMP-CN | Entrega |
|---|---|---|
| NOM-017 | COMPLIANCE_CN_FORMA y COMPLIANCE_CN_FECHA de la firma que cubre cada comunicación (2.4); medidas abiertas, para la ronda | Datos CT_*, lista del personal, supervisor del área |
| Axia REPSE | — | Contrato firmado, su fecha y sus lugares |
| Axia Plataforma | Documento, versión, fecha, huella y movimientos | Firma en papel con escaneo, bitácora, conservación |
| Axia RH y Axia CYA | Nada. No es una política: no lleva acuse del personal ni curso | — |

**Choques encontrados**

| # | Choque | Propuesta |
|---|---|---|
| X1 | El punto 3 obliga al contratista a actualizar su lista antes de que ingrese alguien nuevo, pero su enlace vence al iniciar los trabajos (NOM-017, 3.11; usuarios y perfiles, 11). No tendría por dónde hacerlo | Encargo a Axia NOMs y Axia Plataforma: enlace activo hasta CT_FIN para actualizar la lista. Mientras tanto, el contratista la envía a quien contrata, que la carga. **Resuelta** (27/12/2026): NOM-017 v1.5, 3.11, y usuarios v1.23, 11. Desde CT_INICIO el enlace solo sirve para actualizar la lista; quien contrata o RH también puede cargarla |
| X2 | COMPLIANCE_CN_FORMA se registró «por contratista y centro», pero la hoja solo vale para los trabajos que nombra | Mismo nombre y nivel; se agrega COMPLIANCE_CN_CUBRE y la NOM-017 lee la firma que cubre la comunicación que muestra |
| X3 | La fila de conservación de COMP-CN en Axia Plataforma dice «la del contrato del contratista y su evidencia de seguridad», sin plazo | Se precisa con la sección 5 |

## 9. Puntos propios (aprobados por el usuario el 27/12/2026, con la recomendación)

| # | Punto | Opciones | Recomendación (aprobada) |
|---|---|---|---|
| **CN1** | ¿Dónde se registra cada vez que se impide la entrada o se detiene un trabajo? | (a) Registro breve en esta línea; (b) en las observaciones de la ronda semanal de la NOM-017; (c) fuera del sistema | **(a).** La cláusula obliga a registrar y avisar. Sin esa prueba es difícil defender que el tiempo detenido no se paga, aunque el contratista haya firmado |
| **CN2** | ¿Se ofrece a clientes que no tienen Axia NOMs? | (a) Sí, con una captura breve; (b) no | **(a).** La cláusula es de Axia Compliance y sirve igual. Se les recuerda que la comunicación de riesgos y el aviso de privacidad van aparte |
| **CN3** | ¿Cuánto se conservan la cláusula firmada y el registro de medidas? | (a) 10 años, con los nombres borrados a los 12 meses; (b) 12 meses, como la NOM-017 | **(a).** El Código de Comercio obliga a los comerciantes a conservar diez años sus convenios, y en ese plazo el contratista puede reclamar |
| **CN4** | Si dicen que la cláusula ya está en su contrato, ¿basta con subirlo? | (a) Además, quien lo sube confirma que dice las dos cosas que importan; (b) basta subirlo | **(a).** Un contrato que solo pide usar casco aparecería como «Firmada» sin proteger a la Empresa |

## 10. Encargos que derivan (escritos el 27/12/2026)

- **Axia Plataforma (PL-59):** variables nuevas; COMP-CN en FIRMA_EMPRESA_DOC (representante legal y firmante externo; en papel con escaneo); conservación de la sección 5; enlace del contratista hasta CT_FIN (X1); permisos de la sección 4; tabla de marcas; acción «Copiar el texto».
- **Axia NOMs:** lectura por comunicación (X2); enlace hasta CT_FIN (X1); medidas abiertas y botón «Registrar una medida» en la ronda, con contratista, área y causa a) precargados; «Ya está en el contrato» abre la confirmación de 2.2; reutilizar los contratistas capturados sin Axia NOMs.
- **Axia REPSE (aviso):** al cargar CC-1 o CC-2, la cláusula queda firmada solo en los centros de REPSE_CONTRATO_LUGARES.
- **Axia RH y Axia CYA:** ninguno.

## 11. Casos de prueba

| # | Caso | Resultado esperado |
|---|---|---|
| 1 | Alta de contratista; «Generar la hoja»; se carga firmada | «Firmada en hoja», con su fecha; sin folio ni marcas impresas |
| 2 | Quien recibe la comunicación es el encargado de obra; firma la hoja otra persona | La hoja imprime a la segunda; la comunicación no cambia |
| 3 | «Ya está en el contrato», con «No, o no estoy seguro» | Sigue «Sin firmar»; ofrece la hoja |
| 4 | «Ahora no» | La comunicación y el ingreso siguen; un solo aviso a quien contrata |
| 5 | Nueva comunicación, mismos trabajos, hoja vigente | Sigue firmada; COMPLIANCE_CN_CUBRE con las dos comunicaciones |
| 6 | Nueva comunicación, trabajos distintos | «Sin firmar» para los nuevos; la hoja anterior sigue cubriendo los suyos |
| 7 | CC-1 firmado para el centro A; el contratista entra también al centro B | A, «Firmada en el contrato»; B, «Sin firmar» |
| 8 | Hoja firmada tres días después de iniciar | Se guarda; TXT-CN-TARDE; una medida del primer día muestra TXT-CN-SIN-CLAUSULA |
| 9 | Persona sin casco, dos horas detenida, aviso por llamada | Medida cerrada, causa a), duración 2:00, sin importe |
| 10 | Persona con aliento alcohólico | No hay campo de nombre; pide dos personas; no ofrece COMP-ES ni expediente |
| 11 | La misma, con una sola persona observadora | Se guarda; «Falta la segunda persona» |
| 12 | Contratista sin constancia de capacitación cargada | No aparece como causa |
| 13 | Medida por violencia | TXT-CN-CANAL; sin campo de persona afectada ni de folio |
| 14 | Restricción de acceso por una denuncia (COMP-PR 7.9) | No aparece en este registro |
| 15 | Termina el día sin aviso al contratista | Un aviso a quien registró y a quien contrata |
| 16 | 12 meses después de CT_FIN | Se borran los nombres de las medidas; siguen la hoja y lo demás |
| 17 | Cliente sin Axia NOMs | Captura breve; TXT-CN-RIESGOS; al contratar Axia NOMs, los datos no se recapturan |
| 18 | Instalación de cliente | No se ofrece |
| 19 | Se publica COMP-CN con versión nueva | Las hojas firmadas no cambian ni piden otra firma |

## Impacto en el sistema

**Registradas (diccionario, 13.10):** COMPLIANCE_CN_VERSION, COMPLIANCE_CN_FORMA (Contrato · Hoja · Sin firmar) y COMPLIANCE_CN_FECHA. No cambian de nombre ni de nivel.

**Nuevas (pedidas en PL-59; mientras no se registren, se programan con estos nombres):**

| Variable | Nivel | Tipo y validación | Qué activa |
|---|---|---|---|
| COMPLIANCE_CN_FIRMANTE_NOMBRE | Evento, por hoja | Texto; obligatoria; propone CT_REPRESENTANTE_NOMBRE | Firma del contratista en la hoja |
| COMPLIANCE_CN_ARCHIVO | Evento, por firma | PDF con huella; obligatorio con Hoja o Contrato | V1 |
| COMPLIANCE_CN_CONFIRMA | Evento, por contrato | Sí, con usuario y fecha; obligatoria con Contrato, salvo CC-1 y CC-2 | V4 |
| COMPLIANCE_CN_CUBRE | Evento, por firma | Lista de CT_FOLIO; sin Axia NOMs, centro y CT_TRABAJOS | 2.4 |
| COMPLIANCE_CN_MEDIDAS | Evento, por contratista y centro | Tabla con los datos de la sección 3 | Registro, avisos y PDF |
| COMPLIANCE_CN_ANIOS_CONSERVACION | Configuración de la plataforma, con vigencia | Entero; 10; mínimo 10 | Sección 5 |

**Reutiliza:** PATRON_RAZON_SOCIAL, REP_NOMBRE, REP_CARACTER, CENTRO_NOMBRE, CENTRO_RECIBE_CONTRATISTAS, LUGAR_FIRMA, FECHA_FIRMA, CANAL_DENUNCIAS, LINEA_ESTADO; de la NOM-017, CT_TIPO, CT_CONTRATISTA_RAZON_SOCIAL, CT_TRABAJOS, CT_INICIO, CT_FIN, CT_FOLIO, CT_REPRESENTANTE_NOMBRE, NOM017_CONTRATISTA_PERSONAL y CONSERVACION_NOM017; de Axia REPSE, REPSE_PROVEEDORES y REPSE_CONTRATO_LUGARES.
