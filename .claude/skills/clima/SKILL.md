---
name: clima
description: Consulta el clima actual y la previsión de 3 días de una ciudad con Open-Meteo. Úsala siempre que pregunten por el clima, el tiempo, la temperatura, lluvia o viento, o si hace falta paraguas o abrigo, aunque no digan "clima".
---

# Clima

Usa la herramienta PowerShell. No requiere API key ni instalar nada.

## Ciudad

Usa la que indique el usuario. Si no indica ninguna, usa **Gijón** (ciudad por defecto) sin preguntar. No la deduzcas por IP.

## Consulta

Cambia solo el valor de `$ciudad` (sin país: `Valencia`, no `Valencia, España`).

```powershell
$ciudad = 'Gijón'
$q = [uri]::EscapeDataString($ciudad)
$lugar = (Invoke-RestMethod "https://geocoding-api.open-meteo.com/v1/search?name=$q&count=5&language=es").results
if (-not $lugar) { "No se encontró la ciudad: $ciudad"; return }
$lugar | Format-Table name, admin1, country, latitude, longitude

$l = $lugar[0]
$url = "https://api.open-meteo.com/v1/forecast?latitude=$($l.latitude)&longitude=$($l.longitude)" +
  "&current=temperature_2m,apparent_temperature,relative_humidity_2m,precipitation,weather_code,wind_speed_10m" +
  "&daily=weather_code,temperature_2m_max,temperature_2m_min,precipitation_probability_max" +
  "&timezone=auto&forecast_days=3"
Invoke-RestMethod $url | Select-Object current, daily | ConvertTo-Json -Depth 4
```

Se usa el primer resultado. Si la tabla muestra varios lugares posibles y no está claro cuál quiere, pregunta y repite con sus coordenadas.

## Códigos `weather_code`

| Código | Estado |
|---|---|
| 0 | Despejado |
| 1, 2, 3 | Poco nuboso, parcialmente nublado, cubierto |
| 45, 48 | Niebla |
| 51-57 | Llovizna |
| 61-67 | Lluvia |
| 71-77 | Nieve |
| 80-82 | Chubascos |
| 85, 86 | Chubascos de nieve |
| 95-99 | Tormenta |

## Respuesta

En español y corta:

```
Clima en <ciudad>, <país>
Ahora: <estado>, <temp> °C (sensación <x> °C), humedad <x> %, viento <x> km/h
Hoy: <min>-<max> °C, <estado>, lluvia <x> %
Mañana: ...
Pasado: ...
```

Si la petición falla, dilo y muestra el error. No inventes datos.
