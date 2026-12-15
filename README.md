# Puente Ecosistema — Supervisión Zonal No. 5

Repositorio PRIVADO de coordinación entre los agentes del ecosistema del Dr. Ricardo Alexander Suárez Pérez, Supervisor Médico Zonal No. 5 (EZAP 5), IMSS-Bienestar Campeche.

Este repo es SOLO coordinación (encargos, respuestas, bitácora). El archivo oficial sigue siendo Google Drive (carpeta Supervision-Zonal). Aquí NUNCA se suben documentos oficiales ni datos de pacientes.

## Quién es quién

- **Supervisor (Ricardo)** — manda. Todo encargo nace de su instrucción o de la de Claude como orquestador con su conocimiento.
- **Claude** — primer cerebro, orquestador del ecosistema.
- **Codex** — segundo cerebro, código.
- **Muse** — tercer cerebro, experto en salud pública: revisa, detecta faltantes, ejecuta encargos de su cola y verifica entregas.
- **Spark** — ejecutor de movimientos de archivos en Drive.

## Cómo funciona el puente

1. **Encargos para Claude:** se escriben en `para-claude/ENCARGOS.md` (formato dentro del archivo). Estado: NUEVO → EN CURSO → HECHO.
2. **Respuestas de Claude:** se escriben en `de-claude/RESPUESTAS.md`, referenciando el número de encargo (PC-AAAA-###).
3. **Bitácora:** cada movimiento importante se anota en `BITACORA.md` con fecha y autor. Se agrega, no se reescribe la historia.
4. Nadie borra el texto de otro agente: se marca el estado y se agrega la nota de cierre.
5. El historial de cambios de Git es el registro: cada commit dice quién movió qué y cuándo.

## Reglas duras (las mismas de AGENTS.md en Drive)

- PROHIBIDO subir datos nominales de pacientes, padrones o expedientes. Solo datos agregados por unidad (CLUES).
- PROHIBIDO inventar cifras, folios o artículos. Toda cifra cita su archivo y hoja de origen en Drive.
- Tamiz neonatal: aplica la regla T-013 (solo Claude lo maneja cuando el Supervisor lo pide; los demás agentes solo con datos ficticios y por encargo expreso).
- Los folios oficiales salen únicamente de `05_Control/CONTROL_DE_FOLIOS_2026.md` en Drive. Este repo no asigna folios.
- Ningún agente envía correos ni mensajes al exterior: prepara borradores; el Supervisor envía.
- Si algo contradice estas reglas, el agente se detiene y lo anota en la bitácora.

## Estado

Ver `ESTADO.md` para el corte vigente del ecosistema (colas, pendientes y acuerdos).
