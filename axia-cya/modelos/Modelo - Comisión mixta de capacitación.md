# Modelo - Comisión Mixta de Capacitación, Adiestramiento y Productividad

Línea: Axia CYA (módulo 1, Comisión mixta). Versión 1.2 del 25/12/2026: agrega a las Bases los Apéndices 1 (diagrama) y 2 (documentos de referencia), **aprobados por el usuario el 25/12/2026**; el texto de las Bases no cambia (ver «Cambios de la versión 1.2» al final). Versión 1.1 del 07/12/2026: aplica las decisiones del registro posteriores a la aprobación. Cerrado: aprobado por el usuario el 06/12/2026; cambios de la versión 1.1 aprobados el 07/12/2026. Sustituye la redacción del documento de trabajo del 24-26/10/2026 («Comisión Mixta de Capacitación, Adiestramiento y Productividad — Revisión y modelo maestro»), que queda como antecedente.

Convenciones: variables en MAYÚSCULAS_CON_GUION_BAJO y, dentro del texto, entre llaves dobles: {{VARIABLE}}. Texto condicional: [SI condición] … [FIN SI]. Las marcas nunca se imprimen. «la Empresa»; «las personas trabajadoras» en plural y minúscula; denominación legal de la comisión. Los documentos que recibe el cliente no llevan marca del sistema. Arial 12. Cuerpo del texto justificado; títulos, subtítulos, tablas y bloques de firma conservan su alineación.

---

## 0. Notas para el sistema (no se imprimen)

**Activación.** [SI PLANTILLA_NUM > 50 O MOD_PRUEBA = Sí] se generan los documentos de este modelo.

**Leyenda en la configuración:** «La Comisión Mixta de Capacitación, Adiestramiento y Productividad es obligatoria cuando la Empresa tiene más de 50 personas trabajadoras o cuando usa periodo de prueba o capacitación inicial.» Debajo, el estado: «Obligatoria para su empresa»; [SI no es obligatoria Y PLANTILLA_NUM > CMPCA_PLANTILLA_RECOMENDADA] «Recomendada para su empresa», con la opción de integrarla de forma voluntaria [FIN SI]; en los demás casos, «No obligatoria para su empresa». Una Comisión voluntaria sigue la Base 19.

**Cruce del umbral de 50 personas (contradicción 7 del mapa).**
- Si PLANTILLA_NUM pasa de 50 o MOD_PRUEBA cambia a Sí y no hay Comisión integrada, el sistema alerta a Recursos Humanos y fija un plazo de {{CMPCA_PLAZO_INTEGRACION_DIAS}} días hábiles para integrarla. La alerta se repite hasta que se registre el acta de integración e instalación.
- Si PLANTILLA_NUM baja a 50 o menos y MOD_PRUEBA = No, la Comisión integrada no se disuelve sola: continúa hasta que termine el periodo del cargo de sus integrantes (Base 19). Al renovarse, el sistema pregunta si la Empresa la conserva de forma voluntaria.
- Mientras exista la Comisión, la opinión del art. 39-A/39-B (Base 14) se pide aunque la plantilla sea de 50 o menos.
- Los documentos de este modelo solo están disponibles para clientes que contratan Axia CYA. Si un cliente de Axia RH usa periodo de prueba o capacitación inicial (MOD_PRUEBA = Sí) sin Axia CYA, no tendrá el F-2; el módulo 4 de Axia RH procede con «Continuar sin requisitos». Decisión comercial del usuario (06/12/2026): se presenta como argumento de venta de Axia CYA.

**Documentos del modelo.**

| Núm. | Documento | Se genera cuando |
| --- | --- | --- |
| 1 | Oficio al sindicato | SINDICATO = Sí |
| 2 | Acta de integración e instalación con Bases de Funcionamiento (Anexo Único) | Siempre que se active el modelo |
| F-1 | Acta de sesión | Cada sesión |
| F-2 | Opinión sobre el periodo de prueba o de capacitación inicial | Con los documentos de terminación al vencer el periodo |
| F-3 | Acuerdo de firma digitalizada de constancias | CMPCA_FIRMA_DC3 = Digitalizada |
| F-4 | Acta de sustitución de integrante | Al presentarse una causa de la Base 6 |
| F-5 | Informe anual de actividades | Cada doce meses desde la instalación |

Sin sindicato no hay convocatoria, constancia ni acta de elección propias (criterio común del 02/11/2026). Por omisión, las personas trabajadoras designan a su representación y el acta de instalación lo hace constar. Si DESIGNACION_OBRERA = Elección, se usan D-01 y D-02 del kit de PTU (Axia RH), con boleta separada para esta Comisión, y su acta se agrega como antecedente.

**Carátula común de los documentos 1 y 2**

| Dato | Valor |
| --- | --- |
| Razón social | {{PATRON_RAZON_SOCIAL}} |
| RFC | {{PATRON_RFC}} |
| Domicilio fiscal | {{PATRON_DOMICILIO}} |
| Actividad | {{PATRON_ACTIVIDAD}} |
| Centros de trabajo en que rige la Comisión, con su registro patronal | {{CENTRO_NOMBRE}} · {{CENTRO_REGISTRO_PATRONAL}} (una fila por centro) |
| Personas trabajadoras | {{PLANTILLA_NUM}} |

---

## 1. Oficio al sindicato [SI SINDICATO = Sí]

**ASUNTO: Solicitud de designación de representantes ante la Comisión Mixta de Capacitación, Adiestramiento y Productividad.**

{{SINDICATO_NOMBRE}}, titular del contrato colectivo de trabajo {{CCT_DATOS}}.

Con fundamento en los artículos 153-A y 153-E de la Ley Federal del Trabajo y 7 del Acuerdo por el que se dan a conocer los criterios administrativos, requisitos y formatos para realizar los trámites y solicitar los servicios en materia de capacitación, adiestramiento y productividad de los trabajadores (DOF 14/06/2013), {{PATRON_RAZON_SOCIAL}} (la «Empresa») solicita a ese sindicato que designe a {{NUM_REPRESENTANTES_POR_PARTE}} representante(s) propietario(s) [SI REPRESENTANTES_SUPLENTES = Sí] y a igual número de suplentes [FIN SI] ante la Comisión Mixta de Capacitación, Adiestramiento y Productividad, que es la misma a que se refieren los artículos 39-A y 39-B de la Ley Federal del Trabajo, dentro de los {{CMPCA_PLAZO_DESIGNACION_DIAS}} días hábiles siguientes a la recepción de este oficio.

Las personas designadas deberán prestar servicios en alguno de los centros de trabajo en que rige la Comisión y no desempeñar un puesto de confianza. La designación se comunica por escrito firmado por la representación sindical facultada y se agrega al acta de integración e instalación. [SI CCT_REGULA_COMISION = Sí] Se estará a lo pactado en la cláusula {{CCT_CLAUSULA_COMISION}} del contrato colectivo. [FIN SI]

{{CENTRO_MUNICIPIO_ESTADO}}, a {{FECHA_OFICIO}}.

{{REP_NOMBRE}}
{{REP_CARACTER}} de {{PATRON_RAZON_SOCIAL}}

Acuse de recibo del sindicato: nombre, cargo, firma y fecha.

---

## 2. Acta de integración e instalación

**ACTA DE INTEGRACIÓN E INSTALACIÓN DE LA COMISIÓN MIXTA DE CAPACITACIÓN, ADIESTRAMIENTO Y PRODUCTIVIDAD DE {{PATRON_RAZON_SOCIAL}}**

En {{LUGAR_INSTALACION}}, el {{FECHA_INSTALACION}}, a las {{HORA_INSTALACION}} horas, se reúnen las personas que integran la representación de la Empresa y la representación de las personas trabajadoras para integrar e instalar la Comisión Mixta de Capacitación, Adiestramiento y Productividad (la «Comisión»), prevista en el artículo 153-E de la Ley Federal del Trabajo, que es la misma a que se refieren sus artículos 39-A y 39-B.

**ANTECEDENTES**

[SI SINDICATO = No Y DESIGNACION_OBRERA = Designación]
I. Las personas trabajadoras de los centros en que rige la Comisión designaron a sus representantes el {{FECHA_DESIGNACION_OBRERA}}, mediante {{FORMA_DESIGNACION_OBRERA}}. La Empresa no intervino en la postulación ni en la designación, y se limitó a facilitar el tiempo y el lugar que le fueron solicitados.
[SI CONFORMIDAD_FIRMAS = Sí] II. Se agrega como Anexo A la relación de conformidad con la designación, firmada por {{NUM_FIRMAS_CONFORMIDAD}} personas trabajadoras. [FIN SI]
[FIN SI]

[SI SINDICATO = No Y DESIGNACION_OBRERA = Elección]
I. El {{FECHA_JORNADA_ELECCION}} se celebró la jornada común de elección de representantes ante las comisiones mixtas, conforme a la convocatoria y al acta de la jornada (D-01 y D-02), con boleta separada para esta Comisión. Copia del acta de la jornada se agrega como Anexo A.
[FIN SI]

[SI SINDICATO = Sí]
I. Mediante escrito de {{FECHA_DESIGNACION_SINDICAL}}, {{SINDICATO_NOMBRE}}, titular del contrato colectivo de trabajo, designó a las personas representantes de las personas trabajadoras. El escrito se agrega como Anexo A.
[FIN SI]

{{NUM_ANTECEDENTE}}. Mediante nombramiento escrito de {{FECHA_NOMBRAMIENTO_EMPRESA}}, {{REP_NOMBRE}} designó a las personas representantes de la Empresa.

**ACUERDOS**

**PRIMERO. Integración.** La Comisión queda integrada de forma bipartita y paritaria:

| Representación | Carácter | Nombre | Puesto | Cargo en la Comisión |
| --- | --- | --- | --- | --- |
| Empresa | Propietaria | {{INTEGRANTE_EMPRESA_CMPCA_1}} | {{PUESTO_INTEGRANTE_EMPRESA_CMPCA_1}} | Coordinación |
| Empresa | Propietaria | {{INTEGRANTE_EMPRESA_CMPCA_N}} | {{PUESTO_INTEGRANTE_EMPRESA_CMPCA_N}} | Vocal |
| [SI REPRESENTANTES_SUPLENTES = Sí] Empresa | Suplente | {{SUPLENTE_EMPRESA_CMPCA_N}} | {{PUESTO_SUPLENTE_EMPRESA_CMPCA_N}} | — [FIN SI] |
| Personas trabajadoras | Propietaria | {{INTEGRANTE_TRAB_CMPCA_1}} | {{PUESTO_INTEGRANTE_TRAB_CMPCA_1}} | Secretaría |
| Personas trabajadoras | Propietaria | {{INTEGRANTE_TRAB_CMPCA_N}} | {{PUESTO_INTEGRANTE_TRAB_CMPCA_N}} | Vocal |
| [SI REPRESENTANTES_SUPLENTES = Sí] Personas trabajadoras | Suplente | {{SUPLENTE_TRAB_CMPCA_N}} | {{PUESTO_SUPLENTE_TRAB_CMPCA_N}} | — [FIN SI] |

**SEGUNDO. Aceptación y elegibilidad.** Cada integrante acepta el cargo con su firma. Las personas representantes de las personas trabajadoras declaran prestar servicios en alguno de los centros en que rige la Comisión, no desempeñar un puesto de confianza y no formar parte de la representación de la Empresa.

**TERCERO. Cargos.** La coordinación corresponde a la representación de la Empresa y la secretaría a la representación de las personas trabajadoras. Las vocalías se distribuyen entre las demás personas integrantes propietarias.

**CUARTO. Bases de Funcionamiento.** Ambas representaciones aprueban las Bases de Funcionamiento que se agregan como Anexo Único y forman parte de esta acta, en cumplimiento del artículo 8, fracción II, del Acuerdo STPS de 14/06/2013.

**QUINTO. Alcance.** La Comisión rige en los centros de trabajo señalados en la carátula. [SI CMPCA_SUBCOMISIONES = Sí] Se constituyen subcomisiones en {{CMPCA_LISTA_SUBCOMISIONES}}, que funcionan conforme a las mismas Bases. [FIN SI]

**SEXTO. Formato DC-1.** La Empresa elabora y firma el formato DC-1 «Informe sobre la constitución de la Comisión Mixta de Capacitación, Adiestramiento y Productividad», con fecha de constitución {{FECHA_INSTALACION}}, y lo conserva en sus registros con esta acta.

**SÉPTIMO. Primeras acciones.** La Comisión celebrará su primera sesión ordinaria a más tardar el {{FECHA_PRIMERA_SESION}} para aprobar su calendario anual de sesiones. [SI PLAN_VIGENTE = No] La Empresa y la Comisión formularán el plan y programas de capacitación a más tardar el {{FECHA_LIMITE_PLAN}}. [FIN SI] [SI PLAN_VIGENTE = Sí] La Comisión revisará el plan y programas vigentes ({{VIGENCIA_PLAN}}) y propondrá ajustes en su primera sesión. [FIN SI]

Se cierra el acta a las {{HORA_CIERRE_INSTALACION}} horas. Firman todas las personas integrantes.

| Representación | Nombre | Cargo | Firma |
| --- | --- | --- | --- |
| Empresa | {{INTEGRANTE_EMPRESA_CMPCA_1}} | Coordinación | |
| Empresa | {{INTEGRANTE_EMPRESA_CMPCA_N}} | Vocal o suplente | |
| Personas trabajadoras | {{INTEGRANTE_TRAB_CMPCA_1}} | Secretaría | |
| Personas trabajadoras | {{INTEGRANTE_TRAB_CMPCA_N}} | Vocal o suplente | |

*Anexos: A. Designación de las personas trabajadoras (relación de conformidad, acta de la jornada o escrito sindical, según el caso); B. Nombramiento de la representación de la Empresa; Anexo Único. Bases de Funcionamiento.*

---

## Anexo Único. Bases de Funcionamiento

**CAPÍTULO I. Naturaleza y alcance**

**Base 1. Naturaleza.** La Comisión es un órgano bipartito y paritario sin personalidad jurídica. No representa a la Empresa ni a las personas trabajadoras frente a terceros o autoridades, y no sustituye las facultades que la ley reserva a la Empresa ni, en su caso, al sindicato.

**Base 2. Materias excluidas.** No corresponden a la Comisión la investigación de faltas, la imposición de medidas disciplinarias, la terminación de relaciones de trabajo, la fijación de salarios o prestaciones, ni la administración de la nómina. Esas materias se rigen por el Reglamento Interior de Trabajo, los contratos y las políticas de la Empresa. La falta de intervención de la Comisión no afecta la validez de los actos que la Empresa adopte en esas materias.

**CAPÍTULO II. Funciones**

**Base 3. Funciones.** Corresponde a la Comisión:

1. Participar en la detección de las necesidades de capacitación y adiestramiento de todos los puestos y niveles.
2. Formular con la Empresa, de común acuerdo, el plan y programas de capacitación, adiestramiento y productividad, por periodos no mayores de dos años, y proponer su actualización.
3. Vigilar, instrumentar, operar y mejorar los sistemas y programas, y dar seguimiento a su ejecución por etapas.
4. Proponer cambios en maquinaria, equipos, organización del trabajo y relaciones laborales que incrementen la productividad.
5. Autentificar las constancias de competencias o habilidades laborales (DC-3), en los términos de la Base 15, y verificar su entrega dentro de los veinte días hábiles siguientes al término de cada curso.
6. Revisar, antes de su envío, la lista de constancias que la Empresa presente en el SIRCE dentro de los sesenta días hábiles posteriores a cada año del plan.
7. Emitir opinión sobre la permanencia de las personas contratadas a prueba o en capacitación inicial (Base 14).
8. Recibir propuestas e inconformidades de las personas trabajadoras sobre la capacitación y darles respuesta.
9. Coordinarse con la Comisión de Seguridad e Higiene para que el plan incluya la capacitación que exijan las normas oficiales mexicanas.
10. Elaborar el informe anual de actividades de los últimos doce meses.
11. Proponer las medidas acordadas por el Comité Nacional y los Comités Estatales de Productividad, con el propósito de impulsar la capacitación, medir y elevar la productividad y garantizar el reparto equitativo de sus beneficios.
12. Vigilar el cumplimiento de los acuerdos de productividad.
13. Resolver las objeciones que presenten las personas trabajadoras con motivo de la distribución de los beneficios de la productividad[SI CMPCA_MOD_PRODUCTIVIDAD = Sí], conforme al procedimiento de la Base 17[FIN SI].

**CAPÍTULO III. Integración**

**Base 4. Integración.** La Comisión se integra con {{NUM_REPRESENTANTES_POR_PARTE}} representante(s) propietario(s) por cada parte [SI REPRESENTANTES_SUPLENTES = Sí] y con igual número de suplentes [FIN SI]. Una misma persona puede representar a las personas trabajadoras en esta y en otras comisiones mixtas.

**Base 5. Duración del cargo.** Las personas representantes duran {{CMPCA_DURACION_CARGO_ANIOS}} años en el cargo y pueden ser designadas de nuevo. Al vencer el periodo continúan en funciones hasta que se acredite a quien las sustituya, sin exceder de {{CMPCA_PRORROGA_DIAS}} días hábiles.

**Base 6. Causas de sustitución.** Procede sustituir a una persona representante por: terminación de su relación de trabajo; renuncia al cargo por escrito; promoción a un puesto de confianza, si representa a las personas trabajadoras; tres inasistencias consecutivas injustificadas a sesiones ordinarias; o decisión de quien la designó.

**Base 7. Procedimiento de sustitución.** [SI REPRESENTANTES_SUPLENTES = Sí] La vacante de la representación de las personas trabajadoras la cubre la persona suplente. [FIN SI] A falta de suplente, la nueva persona representante se designa dentro de los veinte días hábiles siguientes en la misma forma en que se designó a la anterior: [SI SINDICATO = No Y DESIGNACION_OBRERA = Designación] por las personas trabajadoras, haciendo constar que la Empresa no intervino [FIN SI][SI SINDICATO = No Y DESIGNACION_OBRERA = Elección] mediante elección conforme a D-01 y D-02 [FIN SI][SI SINDICATO = Sí] por escrito del sindicato [FIN SI]. La vacante de la representación de la Empresa se cubre por nombramiento escrito. Toda sustitución se hace constar en el formato F-4.

**CAPÍTULO IV. Cargos**

**Base 8. Coordinación.** La ocupa una persona representante de la Empresa. Convoca y conduce las sesiones; propone el orden del día y el calendario anual; da seguimiento a los acuerdos; y custodia el archivo de la Comisión.

**Base 9. Secretaría.** La ocupa una persona representante de las personas trabajadoras. Verifica el quórum; levanta y certifica las actas; certifica las opiniones y la autentificación de constancias. Cuando la coordinación no convoque oportunamente una sesión o no asista a ella, la secretaría puede convocarla y conducirla. Esta suplencia se limita a esa sesión y no cambia la titularidad de la coordinación ni sus demás funciones.

**Base 10. Vocales.** Participan con voz y voto, proponen asuntos, comunican a la Comisión las necesidades e inconformidades que reciban y ejecutan las tareas que se les asignen.

**CAPÍTULO V. Sesiones, acuerdos y opiniones**

**Base 11. Sesiones.** La Comisión sesiona de forma ordinaria con periodicidad {{CMPCA_SESIONES_PERIODICIDAD}}, conforme al calendario anual, y de forma extraordinaria cuando lo solicite cualquier integrante, con tres días hábiles de anticipación, o con un día hábil para las opiniones de la Base 14. [SI CMPCA_MODALIDAD_SESIONES = Híbrida] Las sesiones pueden celebrarse por videoconferencia, con registro de asistencia y grabación o constancia escrita de los acuerdos. [FIN SI] El tiempo dedicado a las sesiones es tiempo de trabajo con goce de salario.

**Base 12. Quórum.** Hay quórum con la mitad más uno de las personas integrantes propietarias, siempre que asista al menos una de cada representación. [SI REPRESENTANTES_SUPLENTES = Sí] Las suplentes votan solo en ausencia de la propietaria a la que suplen. [FIN SI]

**Base 13. Acuerdos.** Los acuerdos requieren el voto favorable de la mayoría de las personas presentes de cada representación. Nadie tiene voto de calidad. Si no hay acuerdo, el acta registra la posición de cada representación y sus razones; la Comisión podrá tratar el asunto de nuevo en la siguiente sesión o solicitar la asistencia técnica de la Secretaría del Trabajo y Previsión Social. La falta de acuerdo no suspende la obligación de la Empresa de proporcionar capacitación. Pueden adoptarse acuerdos fuera de sesión si constan por escrito con la firma de todas las personas integrantes propietarias.

**Base 14. Opinión sobre periodos de prueba y capacitación inicial.** Cuando la Empresa considere no continuar una relación de trabajo al vencer el periodo de prueba o de capacitación inicial, solicitará por escrito la opinión de la Comisión antes del vencimiento y le entregará la evaluación final, hecha con base en el perfil de puesto, y, en capacitación inicial, el expediente de la capacitación impartida (programa, asistencia y evaluación con su resultado). La Comisión emite su opinión en el formato F-2, que se genera junto con los documentos de terminación al vencer el periodo. El F-2 debe quedar firmado antes de que la Empresa firme la terminación, aunque ambos tengan la misma fecha. Si no hay acuerdo, el F-2 recoge la opinión de cada representación. Si la Comisión no emite su opinión a tiempo, se levanta en el mismo formato la constancia de que fue solicitada oportunamente. La decisión corresponde a la Empresa, tomando en cuenta la opinión.

**CAPÍTULO VI. Constancias y documentación**

**Base 15. Autentificación de constancias.** Las constancias se autentifican conforme al artículo 24, fracción II, del Acuerdo STPS de 14/06/2013, según el número de personas trabajadoras de la Empresa a la fecha de término de cada curso: cuando exceda el que señala ese artículo, con la firma de al menos una persona representante de cada parte; en los demás casos, por la Empresa, por conducto de su representante legal, aunque la Comisión esté integrada. [SI CMPCA_FIRMA_DC3 = Digitalizada] Por acuerdo unánime de las personas integrantes, que consta en el formato F-3, se autoriza el uso de sus firmas en imagen digitalizada. La autorización se revoca de inmediato cuando la persona firmante deja la Comisión. [FIN SI]

> Nota de sistema (no se imprime): la Base se imprime con las dos reglas y sin condición, porque la plantilla puede cambiar después de la instalación (decisión del usuario del 07/12/2026). El texto no fija la cifra: remite al Acuerdo. El módulo de constancias aplica la regla con PLANTILLA_NUM a la fecha de término de cada curso y el umbral de la tabla normativa con vigencia (hoy, más de 50; decisión C1-A del 06/12/2026).

**Base 16. Archivo.** La coordinación conserva, en físico o en electrónico: el acta de integración e instalación con sus anexos, estas Bases, el DC-1, las actas de sesión, los formatos F-2 a F-5, las copias de las constancias y los acuses del SIRCE. Los documentos se conservan durante la vigencia del plan y {{CMPCA_ANIOS_CONSERVACION}} años posteriores, y como mínimo las actividades de los últimos doce meses y las constancias del último año, a disposición de la Secretaría del Trabajo y Previsión Social. Los datos personales se tratan conforme al aviso de privacidad para personas trabajadoras.

[SI CMPCA_MOD_PRODUCTIVIDAD = Sí]
**Base 17. Objeciones al reparto de beneficios de productividad.** La persona trabajadora puede presentar su objeción por escrito dentro de los {{CMPCA_DIAS_OBJECION}} días hábiles siguientes al pago o comunicación del beneficio. La Comisión resuelve dentro de los {{CMPCA_DIAS_RESOLUCION}} días hábiles siguientes, con base en el acuerdo de productividad aplicable, y notifica por escrito. Lo resuelto no limita las acciones legales de la persona trabajadora.
[FIN SI]

**CAPÍTULO VII. Garantías, continuidad y reformas**

**Base 18. Facilidades y garantías.** El tiempo dedicado a sesiones y tareas de la Comisión es tiempo de trabajo con goce de salario. Ninguna persona integrante puede ser perjudicada por el ejercicio de su cargo. Las personas integrantes guardan confidencialidad sobre los datos personales y las evaluaciones que conozcan.

**Base 19. Continuidad.** La Comisión no se disuelve por la disminución del número de personas trabajadoras. Continúa hasta que concluya el periodo del cargo de sus integrantes; al renovarse, la Empresa decide si la conserva cuando ya no sea obligatoria, y lo hace constar en acta.

**Base 20. Reformas.** Estas Bases se reforman por acuerdo de ambas representaciones, que conste en acta.

**TRANSITORIO ÚNICO.** Estas Bases rigen desde la firma del acta de integración e instalación.

### Apéndice 1. Diagrama de las Bases

Resume estas Bases. Los números entre paréntesis remiten a la Base correspondiente. Si difiere del texto, rige el texto.

[Diagrama: `diagramas/Bases de Funcionamiento.html`]

### Apéndice 2. Documentos de referencia

Se consultan en su texto vigente. Actualizar esta lista no modifica estas Bases.

| Documento | Para qué se usa y en qué Base |
| --- | --- |
| **Leyes y acuerdos** | |
| Ley Federal del Trabajo (DOF 01/04/1970) | Funciones de la Comisión (3), opinión sobre los periodos de prueba y de capacitación inicial (14) y autentificación de constancias (15) |
| Acuerdo por el que se dan a conocer los criterios administrativos, requisitos y formatos para realizar los trámites y solicitar los servicios en materia de capacitación, adiestramiento y productividad de los trabajadores (DOF 14/06/2013) | Integración bipartita y paritaria (1, 4), funciones (3), constancias y su lista (3, 15), y documentación que se conserva (16) |
| Ley Federal de Protección de Datos Personales en Posesión de los Particulares (DOF 20/03/2025) | Datos personales y confidencialidad (16, 18) |
| **Documentos de la Empresa** | |
| Reglamento Interior de Trabajo | Materias que no corresponden a la Comisión (2) |
| Plan y programas de capacitación, adiestramiento y productividad | Formulación y seguimiento (3) y plazo de conservación del archivo (16) |
| Perfil de puesto | Evaluación final que recibe la Comisión para su opinión (14) |
| [SI SINDICATO = No Y DESIGNACION_OBRERA = Elección] Convocatoria y acta de la jornada de elección (D-01 y D-02) | Sustitución de representantes de las personas trabajadoras (7) [FIN SI] |
| [SI CMPCA_MOD_PRODUCTIVIDAD = Sí] Acuerdo de productividad aplicable | Resolución de objeciones al reparto de beneficios (17) [FIN SI] |
| Aviso de privacidad para personas trabajadoras | Tratamiento de los datos personales (16) |

> Nota de sistema (no se imprime): se llaman «Apéndice» y no «Anexo» porque las Bases ya son el Anexo Único del acta, que tiene además los Anexos A y B. Cada apéndice empieza en página nueva, después del transitorio, y forma parte del acta que se firma. Un cambio solo en el Apéndice 2 no es una reforma en los términos de la Base 20. Si se reforma una Base que cita el diagrama, el diagrama se revisa en el mismo cambio. Las Comisiones ya instaladas no firman de nuevo: reciben los apéndices en su siguiente renovación o reforma.

---

## F-1. Acta de sesión

**ACTA DE LA SESIÓN {{TIPO_SESION}} NÚMERO {{NUM_SESION}} DE LA COMISIÓN MIXTA DE CAPACITACIÓN, ADIESTRAMIENTO Y PRODUCTIVIDAD DE {{PATRON_RAZON_SOCIAL}}**

En {{LUGAR_SESION}}, el {{FECHA_SESION}}, a las {{HORA_INICIO_SESION}} horas, conforme a la convocatoria de {{FECHA_CONVOCATORIA_SESION}} emitida por {{CONVOCANTE}}, se celebra la sesión con la asistencia siguiente:

| Representación | Nombre | Carácter | Asiste |
| --- | --- | --- | --- |
| Empresa | {{INTEGRANTE_EMPRESA_CMPCA_1}} | Coordinación | {{ASISTE_EMPRESA_1}} |
| Empresa | {{INTEGRANTE_EMPRESA_CMPCA_N}} | Vocal o suplente | {{ASISTE_EMPRESA_N}} |
| Personas trabajadoras | {{INTEGRANTE_TRAB_CMPCA_1}} | Secretaría | {{ASISTE_TRAB_1}} |
| Personas trabajadoras | {{INTEGRANTE_TRAB_CMPCA_N}} | Vocal o suplente | {{ASISTE_TRAB_N}} |

**I. Quórum.** La secretaría certifica que asisten {{NUM_ASISTENTES}} de {{NUM_PROPIETARIOS}} personas integrantes propietarias, con al menos una de cada representación, por lo que hay quórum (Base 12). [SI SUPLENTE_EN_FUNCIONES = Sí] {{SUPLENTE}} vota en lugar de {{PROPIETARIA_AUSENTE}}. [FIN SI] [SI CONDUCE_SECRETARIA = Sí] Conduce la sesión la secretaría, en los términos de la Base 9, porque {{MOTIVO_SUPLENCIA}}. [FIN SI]

**II. Orden del día.** Se aprueba el siguiente: {{ORDEN_DEL_DIA}}. El primer punto de toda sesión ordinaria es el seguimiento de acuerdos anteriores.

**III. Seguimiento de acuerdos anteriores.**

| Acuerdo | Responsable | Fecha comprometida | Estado | Evidencia |
| --- | --- | --- | --- | --- |
| {{NUM_ACUERDO_PREVIO}} | {{RESPONSABLE_PREVIO}} | {{FECHA_PREVIA}} | {{ESTADO_ACUERDO}} | {{EVIDENCIA_ACUERDO}} |

**IV. Acuerdos de esta sesión.**

| Núm. | Acuerdo | Votación de la Empresa (a favor / en contra) | Votación de las personas trabajadoras (a favor / en contra) | Responsable | Fecha límite |
| --- | --- | --- | --- | --- | --- |
| {{NUM_SESION}}-01 | {{TEXTO_ACUERDO}} | {{VOTOS_EMPRESA}} | {{VOTOS_TRABAJADORES}} | {{RESPONSABLE_ACUERDO}} | {{FECHA_LIMITE_ACUERDO}} |

**V. Asuntos sin acuerdo.** [SI HAY_DESACUERDO = Sí] Asunto: {{ASUNTO_DESACUERDO}}. Posición de la representación de la Empresa: {{POSICION_EMPRESA}}. Posición de la representación de las personas trabajadoras: {{POSICION_TRABAJADORES}}. Tratamiento: {{TRATAMIENTO_DESACUERDO}} (Base 13). [FIN SI]

**VI. Propuestas e inconformidades recibidas.** {{PROPUESTAS_RECIBIDAS}}.

**VII. Próxima sesión.** {{FECHA_PROXIMA_SESION}}.

Se cierra la sesión a las {{HORA_CIERRE_SESION}} horas. La secretaría certifica el contenido de esta acta. Firman las personas asistentes.

| Nombre | Representación | Firma |
| --- | --- | --- |
| {{ASISTENTE_N}} | {{REPRESENTACION_N}} | |

*Anexos: convocatoria a la sesión; documentos revisados; en sesión remota, registro de conexión.*

Notas de uso (no se imprimen): (1) La numeración consecutiva de sesiones y acuerdos permite reconstruir el historial sin libro físico. (2) Un acuerdo sin responsable ni fecha se registra como comentario. (3) Si una persona asistente se niega a firmar, la secretaría lo asienta y el acta conserva su validez con las firmas que reúnan el quórum.

---

## F-2. Opinión sobre el periodo de prueba o de capacitación inicial

**OPINIÓN DE LA COMISIÓN MIXTA DE CAPACITACIÓN, ADIESTRAMIENTO Y PRODUCTIVIDAD EN TÉRMINOS DEL ARTÍCULO {{ARTICULO_LFT}} DE LA LEY FEDERAL DEL TRABAJO**

Folio: {{DOC_FOLIO}}

**1. Datos de la relación de trabajo**

| Dato | Valor |
| --- | --- |
| Persona trabajadora | {{TRAB_NOMBRE}} |
| Puesto | {{PUESTO}} |
| Modalidad | {{PRUEBA_OPCION}} |
| Fecha de inicio | {{FECHA_INICIO}} |
| Fecha de vencimiento del periodo | {{PERIODO_FIN}} |
| Fecha en que la Empresa solicitó la opinión | {{F2_SOLICITUD_FECHA}} |

**2. Elementos considerados.** La Comisión revisó:

- Perfil de puesto y requisitos y conocimientos exigidos.
- Evaluación final de {{FECHA_EVALUACION_FINAL}}.
- [SI PRUEBA_OPCION = Capacitación inicial] Expediente de la capacitación impartida durante el periodo: {{EXPEDIENTE_CAPACITACION}}. [FIN SI]
- Resultados de evaluaciones prácticas o de conocimientos: {{RESULTADOS_EVALUACION}}.
- Manifestaciones de la persona trabajadora, si las presentó: {{MANIFESTACIONES}}.

[SI F2_EMITIDA = Sí]
**3. Análisis.** {{ANALISIS_OPINION}}

**4. Opinión.** [SI F2_SENTIDO ≠ Sin acuerdo] [SI PRUEBA_OPCION = Periodo de prueba] La Comisión opina que la persona trabajadora [SI F2_SENTIDO = Favorable] sí [FIN SI][SI F2_SENTIDO = Desfavorable] no [FIN SI] acredita satisfacer los requisitos y conocimientos necesarios para desarrollar las labores del puesto. [FIN SI] [SI PRUEBA_OPCION = Capacitación inicial] La Comisión opina que la persona trabajadora [SI F2_SENTIDO = Favorable] sí [FIN SI][SI F2_SENTIDO = Desfavorable] no [FIN SI] acredita competencia en los conocimientos o habilidades necesarios para la actividad para la que fue contratada. [FIN SI] [FIN SI] [SI F2_SENTIDO = Sin acuerdo] No hubo acuerdo. La representación de la Empresa opina: {{OPINION_EMPRESA}}. La representación de las personas trabajadoras opina: {{OPINION_TRABAJADORES}}. [FIN SI]

**5. Alcance.** Esta opinión se emite para que la Empresa la tome en cuenta al decidir. La decisión sobre la continuación de la relación de trabajo corresponde a la Empresa, que considerará esta opinión y la naturaleza de la categoría o puesto, conforme al artículo {{ARTICULO_LFT}} de la Ley Federal del Trabajo.

{{CENTRO_MUNICIPIO_ESTADO}}, a {{F2_FECHA}}. La secretaría certifica.

| Representación | Nombre | Firma |
| --- | --- | --- |
| Empresa | {{INTEGRANTE_EMPRESA_CMPCA_1}} | |
| Personas trabajadoras | {{INTEGRANTE_TRAB_CMPCA_1}} | |
[FIN SI]

[SI F2_EMITIDA = No]
**3. Constancia de solicitud oportuna.** La Empresa hace constar que solicitó la opinión de la Comisión el {{F2_SOLICITUD_FECHA}}, con los documentos señalados en el apartado 2, y que la Comisión no la emitió antes del {{PERIODO_FIN}}. La decisión sobre la continuación de la relación de trabajo corresponde a la Empresa, conforme al artículo {{ARTICULO_LFT}} de la Ley Federal del Trabajo.

{{CENTRO_MUNICIPIO_ESTADO}}, a {{F2_FECHA}}.

| Cargo | Nombre | Firma |
| --- | --- | --- |
| Recursos Humanos | {{F2_FIRMANTE_RH}} | |
| Coordinación de la Comisión | {{INTEGRANTE_EMPRESA_CMPCA_1}} | |
[FIN SI]

Notas de uso (no se imprimen): (1) El F-2 se genera e imprime junto con los documentos de terminación al vencer el periodo. Puede tener la misma fecha que la terminación, pero debe firmarse y cargarse antes que ella; si no, el módulo 4 de Axia RH avisa sin bloquear y no genera el comunicado de respaldo. (2) Los requisitos no bloquean la terminación en Axia RH: con «Continuar sin requisitos» la baja procede con convenio y solo deja de generarse el comunicado de respaldo del módulo 4. (3) El F-2 se archiva en el expediente de la persona y en el de la Comisión; no se le entrega como comunicación de terminación. (4) Axia RH lee F2_EMITIDA, F2_FECHA, F2_SENTIDO y F2_SOLICITUD_FECHA.

---

## F-3. Acuerdo de firma digitalizada de constancias [SI CMPCA_FIRMA_DC3 = Digitalizada]

**ACUERDO UNÁNIME DE LA COMISIÓN MIXTA DE CAPACITACIÓN, ADIESTRAMIENTO Y PRODUCTIVIDAD DE {{PATRON_RAZON_SOCIAL}} SOBRE EL USO DE FIRMAS EN IMAGEN DIGITALIZADA**

Con fundamento en los artículos 8, fracción II, y 24, fracción II, del Acuerdo STPS de 14/06/2013, todas las personas integrantes propietarias de la Comisión acuerdan por unanimidad, en la sesión {{NUM_SESION}} de {{FECHA_SESION}}, lo siguiente.

**PRIMERO. Firmantes autorizados.** Se autoriza el uso de la imagen digitalizada de la firma autógrafa de las personas siguientes, únicamente para autentificar constancias de competencias o habilidades laborales:

| Representación | Nombre | Muestra de firma autógrafa | Archivo de imagen |
| --- | --- | --- | --- |
| Empresa | {{FIRMANTE_EMPRESA}} | | {{ARCHIVO_FIRMA_EMPRESA}} |
| Personas trabajadoras | {{FIRMANTE_TRAB}} | | {{ARCHIVO_FIRMA_TRAB}} |

**SEGUNDO. Uso permitido.** Cada constancia lleva la firma de al menos una persona de cada representación. La firma solo se aplica a constancias de cursos que figuren en el plan vigente y a personas que aparezcan como aprobadas en la lista de resultados firmada por el instructor o agente capacitador. Cualquier otro uso queda prohibido.

**TERCERO. Resguardo y control.** Los archivos se conservan en {{UBICACION_RESGUARDO}}, bajo la responsabilidad de {{RESPONSABLE_RESGUARDO}}, con acceso restringido a {{PERSONAS_CON_ACCESO}}. Cada emisión se registra en una bitácora con fecha, curso, número de constancias y persona que las generó. Las imágenes se cargan en el SIRCE solo por {{RESPONSABLE_SIRCE}}.

**CUARTO. Verificación.** La Comisión revisa en cada sesión ordinaria la bitácora contra las listas de aprobados. Cualquier persona firmante puede pedir en todo momento la relación de constancias emitidas con su firma.

**QUINTO. Revocación.** La autorización de una persona firmante se revoca de inmediato cuando deja la Comisión, retira por escrito su consentimiento o se detecta un uso indebido. La persona responsable del resguardo elimina el archivo y lo hace constar. La nueva persona integrante solo puede firmar digitalmente después de otro acuerdo unánime en este formato.

**SEXTO. Conservación.** Este acuerdo y las muestras de firma se conservan en el archivo de la Comisión, a disposición de la Secretaría del Trabajo y Previsión Social.

Firman de forma autógrafa todas las personas integrantes propietarias.

| Representación | Nombre | Firma |
| --- | --- | --- |
| Empresa | {{INTEGRANTE_EMPRESA_CMPCA_N}} | |
| Personas trabajadoras | {{INTEGRANTE_TRAB_CMPCA_N}} | |

---

## F-4. Acta de sustitución de integrante

**ACTA DE SUSTITUCIÓN DE INTEGRANTE DE LA COMISIÓN MIXTA DE CAPACITACIÓN, ADIESTRAMIENTO Y PRODUCTIVIDAD DE {{PATRON_RAZON_SOCIAL}}**

En {{LUGAR_SESION}}, el {{FECHA_SESION}}, en la sesión {{NUM_SESION}}, la Comisión hace constar lo siguiente.

**PRIMERO. Causa.** {{NOMBRE_SALIENTE}}, integrante {{CARACTER_SALIENTE}} por la representación {{REPRESENTACION_SALIENTE}}, deja la Comisión por {{CAUSA_SUSTITUCION}}, lo que se acredita con {{DOCUMENTO_CAUSA}} (Base 6).

**SEGUNDO. Forma de cobertura.**

[SI VACANTE = Personas trabajadoras Y HAY_SUPLENTE = Sí] Asume como propietaria {{NOMBRE_SUPLENTE}}, suplente designada el {{FECHA_DESIGNACION_SUPLENTE}}. [FIN SI]

[SI VACANTE = Personas trabajadoras Y HAY_SUPLENTE = No Y SINDICATO = No Y DESIGNACION_OBRERA = Designación] Las personas trabajadoras designaron a {{NOMBRE_ENTRANTE}} el {{FECHA_DESIGNACION_OBRERA}}, mediante {{FORMA_DESIGNACION_OBRERA}}, sin intervención de la Empresa. [SI CONFORMIDAD_FIRMAS = Sí] Se agrega la relación de conformidad firmada. [FIN SI] [FIN SI]

[SI VACANTE = Personas trabajadoras Y HAY_SUPLENTE = No Y SINDICATO = No Y DESIGNACION_OBRERA = Elección] Se agrega el acta de la elección celebrada el {{FECHA_JORNADA_ELECCION}} conforme a D-01 y D-02. [FIN SI]

[SI VACANTE = Personas trabajadoras Y HAY_SUPLENTE = No Y SINDICATO = Sí] Se agrega la designación por escrito del sindicato de {{FECHA_DESIGNACION_SINDICAL}}. [FIN SI]

[SI VACANTE = Empresa] Se agrega el nombramiento escrito de {{REP_NOMBRE}} de {{FECHA_NOMBRAMIENTO_EMPRESA}}. [FIN SI]

**TERCERO. Aceptación.** {{NOMBRE_ENTRANTE}} acepta el cargo. [SI VACANTE = Personas trabajadoras] Declara prestar servicios en alguno de los centros en que rige la Comisión y no desempeñar un puesto de confianza. [FIN SI]

**CUARTO. Cargo.** [SI CARGO_SALIENTE = Coordinación] La coordinación la ocupa {{NOMBRE_NUEVO_CARGO}}, de la representación de la Empresa. [FIN SI] [SI CARGO_SALIENTE = Secretaría] La secretaría la ocupa {{NOMBRE_NUEVO_CARGO}}, de la representación de las personas trabajadoras. [FIN SI] La persona entrante concluye el periodo de quien sustituye.

**QUINTO. Firma digitalizada.** [SI CMPCA_FIRMA_DC3 = Digitalizada] Queda revocada la autorización de firma digitalizada de {{NOMBRE_SALIENTE}} y se elimina su archivo, según constancia de {{RESPONSABLE_RESGUARDO}}. La persona entrante firmará de forma autógrafa hasta que se adopte un nuevo acuerdo F-3. [FIN SI]

Firman las personas asistentes y la persona entrante.

| Nombre | Representación | Carácter | Firma |
| --- | --- | --- | --- |
| {{NOMBRE_ENTRANTE}} | {{REPRESENTACION_ENTRANTE}} | Entrante | |
| {{ASISTENTE_N}} | {{REPRESENTACION_N}} | {{CARGO_N}} | |

Nota de uso (no se imprime): si la persona saliente terminó su relación de trabajo, no se requiere su firma; basta el documento que acredita la causa.

---

## F-5. Informe anual de actividades

**INFORME DE ACTIVIDADES DE LA COMISIÓN MIXTA DE CAPACITACIÓN, ADIESTRAMIENTO Y PRODUCTIVIDAD DE {{PATRON_RAZON_SOCIAL}}, PERIODO DEL {{FECHA_INICIO_PERIODO}} AL {{FECHA_FIN_PERIODO}}**

Informe elaborado en cumplimiento del artículo 8, fracción III, del Acuerdo STPS de 14/06/2013 y de la Base 3, numeral 10. Se aprueba en la sesión {{NUM_SESION}} de {{FECHA_SESION}}.

**1. Integración y cambios.** Integración vigente: {{TABLA_INTEGRANTES}}. Sustituciones en el periodo: {{FOLIOS_F4}}.

**2. Sesiones.** Ordinarias programadas: {{SESIONES_PROGRAMADAS}}. Celebradas: {{SESIONES_CELEBRADAS}}. Extraordinarias: {{SESIONES_EXTRAORDINARIAS}}. Actas: {{FOLIOS_F1}}. Acuerdos adoptados: {{ACUERDOS_ADOPTADOS}}; cumplidos: {{ACUERDOS_CUMPLIDOS}}; pendientes: {{ACUERDOS_PENDIENTES}}.

**3. Plan y programas.** Programas vigentes en el periodo:

| Programa | Alcance | Vigencia | Etapa |
| --- | --- | --- | --- |
| {{PLAN_FOLIO_N}} | {{PLAN_ALCANCE_N}} | Del {{INICIO_PLAN_N}} al {{FIN_PLAN_N}} | {{ETAPA_ACTUAL_N}} de {{TOTAL_ETAPAS_N}} |

Ajustes propuestos por la Comisión: {{AJUSTES_PROPUESTOS}}.

**4. Capacitación impartida y constancias.**

| Curso | Agente capacitador | Horas | Personas aprobadas | Constancias entregadas dentro de 20 días hábiles |
| --- | --- | --- | --- | --- |
| {{CURSO_N}} | {{AGENTE_N}} | {{HORAS_N}} | {{APROBADAS_N}} | {{ENTREGA_OPORTUNA_N}} |

**5. SIRCE.** Lista de constancias presentada el {{FECHA_SIRCE}}, acuse {{FOLIO_ACUSE_SIRCE}}. [SI SIRCE_PRESENTADO = No] Fecha límite: {{FECHA_LIMITE_SIRCE}}; responsable: {{RESPONSABLE_SIRCE}}. [FIN SI]

**6. Opiniones sobre periodos de prueba y capacitación inicial.** Emitidas: {{OPINIONES_EMITIDAS}}. Sin acuerdo entre representaciones: {{OPINIONES_SIN_ACUERDO}}. Constancias de solicitud oportuna: {{CONSTANCIAS_SOLICITUD}}.

**7. Productividad.** Medidas propuestas: {{MEDIDAS_PRODUCTIVIDAD}}. Acuerdos de productividad vigilados: {{ACUERDOS_PRODUCTIVIDAD}}. Objeciones al reparto de beneficios recibidas: {{OBJECIONES_RECIBIDAS}}; resueltas: {{OBJECIONES_RESUELTAS}}. Propuestas sobre organización del trabajo, equipo o procesos: {{PROPUESTAS_ORGANIZACION}}.

**8. Propuestas e inconformidades de las personas trabajadoras.** Recibidas: {{PROPUESTAS_RECIBIDAS_TOTAL}}. Atendidas: {{PROPUESTAS_ATENDIDAS}}. Temas principales: {{TEMAS_PRINCIPALES}}.

**9. Pendientes para el siguiente periodo.** {{PENDIENTES_SIGUIENTE_PERIODO}}.

Firman la coordinación y la secretaría. La secretaría certifica.

| Cargo | Nombre | Firma |
| --- | --- | --- |
| Coordinación | {{INTEGRANTE_EMPRESA_CMPCA_1}} | |
| Secretaría | {{INTEGRANTE_TRAB_CMPCA_1}} | |

Nota de uso (no se imprime): los apartados 3 y 4 se alimentan de los módulos de plan y programas, cursos y constancias de Axia CYA; los apartados 2, 5 y 6, de los folios de F-1, F-2 y F-4 y de los acuses del SIRCE.

---

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación u omisión | Qué activa |
| --- | --- | --- | --- | --- |
| PLANTILLA_NUM | Calculada (sistema; función por fecha de corte) | Entero | — | Activación (> 50); autentificación de la DC-3 a la fecha de término del curso (la aplica el módulo de constancias; la Base 15 ya no se condiciona); alerta de integración; leyenda de Comisión recomendada |
| CMPCA_PLANTILLA_RECOMENDADA | Configuración propia de Axia CYA | Entero | ≥ 1; por omisión: 10 | Leyenda «Recomendada para su empresa» (sección 0). Decisión 2 de planes y programas |
| MOD_PRUEBA | Empresa (Axia RH, P6) | Sí/No | Sin valor por omisión | Activación aunque PLANTILLA_NUM ≤ 50 |
| SINDICATO, SINDICATO_NOMBRE | Empresa (Axia RH, 1.8) | Sí/No · texto | — | Documento 1; antecedentes y Base 7 |
| DESIGNACION_OBRERA | Empresa (Axia RH, 1.8) | Designación · Elección | Designación; solo con SINDICATO = No | Antecedentes del acta; Base 7; F-4 |
| NUM_REPRESENTANTES_POR_PARTE | Empresa (Axia RH, 1.8) | Entero | ≥ 1 | Documento 1; tabla de integración; Base 4 (sustituye a N_REP) |
| REPRESENTANTES_SUPLENTES | Empresa (Axia RH, 1.8) | Sí/No | Sí | Filas de suplentes; Bases 4, 7 y 12 |
| CONFORMIDAD_FIRMAS | Evento (acta) | Sí/No | No | Antecedente II y Anexo A; F-4 |
| CENTRO_NOMBRE, CENTRO_REGISTRO_PATRONAL, CENTRO_MUNICIPIO_ESTADO | Catálogo de centros (Axia RH) | Selección | Al menos un centro | Carátula y lugar de firma (sustituyen a CENTROS y REGISTRO_PATRONAL) |
| PATRON_RAZON_SOCIAL, PATRON_RFC, PATRON_DOMICILIO, PATRON_ACTIVIDAD, REP_NOMBRE, REP_CARACTER | Empresa (Axia RH) | Texto | — | Carátula y firmas (sustituyen a RAZON_SOCIAL, RFC, DOMICILIO_FISCAL, ACTIVIDAD y REPRESENTANTE_LEGAL) |
| CMPCA_DURACION_CARGO_ANIOS | Configuración propia de Axia CYA | Entero | ≥ 1; por omisión: 2 | Base 5 |
| CMPCA_SESIONES_PERIODICIDAD | Configuración propia de Axia CYA | Mensual · Bimestral · Trimestral · Semestral | Trimestral | Base 11 |
| CMPCA_ANIOS_CONSERVACION | Configuración propia de Axia CYA | Entero | ≥ 1; por omisión: 5, sujeta a la tabla transversal de conservación | Base 16 |
| CMPCA_DIAS_OBJECION | Configuración propia de Axia CYA | Entero (días hábiles) | 10; solo con CMPCA_MOD_PRODUCTIVIDAD = Sí | Base 17 |
| CMPCA_DIAS_RESOLUCION | Configuración propia de Axia CYA | Entero (días hábiles) | 15; solo con CMPCA_MOD_PRODUCTIVIDAD = Sí | Base 17 |
| CMPCA_PRORROGA_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 30 | Base 5 (sustituye a PRORROGA_DIAS) |
| CMPCA_MODALIDAD_SESIONES | Configuración propia de Axia CYA | Presencial · Híbrida | Presencial | Base 11 |
| CMPCA_FIRMA_DC3 | Configuración propia de Axia CYA | Autógrafa · Digitalizada | Autógrafa | Base 15 (párrafo de firma digitalizada), F-3, F-4 |
| CMPCA_MOD_PRODUCTIVIDAD | Configuración propia de Axia CYA | Sí/No | No | Base 17 y su remisión en la Base 3, numeral 13. Las funciones de productividad de la Base 3 (numerales 11 a 13, art. 153-E fr. III a V LFT) y el apartado 7 del F-5 ya no dependen de esta variable |
| CMPCA_PLAZO_INTEGRACION_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 30 | Alerta de integración al cruzar el umbral |
| CMPCA_PLAZO_DESIGNACION_DIAS | Configuración propia de Axia CYA | Entero (días hábiles) | 10 | Documento 1 |
| CMPCA_SUBCOMISIONES, CMPCA_LISTA_SUBCOMISIONES | Configuración propia de Axia CYA | Sí/No · lista de centros | No | Acuerdo QUINTO |
| CCT_DATOS, CCT_REGULA_COMISION, CCT_CLAUSULA_COMISION | Evento (oficio) | Texto · Sí/No | Solo con SINDICATO = Sí | Documento 1 |
| INTEGRANTE_EMPRESA_CMPCA_n, INTEGRANTE_TRAB_CMPCA_n, SUPLENTE_EMPRESA_CMPCA_n, SUPLENTE_TRAB_CMPCA_n | Evento (acta) | Selección de personas del alta | INTEGRANTE_TRAB_CMPCA y SUPLENTE_TRAB_CMPCA: CLASIFICACION ≠ Confianza y centro dentro del alcance; igual número por parte | Acta, F-1 a F-5 (sustituyen a REP_EMP_n y REP_TRAB_n). Sufijo _CMPCA para distinguirlas de los integrantes de otras comisiones |
| F2_EMITIDA, F2_FECHA, F2_SENTIDO, F2_SOLICITUD_FECHA | Evento (F-2) | Sí/No · fecha · Favorable · Desfavorable · Sin acuerdo · fecha | F2_FECHA igual o anterior a la firma de la terminación; F-2 firmado cargado antes que la terminación (lo valida el módulo 4 de Axia RH, sin bloquear) | F2_EMITIDA: apartados 3 a 5 y firmas de la Comisión (Sí) o constancia de solicitud oportuna (No). Los lee el módulo 4 de Axia RH |
| F2_FIRMANTE_RH | Evento (F-2) | Usuario de RH | Obligatorio con F2_EMITIDA = No | Firma de la constancia de solicitud oportuna |
| PERIODO_FIN | Alta y módulo 4 (Axia RH) | Fecha | — | F-2, apartado 1 y constancia (sustituye a FECHA_VENCIMIENTO_PERIODO, que queda como alias) |
| DOC_FOLIO | Sistema (Axia Plataforma) | Texto; tipo CMPCA, subtipo F2 | Único | Folio del F-2 (sustituye a FOLIO_OPINION) |
| PLAN_FOLIO_N, PLAN_ALCANCE_N, INICIO_PLAN_N, FIN_PLAN_N, ETAPA_ACTUAL_N, TOTAL_ETAPAS_N | Calculadas por planes y programas | Una fila por programa vigente en el periodo | Al menos una fila si hay plan | F-5, apartado 3 (decisión E10: varios programas por empresa). Nombres aprobados por el usuario el 07/12/2026; «Planes y programas» debe entregarlos |
| PRUEBA_OPCION | Alta (Axia RH) | Periodo de prueba · Capacitación inicial | — | F-2: fórmula de la opinión (art. 39-A o 39-B) y expediente de capacitación |
| ACUERDOS_PRODUCTIVIDAD | Evento (F-5) | Texto o relación de acuerdos | — | F-5, apartado 7 |
| EXPEDIENTE_CAPACITACION | Evento (F-2) | Referencia al expediente de la capacitación impartida | Solo con PRUEBA_OPCION = Capacitación inicial | F-2, apartado 2 |

**Eliminadas:** convocatoria, constancia y acta de elección propias, con sus variables (FECHA_CORTE, FECHA_CIERRE_REGISTRO, NUM_PROPONENTES, FECHA_VOTACION, horarios, ENLACE_EMPRESA, mesa, votos, PORCENTAJE_PARTICIPACION); CMRIT_EN_JORNADA; N_REP; PERIODO_CARGO, PERIODICIDAD_SESIONES, ANOS_CONSERVACION, DIAS_OBJECION, DIAS_RESOLUCION, PRORROGA_DIAS, MODALIDAD_SESIONES, FIRMA_DC3 y MOD_PRODUCTIVIDAD sin prefijo, y el prefijo CMCAP_ (sustituido por CMPCA_ el 06/12/2026); TURNOS y FECHA_INICIO_OPERACIONES de la carátula.

---

## Cambios de la versión 1.1 (07/12/2026)

Aplicación de las decisiones del registro posteriores a la aprobación del modelo.

| # | Cambio | Fuente | Estado |
| --- | --- | --- | --- |
| 1 | Base 15: se imprime siempre con las dos reglas, sin condición por PLANTILLA_NUM, según la plantilla a la fecha de término de cada curso y con remisión al art. 24, fr. II, del Acuerdo (sin fijar la cifra); la nota de sistema sobre la contradicción 6 se sustituye por la regla resuelta | Registro, sección 8, C1-A; Nota de Cerebro 16; decisión del usuario del 07/12/2026 | Aprobado |
| 2 | F-2: los apartados 3 a 5 y las firmas de la Comisión solo se imprimen con F2_EMITIDA = Sí; con No, la constancia de solicitud oportuna pasa a ser el apartado 3, con su propio bloque de firmas (Recursos Humanos y coordinación) | Registro, sección 3 (apartados 3 y 4); el apartado 5 y las firmas, por coherencia | Aprobado (apartado 5 y bloque de firmas, el 07/12/2026) |
| 3 | Base 14, F-2 (nota de uso 1) y tabla de impacto: misma fecha permitida; el F-2 se firma y carga antes que la terminación | Registro, sección 3; Nota de Cerebro 6 | Aprobado |
| 4 | F-2: {{PERIODO_FIN}} sustituye a {{FECHA_VENCIMIENTO_PERIODO}} y {{DOC_FOLIO}} a {{FOLIO_OPINION}} | Nota de Cerebro 4 y 8 | Aprobado |
| 5 | Sección 0: leyenda «Recomendada para su empresa» con CMPCA_PLANTILLA_RECOMENDADA | Registro, sección 7, decisión 2; Nota de Cerebro 13 | Aprobado |
| 6 | F-5, apartado 3, y acta de instalación, acuerdo SÉPTIMO: una fila por programa vigente | Corte del expediente único, E10 | Aprobado el 07/12/2026, con los nombres PLAN_FOLIO_N y PLAN_ALCANCE_N (depende de que «Planes y programas» admita varios programas) |

Sin cambio de texto: puntos de productividad y de visita de inspección en el F-1 (Notas de Cerebro 11 y 12), puntos del plan en el orden del día (Nota 13), plan aprobado con constancia (Nota 14) y acceso a los F-2 (Nota 9). Son reglas del sistema y están en la especificación.

---

## Cambios de la versión 1.2 (25/12/2026)

| # | Cambio | Fuente | Estado |
| --- | --- | --- | --- |
| 1 | Bases: Apéndice 1, diagrama de una página con dos partes (A, sesiones y acuerdos; B, opinión de la Base 14) | Encargo CYA-23 de Axia Compliance; registro, K21; mapa, punto 31; petición del usuario del 23/12/2026 | Aprobado el 25/12/2026 |
| 2 | Bases: Apéndice 2, documentos de referencia | Los mismos | Aprobado el 25/12/2026 |

El texto de las Bases 1 a 20, el acta, el oficio y los formatos F-1 a F-5 no cambian. **Impacto en el sistema:** ninguna variable nueva; SINDICATO, DESIGNACION_OBRERA y CMPCA_MOD_PRODUCTIVIDAD activan además un renglón del Apéndice 2.
