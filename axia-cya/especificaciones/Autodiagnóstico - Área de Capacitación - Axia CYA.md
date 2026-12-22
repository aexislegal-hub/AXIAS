# AXIA CYA: autodiagnóstico laboral y de capacitación, área de Capacitación

Versión 1.0 · 22/12/2026 · Cerebro de Axia CYA. Atiende el encargo de Axia RH del 22/12/2026 (`axia-rh/encargos-para-axia-cya.md`): escribir el área de Capacitación del autodiagnóstico conjunto (`axia-rh/especificaciones/autodiagnostico-rh-y-cya.md` v1.1, sección 0).

**Estado:** **aprobada por el usuario el 22/12/2026, con F-6** (opción A de la sección 4). A petición del usuario, el Cerebro de Axia CYA la incorporó ese mismo día en `axia-rh/especificaciones/autodiagnostico-rh-y-cya.md` v1.2 (área de Capacitación, multa y casos de prueba). Es una excepción, solo para este cambio, a la regla de que Axia CYA no modifica axia-rh/. Si este documento cambia, el cambio se lleva también allá.

Respeta las reglas de encaje de la sección 0 de Axia RH:

- usa sus columnas y sus cuatro opciones de respuesta;
- usa claves F-n y no reutiliza ninguna;
- pesos de 1 a 3 y un hallazgo por pregunta, que dice «No puede mostrar…»;
- no pide montos ni nombres;
- seis preguntas, dentro del máximo recomendado;
- P-1 como única pregunta de perfil.

---

## 1. Qué cambia frente a la versión provisional

| # | Pregunta | Cambio | Por qué | Tipo |
|---|---|---|---|---|
| 1 | F-1 | Dice «plan y programas» y «todos los puestos de la empresa». El hallazgo agrega que el inspector coteja el plan con el organigrama | Así lo revisa la inspección (rubro 8 d de «Inspección en capacitación», referencia de la línea). Los requisitos son los del art. 153-H LFT y los arts. 9 a 12 del Acuerdo STPS del 14/06/2013 | Recomendable |
| 2 | F-2 | Agrega el formato DC-1. El hallazgo aclara que la comisión ya no se registra ante la STPS, pero debe existir y poder mostrarse | El Acuerdo de 2013 pide conservar el DC-1 y exhibirlo si se requiere (art. 8). La simplificación de mayo de 2026 eliminó el trámite STPS-04-004, pero no la obligación del art. 153-E. Sin esa aclaración, una empresa podría creer que ya no necesita la comisión | Recomendable |
| 3 | F-3 | Mismo texto. El fundamento cita los arts. 24 y 26 del Acuerdo, y ya no solo el 24 | El art. 24 regula la autentificación y el art. 26 la conservación de la imagen de las constancias, al menos del último año. Las dos cosas son lo que se exhibe | Corrección |
| 4 | F-4 | Mismo texto. El hallazgo dice «dentro de los 60 días hábiles siguientes a cada año del plan y a su término» | Art. 26 del Acuerdo. El Acuerdo del 04/04/2025 convirtió la lista en un aviso por formulario en línea y no cambió el plazo | Corrección |
| 5 | F-5 | Se pregunta por la terminación por no acreditar el periodo, no por «si alguien no pasó». La opción que no cuenta es «No he terminado ninguna relación por ese motivo». Lo que le pedirían admite la opinión del mismo día, si es anterior a la terminación | La opinión solo importa si la empresa terminó la relación. Con «no pasó», una empresa que conservó a la persona respondería No sin razón. La opinión del mismo día es la regla aprobada de la línea (mapa, decisión 8) | Corrección |
| 6 | **F-6 (nueva)** | Expediente de la capacitación impartida durante la capacitación inicial | Para terminar al vencer la capacitación inicial, la empresa tiene que probar dos cosas: que dio la capacitación y que la persona no adquirió los conocimientos (art. 39-B LFT). La DC-3 no sirve, porque solo la recibe quien aprueba (art. 153-V; registro de la línea, sección 8). Es lo que más se pierde en un juicio y casi nadie lo sabe | **Decisión del usuario** (sección 4) |
| 7 | Multa | El fundamento de la fila «Capacitación» dice «994 fr. IV, por incumplir el art. 132 fr. XV». F-5 y F-6 no imprimen multa | La fr. IV del art. 994 sanciona el incumplimiento del art. 132 fr. XV (capacitar en los términos del Capítulo III Bis), con 250 a 5,000 UMA. F-5 y F-6 no son obligaciones de ese capítulo: su consecuencia es perder la prueba en un juicio | Precisión |

**No se proponen más preguntas.** Se consideraron y se descartaron:

- **Diagnóstico de necesidades:** lo pide la NOM-035 y va en el autodiagnóstico de Axia NOMs.
- **Capacitación por NOM:** es de seguridad y salud, que está fuera del alcance (decisión 6 de Axia RH).
- **Programa de productividad:** no hay obligación expresa por empresa (art. 153-J, registro de la línea, sección 10).
- **Capacitación en violencia y acoso:** el art. 16 LFT la exige desde el 16/01/2026, pero el protocolo está fuera del alcance (decisión 6) y es de Axia Compliance.

---

## 2. Preguntas

**Versión de Axia CYA. Sustituye a la provisional cuando el usuario la apruebe.**

| Clave | Pregunta | Opción que no cuenta | Se muestra si | Peso | NE |
| --- | --- | --- | --- | --- | --- |
| F-1 | ¿Tiene por escrito un plan y programas de capacitación vigentes, por periodos de no más de dos años, que comprendan todos los puestos de su empresa? | — | Siempre | 3 | Sí |
| F-2 | ¿Puede mostrar el acta de integración de su comisión mixta de capacitación (o su formato DC-1) y las actas de sus sesiones del último año? | — | P-1 mayor que {{UMBRAL_CMPCA_PERSONAS}} | 3 | Sí |
| F-3 | De los cursos que dio en el último año, ¿cada persona que aprobó recibió su constancia (DC-3)? | — | Siempre | 2 | No |
| F-4 | ¿Avisó a la STPS, en su sistema en línea (SIRCE), de las constancias que entregó? | Todavía no vence el plazo | F-3 = Sí (cualquiera de las dos) o No sé | 2 | Sí |
| F-5 | Si terminó la relación de alguien porque no acreditó su periodo de prueba o de capacitación inicial, ¿tiene por escrito la opinión de la comisión mixta de capacitación, dada antes de la terminación? | No he terminado ninguna relación por ese motivo | P-1 mayor que {{UMBRAL_CMPCA_PERSONAS}} | 2 | Sí |
| F-6 | Si contrata con capacitación inicial, ¿puede mostrar qué capacitación recibió cada persona durante ese periodo (temas, fechas, horas y quién la dio) y cómo se evaluó? | No contrato con capacitación inicial | Siempre | 2 | Sí |

P-1 sigue activando F-2 y F-5. F-6 no depende del tamaño: la capacitación inicial existe en cualquier empresa.

---

## 3. Textos de los hallazgos

| Clave | Título | Por qué importa | Lo que le pedirían | Fundamento | Pasa a |
| --- | --- | --- | --- | --- | --- |
| F-1 | No puede mostrar un plan de capacitación vigente para todos los puestos | Es obligatorio sin importar el tamaño de la empresa. Dar cursos sin plan no basta, y el inspector coteja el plan con los puestos de su organigrama. | Plan y programas de capacitación (formato DC-2 o equivalente), formulados con la comisión mixta cuando existe | LFT 132 fr. XV, 153-A, 153-F Bis y 153-H; Acuerdo STPS DOF 14/06/2013, arts. 9 a 12 | Planes y programas |
| F-2 | No puede mostrar la comisión mixta de capacitación ni sus sesiones | Con más de {{UMBRAL_CMPCA_PERSONAS}} personas es obligatoria. Ya no se registra ante la STPS, pero debe existir: si no se muestra el acta, el inspector la da por no cumplida. | Acta de integración o formato DC-1, y actas de sesión | LFT 153-E; Acuerdo STPS DOF 14/06/2013, arts. 7 y 8 | Comisión mixta |
| F-3 | No puede mostrar constancias (DC-3) de los cursos del último año | El personal puede decir que tomó cursos, pero lo que cuenta es la constancia. Si no hubo cursos, tampoco hay forma de acreditar que capacita. | Constancias DC-3 autentificadas, con acuse | LFT 153-T y 153-V; Acuerdo STPS DOF 14/06/2013, arts. 24 y 26 | Constancias |
| F-4 | No puede mostrar el aviso de sus constancias a la STPS | Muchas empresas entregan constancias y olvidan el aviso. Se presenta dentro de los 60 días hábiles siguientes a cada año del plan y a su término. | Acuse del SIRCE | LFT 153-V; Acuerdo STPS DOF 14/06/2013, art. 26, y Acuerdo DOF 04/04/2025 | Constancias y SIRCE |
| F-5 | No puede mostrar la opinión de la comisión sobre quien no acreditó el periodo de prueba o la capacitación inicial | La ley pide tomar en cuenta esa opinión para terminar la relación sin responsabilidad. Si no existe o es posterior, la terminación es más difícil de sostener. | Opinión escrita de la comisión, anterior a la terminación o del mismo día | LFT 39-A y 39-B | Comisión mixta; terminación |
| F-6 | No puede mostrar la capacitación que dio durante la capacitación inicial | Para terminar la relación al concluir ese periodo, la empresa tiene que probar que dio la capacitación y que la persona no adquirió los conocimientos. La constancia DC-3 solo la recibe quien aprueba, así que no sirve para eso. Sin ese registro, la terminación puede tratarse como un despido. | Programa de la capacitación inicial, registro de lo impartido (temas, fechas, horas, quién la dio, asistencia) y evaluación | LFT 39-B y 153-V | Planes y programas (programa del puesto); gestión de cursos (expediente de la capacitación inicial) |

---

## 4. Decisión del usuario: F-6

| Opción | Efecto |
|---|---|
| **A (recomendada): agregar F-6** | El cuestionario pasa a 26 a 32 preguntas de evidencia, dentro de los diez minutos. Cubre la prueba que más se pierde en un juicio de terminación. Es peso 2 y no evidente, así que entra a los hallazgos cuando falta y no hay tres más graves |
| B: no agregarla | El área queda con cinco preguntas. La capacitación impartida durante la capacitación inicial no se revisa, aunque A-3 revisa que el contrato diga cuánto dura ese periodo |

---

## 5. Multa (fila de la sección 6 de Axia RH)

| Tema | Preguntas | Multa (veces la UMA) | Fundamento (LFT) |
| --- | --- | --- | --- |
| Capacitación | F-1 a F-4 | 250 a 5,000 | 994 fr. IV (incumplimiento del art. 132 fr. XV) |

Las claves de la fila y los montos no cambian; solo se precisa el fundamento. F-5 y F-6 no imprimen multa. Fuente del art. 994: texto consolidado en mley.mx, consultado el 22/12/2026, con la fr. III reformada el 04/04/2024 y la última adición el 01/05/2026. El texto oficial de la Cámara de Diputados (última reforma DOF 14/05/2026) no se pudo leer completo en esta sesión. **Por confirmar en la fuente oficial.**

---

## 6. Casos de prueba que cambian (sección 9 de Axia RH)

Solo cambian si el usuario elige la opción A. F-6 se muestra siempre: suma una pregunta a cada caso. En ningún caso cambian el color ni los hallazgos.

| # | Preguntas (antes → con F-6) | Resultado | Hallazgos | Comprobación |
|---|---|---|---|---|
| 1 | 28 → 29 | Igual | Igual | F-6 en «Sí, y lo puedo mostrar» |
| 2 | 30 → 31 | Igual | Igual | Ídem |
| 3 | 31 → 32 | Igual | Igual | Ídem |
| 4 | 28 → 29 | Ámbar | A-1, B-1, B-2, B-5, F-1 | F-6 es peso 2 sin documento: va después de las de peso 3 y no entra entre los cinco |
| 5 | 25 → 26 | Rojo | A-1, B-1, B-2, B-5, F-1 | F-6 en No es peso 2 no evidente: queda después de las de peso 3 |
| 6 | 28 → 29 | Igual | F-1 | F-6 acreditable |
| 7 | 26 → 27 | Rojo; Capacitación en ámbar | Igual (regla 5) | Capacitación con 10 personas: F-1 (3), F-3 (2), F-4 (2) y F-6 (2). Con F-4 en No: 7/9 = 78 %, ámbar |
| 8 | 28 → 29 | Ámbar | F-4 | 7/9 = 78 %, ámbar, igual que antes (5/7 = 71 %) |
| 9 a 13 y 15 a 17 | +1 cada uno | Igual | Igual | F-6 acreditable (casos 15 a 17 de la v1.1 de Axia RH, registro electrónico por centro) |
| 14 | 27 → 28 | Verde | Ninguno | F-6 en «No contrato con capacitación inicial», que no cuenta |

Axia RH no tiene que volver a correr las 200,000 combinaciones. F-6 tiene peso 2 y texto de hallazgo, así que la garantía de su sección 5 se mantiene.

---

## 7. Al contratar

Se aplica la sección 7 de Axia RH. Las respuestas pasan a Axia CYA solo si la empresa contrató esta línea. Por clave:

- **F-1:** pendiente en planes y programas: plan vigente que comprenda todos los puestos.
- **F-2:** pendiente en la comisión mixta: integración o carga del acta existente.
- **F-3 y F-4:** pendiente en constancias y SIRCE: carga de constancias externas y del acuse.
- **F-5:** pendiente en la comisión mixta: opinión F-2 en las próximas terminaciones. No se reconstruye una opinión pasada.
- **F-6:** pendiente en planes y programas (programa de capacitación inicial por puesto) y en gestión de cursos (GC-5).

Nada entra como cumplido. El EXP-2, autodiagnóstico interno, no cambia.

---

## 8. Verificación de fuentes

- **Acuerdo STPS del 14/06/2013:** arts. 7, 8, 9 a 12, 24 y 26, cotejados por la línea el 06/12/2026 y el 07/12/2026 (registro, secciones 3, 6, 7 y 8). Cumple el punto 3 del encargo: F-3 y F-4 citan ese Acuerdo.
- **Acuerdo del 04/04/2025:** solo cambia el trámite STPS-04-002. La lista de constancias pasa a aviso por formulario en línea en el SIRCE, el DC-4 queda sin efectos y no cambian los plazos (registro, sección 3).
- **Acuerdo de simplificación de mayo de 2026:** elimina el trámite STPS-04-004, constitución de la comisión, sin eliminar la obligación (registro, sección 3; SIDOF, nota 5788734).
- **LFT 39-A, 39-B, 132 fr. XV, 153-A, 153-E, 153-F Bis, 153-H, 153-J, 153-T y 153-V:** cotejados por la línea contra el texto con última reforma DOF 14/05/2026 (registro, secciones 3, 7, 8 y 10).
- **LFT 994 fr. IV:** ver sección 5, por confirmar en la fuente oficial.

---

## Impacto en el sistema

No se crea, cambia ni elimina ninguna variable. F-6 usa las columnas, las opciones y las reglas de cálculo de la especificación de Axia RH, y usa {{UMBRAL_CMPCA_PERSONAS}} igual que F-2 y F-5. Con la opción A, Axia RH agrega F-6 a su lista de claves y RHCYA_AUTODIAG_BANCO_VERSION sube de versión. Así lo pide su sección 5: un informe ya enviado no se regenera con otra versión.
