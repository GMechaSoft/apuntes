# GNOME Remote Desktop: aceleración por GPU (AMD) en Ubuntu 24.04 vs 26.04

Verificación realizada el 2026-11-24 en un portátil con APU AMD Ryzen (Radeon Vega 10, driver `radeonsi`), sesión Wayland, cliente Windows (MSTSC) por RDP.

**Pregunta:** ¿`gnome-remote-desktop` puede usar la GPU para codificar H.264 bajo Wayland? En Ubuntu 24.04 no podía; se quería comprobar si cambió en Ubuntu 26.04.

**Conclusión:** en Ubuntu 26.04.1 con `gnome-remote-desktop` 50.2 **sí usa VA-API** en la Vega 10, sin software de terceros.

## 1. Resumen

| # | Hallazgo | Estado |
|---|----------|--------|
| 1 | En 24.04 (GRD 46.3) no había código VA-API, solo NVENC/CUDA; la codificación caía a CPU | Causa raíz original |
| 2 | En 26.04.1 (GRD 50.2) el binario incluye `GrdEncodeSessionVaapi` y `GrdHwAccelVulkan` | **Resuelto** |
| 3 | Con una sesión RDP real, VA-API se inicializa en la Vega 10 y el motor de codificación de la GPU trabaja | **Confirmado** |
| 4 | Hay avisos menores sin relación con la GPU (PipeWire, portapapeles, TPM) | Sin impacto, sin tratar |
| 5 | Negociación de perfil (AVC420 vs AVC444) no verificada | Pendiente |

## 2. Contexto en Ubuntu 24.04 (histórico)

- Versión: `gnome-remote-desktop` 46.3. Solo tenía el codificador NVENC (`grd_hwaccel_nvidia_avc420_encode_bgrx_frame`) y cero referencias a VA-API.
- Al iniciar intentaba cargar `libcuda.so.1` y `libnvidia-encode.so.1`, fallaba y degradaba a codificación por software (CPU).
- Los pasos de la guía (grupos `render`/`video`, deshabilitar AVC 444 en Windows, desactivar animaciones de GNOME) no podían activar la GPU: el código no existía.
- Descartado en su momento: compilar GRD 49+ desde fuente (requería backportear FreeRDP, PipeWire, libei, glib y Vulkan SDK) y buscar un PPA (no existía).
- Plan: actualizar a Ubuntu 26.04 LTS tras la 26.04.1. Es lo que se ejecutó.

## 3. Estado del sistema en 26.04.1

| Componente | Versión |
|------------|---------|
| Ubuntu | 26.04.1 LTS (Resolute Raccoon), kernel 7.0.0-44 |
| gnome-remote-desktop | 50.2-0ubuntu0.1 |
| FreeRDP | 3.32.2 |
| Mesa (VA-API y Vulkan) | 26.0.8 |
| libva / vainfo | 2.23.0 / 2.22.0 |

- Los permisos ya estaban correctos: el usuario está en `video` y `render`, y el usuario `gnome-remote-desktop` está en `render`. `/dev/dri/renderD128` es accesible para el grupo `render`.
- `vainfo` carga `radeonsi_drv_video.so` y expone `VAProfileH264ConstrainedBaseline`, `Main` y `High` con `VAEntrypointEncSlice` (codificación por hardware).
- El binario `/usr/libexec/gnome-remote-desktop-daemon` está enlazado con `libva`, `libva-drm` y `libvulkan`.

## 4. Activación del escritorio remoto

1. Habilitar RDP (`grdctl rdp enable`, `grdctl rdp set-credentials`, `grdctl rdp disable-view-only`) y reiniciar el equipo.
2. El servicio relevante es el **de sistema** (`gnome-remote-desktop.service`, `--system`), no el de usuario. Por eso `systemctl --user status gnome-remote-desktop` aparece inactivo y `journalctl --user -u gnome-remote-desktop` no muestra nada.
3. Al conectar, el daemon de sistema redirige la conexión a un proceso `--handover` dentro de la sesión del usuario, que es el que codifica el vídeo.
4. Conexión desde Windows realizada con éxito.

## 5. Evidencia de que la GPU codifica

**Logs del daemon** (`journalctl -b`):

```text
[HWAccel.Vulkan] Initialization of Vulkan was successful
[HWAccel.VAAPI] Successfully initialized VAAPI 1.23 with vendor: Mesa Gallium driver 26.0.8-1ubuntu0.3 for AMD Radeon Vega 10 Graphics (radeonsi, raven, ACO, DRM 3.64, 7.0.0-44-generic)
[RDP.RDPGFX] CapsAdvertise: Accepting capability set with version RDPGFX_CAPVERSION_106, Client cap flags: H264 (AVC444): true, H264 (AVC420): true
```

- `Cannot load libcuda.so.1` y `Cannot load libnvidia-encode.so.1` siguen apareciendo. Solo indican que no hay NVIDIA; VA-API se inicializa a continuación. No son un fallo.

**Motor de codificación de la GPU:** el proceso `--handover` tiene abiertos descriptores de `amdgpu` y su contador `drm-engine-enc` crece durante la sesión (de 34,05 s a 35,37 s en unos 3 s de muestreo). La codificación por software no incrementaría ese contador.

**Coste en CPU:** el proceso acumuló 22 s de CPU en 6 min 34 s de vida (5,8 % puntual), bajo para H.264 por software.

## 6. Avisos observados (sin impacto en la GPU)

| Mensaje | Significado |
|---------|-------------|
| `pw_stream_set_active called from wrong context` | Aviso de PipeWire dentro de GRD; no afecta al vídeo |
| `Converting clipboard content failed` | Falla ocasional al convertir contenido del portapapeles |
| `Init TPM credentials failed ... using GKeyFile as fallback` | No hay TPM accesible; las credenciales RDP se guardan en un archivo |
| `g_atomic_ref_count_dec: assertion 'old_value > 0' failed` | Aserción del daemon de sistema durante el traspaso a la sesión; la conexión continuó |

## 7. Comandos de verificación

```bash
# Logs de GRD (el servicio de usuario no sirve; es un servicio de sistema)
journalctl -b | grep gnome-remote-desktop-daemon

# Confirmar VA-API en la GPU
vainfo | grep -E 'Driver|H264.*Enc'

# Uso del motor de codificación de la GPU por el proceso de la sesión
pid=$(pgrep -f 'gnome-remote-desktop-daemon --handover')
grep -h 'drm-engine-enc' /proc/$pid/fdinfo/* | sort -u

# Carga general de la GPU
cat /sys/class/drm/card1/device/gpu_busy_percent
```

## 8. Pendiente

- Confirmar qué perfil se negocia (AVC420 o AVC444). El cliente anuncia ambos; los logs no muestran el elegido. Si la sesión fuera lenta, probar deshabilitando la directiva AVC 444 en el cliente Windows (`gpedit.msc`, "Priorizar el modo de gráficos H.264/AVC 444").
- Medir la fluidez subjetiva y los FPS en uso real; esta verificación solo prueba que la GPU codifica.
