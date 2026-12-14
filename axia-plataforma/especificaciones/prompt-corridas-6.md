# Prompt para el programador — corrida 6 de la familia Axia

Preparado por el Cerebro de Axia Plataforma el 14/12/2026. Se pega tal cual.

---

Trae la última versión del repositorio AXIAS y lee primero `PROGRAMACION.md`. El repositorio es de solo lectura para ti: no hagas commits, ramas ni pull requests.

Esta corrida responde tu «Corrida 5 de Axia: reporte para AEXIS» (11/12/2026, PR #59) y agrega el canal de denuncias completo. Las respuestas de cada línea, clave por clave, están en:
- `axia-plataforma/revision-corrida-5.md`;
- `axia-rh/revision-corrida-5.md`;
- `axia-noms/revision-corrida-5.md`;
- `axia-cya/revision-corrida-5.md`.

Donde una respuesta dice «se confirma», no hay cambio. Donde dice «se corrige» o «cambia», manda sobre el texto de la especificación. Las Notas de Cerebro del 13/12/2026 y del 14/12/2026 de cada especificación dicen lo mismo.

Carga en este orden:

1. **Axia Plataforma:** `axia-plataforma/especificaciones/corrida-6-funciones-de-plataforma.md`.
   - Empieza por su sección 0. Son las correcciones de la corrida 5: días hábiles, aviso al representante legal, centros en módulos de toda la empresa y ZIP del EXP-037.
   - Después programa el canal de denuncias en el orden de su sección 2.1.
   - Usa el diccionario vigente (v1.24).
2. **Axia RH:**
   - las respuestas de `axia-rh/revision-corrida-5.md`: orden de causas del FD-3 (RIT, cambio 12 a) y votación por comisión en D-01 y D-02 (kit de PTU, Nota de Cerebro del 13/12/2026);
   - el canal de denuncias en el RIT (cambio 13): expediente con origen en el canal, FD-6, ruta del protocolo y acta de acuerdo del protocolo.
3. **Axia NOMs:** las respuestas de `axia-noms/revision-corrida-5.md`, con sus Notas de Cerebro en la NOM-037 y la NOM-035:
   - catálogos fijos de la NOM-037 frente a las tablas de sugerencias, que quedan en borrador hasta que AEXIS las apruebe;
   - adopción de la lista de verificación de teletrabajo dentro del acta de la NOM-019;
   - texto del correo de NOM035_ENVIOS, con el ajuste de plataforma de la sección 1 de la corrida 6;
   - N035-14 leyendo CANAL_DENUNCIAS.
4. **Axia CYA:** las respuestas de `axia-cya/revision-corrida-5.md`, aprobadas por el usuario, y `axia-cya/revision-corrida-4.md` corregida en A4.5. El acta de integración de la Comisión de capacitación toma las personas electas de su propia fila del D-02.

**Reglas:**
- Lo que ya esté programado, verifícalo contra la especificación.
- Lo que cada archivo pone en «no entra» no se programa: usa lo que dice para mientras tanto.
- Si dos especificaciones chocan, no elijas: repórtalo a AEXIS con las secciones exactas.
- Las pantallas siguen las reglas generales de la plataforma aunque la especificación de la línea no las mencione.
- Si al cargar no están en main los textos de Axia Compliance (`axia-compliance/modelos/`), programa la captura, los accesos y los flujos del canal, y deja la generación de esos documentos como pendiente en tu reporte (corrida 6, sección 2.1).

**Al terminar cada paquete,** corre sus casos de prueba. Después de la corrección de días hábiles, vuelve a correr todos los casos de plazos de las corridas 4 y 5 de todas las líneas.

Repórtale a AEXIS, en un solo documento con el formato del anterior:
- qué pasó;
- qué no se pudo programar como está escrito y por qué;
- las reglas ambiguas, con su sección;
- lo que falta para publicar.

No avances al siguiente paquete si el anterior tiene casos de acceso, firma o datos sensibles sin pasar. En el canal de denuncias, esto incluye los casos 5, 9, 11, 13 y 14 de la corrida 6.
