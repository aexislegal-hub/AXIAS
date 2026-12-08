# AXIA COMPLIANCE — Mapa

Versión 1.0 · 08/12/2026 · Preparado por el Cerebro de Axia Plataforma para arrancar la línea. Desde que exista el Cerebro de Axia Compliance, solo él escribe en este archivo.

---

## 1. Alcance (decisión del usuario del 15/11/2026)

**Entra:**
- integridad y anticorrupción: código de ética, política anticorrupción, regalos, atenciones y conflictos de interés, canal de denuncias e investigaciones;
- documento del Comité de Integridad y Disciplina;
- políticas legales: trabajo híbrido, teletrabajo y jornada flexible; protocolo contra la discriminación, la violencia y el acoso u hostigamiento sexual; prevención de riesgos psicosociales (con la NOM-035 de Axia NOMs);
- políticas organizacionales a las que remite el RIT: vestimenta, tecnologías de la información, vehículos (solo con VEHICULOS_ASIGNADOS = Sí), exámenes médicos y pruebas de alcohol y drogas, prevención de la fatiga, ergonomía y pausas activas, viáticos y traslados;
- el catálogo de políticas vigentes que alimenta el registro de acuses de Axia RH.

**Se queda en Axia RH:** el RIT y sus remisiones; el registro de acuses en el expediente; la alerta del transitorio quinto; la aplicación de la conducta 21.

**Por definir:** ver D4 (cláusulas con contratistas y expediente de subcontratación).

---

## 2. Avance

Todos los documentos del registro, sección 1, están **por diseñar**. No hay especificaciones ni cortes.

En el software existe ya una pestaña de Compliance con la gráfica «Cumplimiento por categoría» (Axia NOMs, corrida 1, punto 11). Su contenido se revisa cuando esta línea defina su tablero.

---

## 3. Dependencias

| Línea | Lo que necesita de Axia Compliance | Lo que Axia Compliance necesita de ella |
|---|---|---|
| Axia RH | Documento del Comité (COMITE_INTEGRANTES); políticas del art. 4 del RIT dentro de DIAS_EMISION_POLITICAS; política de TIC (carta responsiva y aviso de privacidad); política de registro de jornada (módulo 9); política de trabajo híbrido (art. 22) | Registro de políticas y acuses; catálogo de conductas; CANAL_DENUNCIAS y DIAS_ACUSE_DENUNCIA; variables de empresa, organigrama y alta |
| Axia NOMs | Política de prevención de riesgos psicosociales (N035-01, N035-08, EXP-035); medio de quejas (N035-14 y versión para el personal); protocolo de violencia laboral (8.2 g); lineamiento contra la discriminación (8.2 a 2); COMPLIANCE_POLITICA_ADICCIONES (NOM-030); recepción de canalizaciones de la comisión (NOM-019, 6.4); cláusula con contratistas (NOM-017) | Política de teletrabajo redactada en la NOM-037 |
| Axia CYA | Catálogo de capacitaciones por política; misión, visión y valores | — |
| Axia Plataforma | Qué reporta AEXIS a la Empresa de cada denuncia; obligaciones para el plan anual; filas de la tabla de conservación; tipos de aviso | Canal (expedientes solo AEXIS), registro de lectura, firma, bitácora, conservación, diccionario |

---

## 4. Decisiones del usuario para arrancar

| # | Decisión | Propuesta |
|---|---|---|
| D1 | **Un solo canal de denuncias** para el RIT (art. 74), el mecanismo de quejas de la NOM-035 (8.1 b) y el protocolo, o canales separados | Uno solo, con categorías. Nombre canónico CANAL_DENUNCIAS (ya existe en el RIT). COMPLIANCE_MEDIO_QUEJAS pasa a ser equivalencia en el diccionario (contradicción C2). Una persona no tiene que adivinar a dónde acudir, y la Empresa acredita un solo mecanismo |
| D2 | **Qué reporta AEXIS a la Empresa** de cada denuncia (decisión 37 de la plataforma) | Acuse y folio, categoría, estado, medidas de protección que pide aplicar, conclusión y medida propuesta. Nunca la identidad de quien denuncia sin su consentimiento. La Empresa decide e impone la medida por la ruta del RIT |
| D3 | **Quién investiga el acoso y el hostigamiento sexual**: el Comité de Integridad y Disciplina, una persona designada con perspectiva de género, o AEXIS | El protocolo designa a una persona investigadora capacitada (de AEXIS o designada por la Empresa) y el Comité resuelve. Evita que la investigación la haga un órgano donde puede haber jerarquía sobre la víctima |
| D4 | **Contratistas y subcontratación**: cláusula del contrato con contratistas (NOM-017) y expediente de subcontratación disponible en una inspección (informativo de Axia CYA) | Decidir si entran a Axia Compliance o esperan a una línea corporativa o REPSE. Recomendación: la cláusula de la NOM-017, aquí; el expediente REPSE, en su propio módulo (usuarios, decisión 41, ya lo deja para un módulo REPSE) |
| D5 | **Orden de trabajo** | Sección 8 |

---

## 5. Encargos recibidos

| Línea · fecha | Encargo | Dónde está |
|---|---|---|
| Axia CYA · 06/12/2026 | Catálogo de capacitaciones por política: destinatarios, periodicidad, si deriva de una obligación legal y preguntas de comprobación | `axia-cya/encargos-para-axia-compliance.md` |
| Axia CYA · 06/12/2026 | Informativo: una inspección de capacitación revisa subcontratación; valorar un expediente disponible en el momento | Ídem (ver D4) |
| Axia CYA · 06/12/2026 | Misión, visión y valores: nombres de variable para que la DNC los lea | Ídem. Ya están en el diccionario: EMPRESA_MISION, EMPRESA_VISION, EMPRESA_VALORES. Basta confirmarlo y marcarlo |
| Axia NOMs · 02 a 07/12/2026 | (1) Nombre canónico del medio de quejas (provisional COMPLIANCE_MEDIO_QUEJAS) · (2) exponer COMPLIANCE_POLITICA_ADICCIONES · (3) política de prevención de riesgos psicosociales con C4 resuelta · (4) recibir las canalizaciones de la comisión · (5) adoptar la política de teletrabajo de la NOM-037 cuando el usuario la apruebe | `axia-noms/mapa.md`, encargos para Axia Compliance (por conducto del usuario) |
| Axia NOMs · 07/12/2026 | Cláusula del contrato con contratistas: portar el equipo, recibir la CT, dar la lista de su personal; impedir el ingreso o suspender la actividad | NOM-017, especificación y anexo de contratistas (ver D4) |
| Axia RH · 15 y 20/11/2026 | Documento del Comité; políticas a las que remite el RIT; política de registro de jornada | `axia-rh/registro-de-decisiones.md` y `axia-rh/mapa-del-pmv.md` |

---

## 6. Contradicciones

C1 y C2: registro, sección 4.

---

## 7. Vigilancia normativa

Lista de la sección 13 de las instrucciones del proyecto. Ninguna fuente se ha verificado todavía en esta línea.

---

## 8. Orden de trabajo propuesto

Una conversación por documento:

1. **Canal de denuncias y protocolo** (con D1 a D3). Son obligación legal (LFT, 132, XXXI) y de la NOM-035, y de ellos dependen el RIT (arts. 71, 74 y 85), N035-14 y la versión para el personal de la NOM-035.
2. **Política de prevención de riesgos psicosociales.** Se revisa en una inspección de la NOM-035 (N035-01 y N035-08). Hay que ajustar C1.
3. **Documento del Comité de Integridad y Disciplina.** Lo necesita el RIT, art. 79.
4. **Políticas con efecto legal inmediato:**
   - tecnologías de la información;
   - exámenes médicos y alcohol y drogas (NOM-030);
   - registro de jornada;
   - trabajo híbrido;
   - adopción de la de teletrabajo.
5. **Código de ética** (con misión, visión y valores), anticorrupción, regalos y conflictos de interés.
6. **Políticas organizacionales:** vestimenta, vehículos, fatiga, ergonomía, viáticos.
7. **Catálogo de políticas** para el registro de acuses de Axia RH, el catálogo de capacitaciones de Axia CYA, las obligaciones del plan anual y los plazos de conservación.

**Por qué importa el orden comercialmente:** con el transitorio quinto del RIT, un cliente que deposita su RIT tiene DIAS_EMISION_POLITICAS días (60 por omisión) para emitir y comunicar sus políticas. Tenerlas listas es lo que permite cumplir ese plazo.
