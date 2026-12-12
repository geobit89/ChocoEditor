# ChocoEditor

Editor web independiente para preparar configuraciones de Chocolate Plus mediante un archivo maestro TXT y comunicación Web MIDI/SysEx.

Este proyecto forma parte del Sistema de Interpretación de Guitarra (SIG), pero es independiente de MIDI HUD.

## Publicación
Aplicación estática servida desde `index.html`; no requiere compilación. Para GitHub Pages: Settings → Pages → Deploy from a branch → `main` → `/(root)`.

## Alcance de esta versión
- Hasta 8 grupos y 4 pulsadores por grupo.
- Compactación automática de grupos ocupados para eliminar huecos, preservando el orden y moviendo bloques completos de memoria.
- Los grupos solo se consideran vacíos si todo su bloque está a cero; los datos no interpretados se conservan como ocupación.
- Una secuencia primaria por pulsador, hasta 16 mensajes MIDI.
- Parser explícito `[BANK 1..8]` y `[SWITCH A..D]`.
- Lectura completa, copia de seguridad, vista previa, escritura y lectura posterior byte a byte.

## Limitaciones
No implementa navegación física entre los ocho grupos. La verificación de lectura posterior comprueba la configuración almacenada, no el funcionamiento físico de los pulsadores ni el destino MIDI. Utiliza únicamente con hardware compatible y mantén una copia de seguridad externa.
