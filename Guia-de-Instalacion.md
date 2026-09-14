# 📥 Guía de Instalación y Requisitos

Esta guía detalla los pasos necesarios para instalar y dejar funcionando la suite en tu instalación limpia o existente de GTA V.

---

## 📋 Requisitos Previos

Antes de instalar, asegúrate de contar con:
1. **Grand Theft Auto V** (versión original de Steam, Epic Games o Rockstar Launcher).
2. **[RAGE Plugin Hook](https://ragepluginhook.net/)** (incluido habitualmente con LSPDFR).
3. **[LSPD First Response (LSPDFR) 0.4.9+](https://www.lcpdfr.com/lspdfr/)** instalado y verificado.
4. **[RAGENativeUI.dll](https://github.com/alexguirre/RAGENativeUI/releases)** (versión 1.9+ colocada en la carpeta raíz de GTA V).

---

## ⚙️ Pasos de Instalación

### Método 1: Copiar la carpeta `plugins/` (Recomendado)
1. Descarga el repositorio o ve a la carpeta `plugins/LSPDFR/`.
2. Copia todos los archivos `.dll` y `.ini` contenidos en esa carpeta.
3. Pégalos en el directorio de tu juego:
   ```text
   C:\Program Files (x86)\Steam\steamapps\common\Grand Theft Auto V\plugins\LSPDFR\
   ```
4. Comprueba que dentro de `Grand Theft Auto V\plugins\LSPDFR\` se encuentren:
   - `SistemaPolicialIntegral.dll` e `.ini`
   - `PoliceLifeSystem.dll` e `.ini`
   - `TacticalOps.dll` e `.ini`
   - `RadioYJusticia.dll` e `.ini`
   - `MisionesEspeciales.dll` e `.ini`
   - `TacticalAndFederalCallouts.dll` e `.ini`
   - `PeligroExtremoCallouts.dll` e `.ini`
   - `AlternativeCallouts.dll` e `.ini`

---

## 🎮 Entrada de Servicio en el Juego

1. Ejecuta **`RAGEPluginHook.exe`** como Administrador.
2. Carga la historia de GTA V.
3. Para iniciar tu turno policial:
   - Acude a cualquier comisaría de policía (icono azul en el mapa) y pulsa **`E`**, **o bien**
   - Pulsa **`F4`** para abrir la consola de RPH y teclea:
     ```text
     ForceDuty
     ```
4. Se reproducirá el sonido de apertura de la radio SIRDEE y aparecerá en pantalla la notificación de que todos los módulos españoles están listos.
