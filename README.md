# Errores de Claude Code, uno a uno

Qué significa cada mensaje, a quién le toca y qué hacer. Es la tabla del vídeo de [Código en Obra](https://www.youtube.com/@codigoenobra).

**La regla:** si el número empieza por 5, falla su servidor. Si empieza por 4, mira tu lado. La excepción es el 429.

| Lo que sale en pantalla | Qué pasa | Le toca a | Qué hacer |
| --- | --- | --- | --- |
| `529 Overloaded` | Servidor saturado | Ellos | Espera: lo reintenta solo unos 3 minutos. Con prisa, `/model` y otro modelo. No gasta de tu límite |
| `500 Internal server error` | Fallo de su servidor | Ellos | Espera, igual que con el 529 |
| `You've hit your 5-hour limit · resets…` | El límite de tu plan (es un 429, aunque no lo ponga) | Tú | Déjalo abierto: continúa solo cuando se renueva. `/usage-credits` es seguir ya, y se paga aparte |
| `Rate limited`, `429 …` o `Server is temporarily limiting requests (not your usage limit)` | Su servidor está frenando | Ellos | Espera, igual que con el 529 |
| `Please run /login · API Error: 401 Invalid authentication credentials` | La sesión ya no vale | Tú | `/login` |
| `401 invalid x-api-key` o `Invalid API key · Fix external API key` | Está usando una clave que no vale | Tú | Pulsa Esc y quita la clave (abajo) |
| `Credit balance too low · Add funds…` | La clave no tiene saldo | Tú | Si pagas un plan, no añadas dinero: quita la clave |
| `API Error: 403 Request not allowed` | Te reconoce, pero no te deja pasar | Tú | Mira si tu suscripción está activa, si te filtra la red de tu empresa y si [tu país está en la lista](https://www.anthropic.com/supported-countries) |
| `API Error: 400 due to tool use concurrency issues. Run /rewind…` | La conversación se ha roto por dentro | Tú | `/rewind`, el último paso que fue bien y «Restore conversation». Insistir no sirve |
| `Prompt is too long` | La conversación no cabe | Tú | Casi siempre la resume él solo. Si no, `/compact` o `/clear` |
| `Can't reach the API server — check your internet or DNS` | No llega al servidor | Tú | Internet, la VPN, el cortafuegos o el antivirus |

## Para copiar

Recuperar la conversación si cerraste la ventana:

```
claude --continue
```

Ver si está usando tu plan o una clave:

```
/status
```

Quitar la clave de esta ventana, en Mac y Linux:

```
unset ANTHROPIC_API_KEY
```

En Windows, en PowerShell:

```
Remove-Item Env:ANTHROPIC_API_KEY
```

Después, bórrala también de donde la guardaste, o volverá en la próxima ventana: `~/.zshrc` en Mac, `~/.bashrc` en Linux o las variables de entorno de tu cuenta en Windows.

## Cómo se probó

El 24 y el 25 de diciembre de 2026, con Claude Code 2.1.358 en Linux y un servidor de mentira que contesta como el de Anthropic, siempre con el error que se le pide. Cada prueba, tres veces como mínimo.

| Error | Intentos | Tiempo hasta rendirse |
| --- | --- | --- |
| 529 | 11 | entre 2:58 y 3:08 |
| 500 | 11 | entre 2:59 y 3:13 |
| 429 de su servidor | 11 | entre 2:50 y 3:00 |
| 429 de tu límite | 1 | al momento; espera a que se renueve |
| 401 con la sesión caducada | 2 | 2 segundos |
| 401 con una clave mala | 11 | entre 2:51 y 3:00 |
| 403 | 1 | al momento |
| 400 | 1 | al momento |
| Sin internet | 11 | entre 2:56 y 3:07 |

Con tres fallos seguidos y a la cuarta bien, sigue solo a los 4 segundos.

Los mensajes cambian de una versión a otra y según el ancho de la ventana. En Windows y en Mac no se ha probado: esas líneas salen de la [documentación oficial](https://code.claude.com/docs/en/errors).

Hecho con IA (Claude, con Opus 5.6). No tiene relación con Anthropic.
