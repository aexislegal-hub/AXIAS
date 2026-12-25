# Corte: revisión final de los formatos de integridad

Hilo «Revisar versión final de ética y anticorrupción» · 25/12/2026 · Corte 1, versión final · Estado: **aprobado por el usuario** el 25/12/2026 (tarjeta, «Sí, fusionar; quedan definitivos»; PR 186). Formatos: declaración de intereses (COMP-DI v1.2) y registro de regalos y atenciones (COMP-RG v1.1).

**Encargo (23/12/2026):** seguir la revisión final con los dos formatos de COMP-AN, que debían ajustarse a su versión 1.3, definitiva.

## I. Diagnóstico

Los formatos son breves y útiles, pero quedaron atrás de la política. COMP-DI no permitía cumplir el 6.4 (comunicar la medida por escrito) y pedía un dato que puede ser sensible sin necesitarlo. COMP-RG no permitía cumplir el 5.4 c) y el 5.5 (autorización previa) ni reunía los datos para clasificar un regalo. Ninguna ley obliga a tener estos formatos: su valor es preventivo y probatorio (LGRA, art. 25). Lo que sí pide la ley es cómo se tratan los datos.

## II. Cambios desde la última aprobación del usuario

- **COMP-DI:** solo la pregunta 6, limitada en la revisión cruzada (v1.1, 23/12/2026).
- **COMP-RG (v1.0, 18/12/2026):** ninguno.

## III. Propuestas

| # | Formato | Problema | Cambio | Tipo |
|---|---|---|---|---|
| 1 | COMP-DI, 1 | Pide decir si la relación es de pareja o de parentesco; puede revelar la preferencia sexual | Basta el nombre; la medida es la misma | Obligatorio (LFPDPPP, arts. 2, fr. VI, y 12) |
| 2 | COMP-DI, cierre | No recoge consentimiento expreso para un dato sensible que alguien escriba | La firma lo recoge, para un solo fin | Obligatorio si hay datos sensibles (LFPDPPP, art. 8) |
| 3 | COMP-DI, tipo | Falta el de quien ya trabajaba | «Inicial» | Error |
| 4 | COMP-DI | Sin comunicación escrita de la medida | Hoja de resolución, en lugar de la nota interna | Error |
| 5 | COMP-DI, cierre | Compromiso menor que el 6.2 c) y el 6.3 | Aviso antes de intervenir y abstención | Error |
| 6 | COMP-DI, cierre | «Verdadera y completa» sobre terceros | «Hasta donde sé»; se define «pariente» | Error |
| 7 | COMP-DI, 4 y 5 | No dicen que son informativas; la 4 imprime una instrucción | Se aclara; la 4 sale solo cuando procede. TXT-AN-DI-ANUAL ya no dice «seis» | Error |
| 8 | COMP-DI, inicio | No dice que declarar no es falta | Se agrega | Recomendable |
| 9 | COMP-RG | Sin solicitud previa | Dos trámites nuevos y su decisión | Error |
| 10 | COMP-RG | Sí o no a «algo en curso» | Se elige cuál | Error |
| 11 | COMP-RG | No pregunta qué es | Cinco tipos | Error |
| 12 | COMP-RG | No pregunta si lo pidió ni si fue a cambio de algo | Dos preguntas | Error |
| 13 | COMP-RG, decisión | Iguales opciones en todos los casos | Según trámite y clasificación; tomar nota de lo que ya ocurrió | Error |
| 14 | COMP-RG, decisión | No prevé a Recursos Humanos ni a la Dirección | Lo asigna el sistema | Error |
| 15 | COMP-RG, valor | Obliga a una cantidad | «No sé» (EI2), por persona, y suma de doce meses | Error |
| 16 | COMP-RG, carta | Sin destinatario ni firma; no cubre la donación | Carta completa y su variante | Recomendable |
| 17 | COMP-RG | Sin aviso de privacidad ni canal | Una línea | Recomendable |

**Diagrama y referencias:** ninguno los lleva (carátula, 4.1).

**Descartado:** pedir firma a quien registra un regalo (lo hace en su portal, con su usuario); pedir el parentesco exacto en las preguntas 2, 5 y 6 (no cambia la medida).

## IV. Interpretación y riesgo que permanece

- La LFPDPPP permite tratar datos sin consentimiento cuando derivan de una relación jurídica (art. 9), pero no es claro que esa excepción alcance a los sensibles. Por eso se pide el consentimiento expreso. El consentimiento de una persona trabajadora puede discutirse por la subordinación; lo que más protege es no pedir el dato (propuesta 1).
- Negarse a aceptar el uso de los datos no libera de declarar: la obligación es del Reglamento. En ese caso, Recursos Humanos recibe la declaración sin el dato sensible.

## V. Escenarios revisados

Persona que ya trabajaba; exservidora pública; pareja en la misma línea de mando; conflicto sin medida; único dueño; regalo pedido; tarjeta de regalo que no puede devolverse; cena que ya ocurrió; viaje durante un concurso; regalo dado sin autorización; valor desconocido; regalo de una persona de Recursos Humanos. Se comprobó que los formatos se leen bien en todas las combinaciones de sus condiciones: 32 la declaración y 36 el registro.

## VI. Verificación

LFPDPPP, arts. 2, 8, 9 y 12, en el PDF de la Cámara de Diputados. El aviso de privacidad para personas trabajadoras de Axia RH ya cubre la declaración y el registro (inciso k y finalidad p); no necesita cambios.

## VII. Decisión del usuario (25/12/2026)

Aprobados los dos formatos, con las 17 propuestas; quedan definitivos. Las declaraciones ya firmadas siguen vigentes; no se piden de nuevo.

## Impacto en el sistema

| Variable | Nivel | Tipo | Validación | Qué texto activa |
|---|---|---|---|---|
| COMPLIANCE_DI_TIPO | Evento | Agrega «inicial» (ya pedido, PL-44) | — | COMP-DI, pregunta 4 |
| COMPLIANCE_DI_ESTADO | Evento | Sin cambio | — | COMP-DI, hoja de resolución |
| COMPLIANCE_DI_FECHA, COMPLIANCE_DI_RESOLUCION_FECHA | Evento | Fecha | — | COMP-DI |
| COMPLIANCE_DI_MEDIDA_DESDE, COMPLIANCE_DI_MEDIDA_HASTA | Evento | Fecha opcional | HASTA ≥ DESDE | COMP-DI, hoja de resolución |
| COMPLIANCE_RG_TRAMITE | Evento | Recibido · Dado · Solicitud para dar · Solicitud de viaje | V19 | COMP-RG, renglones y decisión |
| COMPLIANCE_RG_TIPO, COMPLIANCE_RG_EN_CURSO | Evento | Catálogos | 5.4; V20 | Ninguno; clasifican |
| COMPLIANCE_RG_SOLICITADO, COMPLIANCE_RG_A_CAMBIO | Evento | Sí/No | 5.4 | Ninguno; clasifican |
| COMPLIANCE_RG_FECHA, COMPLIANCE_RG_RESUELVE | Evento | Fecha; RH · Comité · Órgano · Único socio | COMP-AN 5.4 b) y 6.5 | COMP-RG |
| COMPLIANCE_RG_ACUMULADO | Evento, calculada | Moneda | 5.4 | COMP-RG, valor |
| COMPLIANCE_RG_DECISION | Evento | Agrega «Se toma nota», «Autorizado» y «No autorizado» | V20 | COMP-RG, cartas |

Los nombres se piden a Axia Plataforma en PL-46.
