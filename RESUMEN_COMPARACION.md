# Resumen: mi versión vs. la versión de SubscriptionGroup/A-frame-code

Las dos versiones parten del mismo código. La tuya se modificó con Claude, pero sin el contexto de
cómo funciona la máquina en planta. Por eso hay cambios que son buenos y otros que chocan con
decisiones de proceso. Este documento explica cuáles incluyo en mi versión, cuáles quedan
pendientes y cuáles no aplico, y por qué.

## Tamaño de cada versión

| | Mi versión | Tu versión |
|---|---|---|
| Archivos (POUs, structs, GVL) | 27 | 38 (+ README, CLAUDE.md, tools) |
| Líneas de código (sin líneas vacías) | ~2.900 | ~5.350 |
| Commits desde la base común | — | 217 |

Por archivo (líneas sin vacías):

| Archivo | Mi versión | Tu versión |
|---|---|---|
| FB_DispenserMotor | 281 | 606 |
| AlarmManager | 240 | 600 |
| HMI_DataManager | 695 | 1.146 |
| OrderManager | 113 | 321 |
| ManualControl | 161 | 285 |
| SectionControl | 174 | 259 |
| PLC_PRG | 242 | 301 |
| Initialisation | 193 | 238 |

Además, tu versión renombró archivos y structs: `GVL_PRG` → `GlobalVariables`, `Order` → `OrderStruct`,
`PLC_PRG` → `PLC_PGR`, etc. También añadió funciones auxiliares nuevas: `IsRunHead`, `RemoveOrder`,
`RemoveQueuePos`, `AddToHistory`, `WriteHistoryRecord`, `ParseQty`, `SKUOnActiveDispenser`,
`ValidateCompletedIDRing`. Por eso los archivos no se pueden copiar de una versión a otra: los
cambios que adopto los reescribo sobre mi código.

## 1. Cambios tuyos que incluyo (adaptados a mi código)

- **OrderManager y PopUpDecisionManager se ejecutaban dos veces por ciclo.** Ya están en la
  tarea de 10ms y además PLC_PRG los llamaba. Quité las llamadas de PLC_PRG.
- **Validación de órdenes en APIClient:** se descarta la orden entera si trae más de 10 líneas
  (antes se recortaba a 10 y se perdían productos sin avisar) o una cantidad ≤0 / no numérica.
  Usa una alarma nueva, `Alarm_OrderInvalid`, con el ID en `InvalidOrderID`. No debería pasar,
  porque las órdenes vienen del sistema de la empresa, pero queda como protección.
- **Watchdog de la petición HTTP** (por si acaso), además del `tTimeout` del bloque.
  No adopté llamar a `HttpGet` en cada ciclo: la forma actual funciona.
- **SKU en el HMI para los 10 dispensadores** (antes `StringToSKURegisters` solo se llamaba
  para D1). Se probará en la máquina real.

## 2. Cambios tuyos que quedan como pendientes (se valoran más adelante)

- **Rechazar órdenes con un SKU que no está en ningún dispensador activo.** Hoy esa línea se
  salta. Se definirá cuando el sistema esté más acotado.
- **Sumar líneas repetidas del mismo SKU (`SearchQtySKU`).** No debería pasar, porque el
  sistema de órdenes agrupa por SKU. Queda anotado.
- **Control de duplicados con las últimas 20 órdenes, en memoria RETAIN.** De acuerdo para
  producción; para las pruebas es más cómodo seguir con 5.
- **`FaultSinceActive`.** Mi versión ya solo reactiva por reposición los dispensadores que se
  apagaron por nivel (`DeactivatedByLevel`); las otras fallas no las resetea el sensor de nivel.
  Lo tuyo cubre además el caso raro de falla y nivel 0 a la vez.
- **En evaluación:**
  - Leer `IncomingOrderReady` por nivel en lugar de por flanco en OrderManager.
  - Antirrebote del arranque fuera de home en Manual.

## 3. Cambios tuyos que no aplico, y por qué

**Modo Manual.** En planta se definió así:
- **Una vuelta por pulsación.** En tu versión gira de forma continua mientras se mantiene
  pulsado.
- **El motor para con el flanco del sensor inHome.** Si la cadena sigue activa más de 1,2 s sin
  ese flanco, salta una alarma manual propia (`AlarmM_Stuck`).
- **Alarmas manuales separadas** (`AlarmM_Stuck`, `AlarmM_CountMismatch`). Tu versión usa la
  `Alarm9` de automático, y con ella AlarmManager desactiva el dispensador y vacía su cola, algo
  que en manual no se quiere.
- **Comprobación contador home vs. dispensados también en manual.** Tu versión no la tiene.
- **En manual no se tocan nivel ni contadores de producción.**
- **Los botones del HMI no se fuerzan a FALSE fuera de Manual**, y ManualControl solo se ejecuta
  en Manual (con un reset al entrar).

**Nivel 0 a mitad de una vuelta.** Tu versión desactiva el dispensador en ese momento. En la mía
termina la vuelta en curso y después se para (`PendingStop`), para no dejar el motor fuera de home.

**Asignación caja→orden en el sensor de entrada y compactación de colas (`RemoveOrder`,
`RemoveQueuePos`, `IsRunHead`, `HeadDispensed`, `LastBatch*`).** Supone que el operario retira la
caja después de un ESTOP. En planta se decidió que no la retire, por safety y acceso, y porque
retrasaría el rearme si la línea crece: la caja sigue vacía y consume el hueco de la cola. Además
duplica la complejidad de FB_DispenserMotor y de OrderManager.

**Timeout de sección esperando a que paren los motores.** Añade latencia antes de que entre la
siguiente orden y no aporta: si la falla es grave, la alarma ya desactiva ese motor.

**Popup de missing setup con 3 minutos de retraso.** En la mía aparece al momento. El OK del
operario lo oculta durante un tiempo de gracia (`MissingSetupGraceTime`), y si sigue sin
configurar, vuelve a aparecer.

**Calibraciones.** Tu versión tiene valores anteriores de `DelayStartSect`, `DispStartOffset` y del
tiempo de motor en manual. Los de mi versión son los ajustados en la máquina.

**Configuración de tareas.** El README asume un reparto de tareas distinto al real:
- **Tarea de 10ms:** OrderManager, PopUpDecisionManager y PLC_PRG.
- **Tarea de 100ms:** APIClient y HMI_DataManager.

## 4. Otros cambios hechos en mi versión (para que los tengas en cuenta)

- **Manual controlado por el sensor inHome** en lugar de por tiempo, con alarmas manuales propias.
- **Se reinician los contadores del FB cuando se desplaza la cola** (`ShiftCount`), para no
  arrastrar conteos a la siguiente orden.
- **Nivel 0 a mitad de vuelta:** termina la vuelta y para (`PendingStop`).
- **Conteo por orden** (`ExpectedQty` / `DispensedQty`) y errores de la orden enviados al
  historial y al HMI.
- **Timeout de sección pausable:** solo cuenta con el sistema en marcha.
- **Pantalla de órdenes saliendo:** ~25 s de cinta después de entrar.
- **APIClient pide la siguiente orden en cuanto se libera un slot.**
- **Corregido el bucle del popup de missing setup.**
- **Limpieza de código:** se quitaron el control adaptativo comentado y sus variables,
  `Transform_StringDesc` y el estado 4 de SectionControl.
