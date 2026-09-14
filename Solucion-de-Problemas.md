# 🔧 Solución de Problemas (FAQ & Troubleshooting)

---

### ❓ 1. El juego se cierra al cargar o al pulsar `ForceDuty`
- **Causa**: Falta el archivo `RAGENativeUI.dll` o es una versión desactualizada.
- **Solución**: Descarga la última versión de [RAGENativeUI](https://github.com/alexguirre/RAGENativeUI/releases) y asegúrate de que esté en la raíz de GTA V (`Grand Theft Auto V\RAGENativeUI.dll`).

---

### ❓ 2. Una tecla no abre el menú correspondiente
- **Causa**: Conflicto con otro mod de terceros (como ELS, Trainer o Menyoo).
- **Solución**: Abre el archivo `.ini` correspondiente en `plugins/LSPDFR/` (por ejemplo `SistemaPolicialIntegral.ini`) y cambia la tecla asignada por otra libre (por ejemplo `F9` por `F12` o `G`).

---

### ❓ 3. Las llamadas de misiones especiales no entran por la radio
- **Causa**: En el archivo `MisionesEspeciales.ini` las llamadas pueden estar deshabilitadas.
- **Solución**: Comprueba que el parámetro `ModEnabled=true` esté activo en el `.ini`. También puedes forzar una llamada específica en la consola de RPH (`F4`) escribiendo:
  ```text
  StartCallout LaboratorioMeta
  ```

---

### ❓ 4. Los sospechosos no reaccionan al taser de forma realista
- **Causa**: Tienes activado otro mod de modificación de armas que bloquea las físicas ragdoll.
- **Solución**: `SistemaPolicialIntegral.dll` incluye el controlador neuromuscular NMI nativo. Desactiva mods externos de taser para evitar interferencias.
