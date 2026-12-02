# NOM-019 — Modelo CSH-10: nombramiento y constancia de integrante de la comisión

Conversación NOM-019 · 02/12/2026 · Estado: **borrador para revisión**. No es la versión final para programación.

**Origen.** Decisión del usuario (02/12/2026, provisional): entregar a cada integrante un documento personal de su designación, en hoja membretada de la Empresa. Es una **buena práctica**: la NOM-019 no lo exige. La integración se acredita con el acta CSH-3.

**Para qué sirve:**
- Formaliza el cargo ante la persona.
- Le dice por escrito qué hace, cuánto dura y qué garantías tiene.
- Ayuda a la entrevista del inspector, en la que al menos dos integrantes deben confirmar que forman parte de la comisión (12.3, criterio de 5.1). También sirve para la entrevista sobre facilidades (5.7).

**Dos variantes, por una razón legal.** A la representación de la Empresa la nombra la Empresa (5.2). A la de las personas trabajadoras la designan ellas mismas (6.2) o el sindicato. Si la Empresa le entregara un «nombramiento» a un representante obrero, el documento sugeriría que la Empresa lo eligió. Esto contradice la decisión de no intervenir en la designación obrera y daría pie a impugnarla. Por eso:

| Variante | Destinatario | Título | Qué acredita |
|---|---|---|---|
| A | Representación de la Empresa | Nombramiento | Que la Empresa la designó, con base en sus funciones |
| B | Representación de las personas trabajadoras | Constancia de integración | Que fue designada por las personas trabajadoras o por el sindicato y que se integró a la comisión por el acta |

Reglas:
- Se emite **una por integrante**, en forma automática, cuando CSH-3 queda firmada. En el acta de actualización solo se emite a quien entra o cambia de cargo. En la renovación, a todas las personas, porque los cargos se alternan.
- Va en la **hoja membretada de la Empresa**, la empleadora de la persona integrante (EMPRESA_MEMBRETE; encargo a Axia RH). Sin marca AEXIS ni Axia. En una Empresa REPSE con comisión en la instalación de un cliente, el membrete es el de la Empresa, nunca el del cliente.
- Sin cifras: el periodo se imprime como fecha calculada.
- Arial; PDF generado en el servidor, con la hoja membretada como imagen de fondo en cada página, por el mismo mecanismo que AEXIS_MEMBRETE.

---

## CSH-10. Variante A — Nombramiento (representación de la Empresa)

**NOMBRAMIENTO COMO INTEGRANTE DE LA COMISIÓN DE SEGURIDAD E HIGIENE**

Folio: {{CSH_CONSTANCIA_FOLIO}}

{{CSH_INT_NOMBRE}}
{{CSH_INT_PUESTO}} · {{CSH_INT_AREA}} · {{CSH_INT_TURNO}}
Presente

{{PATRON_RAZON_SOCIAL}} (la Empresa), por conducto de {{REP_NOMBRE}}, con fundamento en el artículo 509 de la Ley Federal del Trabajo y en la Norma Oficial Mexicana NOM-019-STPS-2011, le comunica que, por las funciones que desempeña, la designó como su representante en la comisión de seguridad e higiene del centro de trabajo {{CENTRO_NOMBRE}}, según consta en el acta del {{CSH_ACTA_FECHA}}.

**1. Cargo y periodo.** [SI TRAMO019 = ≥15]Ocupa el cargo de {{CSH_INT_CARGO}} de la comisión.[FIN SI][SI TRAMO019 = <15]Integra la comisión como representante de la Empresa.[FIN SI] El nombramiento concluye el {{CSH_PERIODO_FIN}}.

**2. Funciones.**
[SI CSH_INT_CARGO = Coordinador]
Preside la comisión. Integra el programa anual de recorridos de verificación y lo presenta a la Empresa. Coordina los recorridos y las investigaciones de accidentes y enfermedades de trabajo. Elabora las actas con el secretario, las entrega a la Empresa y da seguimiento a las medidas propuestas. Propone el programa anual de capacitación de la comisión.
[FIN SI]
[SI CSH_INT_CARGO = Secretario]
Convoca a las reuniones y a los recorridos. Elabora las actas con el coordinador y recaba las firmas. Custodia el expediente de la comisión. Integra el programa anual de capacitación de la comisión.
[FIN SI]
[SI CSH_INT_CARGO = Vocal]
Participa en las reuniones, los recorridos y las investigaciones. Identifica en su área agentes, condiciones peligrosas o inseguras y actos inseguros. Revisa las actas y participa en el seguimiento de las medidas. Suple al {{CSH_INT_SUPLE_CARGO}} en sus ausencias temporales.
[FIN SI]
[SI TRAMO019 = <15]
Integra el programa anual de recorridos y el de capacitación, y entrega las actas a la Empresa. Participa en los recorridos, las investigaciones y el seguimiento de las medidas.
[FIN SI]

**3. Lo que le corresponde.** Desempeña estas funciones dentro de su jornada de trabajo y sin descuento de salario. Tiene acceso a las áreas del centro para los recorridos y a la información que requiera la comisión. Recibe un curso de inducción y capacitación anual. Opera en la plataforma de la Empresa con el equipo que esta le proporcione.

**4. Lo que le pedimos.** Participar en los recorridos y las reuniones programados; tratar con confidencialidad la información personal a la que acceda; y canalizar sin demora al mecanismo que la Empresa tiene establecido cualquier reporte de violencia laboral o de un acontecimiento traumático severo que reciba.

**5. Condiciones de trabajo.** Este nombramiento no modifica su puesto, su salario ni sus demás condiciones de trabajo.

**6. Conclusión anticipada.** El nombramiento termina antes del {{CSH_PERIODO_FIN}} si la Empresa designa a otra persona, si deja de laborar en el centro o por las demás causas de sustitución previstas en el acta de la comisión.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________
{{REP_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}

**Acuse de recibo**

Recibí este nombramiento.

______________________________
{{CSH_INT_NOMBRE}}
Fecha: {{CSH_CONSTANCIA_ACUSE_FECHA}}

---

## CSH-10. Variante B — Constancia de integración (representación de las personas trabajadoras)

**CONSTANCIA DE INTEGRACIÓN A LA COMISIÓN DE SEGURIDAD E HIGIENE**

Folio: {{CSH_CONSTANCIA_FOLIO}}

{{CSH_INT_NOMBRE}}
{{CSH_INT_PUESTO}} · {{CSH_INT_AREA}} · {{CSH_INT_TURNO}}
Presente

{{PATRON_RAZON_SOCIAL}} (la Empresa) hace constar que usted fue designado [SI SINDICATO = Sí]por {{SINDICATO_NOMBRE}}[FIN SI][SI SINDICATO = No]por las personas trabajadoras del centro de trabajo[FIN SI] como su representante en la comisión de seguridad e higiene del centro de trabajo {{CENTRO_NOMBRE}}, y que se integró a la comisión según consta en el acta del {{CSH_ACTA_FECHA}}, conforme al artículo 509 de la Ley Federal del Trabajo y a la Norma Oficial Mexicana NOM-019-STPS-2011.

**1. Cargo y periodo.** [SI TRAMO019 = ≥15]Ocupa el cargo de {{CSH_INT_CARGO}} de la comisión, por elección de la representación de las personas trabajadoras.[FIN SI][SI TRAMO019 = <15]Integra la comisión como representante de las personas trabajadoras.[FIN SI] Su designación concluye el {{CSH_PERIODO_FIN}}.

**2. Funciones.**
[SI CSH_INT_CARGO = Coordinador]
Preside la comisión. Integra el programa anual de recorridos de verificación y lo presenta a la Empresa. Coordina los recorridos y las investigaciones de accidentes y enfermedades de trabajo. Elabora las actas con el secretario, las entrega a la Empresa y da seguimiento a las medidas propuestas. Propone el programa anual de capacitación de la comisión.
[FIN SI]
[SI CSH_INT_CARGO = Secretario]
Convoca a las reuniones y a los recorridos. Elabora las actas con el coordinador y recaba las firmas. Custodia el expediente de la comisión. Integra el programa anual de capacitación de la comisión.
[FIN SI]
[SI CSH_INT_CARGO = Vocal]
Participa en las reuniones, los recorridos y las investigaciones. Identifica en su área agentes, condiciones peligrosas o inseguras y actos inseguros. Revisa las actas y participa en el seguimiento de las medidas. Suple al {{CSH_INT_SUPLE_CARGO}} en sus ausencias temporales.
[FIN SI]
[SI TRAMO019 = <15]
Convoca a los recorridos, recaba las firmas y custodia el expediente de la comisión. Participa en los recorridos, las investigaciones y el seguimiento de las medidas.
[FIN SI]

**3. Lo que la Empresa le garantiza.** Desempeña estas funciones dentro de su jornada de trabajo y sin descuento de salario. Tiene acceso a las áreas del centro para los recorridos y a la información que requiera la comisión. Recibe un curso de inducción y capacitación anual. Opera en la plataforma de la Empresa con el equipo que esta le proporcione, sin obligación de usar un dispositivo propio. Su participación en la comisión, sus opiniones y sus propuestas no serán motivo de represalia, sanción ni trato diferenciado.

**4. Confidencialidad y reportes.** La información personal a la que acceda en la comisión es confidencial. Si recibe un reporte de violencia laboral o de un acontecimiento traumático severo, canalícelo sin demora al mecanismo que la Empresa tiene establecido para ese efecto.

**5. Condiciones de trabajo.** Esta constancia no modifica su puesto, su salario ni sus demás condiciones de trabajo.

**6. Conclusión anticipada.** Su designación termina antes del {{CSH_PERIODO_FIN}} si [SI SINDICATO = Sí]el sindicato[FIN SI][SI SINDICATO = No]las personas trabajadoras[FIN SI] designan a otra persona, si deja de laborar en el centro, si pasa a ocupar un puesto de confianza o por las demás causas de sustitución previstas en el acta de la comisión.

{{LUGAR_FIRMA}}, a {{FECHA_FIRMA}}.

______________________________
{{REP_NOMBRE}}
Por {{PATRON_RAZON_SOCIAL}}

**Acuse de recibo**

Recibí esta constancia.

______________________________
{{CSH_INT_NOMBRE}}
Fecha: {{CSH_CONSTANCIA_ACUSE_FECHA}}

---

## Notas de redacción

1. **La variante B no dice «nombra» ni «designa» en boca de la Empresa.** La Empresa solo hace constar una designación ajena. Así el documento no contradice CSH-2 ni la decisión de no intervenir.
2. **Garantía de no represalia.** Va expresa en la variante B porque es la que protege a la persona frente a la Empresa (RIT, art. 41; acuerdo DÉCIMO PRIMERO de CSH-3). En la variante A sobra: la persona representa a la Empresa.
3. **«No modifica condiciones de trabajo».** Evita que el nombramiento se lea como un cambio de puesto o de funciones que deba pasar por el módulo 5 de modificaciones de Axia RH. El mismo criterio usa D-2 de la NOM-030. Si la Empresa decide pagar una compensación por el cargo, eso sí es una modificación y va por el módulo 5.
4. **Sin fuero.** El texto no promete estabilidad en el empleo ni inamovilidad: la ley no la da a los integrantes de esta comisión. Prometerla crearía un derecho que la Empresa no tiene por qué otorgar.
5. **Los bloques de funciones** resumen el 8.2 a 8.4 en lenguaje sencillo. El texto completo de la norma está en la inducción (Axia CYA).
6. **Vigencia en papel.** Una constancia impresa no se puede retirar. Por eso el punto 6 dice cuándo termina. En la plataforma, la sustitución, la baja o el fin del periodo marcan la constancia como «No vigente».
7. **El acuse** puede ser electrónico (FES) o autógrafo. Si la persona no acusa recibo, la constancia sigue siendo válida: el acuse es evidencia de entrega, no de aceptación del cargo, que ya consta en CSH-2 o en el oficio sindical y en CSH-3.

---

## Impacto en el sistema

| Variable | Nivel | Tipo y validación | Usa |
|---|---|---|---|
| EMPRESA_MEMBRETE | Empresa (Axia RH; **encargo**) | Imagen de la hoja membretada de la empresa empleadora, en PDF o PNG a tamaño carta, con versión y fecha de carga. Mientras Axia RH no la cree, se carga en la configuración NOMs de la empresa | CSH-10; disponible para cualquier documento de la familia que el cliente quiera en su papel membretado |
| CSH_CONSTANCIA_FOLIO | Sistema | Consecutivo por centro y por comisión | CSH-10 |
| CSH_CONSTANCIA_ACUSE_FECHA | Evento | Fecha y hora del acuse (FES) o de la carga del acuse autógrafo; opcional | CSH-10; expediente |
| CSH_CONSTANCIA_ESTADO | Sistema | Vigente / No vigente (sustitución, baja, cambio a confianza o fin del periodo) | Expediente; bandeja de la persona integrante |
| CSH_INT_NOMBRE, CSH_INT_PUESTO, CSH_INT_AREA, CSH_INT_TURNO, CSH_INT_CARGO | Derivadas de CSH_INTEGRANTES | Del alta (TRAB_NOMBRE, PUESTO, AREA, JORNADA_ID) y del acta | CSH-10 |
| CSH_INT_SUPLE_CARGO | Derivada | Coordinador o secretario de la misma representación que el vocal | CSH-10 (vocales) |

Variables existentes que se usan sin cambios: PATRON_RAZON_SOCIAL, REP_NOMBRE, CENTRO_NOMBRE, SINDICATO, SINDICATO_NOMBRE, TRAMO019, CSH_ACTA_FECHA, CSH_PERIODO_FIN, LUGAR_FIRMA y FECHA_FIRMA.

Reglas:
- Se genera al quedar firmada CSH-3: constitución y renovación, para todas las personas integrantes; actualización, solo para quien entra o cambia de cargo.
- La variante se elige según la representación de la persona en CSH_INTEGRANTES. La variante A nunca se emite a la representación de las personas trabajadoras.
- La firma el representante (e.firma o FES institucional) y se envía a la bandeja de la persona integrante para su acuse. Sin plataforma, se imprime para acuse autógrafo.
- No genera fila propia en la matriz: es buena práctica (BP) y su falta no cambia el estado de N019-01.

Encargos:
- **Axia RH:** EMPRESA_MEMBRETE en la configuración de la empresa, con versión. Es la contraparte del cliente de AEXIS_MEMBRETE y sirve a toda la familia.
- **Firma electrónica:** tipo de documento CSH-10, firmado por el representante, con acuse de la persona integrante.
