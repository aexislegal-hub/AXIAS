# Cuestionario de personalización del código de ética

Hilo 8 de Axia Compliance (código de ética y anticorrupción), con autorización del Cerebro de Axia Compliance · 18/12/2026 · Versión 1.0 · Estado: **aprobado por el usuario en revisión final el 18/12/2026**.

**Origen:** corte 3, versión final, del hilo 8, sección X (`axia-compliance/cortes/Corte - Código de ética y política de integridad y anticorrupción.md`, PR 33). El análisis, los escenarios, el impacto en el sistema y las decisiones B1 a B7 siguen en el corte.

**Convenciones:** Arial; «la Empresa»; «las personas trabajadoras»; sin marca AEXIS ni AXIA en lo que recibe la Empresa. Las variables `{{...}}`, las condiciones `[SI …] … [FIN SI]` y las notas entre corchetes en cursiva no se imprimen. Los nombres de variables nuevas se piden a Axia Plataforma (PL-15, 18/12/2026) y pueden cambiar al registrarse.

**Quién lo contesta:** la Empresa (Dirección o RH) al activar Axia Compliance y cuando cambie su operación. Propuesto por el usuario el 18/12/2026 y aprobado con la revisión final. Pantalla y variables pedidas a Axia Plataforma (PL-16).

---

**Para qué sirve.** Lo contesta la Empresa (Dirección o RH) al activar el código y cuando cambie su operación. Cada respuesta **agrega** texto o datos al código; ninguna quita las reglas mínimas del apartado 3, las consecuencias ni el canal. Las preguntas se refieren a riesgos de la operación, no a giros, para que el modelo siga siendo genérico. Lo que ya saben otras líneas no se pregunta (razón social, plantilla, sindicato, canal, puestos expuestos del organigrama).

**Reglas del cuestionario.**
- Nivel: configuración propia de Axia Compliance, por empresa.
- Cambiar una respuesta genera una nueva versión de COMP-CE. Si cambia el texto del apartado 3, pide firma nueva; si solo cambian el mensaje, la misión, la visión, los valores, las consultas o los formatos, basta un aviso con registro de lectura (mismo criterio que COMP-AN 13.1).
- «No sé» en CE-8 muestra la lista de actividades vulnerables en lenguaje llano y deja la respuesta pendiente; el código se emite sin 3.11 hasta que se conteste.

| # | Pregunta (como la ve la Empresa) | Respuesta | Variable | Qué activa en COMP-CE |
|---|---|---|---|---|
| CE-1 | ¿Cuál es la misión de la Empresa? ¿Y su visión? | Texto, opcional | EMPRESA_MISION, EMPRESA_VISION (existen) | Apartado 2 |
| CE-2 | ¿Cuáles son sus valores (hasta 7)? Para cada uno, en una frase: ¿cómo se nota en el trabajo diario? | Lista; descripción opcional por valor | EMPRESA_VALORES (existe) y descripción nueva por valor (EMPRESA_VALORES_DESCRIPCION, provisional) | Apartado 2: un valor por línea con su descripción. La plataforma puede sugerir valores frecuentes como ayuda, nunca como valor por omisión |
| CE-3 | ¿Quiere incluir un mensaje de la Dirección? ¿Quién lo firma? | Texto de 80 a 200 palabras, opcional; nombre y puesto | COMPLIANCE_CE_MENSAJE, COMPLIANCE_CE_MENSAJE_FIRMA | «Mensaje de la Dirección» antes del apartado 1 y frase en 1.3. Aviso al capturar: el mensaje no debe prometer beneficios, anunciar sanciones ni contradecir el código |
| CE-4 | ¿La Empresa vende, presta servicios o participa en licitaciones o concursos con entes públicos? | Sí/No | COMPLIANCE_CE_GOBIERNO | Párrafo de contratación pública en 3.4 |
| CE-5 | ¿La Empresa opera, vende o compra fuera de México, o trata con servidores públicos de otros países? | Sí/No | COMPLIANCE_CE_EXTRANJERO | Frase de servidores públicos extranjeros y leyes del lugar en 3.3 |
| CE-6 | ¿La Empresa vende o presta servicios directamente a consumidores finales? | Sí/No | COMPLIANCE_CE_CONSUMIDORES | 3.10 |
| CE-7 | ¿La Empresa forma parte de un grupo de empresas u opera con empresas de los mismos accionistas? | Sí/No | COMPLIANCE_CE_GRUPO | Frase de operaciones entre relacionadas en 3.5 |
| CE-8 | ¿La Empresa realiza alguna actividad que la ley contra el lavado de dinero considera vulnerable? Si sí, ¿quién recibe los reportes de operaciones inusuales? | Sí/No/No sé; nombre y puesto con Sí | COMPLIANCE_CE_LAVADO, COMPLIANCE_CE_LAVADO_RESPONSABLE | 3.11 |
| CE-9 | ¿Con quién, además de la jefatura, pueden consultar las personas sus dudas sobre el código? | Puesto o área, opcional; Recursos Humanos por omisión | COMPLIANCE_CE_CONSULTAS | 4.1 |
| CE-10 | ¿Hay personas que necesiten el código en otra lengua o en un formato accesible? ¿Cuál? | Lista, opcional: lengua indígena (cuál), lectura fácil, audio, braille, otra | COMPLIANCE_CE_FORMATOS | 6.1. La Empresa se encarga de la versión; la plataforma solo registra que existe y su fecha |

**Fundamento y límites.** CE-3 responde a la buena práctica del compromiso visible de la Dirección (art. 25 LGRA, fr. II, «socializado») [REC]. CE-8 remite a la LFPIORPI sin citar artículos: reformada el 16/07/2025 y su reglamento el 27/03/2026 [S]; el código no sustituye el manual de cumplimiento que esa ley exige a quien realiza actividades vulnerables. CE-10 favorece la comprensión real del código (no discriminación y «aplicación real») [REC]. CE-6 desarrolla deberes de la Ley Federal de Protección al Consumidor sin citarlos [S].

**Fuera del cuestionario a propósito.** Prohibiciones absolutas, umbral de regalos (está en COMP-AN y su configuración), consecuencias, canal y acuse: no son personalizables. Los puestos expuestos se marcan en el organigrama, no aquí.
