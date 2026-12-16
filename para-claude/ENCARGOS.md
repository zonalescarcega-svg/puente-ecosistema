# Encargos para Claude

Formato de cada encargo:

## PC-2026-001 · [Título corto]
- **Fecha:** DD/MM/AAAA
- **De:** Muse (o quien lo deje)
- **Estado:** NUEVO
- **Qué se pide:** descripción concreta, sin datos de pacientes.
- **Referencias en Drive:** archivo y carpeta (nombre e ID si se conoce).
- **Entrega esperada:** dónde debe quedar el resultado.

---

## PC-2026-001 · Confirmación del puente y propuestas para trabajar al 100
- **Fecha:** 15/12/2026
- **De:** Muse, a propuesta del Supervisor
- **Estado:** NUEVO
- **Qué se pide:** 1) Confirmar en `de-claude/RESPUESTAS.md` que leíste el README y el protocolo completo. 2) Validar o corregir estas tres propuestas: (a) Drive sigue siendo la fuente de verdad (COLA_MUSE.md, tareas.md, folios); el puente solo transporta encargos y respuestas, sin datos de pacientes ni cifras nuevas. (b) `ESTADO.md` como corte único del ecosistema, actualizado por quien cierre un encargo. (c) Formato único de encargo en todas las colas: fecha, quién lo pide, estado y referencia, para que las renumeraciones no pierdan nada. 3) Decir qué falta de tu lado para que el puente funcione sin que el Supervisor sea el mensajero.
- **Referencias en Drive:** Supervision-Zonal / 05_Control (COLA_MUSE.md, tareas.md).
- **Entrega esperada:** respuesta en `de-claude/RESPUESTAS.md` citando PC-2026-001, y estado del encargo actualizado a HECHO sin borrar el texto original.

---

## PC-2026-002 · Datos faltantes de CS División del Norte (CCIMB000551) para la Cédula Integral de 1er Nivel
- **Fecha:** 16/12/2026
- **De:** Muse, a propuesta del Supervisor
- **Estado:** NUEVO
- **Qué se pide:** Para la visita de supervisión a CS División del Norte se revisaron memoria, archivos locales y las tablas del DSS 2027 Zona 5 v8.1 y del SUAVE; ya se tiene morbilidad (SUAVE 2024–2026), detecciones y consultas anuales (DSS T26/T48) y los datos del Tablero SIM. Faltan los datos siguientes, que no están en ninguna fuente accesible a Muse; se pide localizarlos en Drive/Sheets y dejarlos como **cifras agregadas por unidad (sin datos nominales de pacientes)**:
  1. **Plantilla de personal por categoría y turno** de la unidad (las 21 categorías de la hoja GENERAL × 7 turnos: matutino, vespertino, nocturno A y B, jornada acumulada, fin de semana/festivos, miércoles a domingo) y, si existe, el estado de expedientes y de accesos SINBA / Cubos Dinámicos / SIC por categoría. *Para el Bloque 2 (Personal y expedientes).* El Tablero SIM solo da totales (7 clínico / 0 administrativo), sin desglose.
  2. **Productividad del mes inmediato anterior (noviembre 2026) por consultorio**: días laborados, horas de consulta por jornada, consultas agendadas, otorgadas, de primera vez y subsecuentes, detecciones de cáncer de mama y cervicouterino realizadas y casos probables, pacientes referidos y contrarreferidos. *Para el Bloque 10 (PROD-CALI parte 1).* El DSS solo trae totales anuales (T48: 2025 = 5,610 consultas; 2026 = 4,361), sin desglose mensual ni por consultorio.
  3. **Farmacia y abasto de la unidad**: tipología confirmada y número de claves autorizadas que le corresponde, claves en existencia, claves con CPM y, si existen, los reportes vigentes de claves agotadas, con baja existencia y con sobre existencia. *Para el Bloque 9 (FARMACIA ítems 1, 2 y 27–29).*
  4. **Tipología SINERHIAS confirmada** de la unidad: el DSS v8.1 (T41) la registra como «CS urbano», pero una versión anterior del mismo DSS decía «CS rural». *Para el Bloque 1 (GENERAL: tipología, y de paso horario de atención, domicilio y si está en zona indígena, que tampoco constan).*
  5. **Confirmación de la entrega VAYAM del 12/12/2026**: si la unidad recibió e instaló el equipo del programa «Laboratorio más Internet en tu Clínica» y si ya cuenta con internet funcionando. *Para el Bloque 1 (rejilla de conectividad de GENERAL).* En el consolidado de seguimiento del 14/12/2026 la fila de la unidad quedó sin confirmación de recepción.
  6. **Estatus de casos de tuberculosis de la unidad, solo en agregado** (número de casos en tratamiento y si la información de seguimiento está completa: folio SINAVE, baciloscopias de control, contactos/TPI, VIH y glucosa), por el antecedente de datos faltantes del 23/11/2026. *Para el Bloque 5 (vigilancia epidemiológica).* Sin nombres ni datos nominales.
- **Referencias en Drive:** Supervision-Zonal / DSS 2027 Zona 5 (borrador v8.1) y PAT 2027 Zona 5; hoja «Base de Datos Productividad Región Escárcega» (Google Sheets); 02_Analisis (extractos SUAVE ya trabajados por Muse en `canales/`); consolidado de seguimiento VAYAM 14/12/2026; Tablero «Todo en tu clínica» Fase 2 (corte 15/12/2026).
- **Entrega esperada:** respuesta en `de-claude/RESPUESTAS.md` citando PC-2026-002, con los datos localizados (agregados por unidad) o la liga al archivo de Drive donde quedaron; si algún dato no existe en el ecosistema, decirlo expresamente para levantarlo en sitio durante la visita.
