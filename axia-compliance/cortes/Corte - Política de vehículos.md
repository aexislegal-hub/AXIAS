# Corte — Política de vehículos

Hilo 11 de Axia Compliance (punto 6 del mapa, «Políticas organizacionales», cuarta en el orden O1; ergonomía se pospone hasta el módulo de la NOM-036-1) · Corte 6, versión final · 22/12/2026 · Estado: **aprobado por el usuario en revisión final el 22/12/2026** («Están bien», sobre los Word de los cuatro documentos). Cierre hecho por el hilo con autorización del Cerebro el mismo día: COMP-VH, COMP-VR, COMP-VL y COMP-VG v1.0 en `modelos/`, C15, RH-22, PL-20, CYA-9, aviso a Axia NOMs, registro v1.27 y mapa v1.26.

**Nota de Cerebro (22/12/2026):** la especificación para programación, aprobada ese día (PR 143), llevó COMP-VH, COMP-VR y COMP-VL a la v1.1 y agregó la versión corta para vehículo propio. El texto vigente es el de `modelos/`; este corte conserva el de la v1.0.

**Cambios del corte 6 (22/12/2026):** el usuario aprobó los cuatro documentos. La redacción no cambia.

**Cambios del corte 5 (22/12/2026), pedidos por el usuario:**
- **Multas (8.1, 8.3 y 8.4):** quien impugna paga los gastos de la impugnación, y pagar la multa no impide impugnarla.
- **Acuerdo de pago:** existe, pero ningún documento impreso lo menciona. Queda en el control interno de RH.
- **Entrega en dos supuestos (3.1 y 3.2):** vehículo sin asignación fija, con checklist en cada entrega (formato nuevo COMP-VL), y vehículo asignado a una persona, con una sola entrega (COMP-VR) y revisiones periódicas con el mismo checklist.
- **Carátula:** COMP-VH adopta la carátula común que el usuario aprobó el mismo día («está bien»). COMP-VR, COMP-VL y COMP-VG van sin ella, como todos los formatos. La carátula ya está en main (PR 130; registro v1.26 y mapa v1.25), así que el texto empieza con los datos de `modelos/Carátula de las políticas.md`.
- **Fallas, desperfectos y faltantes (3.3):** quien no los notifica responde por ellos, salvo que demuestre otra causa (II.5). Sale la regla de no atribuir el daño a la última persona que usó el vehículo y, en COMP-VR, la frase de que firmar la devolución no implica aceptar responsabilidad.

**Cambios del corte 4 (22/12/2026):** el usuario aprobó VH1, VH2 y VH4 («OK») y rechazó que el texto diga «sin acuerdo no hay descuento» («un rotundo NO»). El 8.3 dice ahora, sin salvedades, que esas multas las paga quien conducía; el requisito del acuerdo escrito queda como control interno en las notas. Por la misma razón se redactan en positivo 9.2 y 9.3 y se ajusta 10.3. COMP-VR agrega el compromiso sobre multas (II.4).

**Cambios del corte 3 (22/12/2026):** el usuario eligió la opción A de VH3 («Quien conducía, con acuerdo escrito»). El 8.3 queda como regla única y sale la variable COMPLIANCE_VH_MULTAS, que ya no hace falta.

**Cambios del corte 2 (22/12/2026):** cotejo con una política de vehículos de otra empresa que el usuario compartió como referencia de estructura. Se incorporan tres temas: limpieza y combustible al devolver (3.5), intercambio de piezas y placas (6.4) y pérdida total (E19). La tabla de III explica lo que no se toma. La carátula común la diseñó otro hilo.

**Encargo:** redactar la política de vehículos, con alcance, documentos y decisiones, sin repetir las pausas ni el descanso entre jornadas de COMP-PF ni entrar en viáticos.

**Fuentes del repositorio leídas:** `mapa.md` v1.24 y `registro-de-decisiones.md` v1.25; RIT v2.1 (`axia-rh/especificaciones/rit.md`: arts. 4, 9, 27, 44 a 51, 56, 59 a 62, 76 a 83; catálogo de conductas; FD-5); paquete de contratación (carta responsiva, anexo de inventario y aviso de privacidad integral); permisos y licencias (evento D4 y SUS-2); COMP-TI, COMP-EM v1.1, COMP-AN y COMP-PF; cortes de vestimenta y de fatiga; diccionario v1.31 (búsqueda de VEHIC, LICENCIA_, COMPLIANCE_VH, _VR y _VG: solo existe VEHICULOS_ASIGNADOS).

**Nomenclatura:** VH1 a VH4, decisiones; PV-1 a PV-13, propuestas; E1 a E21, escenarios; C15, contradicción registrada.

**Documentos de este corte:** la política **COMP-VH** («Política de vehículos», nombre que usa el art. 50 del RIT), el formato **COMP-VR** («Entrega y devolución de vehículo asignado»), el checklist **COMP-VL** («Checklist de entrega y revisión de vehículo») y la **COMP-VG** («Guía en caso de accidente o robo»), una hoja que viaja en cada vehículo. Las multas, las fallas y los accidentes son registros de la Plataforma, sin formato impreso.

**Marcas:** [OBL] requisito legal o condición para que el mecanismo valga; [REC] recomendación; [EST] decisión estratégica; [V] verificado el 22/12/2026 en fuente oficial; [S] cotejo de otro hilo o línea; [PV] por verificar.

---

## 0. Alcance y límites

| Tema | Dónde queda | Qué dice COMP-VH |
|---|---|---|
| Quién conduce, entrega, uso, revisión, multas, accidentes, robo, GPS, vehículo propio | **Aquí** | Todo |
| Bitácora de horas de servicio de la NOM-087 | **Aquí**, solo con COMPLIANCE_PF_AUTOTRANSPORTE = Sí | Quién la llena, la revisa y la conserva |
| Pausas al conducir, descanso entre jornadas, aviso de fatiga | **COMP-PF** | Remite; no repite cifras |
| Alcohol, drogas, medicamentos, pruebas y aptitud | **COMP-EM** | Que nadie conduce con alcohol ni bajo los efectos de drogas; las pruebas siguen aquella política |
| Resguardo, inventario, autorización previa de descuento y devolución de bienes | Carta responsiva y RIT, art. 44 (Axia RH) | El vehículo es una fila del inventario; COMP-VR agrega lo que el inventario no pide |
| Investigación de daños y descuentos | RIT, arts. 27, 46, 80 y 81; FD-5 | Remite; solo fija el tope y qué no se cobra |
| Falta de licencia por más tiempo | LFT, arts. 42, fr. VII, 43, fr. IV, y 47, fr. XIV Bis; evento D4 y MOD-5 | El aviso inmediato y que no se conduce |
| Lesiones en un accidente | RIT, art. 62; INC-1 | Remite |
| Dinero a agentes de tránsito | **COMP-AN**, apartado 4 | Una línea |
| Combustible, casetas y viáticos | **Política de viáticos** (hilo siguiente) | Solo el medio de pago ligado al vehículo |
| Montacargas y maquinaria | Procedimientos de seguridad (Axia NOMs) | Quedan fuera |
| Pruebas aleatorias a quienes conducen | PUESTO_CRITICO_SEGURIDAD (Axia RH) | Nada. Si el cliente las quiere, marca el puesto como crítico |

---

## I. Diagnóstico ejecutivo

1. **Es la política con mayor exposición económica frente a terceros.** Quien usa un vehículo responde del daño que cause aunque no haya obrado ilícitamente (Código Civil Federal, art. 1913), y la Empresa responde por lo que su personal cause en ejercicio de sus funciones, salvo que demuestre que no tuvo culpa ni negligencia (art. 1924) [V]. La defensa de la Empresa es poder probar que verificó la licencia, dio mantenimiento, capacitó y no presionó con los tiempos. La política ordena esa prueba.
2. **El RIT ya cerró el uso personal.** El art. 50 dice «solo para fines de trabajo» y la conducta 35 lo sanciona como falta grave. Lo que falta es decidir qué pasa por la noche: si el vehículo duerme en casa de la persona, el trayecto necesita una regla o será «uso personal» tolerado (VH1).
3. **El GPS hoy contradice el aviso de privacidad de Axia RH.** El aviso dice que «no se realiza seguimiento continuo de la ubicación» y solo prevé la ubicación al registrar la jornada. Con un localizador encendido, esa frase es falsa y el dato es impugnable. Hay que ajustar el aviso antes de activarlo (C15, VH2).
4. **Las multas de tránsito no se pueden descontar sin más.** Los descuentos permitidos son una lista cerrada (LFT, art. 110) que no menciona las multas de tránsito, y la autorización de descuento de la carta responsiva solo cubre el valor de los bienes, no las multas. El descuento automático que usan muchas empresas no tiene base (VH3).
5. **El deducible tampoco es automático.** Procede si la persona reconoce su negligencia o esta se determina con audiencia, con tope de un mes de salario y de 30 % del excedente del salario mínimo por descuento (art. 110, fr. I) [V]. La acción para descontar prescribe en un mes (art. 517, fr. I) [V]: una investigación lenta la pierde.
6. **Una licencia vencida no es una falta, es una suspensión.** La LFT prevé la falta de documentos necesarios para el servicio: suspende la relación hasta dos meses y, si se excede, es causa de rescisión. Axia RH ya tiene la ruta (D4, SUS-2 y reubicación MOD-5). La política la conecta y premia el aviso.
7. **El vehículo propio es el riesgo que nadie ve.** Si la persona visita clientes en su auto, la Empresa puede responder del daño por el mismo art. 1924, sin haber revisado el seguro ni la licencia (VH4).
8. **Los formatos diarios de revisión se llenan sin revisar.** La política pide revisar siempre y registrar solo cuando hay una falla.

---

## II. Análisis jurídico (Etapa 1)

### II.1 Fuentes

| Fuente | Qué dice | Consecuencia para COMP-VH | Marca |
|---|---|---|---|
| LFT, arts. 132, fr. III, y 134, fr. VI (última reforma DOF 14/05/2026) | El patrón da los instrumentos en buen estado y los repone; la persona los conserva y no responde del deterioro por el uso, caso fortuito, fuerza mayor o mala calidad | 6 y 10 | [V] [OBL] |
| LFT, art. 135, frs. I y IX | Prohibido poner en peligro la seguridad propia o de terceros y usar las herramientas para otro objeto | 4 y 5 | [V] |
| LFT, arts. 84 y 102 | Las prestaciones en especie integran el salario y deben ser apropiadas al uso personal | Riesgo de la opción B de VH1 | [V] el texto; [PV] criterios sobre automóviles |
| LFT, arts. 107 y 110, fr. I | Prohibidas las multas a los trabajadores; descuentos solo en los casos de la lista, entre ellos «errores, pérdidas, averías», con convenio y topes | 8 y 10 | [V] [OBL] |
| LFT, art. 517, fr. I | Prescriben en un mes las acciones para disciplinar y para descontar; en pérdidas o averías corre desde que se comprueban como imputables | Avisos el mismo día; alertas del sistema | [V] [OBL] |
| LFT, arts. 42, fr. VII, 43, fr. IV, y 47, fr. XIV Bis | Falta de documentos exigidos por ley e imputable a la persona: suspensión hasta por dos meses; si se excede, rescisión | 2.4 | [V] |
| LFT, art. 47, frs. V, VI, VII, XII y XIII | Perjuicios intencionales o por negligencia grave que sea causa única; imprudencia inexcusable; no seguir los procedimientos para evitar accidentes; embriaguez | Sustento de las consecuencias más graves; el texto remite al Reglamento | [V] |
| LFT, arts. 474 y 488 | Es accidente de trabajo el que ocurre al trasladarse directamente entre el domicilio y el trabajo; el patrón queda exceptuado si hubo embriaguez | 4.2 y 9 | [V] |
| Reglamento Federal de Seguridad y Salud en el Trabajo (DOF 13/11/2014), art. 23, frs. V, VIII y IX | En la conducción de vehículos motorizados: supervisar que se cumpla la regulación, informar los riesgos y capacitar en manejo seguro | 13.1 | [S] hilo 10 [OBL] |
| Ley General de Movilidad y Seguridad Vial, art. 49 (última reforma DOF 29/12/2023) | Los reglamentos de tránsito deben prever licencia vigente y adecuada al vehículo (I), límites de velocidad (III), cinturón (IV), casco (IX), prohibición de hablar por teléfono sin manos libres y de leer o enviar mensajes (X), dispositivo en sujetador (XI) y límites de alcohol: 0.25 mg/L en general, 0.1 en motocicleta y **cero en transporte de pasajeros y de carga** (XII) | 2 y 5. Es una base mínima para las leyes locales; el detalle y las sanciones están en el reglamento de cada entidad o municipio | [V] |
| Ley de Caminos, Puentes y Autotransporte Federal, art. 36 (última reforma DOF 14/11/2025) | Los conductores de autotransporte federal requieren licencia federal, salvo los vehículos de los arts. 40 y 44; el permisionario vigila que esté vigente | 2.1 a) condicionado | [V] [OBL] para esos clientes |
| Misma Ley, art. 63 Bis | Todo vehículo que transite en vías federales necesita seguro de daños a terceros; lo contrata el propietario | 6.3 | [V] [OBL] en vías federales; en las locales, según cada entidad |
| NOM-087-SCT-2-2017 (DOF 28/06/2018), 4.3, 4.4, 8.2.1 y 8.5 | El conductor porta la bitácora, personal e intransferible, y la exhibe; puede ser impresa o electrónica; contenido mínimo; se conserva al menos dos años | 5.5 condicionado | [V] [OBL] para esos clientes |
| Código Fiscal de la Federación, art. 22 (última reforma DOF 09/04/2026) | Si se pagó en cumplimiento de un acto de autoridad, el derecho a la devolución nace cuando ese acto se anula | Confirma, en materia **federal**, que pagar y luego obtener la anulación son compatibles (8.4) | [V] el federal; [PV] las multas de tránsito locales, que dependen de cada entidad |
| Código Civil Federal, arts. 1913, 1924 y 1928 (última reforma DOF 14/11/2025) | Responsabilidad objetiva; responsabilidad del patrón; quien paga puede repetir contra su empleado | Fundamento general. En un accidente rige normalmente el código civil **local**, que puede variar | [V] el federal; [PV] el local |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares, arts. 2, 5, 9, fr. IV, 11, 12, 14 y 15 (DOF 20/03/2025; última reforma 14/11/2025) | La ubicación ligada a una persona es dato personal; no requiere consentimiento si es necesaria para la relación jurídica, pero sí aviso previo, finalidad determinada y proporcionalidad | 11 y C15 | [V] el texto; la aplicación al GPS es interpretación propia |
| Código Penal Federal, arts. 60 y 171, fr. II (última reforma DOF 13/11/2026) | Los delitos culposos pueden llevar suspensión de la licencia; conducir en ebriedad e infringir el reglamento es delito | Razón de la guía de accidentes. Normalmente aplica el código local | [V] el federal |

### II.2 Lo que debe poder probarse

1. Que la licencia estaba vigente y era la adecuada: registro con su fecha de vencimiento.
2. Que la persona conocía las reglas y fue capacitada: firma de la política y constancia de Axia CYA.
3. En qué estado se entregó el vehículo: COMP-VR o checklist COMP-VL, con fotografías.
4. Que se dio mantenimiento y se atendieron las fallas: bitácora del art. 48 del RIT.
5. Quién conducía en una fecha y hora: asignación o checklist de entrega. Sin eso, no hay a quién atribuir la multa ni el daño.
6. Que el descuento tuvo reconocimiento o determinación, autorización y topes: FD-5 o FD-3.

### II.3 Interpretación abierta: las multas

- **Lectura estricta:** el art. 110 no menciona multas; ninguna se descuenta, ni con convenio.
- **Lectura amplia:** si la Empresa pagó una multa que correspondía a quien conducía, hay una deuda por «error» o «pérdida» y cabe el convenio de la fr. I.
- No localicé un criterio judicial que lo resuelva [PV]. El texto propuesto privilegia el pago directo a la autoridad, que no es un descuento, y deja el convenio como segunda vía, con reconocimiento escrito. Es la vía más defendible si no se quiere absorber todo, y no elimina el riesgo de que un tribunal siga la lectura estricta y ordene devolver lo descontado.

### II.4 Compromiso sobre multas al recibir el vehículo

| Alternativa | Sustento | Riesgo |
|---|---|---|
| **A.** Compromiso de pagar las multas propias y de reintegrarlas si la Empresa las cubre, sin mencionar el acuerdo de pago (**incluida en COMP-VR y COMP-VL**) | Pagar a la autoridad una infracción propia no es un descuento al salario. Prueba que la persona conocía la regla al recibir el vehículo | Bajo. No basta por sí solo para descontar en nómina |
| **B.** Lo anterior más una autorización general de descuento firmada por adelantado | Se parece a la cláusula décima segunda de la carta responsiva, que cubre daños a los bienes | Alto si se usa sola: al firmar no hay deuda, importe ni pagos; el art. 27 del RIT pide reconocer la deuda «con su monto y número de pagos», y el art. 110 de la LFT no menciona las multas |

**Recomendación: A.** Cuando llegue la multa y la Empresa la haya pagado, se firma un acuerdo breve con el importe y los pagos. El personal no lo lee en ningún documento; RH lo formaliza en cada caso.

### II.5 Fallas, desperfectos y faltantes no notificados

- **Sustento:** la persona debe comunicar las deficiencias que advierta (LFT, art. 134, fr. XII [V]) y conservar los instrumentos en buen estado (fr. VI). El RIT ya ordena reportar cualquier daño o pérdida el mismo día (art. 45) y sanciona no hacerlo (conducta 19).
- **Regla (3.3):** la omisión hace responsable a quien tiene el vehículo a su cargo, y le toca demostrar que la falla ya existía o que se debe a otra causa. Así cumple lo que pidió el usuario sin contradecir la fr. VI, que excluye el desgaste, el caso fortuito, la fuerza mayor y la mala calidad.
- **Riesgo:** callar una falla no prueba haberla causado. Si la Empresa cobra solo por la omisión, sin escuchar a la persona ni determinar su responsabilidad (RIT, arts. 27 y 46), el descuento puede anularse. Alternativa ya incorporada: 9.2.
- **De qué depende:** de que el checklist se llene de verdad en cada entrega. Sin un estado inicial firmado, la regla no se sostiene.

---

## III. Depuración (Etapa 2)

| Contenido habitual | Por qué sale |
|---|---|
| «El trabajador responderá por todo daño, robo o multa» | Contrario a los arts. 110 y 134, fr. VI, de la LFT. Protección aparente |
| Pagarés firmados al recibir el vehículo | Garantizan una deuda que no existe; en juicio se leen como abuso |
| Transcripción del reglamento de tránsito y límites de velocidad | Cambian por entidad. Se remite a la norma del lugar |
| Lista diaria de 20 puntos con firma | Control de papel; se sustituye por revisión breve y registro de fallas |
| Obligación de la persona de pagar mantenimiento o consumibles | Corresponden a la Empresa (art. 132, fr. III) |
| Rastreo «en todo momento y para cualquier fin» | Finalidad indeterminada; invalida el dato que se quiere usar |
| Sanciones propias por kilómetros o velocidad | Solo salen del catálogo del Reglamento |
| Cámaras dentro de la cabina, audio y sensores de somnolencia | Fuera. Si un cliente los usa, requieren su propia regla, aviso de privacidad y valoración de datos sensibles |
| (Referencia) Multa interna por día si el vehículo no se guarda en la empresa | Prohibida por el art. 107 de la LFT, cualquiera que sea su causa. Se atiende como uso no autorizado |
| (Referencia) La última persona que usó el vehículo paga las fallas no reportadas; quien no denuncia en 24 horas repone lo robado | No se toma el cobro automático. Se conserva la responsabilidad por no notificar, con posibilidad de demostrar otra causa y con audiencia (3.3, 7.5 y 9.2) |
| (Referencia) Considerar «depositario» a quien conduce | El vehículo es una herramienta de trabajo; la etiqueta no agrega un cobro válido y contradice el art. 134, fr. VI |
| (Referencia) Licencia federal y pruebas psicosomáticas para todos | La licencia federal solo se exige en autotransporte federal; los exámenes van en COMP-EM |
| Repetir las pausas y la prueba de alcohol | Ya están en COMP-PF y COMP-EM |

---

## IV. Matriz de propuestas (Etapa 3)

| # | Problema | Cambio | Si no se corrige | Carácter |
|---|---|---|---|---|
| PV-1 | El art. 50 habla de «quien tenga asignado un vehículo»; los vehículos sin asignación fija quedan sin regla | Aplica a quien conduzca, en los dos supuestos de entrega | Daños y multas sin responsable identificable | [REC] |
| PV-2 | La licencia se revisa al contratar y nunca más | Registro con fecha de vencimiento, avisos a 60 y 30 días | Negligencia de la Empresa ante un tercero | [OBL] en autotransporte federal; [REC] en lo demás |
| PV-3 | Quien pierde la licencia lo oculta por miedo | Avisar no es falta; se ofrece otra tarea y, si no hay, la ruta legal | Conduce sin licencia | [REC] |
| PV-4 | El inventario no registra placas, kilometraje, póliza ni daños previos | COMP-VR y COMP-VL complementan el inventario, sin sustituirlo | Disputa sobre daños anteriores | [REC] |
| PV-5 | Vehículo en casa sin autorización ni límites | Guarda en domicilio solo autorizada; el trayecto directo es uso permitido (**VH1**) | Uso personal tolerado, que debilita la conducta 35 | [EST] |
| PV-6 | La jefatura presiona con tiempos y mensajes | Reglas para quien programa: rutas posibles, sin exigir respuesta al conducir | La culpa pasa a la Empresa | [REC] |
| PV-7 | Fallas reportadas sin respuesta | La persona puede negarse a conducir un vehículo inseguro; se detiene hasta repararlo | Falta inexcusable (LFT, art. 490, fr. IV [S]) | [REC], ligado al 490 |
| PV-8 | Multas descontadas sin base | Quién paga según la causa; descuento solo con reconocimiento (**VH3**) | Devolución de descuentos y queja | [EST] sobre base [OBL] |
| PV-9 | Reacciones costosas en un accidente: firmar, pagar, aceptar culpa | Pasos claros y guía de una hoja en el vehículo | Pérdida de cobertura y de defensa | [REC] |
| PV-10 | El daño se cobra completo aunque pague el seguro | Tope: lo que la Empresa pagó en realidad | Cobro indebido | [OBL] en su base; [REC] la forma |
| PV-11 | GPS sin reglas | Finalidades cerradas, consulta restringida fuera de la jornada, conservación corta (**VH2**) | Dato impugnable y trato desproporcionado | [EST]; el aviso previo es [OBL] |
| PV-12 | Vehículo propio en silencio | Prohibido por omisión o con autorización y seguro verificado (**VH4**) | Responsabilidad sin control | [EST] |
| PV-13 | Todo el personal firma una política que no le toca | Firman quienes conducen y las jefaturas que programan o asignan | Acuses sin utilidad | [REC] |

---

## V. Escenarios (Etapa 4)

| # | Escenario | Qué pasa |
|---|---|---|
| E1 | Choca y se niega a pagar el deducible | FD-5 sin reconocimiento, aviso de hechos, audiencia y resolución. Sin determinación no hay descuento. Plazo legal: un mes |
| E2 | El otro conductor tuvo la culpa | No hay cargo ni falta. El deducible se recupera por la aseguradora |
| E3 | El daño supera un mes de salario | El descuento no pasa de ese importe. Si hubo negligencia grave que sea causa única, la Empresa valora con su asesoría la rescisión (art. 47, fr. VI) |
| E4 | Llega una fotomulta tres meses después | El responsable identifica quién conducía por la asignación o el checklist y se lo comunica en cinco días hábiles. Si no puede saberse, paga la Empresa |
| E5 | Multa por placas o verificación vencidas | Paga la Empresa, siempre |
| E6 | Multa por estacionarse donde la jefatura indicó | Paga la Empresa |
| E7 | Se vence la licencia de quien es chofer | No conduce. Se ofrece reubicación temporal; si no la acepta o no existe, suspensión hasta dos meses (SUS-2), con visto bueno de consultoría |
| E8 | La suspensión de la licencia se debe a alcohol fuera de la jornada | Misma ruta que E7. No es falta laboral por sí sola: ocurrió fuera del servicio |
| E9 | Detienen a la persona tras un accidente | Se avisa a la aseguradora para la asistencia que incluya la póliza y a su contacto de emergencia. La prisión preventiva o el arresto suspenden la relación (art. 42, frs. III y IV); si obró en defensa de los intereses de la Empresa, puede haber salarios a su cargo |
| E10 | La aseguradora rechaza el siniestro porque la persona había bebido | La Empresa responde ante el tercero. Conductas del Reglamento por embriaguez o imprudencia, con audiencia. El descuento sigue sujeto al tope |
| E11 | Usa la camioneta de la Empresa para una mudanza en domingo | Conducta 35. El GPS puede consultarse por el reporte concreto (11.3), si está activo y avisado |
| E12 | Accidente en el trayecto autorizado a su casa | Puede ser accidente de trabajo de trayecto (art. 474). La guarda autorizada no lo convierte en uso personal |
| E13 | Se desvía a recoger a su hijo con el vehículo guardado en casa | Es uso personal. La graduación del Reglamento considera la circunstancia; procede normalmente la medida más baja del rango |
| E14 | Lleva a una persona herida al hospital | Permitido (4.5) |
| E15 | La persona cubre el localizador | Incumplimiento de 11.5. Primero se descarta una falla del equipo |
| E16 | Incapacidad con el vehículo en su casa | La Empresa lo recoge; no se le pide que lo devuelva conduciendo |
| E17 | Terminación de la relación y no devuelve el vehículo | Requerimiento escrito, consulta del GPS y, según el caso, acciones civiles o penales con asesoría. No se retiene el finiquito como presión |
| E18 | Robo con violencia | No responde. Si el reporte resulta falso, es falta de probidad (conducta 59) |
| E19 | Pérdida total | Se investigan las causas (7.4) y, solo si hay indicios de negligencia, la responsabilidad (9.2). Lo que indemniza la aseguradora no se cobra; el resto tiene el tope legal de un mes de salario |
| E20 | Al entregar el vehículo se descubre un golpe que nadie notificó | Responde quien lo tuvo a su cargo, si el checklist de su entrega no lo registra. Se le escucha: puede demostrar que ya existía o que lo causó otra persona |
| E21 | Paga la multa con descuento por pronto pago y después la impugna | Puede hacerlo si la ley del lugar lo permite y está en plazo; cubre sus gastos. Si se anula, la devolución es de quien pagó |

---

## VI. Estrategia documental (Etapa 5)

| Instrumento | Regula | No regula |
|---|---|---|
| RIT | Uso laboral, licencia, deber de cumplir la política; conductas y descuentos | Cómo se asigna, se guarda o se atiende un accidente |
| COMP-VH | Lo de la sección 0 | — |
| Carta responsiva e inventario | Propiedad, valor, autorización previa de descuento, devolución | Placas, póliza, kilometraje, daños previos |
| COMP-VR | Vehículo asignado: estado, datos, licencia, guarda y compromisos | Descuentos: no lleva autorización propia, para no duplicar la de la carta |
| COMP-VL | Vehículo sin asignación fija: estado en cada entrega y devolución. Vehículo asignado: revisiones periódicas | Lo que ya consta en COMP-VR |
| COMP-VG | Qué hacer en los primeros minutos | Reglas ni responsabilidades |
| COMP-PF, COMP-EM, COMP-AN, COMP-TI | Fatiga; sustancias; trato con autoridades; localización de equipos digitales | El GPS del vehículo |
| Aviso de privacidad (Axia RH) | Debe incluir la ubicación del vehículo cuando haya GPS | — |

**Contradicción registrada (C15, encargada a Axia RH en RH-22):** el aviso de privacidad integral, 2 g), dice «No se realiza seguimiento continuo de la ubicación», y su apartado 5 limita la ubicación al registro de jornada. Con COMPLIANCE_VH_GPS = Sí es inexacto. Solución: texto condicionado en el aviso (sección IX); el sistema no deja activar el GPS en la política hasta que el aviso ajustado se haya puesto a disposición de quienes conducen.

**COMP-TI no cambia.** Su 9.2 dice que la Empresa no sigue la ubicación «a través de las herramientas digitales». COMP-VH 11.1 usa solo un equipo instalado en el vehículo y excluye el teléfono. Si un cliente rastrea con una aplicación en el celular, contradice COMP-TI y no puede hacerlo con estos textos.

---

## VII. Redacción propuesta (Etapa 6)

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. El texto no cita artículos ni conductas del Reglamento. Si se omiten los apartados 11 o 12, el sistema renumera los siguientes. Los nombres de variables nuevas pueden cambiar al registrarse.

### VII.1 Política de vehículos (COMP-VH)

[Condición de generación, no se imprime: VEHICULOS_ASIGNADOS = Sí.]

[Carátula, encabezado y pie: `modelos/Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Política de vehículos
- Clave: COMP-VH
- Versión: {{COMPLIANCE_VH_VERSION}} · Vigente desde: {{COMPLIANCE_VH_FECHA}}
- Aplica a: Quienes conducen un vehículo de la Empresa[SI COMPLIANCE_VH_PROPIO = Con autorización] o usan el propio para el trabajo[FIN SI] y las jefaturas que asignan vehículos o programan viajes]

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece quién puede conducir los vehículos de la Empresa, cómo se usan y qué se hace ante una falla, una multa, un accidente o un robo. Desarrolla el Reglamento Interior de Trabajo y no lo modifica.

1.2. Aplica a las personas trabajadoras que conduzcan un vehículo de la Empresa, porque lo tengan asignado o porque se les entregue para un trabajo, y a las jefaturas que asignen vehículos o programen viajes.[SI COMPLIANCE_VH_PROPIO = Con autorización] También aplica, en lo que indica su apartado, a quienes usen su propio vehículo para el trabajo.[FIN SI]

1.3. Para esta política:

- **Vehículo de la Empresa** es el automóvil, camioneta, motocicleta, camión u otro vehículo de motor que circula por la vía pública y que la Empresa proporciona para el trabajo, sea de su propiedad, arrendado o esté bajo su control. No incluye montacargas ni maquinaria.
- **Responsable de vehículos** es quien ocupa el puesto de {{COMPLIANCE_VH_RESPONSABLE}}. Administra los vehículos, sus documentos, seguros y mantenimiento, y lleva los registros de esta política.

#### 2. Quién puede conducir

2.1. Solo conduce un vehículo de la Empresa la persona trabajadora que:

a) tenga licencia vigente, del tipo que exija el vehículo[SI COMPLIANCE_PF_AUTOTRANSPORTE = Sí], incluida la licencia federal cuando el servicio la requiera[FIN SI];

b) haya firmado esta política y recibido la capacitación que establece; y

c) tenga el vehículo asignado o lo haya recibido con el checklist de entrega.

2.2. El responsable de vehículos revisa la licencia antes de la primera entrega y registra su tipo, número y fecha de vencimiento. La Plataforma avisa a la persona y al responsable 60 y 30 días antes de que venza.

2.3. La persona avisa el mismo día si su licencia vence, se extravía, o si la autoridad la suspende o cancela. Desde ese momento no conduce. Avisar no es una falta; conducir sin licencia vigente sí lo es.

2.4. Mientras regulariza su licencia, la Empresa le propone otras tareas si las hay. Si no es posible, se aplica lo que la Ley Federal del Trabajo prevé para la falta de los documentos necesarios para prestar el servicio.

2.5. Nadie conduce con alcohol en el organismo, en ninguna cantidad, ni bajo los efectos de drogas. Quien tome un medicamento que afecte su capacidad para conducir sigue la política de exámenes médicos, y quien advierta fatiga, la política de prevención de la fatiga. En todos estos casos la persona avisa que no puede conducir, sin explicar causas de salud a su jefatura.

2.6. La Empresa puede cambiar o retirar la asignación de un vehículo por necesidades del trabajo o por seguridad. No es una medida disciplinaria. Cuando el retiro se deba a hechos que se investigan, se sigue lo que el Reglamento Interior de Trabajo establece para las medidas provisionales.

#### 3. Entrega y devolución

3.1. **Vehículo sin asignación fija.** Se entrega al iniciar los trabajos. Cada vez se llena el checklist de entrega de vehículo, en el que se verifica que cuente con lo indispensable, como seguro vigente, combustible, llanta de refacción y documentos, y se anotan el kilometraje y su estado actual, con fotografías. El checklist se completa cuando la persona devuelve el vehículo.

3.2. **Vehículo asignado a una persona.** Se entrega una sola vez, con el formato de entrega y devolución de vehículo asignado, y se incluye en el inventario de herramientas de trabajo de la persona. Mientras lo tenga asignado, es responsable de su cuidado y custodia. La Empresa puede hacer revisiones periódicas con el mismo checklist.

3.3. En ambos casos, quien recibe el vehículo lo revisa y notifica en ese momento cualquier falla, desperfecto o faltante que no esté anotado. Los que aparezcan después los notifica el mismo día. Quien no los notifique es responsable de ellos, salvo que demuestre que ya existían o que se deben a alguna de las causas del numeral 9.1.

3.4. La persona devuelve el vehículo, con sus llaves, documentos y accesorios, cuando la Empresa lo solicite, cuando deje de necesitarlo para sus funciones y, a más tardar, el último día que labore. Durante vacaciones, licencias o incapacidades la Empresa puede pedir su devolución o recogerlo. A quien esté incapacitado no se le pide que lo conduzca para devolverlo.

3.5. El vehículo se entrega sin basura ni objetos personales y, si no tiene asignación fija, con el nivel de combustible que indique el responsable de vehículos. La limpieza y la carga de combustible se hacen dentro de la jornada y a cargo de la Empresa.

#### 4. Uso permitido

4.1. Los vehículos de la Empresa se usan solo para el trabajo. No se usan para asuntos personales, para trabajar para otras personas ni para prestar servicios de transporte o reparto ajenos a la Empresa.

4.2. Al terminar la jornada, el vehículo se guarda en el lugar que indique la Empresa. Solo puede guardarse en el domicilio de la persona si así consta en el formato de entrega y devolución. En ese caso, el trayecto directo entre el domicilio y el lugar de trabajo está permitido y no se considera uso personal. El vehículo se guarda en un lugar seguro y no se usa en días de descanso, permisos ni vacaciones.

4.3. La persona no presta el vehículo ni permite que lo conduzca alguien que no cumpla el apartado 2.

4.4. Solo viajan en el vehículo quienes lo necesiten por motivos de trabajo, cada quien en un asiento con cinturón de seguridad. No se transporta carga ajena a la Empresa, ni más carga o personas de las que el vehículo admite.

4.5. Ante una emergencia que ponga en peligro la vida o la salud de alguien, el vehículo puede usarse para prestar ayuda. La persona lo avisa a su jefatura en cuanto pueda.

[SI COMPLIANCE_VH_PROPIO = No se permite]
4.6. Las actividades de trabajo que requieran un vehículo se realizan con los de la Empresa o con el transporte que ella autorice. Nadie usa su propio vehículo para esas actividades ni puede pedírsele que lo haga. El trayecto habitual entre el domicilio y el trabajo no es una de esas actividades.
[FIN SI]

#### 5. Reglas al conducir

5.1. Quien conduce respeta las disposiciones de tránsito del lugar donde circula, incluidos los límites de velocidad, y además:

a) usa el cinturón de seguridad y verifica que lo usen todas las personas a bordo; en motocicleta, quien conduce y quien acompaña usan casco certificado;

b) no lee, escribe ni envía mensajes. Solo habla por teléfono con manos libres y por el tiempo indispensable;

c) programa el navegador antes de avanzar y lleva el dispositivo en un sujetador que no le quite visibilidad;

d) se estaciona en lugares permitidos y no deja a la vista equipo, documentos ni mercancía; y

e) se detiene en un lugar seguro cuando el vehículo, el clima o el camino no permitan continuar con seguridad.

5.2. Las jefaturas programan las rutas con tiempo suficiente para cumplir los límites de velocidad y las pausas. No exigen que se contesten llamadas o mensajes mientras se conduce, ni sancionan un retraso causado por conducir conforme a esta política.

5.3. Las horas de conducción, las pausas y los descansos se rigen por la política de prevención de la fatiga.

5.4. No se ofrece ni se entrega dinero ni otro beneficio a agentes de tránsito u otras autoridades. Si alguien lo pide, la persona lo reporta conforme a la política de integridad y anticorrupción.

[SI COMPLIANCE_PF_AUTOTRANSPORTE = Sí]
5.5. En los servicios sujetos a la norma oficial mexicana sobre tiempos de conducción y pausas, quien conduce lleva consigo su bitácora de horas de servicio, la llena durante el viaje con los tiempos reales y la muestra a la autoridad que la pida. La bitácora es personal. El responsable de vehículos entrega el formato impreso o electrónico, revisa las bitácoras y las conserva al menos el plazo que fija la norma. Nadie pide, llena ni acepta una bitácora con tiempos falsos.
[FIN SI]

#### 6. Revisión, fallas y mantenimiento

6.1. Antes del primer viaje del día, quien conduce revisa llantas, frenos, luces, espejos, cinturones, fugas visibles y que lleve los documentos del vehículo. En los vehículos asignados solo registra la revisión cuando encuentra una falla; en los demás, la revisión es la del checklist de entrega.

6.2. Si la falla compromete la seguridad, el vehículo no se usa hasta que el responsable de vehículos confirme su reparación. Negarse a conducir por esa causa no es una falta.

6.3. La Empresa paga y mantiene al día el mantenimiento, las placas, la tarjeta de circulación, las verificaciones, los impuestos y el seguro de cada vehículo, que cubre al menos los daños a terceros. Un vehículo sin seguro vigente no circula.

6.4. La persona presenta el vehículo en las fechas de mantenimiento y no lo repara ni lo modifica sin autorización. Nadie quita, cambia ni intercambia piezas o placas entre vehículos. Puede cambiar una llanta u otra pieza sencilla si sabe hacerlo y el lugar es seguro.

6.5. El combustible y las casetas se pagan con el medio que asigne la Empresa, que solo se usa para ese vehículo y con comprobante. Si la persona cubre un gasto autorizado, la Empresa se lo reembolsa contra el comprobante.

#### 7. Accidentes y robo

7.1. En un accidente, la vida y la salud de las personas van primero. Quien conduce:

a) se detiene, no abandona el lugar, enciende las luces de emergencia y señala el sitio si es seguro hacerlo;

b) llama al 911 si hay personas lesionadas o peligro, y no las mueve salvo que corran un riesgo mayor;

c) llama a la aseguradora y a su jefatura en cuanto sea posible, con los datos de la guía que lleva el vehículo;

d) toma fotografías y anota los datos de los demás vehículos, de sus conductores y de los testigos; y

e) no firma convenios, no ofrece ni entrega dinero y no acepta responsabilidad en nombre de la Empresa. Ante la autoridad dice la verdad y puede pedir la asistencia de un abogado antes de declarar.

7.2. El responsable de vehículos acompaña el trámite con la aseguradora. Si la persona es detenida, avisa de inmediato a la aseguradora para que preste la asistencia legal que incluya la póliza, entrega los documentos necesarios y avisa al contacto de emergencia de la persona.

7.3. Las lesiones se atienden como riesgo de trabajo cuando proceda, conforme al Reglamento Interior de Trabajo. Las pruebas de alcohol o drogas después de un accidente solo se aplican en los casos y con las garantías de la política de exámenes médicos.

7.4. El accidente se registra en la Plataforma a más tardar el día hábil siguiente. La Empresa revisa sus causas, incluidos el estado del vehículo, los tiempos de la ruta y los descansos, y corrige lo que dependa de ella.

7.5. En un robo, la persona no se resiste. En cuanto esté en un lugar seguro llama al 911, a la aseguradora y a su jefatura. La Empresa la acompaña a presentar la denuncia. Entregar el vehículo bajo amenaza no es una falta.

#### 8. Multas de tránsito

8.1. Quien reciba una multa la entrega o la comunica al responsable de vehículos a más tardar el día hábil siguiente. Si la multa llega a la Empresa, el responsable la comunica a quien conducía dentro de los cinco días hábiles siguientes, para que exponga su versión y, si lo decide, la impugne en plazo.

8.2. Paga la Empresa las multas por el estado, los documentos, las placas o la verificación del vehículo, por la carga, por una ruta o instrucción de la Empresa, y aquellas en las que no se pueda determinar quién conducía.

8.3. Las multas por la forma de conducir, como exceder la velocidad, usar el teléfono o estacionarse en un lugar prohibido, las paga quien conducía, directamente a la autoridad y dentro del plazo que esta fije. Cuando la Empresa la pague para evitar recargos, la persona le reintegra el importe.

8.4. Quien considere que una de esas multas no procede puede impugnarla y cubre los gastos de la impugnación. Pagar provisionalmente la multa no impide ejercer los medios de defensa que prevea la ley aplicable. La Empresa le facilita los documentos del vehículo que necesite. Si la multa se anula, lo que devuelva la autoridad corresponde a quien la pagó.

8.5. Con independencia de quién pague, conducir sin respetar las disposiciones de tránsito puede atenderse conforme al Reglamento Interior de Trabajo, después de escuchar a la persona.

#### 9. Daños al vehículo

9.1. La persona no responde del desgaste normal, de las fallas mecánicas, del caso fortuito o la fuerza mayor, del robo con violencia ni del daño que cause otra persona.

9.2. Si el daño o la pérdida pudo deberse a su negligencia, se investiga conforme al Reglamento Interior de Trabajo y se le escucha. Cuando su responsabilidad quede establecida, porque la reconozca por escrito o porque se determine en ese procedimiento, cubre el costo conforme a la autorización que firmó con su inventario de herramientas y a la Ley Federal del Trabajo.

9.3. El importe a su cargo es el que la Empresa pagó en realidad por la reparación, la reposición o el deducible, sin incluir lo que cubra la aseguradora.

#### 10. Responsabilidades de la Empresa y las jefaturas

10.1. **Responsable de vehículos:** entregar, recibir y revisar los vehículos con los formatos de esta política; mantener vigentes documentos, seguros y mantenimiento; revisar las licencias; atender el mismo día las fallas que comprometan la seguridad, y poner en cada vehículo la guía en caso de accidente o robo.

10.2. **Jefaturas:** asignar vehículos solo a quien cumpla el apartado 2; programar rutas realizables y retirar de la conducción a quien avise que no puede conducir.

10.3. **Recursos Humanos:** llevar los procedimientos por daños, multas o incumplimientos.

[SI COMPLIANCE_VH_GPS = Sí]
#### 11. Localización de los vehículos

11.1. Los vehículos de la Empresa llevan un equipo de localización que registra su ubicación, recorrido, velocidad y encendido. No graba voz ni imagen. La Empresa no usa el teléfono de la persona para este fin.

11.2. Los datos se usan solo para: a) proteger a las personas y al vehículo, y recuperarlo en caso de robo; b) organizar rutas y servicios; c) programar el mantenimiento; y d) aclarar un accidente, una multa o un reporte concreto de uso indebido.

11.3. Durante la jornada los consultan solo quienes ocupan los puestos de {{COMPLIANCE_VH_GPS_CONSULTA}}. Fuera de la jornada, incluido el tiempo en que el vehículo esté guardado en un domicilio, solo se consultan por robo, emergencia, accidente, falta de devolución o un reporte concreto de uso indebido, y se registra quién consultó y por qué.

11.4. Los datos no sustituyen el registro de jornada ni acreditan por sí solos una falta. Si se usan en un procedimiento, la persona los conoce antes de ser escuchada.

11.5. Nadie desconecta, cubre ni altera el equipo de localización.

11.6. Los datos se conservan {{COMPLIANCE_VH_GPS_DIAS}} días y después se eliminan, salvo los que se necesiten para un accidente, una reclamación, un procedimiento o un requerimiento de autoridad, que se conservan hasta que concluya. Su tratamiento se explica en el aviso de privacidad para personas trabajadoras.
[FIN SI]

[SI COMPLIANCE_VH_PROPIO = Con autorización]
#### 12. Uso del vehículo propio para el trabajo

12.1. Nadie está obligado a usar su propio vehículo para el trabajo, salvo que lo haya acordado así en su contrato. Quien quiera hacerlo necesita la autorización previa del responsable de vehículos, que revisa la licencia, la tarjeta de circulación y un seguro vigente que cubra daños a terceros. La autorización termina cuando venza cualquiera de esos documentos.

12.2. La Empresa cubre los gastos del uso autorizado conforme a sus reglas de gastos de viaje.

12.3. A ese uso le aplican, en lo que corresponda, los apartados 2 y 5 y los pasos en caso de accidente o robo. La Empresa no instala equipos de localización en el vehículo ni consulta su ubicación.

12.4. El trayecto habitual entre el domicilio y el trabajo no requiere autorización y no se rige por esta política.
[FIN SI]

#### 13. Cumplimiento y datos

13.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo. También incumple quien ordene o permita conducir a una persona sin licencia vigente, bajo los efectos del alcohol o de drogas o que haya avisado fatiga, o usar un vehículo con una falla que comprometa la seguridad.[SI CANAL_DENUNCIAS ≠ vacío] Estos hechos pueden denunciarse por {{CANAL_DENUNCIAS}}.[FIN SI]

13.2. Los registros de licencias, entregas, revisiones, multas y accidentes los consultan la persona, su jefatura, el responsable de vehículos y Recursos Humanos, en lo que necesiten para sus funciones. Se conservan {{COMPLIANCE_VH_MESES_REGISTRO}} meses; los relacionados con una reclamación o un procedimiento, hasta que concluya.

#### 14. Capacitación, firma y revisión

14.1. Antes de conducir por primera vez un vehículo de la Empresa, y cuando la política cambie de forma relevante, la persona recibe información sobre los riesgos de la conducción y capacitación en manejo seguro y en qué hacer en un accidente.

14.2. Esta política se publica en la Plataforma y la firman quienes conduzcan y las jefaturas que asignen vehículos o programen viajes. Es obligatoria desde su firma. Cada nueva versión se comunica y se firma de nuevo.

14.3. La Empresa la revisa cuando cambien la Ley, el Reglamento Interior de Trabajo o el tipo de vehículos que usa, y después de un accidente grave.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}
{{FIRMA_SELLO_EMPRESA}}

---

[Notas de diseño, no se imprimen:
- Correspondencia con el RIT: 1.1, arts. 4 y 50; 2.4, evento D4 de permisos y licencias; 2.6, art. 82; 3.2, art. 44 e inventario de la carta responsiva; 3.3, art. 45 y conducta 19; 4.1, art. 50 y conducta 35; 6.2, arts. 48 y 56, último párrafo; 7.3, arts. 60.1 (c) y 62; 9, arts. 27 y 46 y FD-5; 13.1, conductas 14, 19, 20, 21, 26, 31, 35, 46, 47, 49, 50 y 59, según el caso.
- VH1: 4.2. VH2: 11. VH3: 8.3. VH4: 4.6 y 12.
- 2.5: cero alcohol es obligación legal en carga y pasajeros (Ley General de Movilidad y Seguridad Vial, art. 49, fr. XII, b) y regla de la Empresa en los demás vehículos. Un resultado bajo sin embriaguez no es la conducta 50; se valora como 21 o 47.
- 4.2: el texto no dice si el trayecto es tiempo de trabajo. Rige el Reglamento (la jornada empieza con el registro de entrada). Si la persona sale de su casa directamente a visitar a un cliente, registra la entrada en ese lugar.
- 7.2: la Empresa no promete fianzas ni defensa penal propia; solo lo que cubra la póliza.
- **Control interno de RH, 8.3 (no se menciona en ningún documento impreso, por instrucción del usuario):** el reintegro de una multa se formaliza en un acuerdo. Ningún importe de una multa se descuenta en nómina sin un acuerdo firmado con monto y número de pagos (RIT, art. 27; LFT, art. 110, fr. I). Si la persona no paga ni acuerda, RH valora la conducta y la recuperación con asesoría.
- 8.4: antes de aconsejar el pago provisional, RH confirma en la ley de la entidad que no se toma como aceptación de la multa. Las multas de 8.2 las impugna y paga la Empresa.
- 9.2: la autorización previa es la cláusula décima segunda de la carta responsiva; sin ella o sin valor de reposición en el inventario no hay descuento.
- 12.1: si el contrato pide vehículo propio, revisar antes el art. 132, fr. III, de la LFT.
- Antes de la firma no procede la conducta 21 por esta política (transitorio quinto). La conducta 35 sí, porque está en el catálogo.]

### VII.2 Entrega y devolución de vehículo asignado (COMP-VR)

**ENTREGA Y DEVOLUCIÓN DE VEHÍCULO ASIGNADO**

{{PATRON_RAZON_SOCIAL}}

**Persona que recibe**
Nombre: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Área: {{AREA}}
Licencia: tipo {{COMPLIANCE_VH_LICENCIA_TIPO}} · número {{COMPLIANCE_VH_LICENCIA_NUMERO}} · vence el {{COMPLIANCE_VH_LICENCIA_VENCE}}

**Vehículo**
Tipo, marca, modelo y año: {{COMPLIANCE_VH_DESCRIPCION}}
Placas: {{COMPLIANCE_VH_PLACAS}} · Número de identificación vehicular: {{COMPLIANCE_VH_NIV}}
Aseguradora: {{COMPLIANCE_VH_ASEGURADORA}} · Póliza: {{COMPLIANCE_VH_POLIZA}} · vence el {{COMPLIANCE_VH_POLIZA_VENCE}}

**Entrega**
Fecha y hora: {{COMPLIANCE_VR_ENTREGA_FECHA}} · Kilometraje: {{COMPLIANCE_VR_ENTREGA_KM}} · Combustible: {{COMPLIANCE_VR_ENTREGA_COMBUSTIBLE}}
Documentos y accesorios: ☐ Tarjeta de circulación ☐ Póliza ☐ Verificación ☐ Guía en caso de accidente o robo ☐ Llaves ☐ Llanta de refacción y herramienta ☐ Señales de emergencia ☐ Extintor ☐ Medio de pago de combustible ☐ Casco
Daños visibles al entregar: {{COMPLIANCE_VR_ENTREGA_DANOS}}
Fotografías: {{COMPLIANCE_VR_ENTREGA_FOTOS}}

**Guarda al terminar la jornada**
☐ En el lugar que indica la Empresa: {{COMPLIANCE_VR_GUARDA_LUGAR}}
☐ En el domicilio de la persona, autorizado por {{COMPLIANCE_VR_GUARDA_AUTORIZA}}[SI COMPLIANCE_VR_GUARDA_HASTA ≠ vacío], hasta el {{COMPLIANCE_VR_GUARDA_HASTA}}[FIN SI]

[SI COMPLIANCE_VH_GPS = Sí]
Este vehículo lleva un equipo de localización, que se usa en los términos de la política de vehículos y del aviso de privacidad.
[FIN SI]

Recibo el vehículo en el estado que se indica y soy responsable de su cuidado y custodia mientras lo tenga asignado. Notificaré el mismo día cualquier falla, desperfecto o faltante; de lo contrario, seré responsable en los términos de la política de vehículos. Pagaré las multas que se deban a mi forma de conducir y reintegraré a la Empresa las que ella pague.

Entrega por la Empresa: {{COMPLIANCE_VR_ENTREGA_POR}} · {{FIRMA_SELLO_EMPRESA}}
Recibe la persona trabajadora: {{FIRMA_SELLO_TRAB}}

**Devolución**
Fecha y hora: {{COMPLIANCE_VR_DEVOLUCION_FECHA}} · Kilometraje: {{COMPLIANCE_VR_DEVOLUCION_KM}}
Faltantes: {{COMPLIANCE_VR_DEVOLUCION_FALTANTES}}
Daños que no constaban al entregar: {{COMPLIANCE_VR_DEVOLUCION_DANOS}}
Fotografías: {{COMPLIANCE_VR_DEVOLUCION_FOTOS}}
Comentarios de la persona trabajadora: {{COMPLIANCE_VR_DEVOLUCION_COMENTARIOS}}

Recibe por la Empresa: {{COMPLIANCE_VR_DEVOLUCION_POR}} · {{FIRMA_SELLO_EMPRESA}}
Devuelve la persona trabajadora: {{FIRMA_SELLO_TRAB}}

[Notas de diseño, no se imprimen: no lleva autorización de descuento: la de daños está en la carta responsiva y la de multas se firma cuando ya hay importe (II.4). Al firmarse la entrega se propone la fila del inventario (descripción, placas y NIV como identificador, estado y valor de reposición). La devolución se firma en el mismo registro; la firma acredita el estado del vehículo, no un adeudo (9.2). Si hay daños nuevos, el sistema ofrece abrir FD-5 y muestra el plazo de un mes. En una entrega sin persona (incapacidad o abandono), la firma se sustituye por constancia de dos testigos.]

### VII.3 Guía en caso de accidente o robo (COMP-VG)

**EN CASO DE ACCIDENTE O ROBO**

Vehículo: {{COMPLIANCE_VH_DESCRIPCION}} · Placas: {{COMPLIANCE_VH_PLACAS}}

**Teléfonos**
Emergencias: 911
Aseguradora {{COMPLIANCE_VH_ASEGURADORA}}: {{COMPLIANCE_VH_ASEGURADORA_TELEFONO}} · Póliza: {{COMPLIANCE_VH_POLIZA}}
Responsable de vehículos: {{COMPLIANCE_VH_RESPONSABLE_TELEFONO}}

**Si hay un accidente**
1. Detente. Enciende las luces de emergencia y ponte a salvo.
2. ¿Hay personas lesionadas? Llama al 911. No las muevas, salvo que corran más peligro ahí.
3. Llama a la aseguradora y espera a su ajustador. No abandones el lugar.
4. Avisa a tu jefatura o al responsable de vehículos.
5. Toma fotos del lugar, de los vehículos, de las placas y de los daños. Anota nombres y teléfonos de conductores y testigos.
6. No firmes convenios, no entregues dinero y no aceptes la culpa. Con la autoridad, di la verdad; puedes pedir un abogado antes de declarar.

**Si te roban el vehículo**
1. No te resistas. Entrégalo.
2. Ponte a salvo y llama al 911.
3. Llama a la aseguradora y a la Empresa. Te acompañaremos a presentar la denuncia.

**Si el vehículo falla**
Detente en un lugar seguro, señala el sitio y avisa. No sigas si los frenos, la dirección, las llantas o las luces no funcionan bien.

[Notas de diseño, no se imprimen: una hoja, letra de 12 puntos o mayor, impresa para la guantera y disponible en el portal. Usa «tú» porque se lee bajo presión; es la única pieza con ese trato. Se genera de nuevo cuando cambian la póliza o los teléfonos. No lleva datos de la persona.]

### VII.4 Checklist de entrega y revisión de vehículo (COMP-VL)

**CHECKLIST DE ENTREGA Y REVISIÓN DE VEHÍCULO**

{{PATRON_RAZON_SOCIAL}}

Motivo: ☐ Entrega al iniciar los trabajos ☐ Revisión periódica de vehículo asignado
Vehículo: {{COMPLIANCE_VH_DESCRIPCION}} · Placas: {{COMPLIANCE_VH_PLACAS}}
Quien conduce: {{TRAB_NOMBRE}} · Puesto: {{PUESTO}} · Licencia vigente hasta el {{COMPLIANCE_VH_LICENCIA_VENCE}}
Trabajo o destino: {{COMPLIANCE_VL_TRABAJO}}

| Qué se verifica | Entrega o revisión | Devolución |
|---|---|---|
| Fecha y hora | {{COMPLIANCE_VL_FECHA}} | {{COMPLIANCE_VL_DEVOLUCION_FECHA}} |
| Kilometraje | {{COMPLIANCE_VL_KM}} | {{COMPLIANCE_VL_DEVOLUCION_KM}} |
| Nivel de combustible | {{COMPLIANCE_VL_COMBUSTIBLE}} | {{COMPLIANCE_VL_DEVOLUCION_COMBUSTIBLE}} |
| Seguro vigente y póliza a bordo | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Tarjeta de circulación, placas y verificación | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Llanta de refacción, gato y llave de cruz | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Señales de emergencia y extintor | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Guía en caso de accidente o robo | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Llantas en buen estado | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Frenos y dirección responden bien | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Luces, limpiaparabrisas y claxon | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Espejos, cristales y cinturones | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Sin fugas ni testigos encendidos en el tablero | ☐ Sí ☐ No | ☐ Sí ☐ No |
| Limpio y sin objetos personales | ☐ Sí ☐ No | ☐ Sí ☐ No |

Golpes, rayones, fallas o faltantes al entregar o revisar: {{COMPLIANCE_VL_ESTADO}}
Golpes, rayones, fallas o faltantes al devolver: {{COMPLIANCE_VL_DEVOLUCION_ESTADO}}
Fotografías: {{COMPLIANCE_VL_FOTOS}}
Resultado: ☐ Puede circular ☐ No circula hasta que se corrija: {{COMPLIANCE_VL_PENDIENTE}}

Revisé el vehículo y su estado es el que se indica. Notificaré el mismo día cualquier falla, desperfecto o faltante; de lo contrario, seré responsable en los términos de la política de vehículos. Pagaré las multas que se deban a mi forma de conducir y reintegraré a la Empresa las que ella pague.

**Entrega o revisión** · Por la Empresa: {{COMPLIANCE_VL_ENTREGA_POR}} · {{FIRMA_SELLO_EMPRESA}} · Quien conduce: {{FIRMA_SELLO_TRAB}}
**Devolución** · Por la Empresa: {{COMPLIANCE_VL_DEVOLUCION_POR}} · {{FIRMA_SELLO_EMPRESA}} · Quien conduce: {{FIRMA_SELLO_TRAB}}

[Notas de diseño, no se imprimen: se llena en el celular o impreso. En una revisión periódica no se usa la columna de devolución. «No» en seguro, llantas, frenos, dirección, luces o cinturones marca «No circula». El estado al devolver se propone como estado inicial de la siguiente entrega, y quien recibe lo confirma o lo corrige. En motocicleta se sustituyen refacción, cristales y cinturones por casco y cadena.]

---

## VIII. Impacto en el sistema

Ninguna existe en el diccionario v1.31, salvo las que se indican. Pedidas a Axia Plataforma (PL-20).

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| VEHICULOS_ASIGNADOS (existente, Axia RH) | Empresa | Sí/No | — | Generación de COMP-VH, COMP-VR, COMP-VL y COMP-VG |
| COMPLIANCE_PF_AUTOTRANSPORTE (existente, pedida en PL-18) | Configuración propia | Sí/No | — | 2.1 a) y 5.5 |
| COMPLIANCE_VH_RESPONSABLE, COMPLIANCE_VH_RESPONSABLE_TELEFONO | Configuración propia de Axia Compliance | Puesto del organigrama; teléfono | Obligatorias | 1.3; COMP-VG |
| COMPLIANCE_VH_GPS | Configuración propia | Sí/No | Sin valor por omisión. Con Sí, exige el aviso de privacidad ajustado y puesto a disposición (C15) | 11; línea de COMP-VR |
| COMPLIANCE_VH_GPS_CONSULTA | Configuración propia | Lista de puestos | Obligatoria con GPS = Sí; ayuda: los menos posibles | 11.3 |
| COMPLIANCE_VH_GPS_DIAS | Configuración propia | Entero, días | De 30 a 180; por omisión, 90 | 11.6 |
| COMPLIANCE_VH_PROPIO | Configuración propia | No se permite · Con autorización | Por omisión, No se permite | 1.2, 4.6 y 12 |
| COMPLIANCE_VH_MESES_REGISTRO | Configuración propia | Entero, meses | De 24 a 60; por omisión, 24 (mínimo de la NOM-087 para la bitácora) | 13.2; tabla de conservación |
| COMPLIANCE_VH_VERSION, COMPLIANCE_VH_FECHA | Configuración propia | Texto y fecha | La fecha se fija antes de firmar (`modelos/Carátula de las políticas.md`, regla 3.2) | Carátula y encabezado |
| COMPLIANCE_VH_APARTADOS_CAMBIADOS | Evento, por versión | Lista de apartados | La llena el sistema | Historial de cambios de la carátula |
| Catálogo de vehículos: COMPLIANCE_VH_DESCRIPCION, _PLACAS, _NIV, _ASEGURADORA, _ASEGURADORA_TELEFONO, _POLIZA, _POLIZA_VENCE | Configuración propia, por vehículo | Texto y fecha | Póliza vencida: el vehículo no puede asignarse ni registrar salidas; aviso a 30 días | COMP-VR y COMP-VG |
| COMPLIANCE_VH_LICENCIA_TIPO, _NUMERO, _VENCE | Por persona | Texto y fecha | Vencida: bloquea la asignación y ofrece abrir D4; avisos a 60 y 30 días | 2.2; COMP-VR |
| COMPLIANCE_VR_* (los campos de VII.2) | Evento, por entrega | Fecha, entero, texto, archivos | Devolución no anterior a la entrega; kilometraje no menor | COMP-VR |
| COMPLIANCE_VL_* (los campos de VII.4) | Evento, por entrega o revisión | Motivo, fechas, enteros, casillas, texto y fotografías | Bloqueado sin licencia vigente, política firmada o póliza vigente; devolución no anterior a la entrega; kilometraje no menor | COMP-VL; 3.1 a 3.3 |
| COMPLIANCE_VH_REVISION_MESES | Configuración propia | Entero, meses | De 1 a 12; puede quedar vacía (sin recordatorio). No se imprime | Recordatorio al responsable para la revisión periódica (3.2) |
| COMPLIANCE_VH_FALLA, COMPLIANCE_VH_MULTA, COMPLIANCE_VH_SINIESTRO | Evento | Campos cerrados y evidencia | Multa: propone quién conducía según la asignación o el checklist; plazo de cinco días hábiles. Siniestro: sin datos de salud; con lesión, abre INC-1 | 6, 7 y 8 |

**Reglas:** (1) falla que compromete la seguridad: el vehículo queda bloqueado hasta el alta del responsable; (2) daño o multa por recuperar: alerta a RH a los 10 y 20 días del mes de prescripción; (3) el descuento solo se genera desde FD-5, FD-3 o el acuerdo de pago de la multa, nunca desde el registro; (4) al terminar la relación, el vehículo pendiente aparece en el acta de devolución de herramientas.

---

## IX. Encargos (escritos el 22/12/2026: RH-22, PL-20, CYA-9 y aviso a Axia NOMs)

- **Axia RH:** (a) alta de COMP-VH en el registro de políticas, con firma solo de quienes conducen y de las jefaturas que asignan o programan; (b) **C15**, aviso de privacidad: con COMPLIANCE_VH_GPS = Sí, agregar en 2 g) «y, cuando conduzca un vehículo de la Empresa con equipo de localización, la ubicación, el recorrido y la velocidad del vehículo, para la seguridad de las personas y del vehículo, la organización de rutas, su mantenimiento y la aclaración de accidentes, multas o reportes de uso indebido, en los términos de la política de vehículos», y limitar la frase «No se realiza seguimiento continuo» al dispositivo de registro de jornada; ajustar en congruencia los apartados 3 y 5; (c) inventario: tomar de COMP-VR la fila del vehículo; (d) acuerdo de descuento con origen «Multa de tránsito reconocida» (VH3); (e) D4: ofrecerlo cuando venza la licencia de quien conduce. El RIT no cambia.
- **Axia Plataforma:** variables y registros de VIII, avisos de vencimiento, catálogo de vehículos y filas de conservación.
- **Axia CYA:** curso de manejo seguro y actuación en accidentes para quienes conducen (Reglamento Federal de Seguridad y Salud en el Trabajo, art. 23, frs. VIII y IX), unido al de fatiga (CYA-8) para no duplicar; guía breve para jefaturas sobre 5.2 y 10.2.
- **Axia NOMs (aviso):** la política como medida preventiva de la conducción en el diagnóstico de la NOM-030.
- **Hilo siguiente:** viáticos hereda 6.5 y 12.2 (gastos del vehículo propio).

---

## X. Decisiones

| # | Decisión | Opciones | Recomendación | Estado |
|---|---|---|---|---|
| VH1 | Uso personal y guarda nocturna | **A.** Solo trabajo; guarda en el domicilio únicamente con autorización escrita, y el trayecto directo permitido · **B.** Permitir uso personal limitado | **A.** Coincide con el RIT. B exige cambiarlo, puede convertir el vehículo en prestación en especie que integra el salario (LFT, arts. 84 y 102) y deja a la Empresa expuesta por accidentes ajenos al trabajo | **Aprobada por el usuario (22/12/2026):** A |
| VH2 | GPS | **A.** Cada empresa decide si lo usa; si lo usa, con las reglas del apartado 11 y el aviso de privacidad ajustado · **B.** Sin GPS en el modelo | **A.** Muchos clientes ya lo tienen; sin reglas, sus datos son impugnables | **Aprobada por el usuario (22/12/2026):** A |
| VH3 | Multas por la forma de conducir | **A.** Corresponden a quien conducía: pago directo o acuerdo por escrito; sin acuerdo no hay descuento · **B.** Las paga siempre la Empresa y solo se atiende la conducta | **A.** Conserva el incentivo y evita el descuento automático. Riesgo residual en II.3 | **Decidida por el usuario (22/12/2026, tarjeta):** A. El texto no dice que sin acuerdo no hay descuento (usuario, mismo día) |
| VH4 | Vehículo propio para el trabajo | **A.** Cada empresa elige: no se permite (por omisión) o con autorización, licencia y seguro verificados · **B.** Prohibirlo siempre | **A.** Hay clientes con personal de ventas que lo usa; callarlo no quita la responsabilidad | **Aprobada por el usuario (22/12/2026):** A |

**Criterio de diseño, sin tarjeta:** firman solo quienes conducen y sus jefaturas (como la firma de H6), no todo el personal.

---

## XI. Pendientes de validación

- Criterios judiciales sobre multas de tránsito y art. 110, sobre el automóvil como parte del salario y sobre la prueba de GPS: el buscador del Semanario Judicial no respondió a la consulta automatizada y la búsqueda general no arrojó criterios mexicanos. Las lecturas de este corte son del texto legal.
- Pago provisional e impugnación de multas de tránsito (8.4): confirmado en materia federal para la devolución; no localicé una fuente oficial que lo resuelva para todas las entidades. Por eso el texto remite a «la ley aplicable».
- Código civil, código penal y reglamento de tránsito de la entidad de cada cliente.
- Seguro obligatorio en vías locales: depende de cada entidad.
- Reglamento de la LFPDPPP de 2025: vigilar su publicación.
- Estado del PROY-NOM-087-SICT-2-2024 (hilo 10: sin versión definitiva localizada).
- Clientes con VEHICULOS_ASIGNADOS = No cuyo personal usa vehículo propio: hoy no generarían esta política, conforme al mapa. Si VH4 queda en la opción A, conviene valorar que también se genere con COMPLIANCE_VH_PROPIO = Con autorización.
- Cada cliente: condiciones y exclusiones de su póliza (asistencia legal, alcohol, licencia, conductores autorizados).
