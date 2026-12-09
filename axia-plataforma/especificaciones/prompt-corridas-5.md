# Prompt para el programador — corrida 5 de la familia Axia

Preparado por el Cerebro de Axia Plataforma el 09/12/2026. Se pega tal cual.

---

Trae la última versión del repositorio AXIAS y lee primero `PROGRAMACION.md`. El repositorio es de solo lectura para ti: no hagas commits, ramas ni pull requests.

Esta corrida responde tu documento «Corrida 4: puntos por revisar». Las respuestas de cada línea, clave por clave, están en:
- `axia-plataforma/revision-corrida-4.md`;
- `axia-rh/especificaciones/corrida-5-modulos-axia-rh.md`, sección 1;
- `axia-noms/revision-corrida-4.md`;
- `axia-cya/revision-corrida-4.md`.

Donde una respuesta dice «se confirma», no hay cambio. Donde dice «se corrige» o «cambia», manda sobre el texto de la especificación. Las Notas de Cerebro del 09/12/2026 de cada especificación dicen lo mismo.

Carga en este orden:

1. **Axia Plataforma:** `axia-plataforma/especificaciones/corrida-5-funciones-de-plataforma.md`. Empieza por su sección 0, que son las condiciones para publicar:
   - la configuración compartida de la NOM-030;
   - el enlace de activación nunca en pantalla;
   - el filtro por centros;
   - el editor de tablas globales antes del 01/01/2027.

   Usa el diccionario vigente (v1.21).
2. **Axia RH:** `axia-rh/especificaciones/corrida-5-modulos-axia-rh.md`.
3. **Axia NOMs:**
   - las respuestas de `axia-noms/revision-corrida-4.md`, con sus Notas de Cerebro del 09/12/2026 en la NOM-017 y la NOM-035;
   - la NOM-035 v1.2;
   - la interfaz con Axia CYA v1.4;
   - la **NOM-037 v1.0 completa** (`axia-noms/especificaciones/NOM-037 - Especificación para programación.md`), de la que dependen los cambios de teletrabajo de Axia RH;
   - instalaciones de clientes REPSE: la sección 3 de `axia-noms/revision-corrida-4.md` (qué aplica en cada NOM) y la regla de `axia-plataforma/revision-corrida-4.md`, sección 3.
4. **Axia CYA:**
   - las respuestas de `axia-cya/revision-corrida-4.md`, con sus Notas de Cerebro;
   - los textos que se imprimen, que ahora están en `axia-cya/modelos/` (seis «Modelo»): sustituyen la redacción neutra de la corrida 4;
   - el orden de columnas del archivo del SIRCE (en «Modelo - Constancias y SIRCE») y la lista de caracteres prohibidos, que se carga en el editor de tablas globales.

**Reglas:**
- Lo que ya esté programado, verifícalo contra la especificación.
- Lo que cada archivo pone en «no entra» no se programa: usa lo que dice para mientras tanto.
- Si dos especificaciones chocan, no elijas: repórtalo a AEXIS con las secciones exactas.
- Las pantallas siguen las reglas generales de la plataforma aunque la especificación de la línea no las mencione.

**Al terminar cada paquete,** corre sus casos de prueba y vuelve a correr los de la corrida 4 que quedaron en parte o pendientes:
- plataforma: 9, 20 y los nueve de P5;
- NOM-017: caso 25;
- comisión de Axia CYA: caso 17, con una terminación completa.

Repórtale a AEXIS, en un solo documento con el formato del anterior:
- qué pasó;
- qué no se pudo programar como está escrito y por qué;
- las reglas ambiguas, con su sección;
- lo que falta para publicar.

No avances al siguiente paquete si el anterior tiene casos de acceso, firma o datos sensibles sin pasar.
