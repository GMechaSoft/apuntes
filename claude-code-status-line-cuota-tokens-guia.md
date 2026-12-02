# Status line de Claude Code: contexto, tokens y cuota de la suscripción

Guía para recrear una status line que muestra el consumo de Claude Code en una sola línea (Linux).

## Resultado

```text
Sonnet | ctx: [█░░░░░░░░░] 12% (in 24.5k / 200k, out 1.2k) | 5h: [█████░░░░░] 46% | 7d: [██████████] 100%
```

| Segmento | Significado |
|----------|-------------|
| `ctx` | Porcentaje usado de la ventana de contexto (calculado solo con tokens de entrada) |
| `in` | Tokens en el contexto actual, incluidos los leídos y escritos en caché, sobre el máximo de la ventana |
| `out` | Tokens generados en la última respuesta |
| `5h` | Cuota consumida en la ventana de 5 horas |
| `7d` | Cuota semanal consumida |

## Limitaciones

- La suscripción no expone un consumo **diario**: las ventanas son de 5 horas y de 7 días.
- Las cifras de tokens describen el contexto actual, **no el acumulado de la sesión**.
- Las cuotas solo llegan con suscripción Pro, Max o Ultra de claude.ai (o tras un gateway que fije un límite de gasto) y después de la primera respuesta de la sesión. Cada ventana puede faltar por separado y desaparece al pasar su hora de reinicio; el script omite entonces su segmento.
- Hasta aceptar el diálogo de confianza del workspace, la status line queda en blanco.
- Si el script termina con un código distinto de 0 (por ejemplo, ante un JSON inválido), la línea queda en blanco. Para diagnosticarlo, `claude --debug` registra el stderr del script.
- En Windows, Claude Code ejecuta el comando con Git Bash si está instalado; si no, con PowerShell, y este script no funcionaría.

Referencia de los campos: <https://code.claude.com/docs/en/statusline>

## Opción A: prompt para otra sesión de Claude Code

```text
Configura la status line de Claude Code en este equipo para que muestre, en una sola línea:

1. El nombre del modelo activo.
2. El uso de la ventana de contexto, con la etiqueta "ctx": barra, porcentaje, tokens de
   entrada sobre el tamaño máximo de la ventana y tokens de salida.
3. El porcentaje consumido de la cuota de mi suscripción en la ventana de 5 horas, con la etiqueta "5h".
4. El porcentaje consumido de la cuota semanal, con la etiqueta "7d".

Cada porcentaje debe verse como una barra de 10 bloques (llenos "█" y vacíos "░") entre
corchetes, seguida del valor redondeado a entero. Los segmentos se separan con " | ".
Ejemplo:

Sonnet | ctx: [█░░░░░░░░░] 12% (in 24.5k / 200k, out 1.2k) | 5h: [█████░░░░░] 46% | 7d: [██████████] 100%

Requisitos:
- Toma los datos del JSON que Claude Code envía por la entrada estándar al comando de la status line.
  Verifica en la documentación oficial (https://code.claude.com/docs/en/statusline) los nombres
  y el significado actual de los campos.
- Los tokens de entrada deben incluir los leídos y escritos en caché. Los de salida
  corresponden a la última respuesta.
- Abrevia las cantidades con "k" y "M", usando como máximo un decimal y punto decimal.
  Un valor que al redondear llegue a 1000k debe mostrarse como 1M.
- Redondea los bloques llenos al más cercano y limita la barra al rango de 0 a 100.
- Si un dato no está disponible, omite su segmento o su parte sin mostrar errores. Antes de
  la primera respuesta los tokens llegan en cero; en ese caso no los muestres. Las cuotas
  solo llegan con suscripción Pro, Max o Ultra, después de la primera respuesta de la sesión,
  y cada ventana puede faltar por separado.
- Implementa la lógica en un script dentro de mi carpeta de configuración de Claude y
  referéncialo desde la configuración de usuario, sin alterar los demás ajustes. Haz una
  copia de seguridad de la configuración antes de modificarla.
- El script debe funcionar con cualquier configuración regional, incluidas las que usan coma decimal.
- El código y los comentarios deben estar en inglés.
- Si ya existe una status line o un script con el mismo nombre, muéstramelo y pregunta antes
  de reemplazarlo.
- Si falta alguna dependencia, indícame cómo instalarla.
- Antes de darlo por terminado, pruébalo con datos completos, sin datos de cuota, antes de la
  primera respuesta y con una entrada vacía, y muéstrame los resultados.
```

## Opción B: instalación manual

Requisito: `jq` (probado con 1.8.1).

### 1. Crear `~/.claude/statusline.sh`

```bash
#!/usr/bin/env bash
# Claude Code status line: model, context usage (percentage and tokens)
# and subscription quota (5h / 7d). Requires jq.
exec jq -r '
  def bar:
    ((([., 0] | max) | [., 100] | min | round) + 5) / 10 | floor
    | . as $filled
    | [range(10) | if . < $filled then "█" else "░" end] | add;
  def gauge: "[\(bar)] \(round)%";

  # 950 -> "950", 24512 -> "24.5k", 1000000 -> "1M"
  def one_decimal: (. * 10 | round) / 10;
  def abbrev:
    if . < 1000 then "\(.)"
    elif . < 999950 then "\(. / 1000 | one_decimal)k"
    else "\(. / 1000000 | one_decimal)M"
    end;

  # Tokens of the live context, from the most recent API response.
  # Input includes cache reads and writes. Both are zero before the first response.
  def token_details:
    if (.total_input_tokens // 0) == 0 then empty
    else
      "(in \(.total_input_tokens | abbrev)"
      + (if .context_window_size then " / \(.context_window_size | abbrev)" else "" end)
      + (if .total_output_tokens then ", out \(.total_output_tokens | abbrev)" else "" end)
      + ")"
    end;

  def context_segment:
    [ (.used_percentage | if . == null then empty else gauge end), token_details ]
    | if length == 0 then "" else " | ctx: " + join(" ") end;
  def quota_segment($label):
    if . == null then "" else " | \($label): \(gauge)" end;

  (.model.display_name // "Claude")
  + (.context_window // {} | context_segment)
  + (.rate_limits.five_hour.used_percentage | quota_segment("5h"))
  + (.rate_limits.seven_day.used_percentage | quota_segment("7d"))
'
```

```bash
chmod +x ~/.claude/statusline.sh
```

### 2. Registrar el script en `~/.claude/settings.json`

Añadir o reemplazar solo la clave `statusLine`, conservando el resto del archivo:

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh"
  }
}
```

## Verificación

```bash
echo '{"model":{"display_name":"Sonnet"},"context_window":{"used_percentage":12,"total_input_tokens":24512,"total_output_tokens":1200,"context_window_size":200000},"rate_limits":{"five_hour":{"used_percentage":46},"seven_day":{"used_percentage":100}}}' | ~/.claude/statusline.sh
```

La salida debe coincidir con la línea de [Resultado](#resultado).

En Claude Code, la barra se ejecuta al iniciar la sesión, cuando cambia `command` y tras cada respuesta, `/compact` o cambio de modo de permisos (con un retardo de 300 ms). Si no aparece, revisar la confianza del workspace y `claude --debug`.
