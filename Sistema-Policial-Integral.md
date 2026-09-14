# 🛡️ Sistema Policial Integral (StopThePed & UltimateBackup 100%)

`SistemaPolicialIntegral.dll` representa el núcleo operativo de la suite. Integra las funciones más avanzadas de control físico y apoyo táctico adaptadas a la realidad policial española.

---

## 👤 Control Físico del Sospechoso (`PedControlManager.cs`)

Reemplaza por completo las mecánicas de *StopThePed*:

1. **Agarrar / Soltar del Brazo (Escolta Dinámica)**:
   - Ancla físicamente al detenido al brazo derecho del agente mediante sincronización de matrices de posición.
   - Si el agente camina o corre, el sospechoso acompaña el movimiento automáticamente.
2. **Introducir en Coche Patrulla**:
   - Detecta el vehículo policial más cercano a menos de 8 metros.
   - Abre la puerta trasera, sienta al detenido y aplica el bloqueo de seguridad infantil (`SET_VEHICLE_DOORS_LOCKED = 4`) para impedir que escape desde el interior.
3. **Sacar del Coche Patrulla**:
   - Desbloquea la puerta, ayuda a apearse al detenido y lo coloca a pie junto a la patrulla.
4. **Posturas de Espera Controlada**:
   - **Arrodillarse**: El sospechoso se arrodilla con las manos en la nuca o detrás de la espalda.
   - **Sentarse en Bordillo**: Útil para mantener a varios retenidos controlados en la acera mientras se inspecciona un vehículo.
   - **Ponerse de Pie**: Reincorpora al sujeto de inmediato.

---

## 🚗 Paradas de Tráfico Interactivas (`TrafficStopInteraction.cs`)

Al acercarse a la ventanilla del vehículo intervenido y seleccionar la opción en el menú **`F9`**:
- **Baja la Ventanilla**: Se enrolla el cristal del conductor (`ROLL_DOWN_WINDOW`).
- **Apagado del Motor**: Se corta el encendido por seguridad policial.
- **Contacto Visual**: El conductor gira la cabeza para mirar de frente al policía (`TASK_LOOK_AT_ENTITY`).
- **Diálogo en 3 Niveles en Español**:
  - *Colaborador*: «Buenas tardes agente, aquí tiene mi carnet y los papeles del coche.»
  - *Sospechoso*: Conductor nervioso con signos evidentes de consumo de sustancias.
  - *Hostil*: Resistencia verbal y desobediencia.

---

## 🛑 Persecución y Apoyo Táctico (`SirdeeBackupMenu.cs`)

Reemplaza al 100% *UltimateBackup*:
- **Bandas de Clavos (`SpikeStripManager.cs`)**: Lanza la banda de clavos táctica `p_ld_stinger_s`. Al ser pisada por el fugitivo, se revientan de inmediato los neumáticos con chispas de fricción.
- **Bloqueo Táctico de Carretera (`RoadblockManager.cs`)**: Coloca dos patrullas en V a 200m del trazado de la calzada con dos agentes GEO armados con fusiles en cobertura (`Tasks.TakeCoverFrom`).
- **Maniobra PIT (`PursuitTacticsManager.cs`)**: Impacto angular asistido en el eje trasero para forzar un trompo controlado.
- **Maniobra de Caja (Boxing-In)**: Despliegue en embudo para encerrar al fugitivo entre vehículos policiales.

---

## 🧪 Pruebas de Alcohol y Drogas

- **Etilómetro Dräger Alcotest**:
  - Muestra la tasa en mg/l en aire espirado en pantalla.
  - Compara con el límite legal español: 0.25 mg/l (general) / 0.15 mg/l (novel o profesional).
  - Tasas superiores a 0.60 mg/l constituyen delito penal contra la seguridad vial (Art. 379.2 CP).
- **Dräger DrugTest 5000**:
  - Detección de sustancias: THC (Cannabis), Cocaína, Opiáceos y Anfetaminas.
