# Revisión de la corrida 4 — respuestas de Axia CYA

Cerebro de Axia CYA · 09/12/2026. Responde al paquete 4 del documento «Corrida 4: puntos por revisar» del programador (09/12/2026), con las claves del programador. Las reglas comunes que ya resolvió Axia Plataforma (`axia-plataforma/revision-corrida-4.md`) no se repiten. Estas respuestas son Notas de Cerebro sobre las especificaciones de Axia CYA y prevalecen sobre su texto donde difieran. Son provisionales hasta la revisión final del usuario.

---

## 1. Claves A4

| Clave | Respuesta | Especificación que modifica |
|---|---|---|
| A4.1 | **El sistema está bien; el caso 1 estaba mal.** Con 40 personas, sin MOD_PRUEBA y CMPCA_PLANTILLA_RECOMENDADA = 10, la leyenda es «Recomendada para su empresa» (§1.2). Caso corregido: espera «Recomendada»; con 10 personas o menos espera «No obligatoria» | Comisión, caso 1 |
| A4.2 | Se confirma: al agotarse la prórroga sigue «En renovación» con alerta, y la obligación entra al plan anual (CYA-CMPCA-INT, «Prórroga agotada») | — |
| A4.3 | Se confirma la casilla, con un requisito: para guardar el F-3 se carga el acuerdo firmado de forma autógrafa por todas las personas integrantes propietarias. La casilla sola no acredita la unanimidad | Comisión §4.5 |
| A4.4 | **Se corrige el sistema.** Las personas electas en la D-02 se precargan en la integración (propietarias y suplentes según el acta) y RH confirma. Al confirmar se aplican las validaciones de §4.2 (no confianza, centro en el alcance, igual número por parte). RH puede corregir con motivo | Comisión §6.4 |
| A4.5 | *(Corregida el 13/12/2026: rige `revision-corrida-5.md`; solo se protege la A calculada.)* **Se corrige.** La regla protege solo la A calculada. Si RH subió una prioridad a mano, puede regresarla a la prioridad calculada, nunca por debajo de ella. Queda en la bitácora | DNC §7.4 |
| A4.6 | **Se corrige.** No se imprime texto del artículo que el Reglamento no entrega. Se cita el número y el título: «artículo {número} del Reglamento Interior de Trabajo, “{título}”». Si el Reglamento llega a entregar el texto, se sigue citando así (la DNC remite, no transcribe) | DNC (dato ART_30) |
| A4.7 | Se confirma. §11.2 rige los documentos de necesidades (DNC-1, DNC-4, DNC-5). La constancia de la consulta es la evidencia del subinciso 2) del 8.2 i) de la NOM-035 y por eso lleva nombres, fechas y si respondió, sin el contenido. No se entrega a la Comisión | DNC §11.2 (excepción expresa) |
| A4.8 | Se confirma. El plan que se aprueba después nombra a los anteriores; el primero no se modifica para nombrarlo. El caso 37 se corrige: la remisión es de uno solo | Planes, caso 37 |
| A4.9 | Se confirma | — |
| A4.10 | Se confirma | — |
| A4.11 | Se confirma (integración de la Comisión y sexo de las personas a la fecha del DC-2) | — |
| A4.12 | Se confirma | — |
| A4.13 | **Se corrige: una alerta por centro**, con la lista de puestos sin curso, para que coincida con la obligación CYA-PPC-PUESTO-{centro} del plan anual. Con varios planes, un plan no «tiene» el faltante: lo tiene el centro | Planes §1.3 |
| A4.14 | Se confirma (2 días hábiles) | — |
| A4.15 | Resuelta por Axia Plataforma (documento de la baja: correo con archivo) | — |
| A4.16 | Se confirma: CAP-019 es por integrante de la comisión de seguridad. Lo disparan los eventos de integrante que envía Axia NOMs, no el cambio de puesto | Gestión §2.3 |
| A4.17 | Se confirma: rige la Nota de Cerebro 3 | — |
| A4.18 a A4.20 | Resueltas por Axia Plataforma (reglas comunes) | — |
| A4.21 | Se confirma | — |
| A4.22 | **Se corrige.** La cláusula del rubro 6 se toma del texto vigente del modelo de contrato de Axia RH (cláusula de capacitación inicial), no del contrato de una persona. La revisión por persona (contrato firmado cargado) sigue igual | Expediente §6 y §5.2 |
| A4.23 | Se confirma | — |
| A4.24 | Se confirma: el acceso dura hasta la fecha límite aunque ya se haya presentado el escrito | — |
| A4.25 | Ver sección 2 | Plan anual y conservación §1.2 |
| A4.26 | Se confirma (30 días hábiles antes de SIRCE_FECHA_LIMITE) | — |
| A4.27 | **Se corrige.** Una fila sale como «Cumplida» solo con el acto que la regulariza. Si sale porque la obligación dejó de aplicar (la Comisión deja de ser obligatoria al bajar la plantilla, un centro se da de baja, un periodo se anula), sale como «No aplica», con motivo y fecha, y no cuenta como regularizada | Plan anual y conservación §1.2 |

## 2. A4.25 — fecha de la DNC en el plan anual

**El documento del programador no es correcto en el fundamento.** La NOM-035-STPS-2018, numeral 8.2, inciso i), subinciso 3), pide detectar las necesidades de capacitación **al menos cada dos años** (texto del DOF verificado). Esa es la fecha normativa.

| Fecha | Cálculo | Uso |
|---|---|---|
| DNC_FECHA_TOPE (calculada) | DNC_FECHA_CIERRE de la última DNC aprobada + tope de la tabla normativa (hoy 24 meses; NOM-035, 8.2 i) 3) | PAC_REFERENCIA_FECHA de CYA-DNC, con referencia **Plazo normativo**. Es la misma fecha que usa Axia NOMs en N035-16 |
| DNC_FECHA_SIGUIENTE | La que ocurra primero entre DNC_FECHA_CIERRE + DNC_PERIODICIDAD_MESES (12 por omisión) y el inicio del plan sucesor | Plazo interno: alertas del módulo y estado «Vencida». No es la referencia del plan anual |

CYA-DNC entra al plan anual como hoy (DNC vencida o primera DNC sin aprobar, solo sin Axia NOMs), pero su referencia es DNC_FECHA_TOPE. Sin DNC previa, **Vigente**. Así el resultado coincide con N035-16 y la advertencia del plan anual se calcula con la fecha que fija la norma, no con la que eligió la Empresa.

## 3. Claves N4

| Clave | Respuesta |
|---|---|
| N4.1 | **Atendido el 09/12/2026.** Los seis «Modelo» ya están en `axia-cya/modelos/`. AEXIS los subió a `axia-cya/modelos/` con el mismo nombre del documento del proyecto. La programación toma de ahí los textos que se imprimen |
| N4.2 | Aceptado por ahora (papel y acuse físico), hasta la conversación «Firma electrónica» |
| N4.3 | El orden A a U está en «Modelo - Constancias y SIRCE», sección «Archivo de carga». El mapa por omisión se programa con esa tabla; cada versión de la plantilla del SIRCE que cargue AEXIS lo confirma |
| N4.4 | La lista es la del contrato 0.2 del modelo de constancias: °, !, ", /, #, $, %, &, paréntesis, =, ?, ¡, *, ¨, corchetes, <, >, comas, apóstrofos y guiones medios. Se carga en la tabla global editable (Plataforma, A2.5 y N4.4). La lista provisional del sistema se sustituye por esa |
| N4.5 | Se programa en Axia CYA: al recibir CONS_ANONIMIZAR, la línea quita nombre, CURP y vínculo con la persona de las respuestas de la DNC, las evaluaciones de jefatura, las brechas y el GC-6; conserva los totales por área, puesto y curso, y confirma a la plataforma |
| N4.6 | Cada copia individual del PPC-3 con acuse se registra como documento de la persona (DOC_FOLIO tipo PPC, subtipo PPC3, con la persona). Así sigue la fila 1 de Axia RH. El programa del puesto sigue su propia fila |
| N4.7 | Se programa el estado del GC-2: Activo · Baja, con fecha y motivo. La baja es el evento de conservación de la fila 8. Un agente en baja no se programa en cursos nuevos; sus cursos impartidos no cambian |
| N4.8 | Resuelta por Axia Plataforma: «Sin porcentaje» |

## 4. Notas de otros paquetes que tocan a Axia CYA

- **A2.1:** se confirma que Axia CYA lee alta y reingreso (capacitación inicial, PPC-3 y DNC-5).
- **P3 / N1.3:** las pantallas de Axia CYA deben aplicar USUARIO_CENTROS antes de publicar, como pide Axia Plataforma.
- **N3.6 (Axia NOMs):** se quitan las cápsulas de la NOM-017; Axia CYA no tenía ese encargo y no hay nada que cambiar.

## 5. Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué activa |
|---|---|---|---|---|
| DNC_FECHA_TOPE | Calculada (configuración propia de Axia CYA) | Fecha | DNC_FECHA_CIERRE de la última DNC aprobada + tope de la tabla normativa; vacía sin DNC aprobada | PAC_REFERENCIA_FECHA de CYA-DNC |
| GC_AGENTE_ESTADO, GC_AGENTE_BAJA_FECHA, GC_AGENTE_BAJA_MOTIVO | Evento (agente) | Activo · Baja; fecha; texto | Motivo obligatorio con Baja | GC-2; programación de cursos; fila 8 de conservación |
