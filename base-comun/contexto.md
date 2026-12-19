# Contexto del sistema Axia

Desarrollo documentos maestros para AXIARH, un software de cumplimiento laboral de la familia Axia que genera documentos de forma automatizada. Los documentos son modelos genéricos con variables y módulos condicionales que el sistema llena con los datos de cada empresa y de cada persona trabajadora; si aparece un dato residual de una empresa real, es un error, no un cliente.

Los documentos tienen tres lectores: Recursos Humanos del cliente, que llena el formulario y no debe tomar decisiones jurídicas; consultoría, que configura la empresa y el organigrama; y el ingeniero que programa el sistema, que necesita variables y reglas sin ambigüedad.

Los datos vienen de tres niveles y cada uno se captura una sola vez: (1) configuración de la empresa; (2) organigrama, con los atributos de cada puesto y su perfil; (3) alta de la persona trabajadora, solo con sus datos personales, el puesto, el centro de trabajo, la fecha de inicio y las modalidades. Las condiciones de trabajo vienen preestablecidas por la empresa y el puesto; a RH no se le pregunta nada que pueda definirse en los niveles 1 o 2.

## Familia Axia

- **Axia RH:** cumplimiento laboral (contratación, RIT, PTU, terminación, modificaciones, permisos y licencias, vacaciones y aguinaldo, Fonacot y análisis de jornada). Desde el 15/11/2026 la comisión mixta de capacitación, el SIRCE y el DC-1 pasaron a Axia CYA; Axia RH conserva la cláusula de prueba o capacitación inicial, la remisión del art. 41 del RIT y la lectura de las variables F2_* para el módulo 4.
- **Axia NOMs:** normas oficiales mexicanas de seguridad y salud en el trabajo (NOM-035, NOM-019, NOM-030 y demás). Usa los niveles 1 a 3 de Axia RH.
- **Axia CYA:** capacitación y adiestramiento: comisión mixta de capacitación (formatos F-1 a F-5), DNC, planes y programas, cursos, DC-1, DC-3 y SIRCE (decisión del 15/11/2026, registro de Axia RH, sección 6).
- **Axia Compliance:** anticorrupción, ética, Comité de Integridad y Disciplina, políticas legales (trabajo híbrido y teletrabajo, prevención de la violencia y el acoso) y políticas organizacionales a las que remite el RIT.
- **Axia REPSE** (15/12/2026): servicios u obras especializadas para la Empresa prestadora: registro REPSE (trámite, renovación y actualización), contratos de servicios con cada cliente, verificación de proveedores, obligaciones periódicas (ICSOE, SISUB y entregas a clientes), expediente de materialidad y preparación para inspecciones. El módulo R de Axia RH (contrato individual con declaraciones REPSE, oficio de asignación y reasignación), las variables REPSE_ que ya existen y las alertas de vigencia del registro siguen siendo de Axia RH; Axia REPSE las lee y avisa a Axia RH antes de pedir un cambio (registro de Axia REPSE, D2).
- **Axia Corporativa:** línea posterior.
- **Axia Plataforma** (02/12/2026): no es una línea sino el proyecto de las funciones comunes de la página: usuarios, perfiles y permisos, acceso por producto contratado, datos sensibles, firma electrónica, reglas generales de pantallas y documentos, notificaciones y bitácora.

## Especificaciones transversales

La especificación de firma electrónica (`axia-plataforma/especificaciones/firma-electronica.md`, v1.5) rige la firma de todos los documentos de la familia. Desde el 02/12/2026 la mantiene Axia Plataforma; cada línea decide quién firma sus documentos y con qué forma.
