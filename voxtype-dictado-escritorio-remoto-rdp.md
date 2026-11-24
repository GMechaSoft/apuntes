# Voxtype: dictado en sesión de escritorio remoto (RDP) — hallazgos

Diagnóstico realizado el 2026-11-24 sobre Voxtype 0.7.1, Ubuntu 26.04 (GNOME Shell 50.1, Wayland) con `gnome-remote-desktop` (RDP), conectando desde Windows con `mstsc`.

**Síntoma:** el audio funciona en ambos sistemas, pero Voxtype no se activa con `INSERT` en la sesión remota, y al forzar la activación el texto no aparece en la sesión remota.

**Decisión final:** se descarta el dictado con Voxtype en sesión remota. No se aplicó ninguna solución definitiva. Este documento deja registradas las causas y las opciones evaluadas.

## 1. El hotkey interno no funciona en remoto (evdev)

- Voxtype detecta el hotkey leyendo `/dev/input/event*` (evdev).
- En RDP, las teclas del cliente las inyecta `gnome-remote-desktop` en Mutter. No pasan por dispositivos del kernel, así que el daemon nunca las ve.
- En la sesión local sí funciona porque el teclado es físico.

**Solución aplicada:** atajo de GNOME que ejecuta `voxtype record toggle`. Mutter sí recibe las teclas inyectadas por RDP. El hotkey interno ya estaba con `[hotkey] enabled = false`.

```bash
P=/org/gnome/settings-daemon/plugins/media-keys
K=$P/custom-keybindings/voxtype-insert/
S=org.gnome.settings-daemon.plugins.media-keys
gsettings set $S custom-keybindings "['$P/custom-keybindings/custom0/', '$K']"
gsettings set $S.custom-keybinding:$K name 'Voxtype toggle (Insert)'
gsettings set $S.custom-keybinding:$K command 'voxtype record toggle'
gsettings set $S.custom-keybinding:$K binding 'Insert'
```

`custom0` ya existía con `<Alt>less` y se conservó. **Atención:** `gsettings set ... custom-keybindings` sobrescribe la lista completa, hay que incluir los atajos previos.

## 2. La escritura cae en la pantalla de login física (uinput / seat0)

- `dotool` y `ydotool` escriben por `uinput`, un teclado virtual del kernel asociado al `seat0` (monitor y teclado físicos).
- `loginctl list-sessions` mostró que la única sesión en `seat0` era `gdm-greeter` (pantalla de login). Las sesiones del usuario (RDP) no tenían seat.
- Resultado: el texto dictado se escribe en el campo de contraseña de la pantalla de login física, no en la sesión remota. Con un salto de línea podría intentar un login.
- `mode = "paste"` (portapapeles + Ctrl+V) tampoco sirve: el Ctrl+V se envía por `ydotool`, al mismo destino equivocado.

**Pendiente de decidir:** el atajo `Insert` sigue creado. En una sesión remota, al pulsarlo se grabaría y se escribiría en la pantalla de login física. Eliminarlo si no se va a usar:

```bash
gsettings set org.gnome.settings-daemon.plugins.media-keys custom-keybindings "['/org/gnome/settings-daemon/plugins/media-keys/custom-keybindings/custom0/']"
```

## 3. Alternativa: dictado en el cliente Windows (Whispering)

- Whispering (procesador de audio en Windows) con tecla `F9` escribe con normalidad en Windows, y pega bien en una ventana de `mstsc` en modo ventana.
- **En pantalla completa no se activa.** Causa: con "Aplicar combinaciones de teclas de Windows" en "Solo cuando use pantalla completa" (`keyboardhook:i:2` en el `.rdp`), `mstsc` instala un hook de teclado que se queda con **todas** las teclas, incluida `F9`. Ningún atajo de teclado global de Windows se dispara mientras ese hook está activo.
- Con `keyboardhook:i:0` ("En este equipo") `F9` sí llegaría a Whispering, pero las combinaciones de teclas del sistema (Win, Alt+Tab) se quedarían en Windows. Se descartó porque se necesitan dentro del escritorio remoto.
- **Salida teórica no probada:** un disparador que no sea el teclado, como un botón extra del ratón con AutoHotkey (`ffmpeg` + `curl` a `http://localhost:8000/v1/audio/transcriptions` + `SendText`). El hook de `mstsc` solo engancha el teclado. No se llegó a implementar ni a verificar que `SendText` llegue bien por RDP.

## 4. Alternativa: solo portapapeles, pegar a mano

- Requiere `mode = "clipboard"` y `driver_order = ["clipboard"]` (sin `dotool` ni `ydotool` como respaldo, para no escribir en el login).
- **Problema encontrado:** Voxtype se bloquea esperando a que se haga clic en una notificación de GNOME antes de actualizar el portapapeles. En el registro, entre `Transcribed: "vuelve a comprobar"` (17:50:06) y `Text pasted via clipboard + ctrl+v` (17:52:03) pasan casi dos minutos.
- No se pudo identificar qué proceso genera la notificación. No quedó rastro en `journalctl --user`, salvo `[RDP.CLIPRDR] Converting clipboard content failed` de `gnome-remote-desktop-daemon`, que apunta a la sincronización de portapapeles de RDP.
- Hipótesis sin confirmar: `wl-copy` desde un servicio sin ventana usa una superficie temporal que, en la entrada remota de GNOME 50, dispara la confirmación.

## 5. Drivers de Voxtype 0.7.1 y vías sin explorar

El binario admite los drivers `wtype`, `eitype`, `dotool`, `ydotool`, `clipboard` y `xclip` (visible en `voxtype --help` y en las cadenas del binario).

| Driver | Estado | Nota |
|---|---|---|
| `eitype` | No instalado | Usa libei, la API de entrada del compositor, por lo que podría escribir en la sesión activa (local o remota). `libei1` y `libeis1` ya están instalados. No está en apt; se instala con `cargo install eitype` (requiere Rust y probablemente `libei-dev`). No se sabe si funciona con la entrada de `gnome-remote-desktop` ni si pide permisos. |
| `xclip` | No instalado | Copia por Xwayland, evitando `wl-copy`. Descartado: no se quiere instalar componentes de X11. |
| `wtype` | No válido | Mutter no soporta el protocolo de teclado virtual que usa. |

**Para retomarlo:** la ruta más prometedora sin tocar Windows es `eitype`. Antes, identificar qué genera la notificación del portapapeles (texto exacto y aplicación que aparece en ella).

## 6. Cosas que se dijeron mal durante el diagnóstico

- Se afirmó que Voxtype 0.7.1 no tenía driver de escritura vía compositor. Es incorrecto: existe `eitype`.
- Se dijo que la opción de `mstsc` solo afectaba a combinaciones con Win o Alt+Tab. En realidad, con el hook activo `mstsc` captura también teclas sueltas como `F9`.

## Relacionado

- [voxtype-diagnostico-hotkey-ydotoold.md](voxtype-diagnostico-hotkey-ydotoold.md): pérdida del hotkey por reconexión del hub USB (evdev) y bucle de `ydotoold`.
- [voxtype-guia-configuracion-gnome-wayland.md](voxtype-guia-configuracion-gnome-wayland.md): configuración base.
