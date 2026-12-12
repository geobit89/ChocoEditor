# ChocoEditor

Editor web para preparar y gestionar configuraciones de **Chocolate Plus** mediante un archivo maestro TXT y comunicación Web MIDI/SysEx.

ChocoEditor es un proyecto independiente que forma parte del contexto de trabajo del **Sistema de Interpretación de Guitarra (SIG)**. No forma parte de MIDI HUD ni requiere o integra ese proyecto.

## Abrir la aplicación

La aplicación estática se publica desde `index.html`; no necesita compilación ni dependencias externas.

- **GitHub Pages:** https://geobit89.github.io/ChocoEditor/
- **Local:** utiliza un servidor HTTP local (por ejemplo, `py -m http.server 8000`) y abre `http://localhost:8000`.

Para acceder al dispositivo MIDI, utiliza una versión reciente de Google Chrome o Microsoft Edge, concede permiso MIDI/SysEx y conecta el pedal mediante un cable USB de datos.

## Contenido

- `index.html` — aplicación web ChocoEditor.
- `Plantilla_Maestra_ChocoEditor_v0.2.txt` — plantilla inicial del archivo maestro.
- `DEPLOY_GITHUB_PAGES.txt` — instrucciones de publicación.

## Alcance de v0.2

- 8 grupos y 4 pulsadores por grupo.
- Una secuencia primaria por pulsador, con un máximo de 16 registros MIDI.
- Parser explícito de `[BANK 1..8]` y `[SWITCH A..D]`.
- Lectura y escritura directa mediante Web MIDI/SysEx, con copia de seguridad, vista previa y lectura posterior de verificación.

## Requisitos y limitaciones importantes

- Navegador Chromium (Chrome o Edge) con Web MIDI y SysEx.
- La aplicación debe servirse desde HTTPS o `localhost`; abrir `index.html` como `file://` no es el modo recomendado.
- La escritura está restringida a la identidad de dispositivo observada `FootCtrlPlus_016`. No se presume compatibilidad con otras identidades o revisiones.
- La lectura posterior byte a byte verifica el contenido almacenado, no el funcionamiento físico de los pulsadores ni el destino MIDI externo.
- La aplicación no implementa navegación física entre los ocho grupos.
- Antes de escribir, descarga y conserva la copia FCP fuera del navegador. Si una escritura falla, vuelve a leer el dispositivo y evalúa su estado antes de cualquier nuevo intento.

## Publicación en GitHub Pages

En el repositorio `geobit89/ChocoEditor`, abre **Settings → Pages** y configura **Deploy from a branch**, seleccionando `main` y `/(root)`. Guarda los cambios. GitHub publicará la aplicación en `https://geobit89.github.io/ChocoEditor/`.

## Estado de validación

La existencia de la aplicación y su documentación no implica validación con hardware físico. La comunicación y escritura con un Chocolate Plus real deben probarse en el equipo antes de considerar la versión cualificada para uso en directo.
