# Pendientes / a considerar

## Diseño de la página de alarmas del HMI
- **Ack de alarmas (A8):** hoy Alarm9 / Alarm10 / Alarm12 no se limpian solas (se limpian a mano en online).
  Propuesta: limpiarlas al reactivar el dispensador (Setup o reposición de nivel) para que el
  R_TRIG del AlarmManager pueda volver a dispararse, y guardar una copia "histórica"
  (p.ej. `AlarmLog9[n]`) que quede hasta que el operario la reconozca en el HMI.
- **Alarm_DispenseTimeout[1..5]:** queda en TRUE hasta que alguien la limpie. Necesita botón Ack.
- **Alarm_OrderInvalid** (+ `InvalidOrderID`): APIClient descartó una orden con >10 líneas o con una
  cantidad <= 0 / no numérica. Queda en TRUE hasta que alguien la limpie. Necesita botón Ack y
  mostrar el ID en el HMI. Si el servidor vuelve a mandar la misma orden, se descarta otra vez en
  cada sondeo (cada API_RetryInterval) hasta que se corrija en el sistema de órdenes.
- **Alarmas manuales** `AlarmM_Stuck[n]` / `AlarmM_CountMismatch[n]` (resumen en `Warning4`):
  se limpian al iniciar una nueva vuelta manual de ese dispensador. Mostrarlas en la pantalla de Manual.
- **AlarmPopUp (AlarmManager):** se pone en TRUE con un ESTOP y nunca vuelve a FALSE, así que
  desde el primer ESTOP la rama ELSE fuerza `PopupManager := 10` en cada scan. Revisar qué valor
  debe tener PopupManager en reposo (10 o 0) al diseñar las pantallas.
- **H5:** `NotEnoughConfirm/Cancel/Activate/DeAct` están declarados con `:= %QX211.x` (inicialización,
  no mapeo). Verificar con el HMI que se escriben; si no, declararlos `AT %QX211.x` o copiarlos
  como los demás botones.

## Prioridad baja
- **A5 (opcional):** OrderManager usa flanco de `IncomingOrderReady`; con nivel (`IF IncomingOrderReady`)
  sería más robusto ante un descuadre de NumBoxesInSystem.
- Variables sin uso en GVL: `CompletedOrdersQueue`, `CompletedOrderTimer` (intento anterior de la
  lista de salida; ahora se usa `ExitOrder*` + `CompletedOrderDisplay`).
- Variables locales que quedaron sin uso en FB_DispenserMotor tras quitar el control adaptativo
  comentado (MotorPattern, WaitMotor, WaitVerifyHome, T_motor, ...): limpiar en la revisión final.

## A considerar en el futuro (comparación con el repo del compañero)
- **SKU que no está en ningún dispensador activo:** hoy esa línea se salta y la orden se registra
  como completada OK sin ese producto. El compañero rechaza la orden con alarma y la guarda en el
  historial como rechazada. Definir el comportamiento cuando el sistema esté acotado.
- **SKU repetido en varias líneas de la misma orden:** `SearchQtySKU` solo toma la primera línea.
  No debería pasar (el sistema de órdenes de la empresa agrupa por SKU), pero si pasara se
  dispensaría menos de lo pedido. Solución simple: sumar todas las líneas del mismo SKU.
- **Control de duplicados con 20 órdenes:** hoy se miran las últimas 5 del historial (más cómodo
  para pruebas). En producción, pasar a 20 (lista RETAIN para que sobreviva a un reinicio).
- **Fallo + nivel 0 a la vez:** si en la última vuelta salta Alarm9/10/12 y a la vez el nivel llega a
  0, la reposición reactivaría un dispensador con falla. Muy raro; el compañero lo cubre con
  `FaultSinceActive`.

## Decisiones tomadas
- **Timeout de sección (no se adopta "esperar a que paren los motores" del compañero):** añade
  latencia a la siguiente orden y no aporta: la alarma ya desactiva el motor que falla.
- **Asignación caja→orden en el sensor de entrada (no se adopta):** implica que el operario retire
  la caja tras un ESTOP (acceso/safety, y retrasa el rearme si la línea crece). Ver A4.
- **A4 (rearme tras ESTOP):** el operario NO retira la caja afectada; la caja sigue vacía por la
  línea y consume el hueco que queda en la cola de cada dispensador. Por eso NO se compacta la cola.
  Revisar si cambia con la expansión del sistema (p.ej. si se retiran cajas tras un ESTOP, habría
  que compactar la cola y vaciar el seguimiento de cajas en el rearme).
