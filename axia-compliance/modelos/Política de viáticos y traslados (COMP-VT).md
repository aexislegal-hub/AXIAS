# Política de viáticos y traslados (COMP-VT)

Hilo 12 de Axia Compliance (políticas organizacionales), con autorización del Cerebro de Axia Compliance · 22/12/2026 · Versión 1.0 · Estado: **vigente con la fusión del PR 131, en la que el usuario da su revisión final**.

**Origen:** corte 4, versión final, del hilo 12, sección VII.1 (`axia-compliance/cortes/Corte - Política de viáticos y traslados.md`, PR 131). El análisis, los escenarios, el impacto en el sistema y las decisiones VT1 a VT5 siguen en el corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes no se imprimen. Si se omiten apartados o numerales condicionados, el sistema renumera los siguientes y ajusta las remisiones. Los nombres de variables nuevas están pedidos a Axia Plataforma (encargo del 22/12/2026, PL-21) y pueden cambiar al registrarse.

**Acuse:** firma solo de quienes viajan o se trasladan por trabajo y de las jefaturas que lo autorizan, versión por versión. Es obligatoria desde la firma. **Folio:** sin folio; se controla por versión y acuse. **Formato:** COMP-VC (autorización y comprobación de gastos de viaje). **Capacitación:** ninguna.

---

[Condición de generación, no se imprime: COMPLIANCE_VT_ACTIVA = Sí.]

[Carátula, encabezado y pie: `modelos/Carátula de las políticas.md`. El texto que sigue empieza en la página 2.
- Título: Política de viáticos y traslados
- Clave: COMP-VT
- Versión: {{COMPLIANCE_VT_VERSION}} · Vigente desde: {{COMPLIANCE_VT_FECHA}}
- Aplica a: Quienes viajan o se trasladan por encargo de la Empresa y las jefaturas que lo autorizan]

#### 1. Para qué sirve y a quién aplica

1.1. Esta política establece cómo se autorizan, se pagan y se comprueban los gastos de los viajes y traslados de trabajo. Desarrolla el Reglamento Interior de Trabajo y no lo modifica.

1.2. Aplica a las personas trabajadoras que viajen o se trasladen por encargo de la Empresa y a las jefaturas que lo autoricen.

1.3. Para esta política:

- **Traslado** es el recorrido que la Empresa ordena durante la jornada entre el centro de trabajo, las instalaciones de un cliente u otro lugar, sin pasar la noche fuera.
- **Viaje** es la salida a otra localidad que la Empresa encomienda por un tiempo determinado, con o sin pernocta.
- **Viáticos** son los recursos que la Empresa paga, anticipa o reembolsa para cubrir los gastos autorizados de un viaje o traslado. No remuneran el trabajo ni se entregan por días en que no se viaja.
- **Responsable de gastos de viaje** es quien ocupa el puesto de {{COMPLIANCE_VT_RESPONSABLE}}. Entrega los recursos para viajar, revisa las comprobaciones y tramita los reembolsos.

1.4. El trayecto habitual entre el domicilio y el lugar donde la persona presta normalmente sus servicios no es un viaje ni un traslado.[SI REPSE_EMPRESA = Sí] Ese lugar es la instalación del cliente cuando la persona está asignada a ella.[FIN SI]

[SI HIBRIDO_APOYO_MODO = Reembolso]
1.5. Los gastos de los días en casa cuyo reembolso prevea el contrato se comprueban y se reembolsan con las reglas del apartado 7, cada mes.
[FIN SI]

#### 2. Autorización

2.1. Todo viaje se autoriza antes de la salida, en la Plataforma o en el formato de autorización y comprobación de gastos de viaje. La autorización indica el motivo, el lugar, las fechas, el transporte, el hospedaje, el presupuesto y la forma de pago.

2.2. Autoriza la jefatura de quien viaja. Los gastos que excedan los límites del anexo[SI COMPLIANCE_VT_EXTRANJERO = Sí] y los viajes al extranjero[FIN SI] requieren además la autorización de {{COMPLIANCE_VT_AUTORIZA_PUESTO}}. Nadie autoriza sus propios gastos.

2.3. Para un traslado basta la instrucción de la jefatura o la orden de servicio.

2.4. La Empresa comunica los viajes con pernocta con al menos {{COMPLIANCE_VT_DIAS_AVISO}} días hábiles de anticipación, salvo urgencia. Quien tenga un impedimento por salud, por el cuidado de su familia o por otra causa lo comunica de inmediato a su jefatura, que valora cambiar la fecha o a la persona. No se piden detalles médicos.

2.5. En una urgencia, la autorización puede darse por mensaje y se registra a más tardar el día hábil siguiente.

2.6. Si el viaje se cancela, la persona devuelve los recursos que recibió dentro de los tres días hábiles siguientes. Los cargos por la cancelación los paga la Empresa, salvo que se deba a una causa personal no justificada.

#### 3. Gastos que se cubren

3.1. La Empresa cubre, hasta los límites del anexo, los gastos necesarios de:

a) transporte al lugar del trabajo y dentro de él, casetas, estacionamiento y equipaje que el trabajo requiera;

b) hospedaje, cuando sea necesario pasar la noche fuera;

c) alimentos durante los viajes. En los traslados se cubren solo si la jefatura los autoriza;

d) lavandería, en viajes de más de cinco noches; y

e) otros gastos indispensables para el trabajo que se hayan autorizado.

3.2. Se paga lo que en realidad se gastó, con comprobante. El límite del anexo es un máximo, no una cantidad fija que se entregue por día.

3.3. Se elige la opción más económica que sea segura y permita cumplir con el trabajo y los descansos. Siempre que sea posible, la Empresa contrata y paga directamente los boletos y el hospedaje.

3.4. Si no hay opciones dentro del límite, la persona pide autorización antes de gastar. Si no puede hacerlo, lo explica en la comprobación.

3.5. No se cubren:

a) bebidas alcohólicas, entretenimiento, compras personales ni gastos de acompañantes;

b) mejoras de asiento, habitación o vehículo sin autorización;

c) propinas mayores al {{COMPLIANCE_VT_PROPINA_MAX}} % del consumo o que no consten en el comprobante o en el voucher; y

d) multas, salvo las que correspondan a la Empresa.

3.6. Quien prolongue su estancia por motivos personales lo acuerda antes con su jefatura y paga los gastos adicionales.

3.7. Las comidas y atenciones a clientes o proveedores no son viáticos y siguen la política de integridad y anticorrupción. Con recursos del viaje nunca se invita ni se entrega nada a una autoridad.

#### 4. Transporte y hospedaje

4.1. Se usan los medios de transporte autorizados. Los taxis se piden por aplicación, en sitios establecidos o en los servicios autorizados de terminales y aeropuertos.

[SI VEHICULOS_ASIGNADOS = Sí]
4.2. El uso de vehículos de la Empresa o rentados para el viaje se rige por la política de vehículos.
[FIN SI]

[SI COMPLIANCE_VH_PROPIO = Con autorización]
4.3. Quien tenga autorizado el uso de su propio vehículo recibe la tarifa por kilómetro del anexo, que cubre el combustible y el uso del vehículo, por la ruta autorizada. Las casetas y el estacionamiento se pagan aparte. La persona entrega los comprobantes fiscales del combustible.
[FIN SI]

[SI COMPLIANCE_VH_PROPIO ≠ Con autorización]
4.3. Los viajes y traslados no se hacen en el vehículo propio.
[FIN SI]

4.4. El hospedaje se contrata en un establecimiento formal, limpio y seguro. La habitación es individual. Dos personas pueden compartirla, en camas separadas, si ambas lo aceptan por escrito. Una jefatura no comparte habitación con una persona a su cargo.

#### 5. Tiempo de viaje

5.1. Las jefaturas programan los viajes y traslados dentro de la jornada siempre que sea posible, con tiempo suficiente para llegar con seguridad y para que la persona descanse antes de su siguiente jornada.

5.2. El tiempo de los traslados y viajes que se hacen durante la jornada es tiempo de trabajo.[SI REPSE_EMPRESA = Sí] El traslado ordenado entre la Empresa y un cliente, o entre clientes, que obligue a prolongar la jornada se rige por el Reglamento Interior de Trabajo.[FIN SI]

5.3. El tiempo que la persona viaja como pasajera fuera de su jornada no forma parte de ella ni es tiempo extraordinario. Durante ese trayecto la persona dispone libremente de su tiempo: no trabaja ni tiene que atender llamadas, mensajes o instrucciones de trabajo. Si la Empresa le encarga conducir o trabajar en ese tiempo, la jefatura lo autoriza antes con la orden que el Reglamento Interior de Trabajo prevé para las horas extra.

5.4. El descanso en el hospedaje, las comidas y el tiempo libre durante el viaje no forman parte de la jornada, salvo que la Empresa encargue un trabajo en ese tiempo.

5.5. Durante el viaje, la persona registra su entrada al empezar a trabajar en el lugar de destino y su salida al terminar, conforme a la política de registro de jornada. Si viaja durante su jornada, registra la entrada a su hora habitual. La conducción, las pausas y el descanso entre jornadas se rigen por la política de prevención de la fatiga.

#### 6. Formas de pago

6.1. La autorización indica cómo se paga cada gasto. Las formas de pago son:

- pago directo de la Empresa al proveedor;

[SI COMPLIANCE_VT_TARJETA = Sí]
- tarjeta para viáticos de la Empresa;
[FIN SI]

[SI COMPLIANCE_VT_ANTICIPO = Sí]
- anticipo que la Empresa deposita a la persona;
[FIN SI]

- pago de la persona con sus propios recursos, que la Empresa le reembolsa.

6.2. Los recursos para el viaje están disponibles a más tardar el día hábil anterior a la salida, según el presupuesto autorizado. Todo depósito para gastos de viaje se identifica por separado del salario.

6.3. Los gastos se pagan con tarjeta o transferencia siempre que el lugar lo permita. El combustible y los pagos que excedan el importe que fija la ley fiscal nunca se pagan en efectivo.

6.4. Mientras una persona tenga una comprobación vencida no se le entregan más recursos para viajar. Si debe hacerlo, la Empresa paga directamente los gastos indispensables.

[SI COMPLIANCE_VT_TARJETA = Sí]
6.5. **Uso de la tarjeta.** La Empresa entrega la tarjeta con acuse e informa su límite. Solo la usa la persona a cuyo cargo está, que no la presta ni comparte su NIP o sus claves. Se usa únicamente para los gastos autorizados del viaje, nunca para gastos personales. Para retirar efectivo se necesita autorización previa.

6.6. **Cargos.** Cada cargo se comprueba conforme al apartado 7, aunque la Empresa ya lo haya pagado. Si la persona hace un cargo personal por error, lo avisa el mismo día y reintegra el importe dentro de los tres días hábiles siguientes. Si advierte un cargo que no reconoce, lo avisa de inmediato para que la Empresa lo aclare con el banco.

6.7. **Robo, extravío o clonación.** La persona llama de inmediato al número de bloqueo que recibió con la tarjeta y avisa al responsable de gastos de viaje el mismo día.

6.8. **Devolución.** La tarjeta se devuelve al terminar el viaje, si se entregó solo para él, cuando la Empresa la solicite y, a más tardar, el último día que la persona labore. La Empresa puede bloquearla o cambiar su límite en cualquier momento.
[FIN SI]

#### 7. Comprobación y reembolso

7.1. Dentro de los {{COMPLIANCE_VT_DIAS_COMPROBACION}} días hábiles siguientes a su regreso, la persona presenta en la Plataforma la relación de sus gastos con los comprobantes. Los gastos de traslados se comprueban juntos, una vez por semana.

7.2. Los comprobantes son fiscales y se expiden con los datos de la Empresa, que esta proporciona antes de la salida. La persona pide la factura al pagar o dentro del plazo que indique el establecimiento.

7.3. Cuando en el lugar no haya quien expida un comprobante fiscal, la persona registra la fecha, el lugar, el concepto y el importe, con la evidencia que tenga, como un recibo simple o una fotografía. Se acepta hasta el límite que fija la ley fiscal. El hospedaje y los boletos de avión siempre requieren comprobante.

7.4. En el mismo plazo, la persona deposita a la cuenta de la Empresa los importes que no comprobó o que usó en gastos no autorizados[SI COMPLIANCE_VT_TARJETA = Sí], incluidos los cargos a la tarjeta[FIN SI][SI COMPLIANCE_VT_ANTICIPO = Sí], y la parte del anticipo que no gastó[FIN SI].

7.5. El responsable de gastos de viaje revisa la comprobación dentro de los {{COMPLIANCE_VT_DIAS_REVISION}} días hábiles siguientes. Si rechaza un gasto o necesita una aclaración, explica la razón y da tres días hábiles para responder o corregir.

7.6. Los gastos autorizados que la persona pagó con sus propios recursos se le reembolsan por transferencia dentro de los {{COMPLIANCE_VT_DIAS_REEMBOLSO}} días hábiles siguientes a la aprobación, por separado del salario.

7.7. Quien no pueda comprobar en plazo lo avisa antes de que venza y explica la causa. La comprobación que se entrega tarde se paga en el siguiente ciclo de reembolsos.

7.8. Presentar comprobantes falsos, alterados, ajenos o de gastos que no se hicieron, o cobrar dos veces el mismo gasto, puede ser una falta de probidad conforme al Reglamento Interior de Trabajo.

#### 8. Seguridad y emergencias

8.1. Antes de autorizar un viaje, la jefatura revisa que la ruta, el horario y el lugar sean seguros. Quien advierta un peligro en el camino se detiene en un lugar seguro y avisa. Retrasar o suspender el trayecto por esa causa no es una falta.

8.2. En caso de accidente, enfermedad o delito durante el viaje, la persona llama al 911 si lo necesita y avisa a su jefatura en cuanto pueda. La Empresa cubre el hospedaje, los alimentos y el transporte adicionales que se requieran para que regrese. Los accidentes de trabajo se atienden conforme al Reglamento Interior de Trabajo.

8.3. El robo o la pérdida del dinero[SI COMPLIANCE_VT_TARJETA = Sí], de la tarjeta[FIN SI] o de los comprobantes se avisa el mismo día. Ante un robo con violencia nadie se resiste, y la persona no responde de lo robado.

8.4. Durante los viajes rigen las reglas de conducta de la Empresa y el protocolo contra la discriminación, la violencia y el acoso u hostigamiento sexual, también en el transporte y el hospedaje y en el trato con clientes.

[SI COMPLIANCE_VT_EXTRANJERO = Sí]
#### 9. Viajes al extranjero

9.1. La Empresa cubre además la visa y los permisos que exija el viaje, un seguro médico de viaje y el regreso a México. La persona cuenta con pasaporte vigente.

9.2. Los gastos se comprueban con los documentos que se expidan en cada país. Se convierten a pesos con el tipo de cambio del cargo en la tarjeta o, si se pagó en efectivo, con el oficial del día del gasto.
[FIN SI]

#### 10. Responsabilidades

10.1. **Personas trabajadoras:** gastar con cuidado, pedir los comprobantes, comprobar en plazo y devolver lo que no corresponda.

10.2. **Jefaturas:** autorizar solo viajes necesarios, con fechas y presupuestos realizables, y confirmar que el trabajo se realizó.

10.3. **Responsable de gastos de viaje:** entregar los recursos y reembolsos en plazo, revisar los comprobantes y avisar a Recursos Humanos de las comprobaciones vencidas el día hábil siguiente a su vencimiento.

#### 11. Cumplimiento y datos

11.1. El incumplimiento de esta política se atiende conforme al Reglamento Interior de Trabajo. También incumple quien pida o autorice comprobantes de gastos que no se hicieron.[SI CANAL_DENUNCIAS ≠ vacío] Estos hechos pueden denunciarse por {{CANAL_DENUNCIAS}}.[FIN SI]

11.2. Las autorizaciones, itinerarios y comprobantes los consultan la persona, su jefatura, el responsable de gastos de viaje, Recursos Humanos y el área contable, en lo que necesiten para sus funciones. Se conservan {{PAGO_CONSERVACION_ANIOS}} años desde el cierre fiscal del ejercicio; los relacionados con un procedimiento o una reclamación, hasta que concluya.

#### 12. Límites, firma y revisión

12.1. La Empresa revisa los límites del anexo cada año y los actualiza cuando los precios lo requieran. El cambio se comunica en la Plataforma antes de aplicarse y no afecta los viajes ya autorizados.

12.2. Esta política se publica en la Plataforma y la firman, antes de su primer viaje o traslado, quienes viajen o se trasladen por trabajo, y las jefaturas que los autoricen. Es obligatoria desde su firma. Cada nueva versión se comunica y se firma de nuevo; el cambio de los límites del anexo solo se comunica.

12.3. La Empresa la revisa cuando cambien la Ley, las disposiciones fiscales o el Reglamento Interior de Trabajo.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}

{{PATRON_RAZON_SOCIAL}}
{{REP_NOMBRE}}
{{FIRMA_SELLO_EMPRESA}}

#### Anexo. Límites de gasto

Vigentes desde el {{COMPLIANCE_VT_LIMITES_FECHA}}. Importes máximos por persona, en pesos y con impuestos incluidos.

| Concepto | Límite |
|---|---|
| Alimentos, por día | {{COMPLIANCE_VT_ALIMENTOS_DIA}} |
| Hospedaje, por noche | {{COMPLIANCE_VT_HOSPEDAJE_NOCHE}} |
| [SI COMPLIANCE_VT_CIUDADES_ALTAS ≠ vacío] Hospedaje, por noche, en {{COMPLIANCE_VT_CIUDADES_ALTAS}} | {{COMPLIANCE_VT_HOSPEDAJE_NOCHE_ALTA}} [FIN SI] |
| Transporte dentro de la localidad, por día | {{COMPLIANCE_VT_TRANSPORTE_DIA}} |
| Lavandería, por semana | {{COMPLIANCE_VT_LAVANDERIA_SEMANA}} |
| [SI COMPLIANCE_VH_PROPIO = Con autorización] Vehículo propio, por kilómetro | {{COMPLIANCE_VT_TARIFA_KM}} [FIN SI] |
| [SI COMPLIANCE_VT_EXTRANJERO = Sí] Alimentos en el extranjero, por día | {{COMPLIANCE_VT_ALIMENTOS_DIA_EXT}} [FIN SI] |
| [SI COMPLIANCE_VT_EXTRANJERO = Sí] Hospedaje en el extranjero, por noche | {{COMPLIANCE_VT_HOSPEDAJE_NOCHE_EXT}} [FIN SI] |

---

[Notas de diseño, no se imprimen:
- Correspondencia con el RIT: 1.1, art. 4; 1.4, art. 9, numerales 1 y 2; 3.1, art. 9, numeral 5; 5.2 y 5.3, arts. 9, numerales 3 y 4, 17 y 18; 7.4, arts. 27 y 28; 11.1, conductas 5, 14, 19, 21, 26, 35 y 59, según el caso.
- VT1: condición de generación. VT2: 3.2 y 7. VT3: 5.3. VT4: 6.4, 7.4 y 7.7. Tarjeta: 6.5 a 6.8. VT5: 4.4.
- **Control interno de RH, 7.4 (no se menciona en ningún documento impreso, conforme al criterio que el usuario fijó para las multas en COMP-VH):** ningún anticipo ni cargo a la tarjeta pendiente se descuenta en nómina sin un acuerdo firmado con el importe y el número de pagos (RIT, art. 27; LFT, art. 110, fr. I). El mes para descontar o disciplinar corre desde el día siguiente a la fecha límite de COMP-VC.
- 2.6: los cargos por cancelar solo se recuperan si se acredita que la causa fue personal y no justificada, después de escuchar a la persona y con el mismo acuerdo.
- 3.2: no ofrecer «por excepción» una cantidad diaria sin comprobantes. Si un cliente la quiere, la paga como salario.
- 4.3: la tarifa puede superar lo que la LISR deja deducir (Reglamento, art. 58). La diferencia, y si es ingreso de la persona, las define el contador.
- 5.3 y 5.4: si la Empresa exige permanecer disponible, ese tiempo puede ser jornada. RH instruye a las jefaturas para que no envíen trabajo a quien viaja fuera de su horario.
- 6.1: con tarjeta y anticipo en No, la persona financia el viaje. El sistema lo advierte a la Empresa: es defendible en gastos menores, no en un viaje con hospedaje.
- 6.5: la tarjeta permanente se agrega al inventario de herramientas de la carta responsiva; la de un solo viaje se entrega con COMP-VC. El combustible con el medio de pago del vehículo sigue COMP-VH.
- 6.7: los cargos posteriores al aviso no se le atribuyen a la persona.
- 5.3: no aplica al chofer ni a quien conduce por turnos; esas horas son trabajo y cuentan para el máximo diario.
- 7.7: el texto no dice que el derecho al reembolso se pierda, porque no se pierde.
- Traslados dentro de la franja de 50 km: se pagan igual; no son deducibles como viáticos.
- Antes de la firma no procede la conducta 21 por esta política.]
