# Pendientes / a considerar

## Diseño de la página de alarmas del HMI
- **Ack de alarmas (A8):** hoy Alarm9 / Alarm10 / Alarm12 no se limpian solas (se limpian a mano en online).
  Propuesta: limpiarlas al reactivar el dispensador (Setup o reposición de nivel) para que el
  R_TRIG del AlarmManager pueda volver a dispararse, y guardar una copia "histórica"
  (p.ej. `AlarmLog9[n]`) que quede hasta que el operario la reconozca en el HMI.
- **Alarm_DispenseTimeout[1..5]:** queda en TRUE hasta que alguien la limpie. Necesita botón Ack.
- **Alarmas manuales** `AlarmM_Stuck[n]` / `AlarmM_CountMismatch[n]` (resumen en `Warning4`):
  se limpian al iniciar una nueva vuelta manual de ese dispensador. Mostrarlas en la pantalla de Manual.
- **AlarmPopUp (AlarmManager):** se pone en TRUE con un ESTOP y nunca vuelve a FALSE, así que
  desde el primer ESTOP la rama ELSE fuerza `PopupManager := 10` en cada scan. Revisar qué valor
  debe tener PopupManager en reposo (10 o 0) al diseñar las pantallas.
- **H5:** `NotEnoughConfirm/Cancel/Activate/DeAct` están declarados con `:= %QX211.x` (inicialización,
  no mapeo). Verificar con el HMI que se escriben; si no, declararlos `AT %QX211.x` o copiarlos
  como los demás botones.

## Prioridad baja
- **H1:** `StringToSKURegisters` solo se llama para D[1] (HMI_DataManager). Del D2 al D10 el SKU
  aparece vacío en Setup / Manual / `Dn_skuX`. No afecta al dispensado.
- **A5 (opcional):** OrderManager usa flanco de `IncomingOrderReady`; con nivel (`IF IncomingOrderReady`)
  sería más robusto ante un descuadre de NumBoxesInSystem.
- Variables sin uso en GVL: `CompletedOrdersQueue`, `CompletedOrderTimer` (intento anterior de la
  lista de salida; ahora se usa `ExitOrder*` + `CompletedOrderDisplay`).
- Variables locales que quedaron sin uso en FB_DispenserMotor tras quitar el control adaptativo
  comentado (MotorPattern, WaitMotor, WaitVerifyHome, T_motor, ...): limpiar en la revisión final.

## Decisiones tomadas
- **A4 (rearme tras ESTOP):** el operario NO retira la caja afectada; la caja sigue vacía por la
  línea y consume el hueco que queda en la cola de cada dispensador. Por eso NO se compacta la cola.
  Revisar si cambia con la expansión del sistema (p.ej. si se retiran cajas tras un ESTOP, habría
  que compactar la cola y vaciar el seguimiento de cajas en el rearme).
