# ⌨️ Guía de Controles y Asignación de Teclas

Todos los módulos han sido programados para no colisionar con los controles predeterminados de GTA V ni de LSPDFR.

---

## 📋 Mapeo Predeterminado

| Tecla | Módulo Responsable | Acción / Menú Desplegado |
|---|---|---|
| **`F9`** | `SistemaPolicialIntegral` | **Menú de Intervención Policial**: Identificación DNI/NIE, alcoholemia, drogas, cacheo, lectura de derechos, esposar, agarrar y escoltar del brazo, meter/sacar del coche patrulla, ordenar arrodillarse, sentar en bordillo, ventanilla de tráfico y liberar. |
| **`F10`** | `SistemaPolicialIntegral` | **Terminal SITEL Policial**: Búsqueda en bases de datos de personas, antecedentes penales, puntos de carnet DGT y órdenes de busca y captura activas. |
| **`Insert`** | `SistemaPolicialIntegral` | **Menú SIRDEE y Tácticas**: Petición de patrullas ZETA, Tráfico ATGC, UPR, GEO, K9 Guías Caninos, Helicóptero Cóndor, Grúa municipal, SAMUR, Científica, **Desplegar/Retirar Clavos**, **Bloqueo Táctico**, **Maniobra PIT** y **Maniobra de Caja**. |
| **`Home`** | `TacticalOps` | **Gestión de Escenas**: Colocación en tiempo real de conos reflectantes, barreras New Jersey, vallas y bengalas luminosas con señalización y desvío de tráfico IA. |
| **`End`** | `TacticalOps` | **Botiquín Táctico IFAK**: Menú interactivo de primeros auxilios. Permite aplicar torniquetes CAT, vendajes hemostáticos, inyector de Naloxona y uso del desfibrilador DEA. |
| **`PageDown`** | `TacticalOps` | **Entrada Táctica CQB**: Organización de asalto en Stack, apertura con ariete, brecha con escopeta, carga explosiva C4 en marco de puerta y lanzamiento de granadas aturdidoras Flashbang. |
| **`NumPad *`** | `RadioYJusticia` | **Radio SIRDEE**: Emisión de mensajes y estados reglamentarios en español (10-4, 10-7, 10-8, 10-20, etc.). |
| **`NumPad -`** | `RadioYJusticia` | **Botón de Pánico (10-99)**: Señal de alarma de máxima prioridad. Despacha 3 patrullas en Código 3 a tu ubicación. |
| **`NumPad +`** | `PoliceLifeSystem` | **Carrera Policial y Nóminas**: Consulta de rango CNP, experiencia, condecoraciones ganadas, saldo bancario y acceso a la tienda de equipamiento. |
| **`NumPad /`** | `PoliceLifeSystem` | **Gestor Documental**: Redacción y tramitación de atestados judiciales, actas de alcoholemia y partes de novedades. |

---

## ⚙️ Cómo Personalizar las Teclas

Si prefieres usar otras teclas, puedes cambiarlas abriendo con el Bloc de notas los archivos `.ini` ubicados en `plugins/LSPDFR/`:
- `SistemaPolicialIntegral.ini`
- `PoliceLifeSystem.ini`
- `TacticalOps.ini`
- `RadioYJusticia.ini`

Basta con sustituir el nombre de la tecla (por ejemplo `InterventionKey=F9` por `InterventionKey=G`) y guardar el archivo.
