# Prompt para el programador — corridas 4 de la familia Axia y módulo completo de Axia CYA

Preparado por el Cerebro de Axia Plataforma el 07/12/2026. Se pega tal cual.

---

Trae la última versión del repositorio AXIAS y lee primero `PROGRAMACION.md`. El repositorio es de solo lectura para ti: no hagas commits, ramas ni pull requests.

Vas a cargar cuatro paquetes, **en este orden**. Cada uno depende del anterior:

1. **Axia Plataforma, corrida 4:** `axia-plataforma/especificaciones/corrida-4-funciones-de-plataforma.md`.
   - Empieza por su sección 0. La pantalla «Usuarios» se rehace: hoy muestra la cuenta maestra de AEXIS como Administrador de la Empresa y deja que cada quien cambie su propio perfil y estado.
   - Crea cuentas de prueba, una por perfil, y no pruebes con la cuenta maestra.
   - Carga el diccionario único en su versión vigente (v1.18). Las corridas que citan una versión anterior usan esta; ningún nombre que usen cambió.
2. **Axia RH, corrida 4:** `axia-rh/especificaciones/corrida-4-modulos-axia-rh.md`.
3. **Axia NOMs, corrida 4:** `axia-noms/especificaciones/corrida-4-axia-noms.md`.
   - Empieza por su sección 0: si la corrida 2 de Axia NOMs no se aplicó, va primero y completa.
4. **Axia CYA, módulo completo** (no tiene corridas previas). Carga sus especificaciones de `axia-cya/especificaciones/` en este orden:
   1. Comisión mixta de capacitación (v1.1).
   2. DNC (v1.0).
   3. Planes y programas (v1.3).
   4. Gestión de cursos (v1.1).
   5. Constancias y SIRCE (v1.0).
   6. Expediente único para inspección (v1.0).
   7. «Plan anual y conservación - Axia CYA» (v1.0): sus filas se cargan en el plan anual y en la tabla de conservación de la plataforma.

   Lee también `axia-noms/especificaciones/interfaz-con-axia-cya.md` y los eventos que publica Axia RH en su corrida 4. Las Notas de Cerebro al inicio de cada especificación rigen sobre el texto que corrigen.

**Reglas para las cuatro:**
- Lo que ya esté programado, verifícalo contra la especificación; no supongas que está bien porque existe.
- Lo que cada archivo pone en «no entra en esta corrida» no se programa: usa lo que dice para mientras tanto. Por ejemplo, los documentos con varios firmantes se firman en papel y se cargan como acuse físico.
- Si dos especificaciones chocan, no elijas: repórtalo a AEXIS con las secciones exactas.
- Las pantallas siguen las reglas generales de la plataforma aunque la especificación de la línea no las mencione:
  - nada de nombres técnicos;
  - un paso por pantalla;
  - ancho completo;
  - colores del semáforo con ícono y texto;
  - nadie edita ni resuelve lo suyo.
- Cada línea y cada pantalla aparece solo si el cliente tiene esa línea activa.

**Al terminar cada paquete,** corre sus casos de prueba y repórtale a AEXIS, por paquete:
- qué casos pasaron y cuáles no, con lo que obtuviste;
- lo que no se pudo programar como está escrito y por qué;
- las decisiones técnicas que tomaste (proveedores, almacenamiento, colas, respaldos);
- las variables o reglas ambiguas, con la sección exacta.

No avances al siguiente paquete si el anterior tiene casos de acceso, firma o datos sensibles sin pasar: repórtalo primero.
