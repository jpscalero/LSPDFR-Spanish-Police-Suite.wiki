# ⚖️ Legislación Policial Española Aplicada

Todos los procedimientos de la suite están fielmente inspirados en el marco jurídico español.

---

## 📜 Artículo 520 de la Ley de Enjuiciamiento Criminal (LECrim)
Toda detención practicada en el mod incluye formalmente la lectura de derechos:
1. **Derecho a guardar silencio** no declarando si no quiere, a no contestar a preguntas o a declarar sólo ante el Juez.
2. **Derecho a no declarar contra sí mismo** y a no confesarse culpable.
3. **Derecho a designar abogado** de libre elección o de oficio y a entrevistarse reservadamente con él.
4. **Derecho a que se ponga en conocimiento de un familiar** o persona designada el hecho de la detención y el lugar de custodia.
5. **Derecho a ser asistido por un intérprete** gratuito si no comprende o habla el castellano.
6. **Derecho a ser reconocido por el médico forense**.

---

## 🚦 Límites Legales de Alcoholemia (DGT / Código Penal)

| Condición del Conductor | Límite Administrativo (Infracción DGT) | Delito Penal (Art. 379.2 CP) |
|---|---|---|
| **Conductor General** | > 0.25 mg/l en aire espirado | Superior a 0.60 mg/l |
| **Conductor Novel (< 2 años)** | > 0.15 mg/l en aire espirado | Superior a 0.60 mg/l |
| **Conductor Profesional** | > 0.15 mg/l en aire espirado | Superior a 0.60 mg/l |

- **Negativa a Someterse a las Pruebas (Art. 383 CP)**: Pena de prisión de 6 meses a 1 año y privación del derecho a conducir de 1 a 4 años.

---

## 🆔 Algoritmo DNI / NIE (Módulo 23)
La comprobación de identidades en el menú **`F9`** y en el terminal SITEL **`F10`** utiliza la tabla matemática del Ministerio del Interior:
- **Secuencia de 23 letras**: `T R W A G M Y F P D X B N J Z S Q V H L C K E`
- **Cálculo**: $\text{Letra} = \text{Tabla}[(\text{Número DNI}) \bmod 23]$

---

## 🎮 Consulta y Aplicación Directa en el Juego

Todo el marco normativo está 100% integrado y accesible mientras juegas:
* **Visor Legal Interactivo**: Pulsa **`F10`** (Terminal SITEL) o **`F9`** (Menú de Intervención) y selecciona **`📖 Manual Jurídico Policial`** para consultar cualquier ley, pena o protocolo sobre la marcha.
* **Boletines de Sanción DGT**: En **`F10`** $\rightarrow$ `Sanciones DGT` puedes tramitar denuncias de tráfico oficiales con importes en euros y retirada exacta de puntos.
* **Atestados Penales Judiciales**: En **`F10`** $\rightarrow$ `Redactar Atestado Penal` puedes instruir diligencias penales con las penas del Código Penal y remitirlas al Juzgado de Guardia.
* **Resoluciones Judiciales Reales**: Al concluir las 72h de custodia, el simulador judicial de `RadioYJusticia` juzga conforme al Código Penal español aplicando agravantes de reincidencia.
* **Manual Completo**: Consulta el compendio íntegro en el **[Manual Jurídico Policial](Manual-Juridico-Policial)**.
