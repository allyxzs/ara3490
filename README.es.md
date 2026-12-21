# Plantas compañeras · Planificador de cama · ARA 3490

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Planifica cuántos parejas compañeras caben en una cama según largo, ancho, espaciado y reserva.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planifica cuántos parejas compañeras caben en una cama según largo, ancho, espaciado y reserva. La demo es offline y determinista: misma entrada, misma salida, siempre.

- El espaciado es promesa de luz y aire; apretar la rompe en silencio.
- Mantén la reserva: senderos, bordes y una plántula que falla.
- Mide la cama una vez, en metros, antes de encargar nada.
- Redondea las plantas hacia abajo, nunca hacia arriba: la cama no se estira.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:34900> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Largo de la cama (m)** = `4.0`
- **Ancho de la cama (m)** = `1.2`
- **Espaciado (cm)** = `30.0`
- **Margen de reserva (%)** = `10.0`

Salidas:

- **Plantas que caben**: `53.33`
- **Área de la cama (m2)**: `4.8`
- **Plantas tras la reserva**: `48.0`
- **Espaciado efectivo (cm)**: `30.0`

```console
$ ./bin/ara3490 demo
Companion Planting Bed Planner
{"agent": "ara3490", "name": "Companion Planting Bed Planner", "inputs": [4.0, 1.2, 30.0, 10.0], "result": [53.33, 4.8, 48.0, 30.0]}
$ ./bin/ara3490 calculate 4.0 1.2 30.0 10.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3490","port":34900}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no recomendación agronómica profesional: espaciado, agua y fechas son estimaciones iniciales para un jardín casero. Suelo, clima, cultivar y plagas lo cambian todo: observa tus plantas, sigue el sobre de semillas y la guía local, y ajusta. Nada aquí sustituye a un agrónomo para cultivo comercial.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (34xx · Garden, Plants & Cultivation).
