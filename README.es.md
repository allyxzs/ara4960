# Planificador de Papelería de Diseño · ARA 4960

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4960/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4960/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Planificador de Papelería de Diseño logo">

**Planificador local de papelería de diseño con metas, tareas, plazos y recordatorios en el dispositivo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Planificador local de papelería de diseño con metas, tareas, plazos y recordatorios en el dispositivo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- La fecha de entrega se vuelve un número semanal: piezas restantes divididas por las semanas de taller. Ajusta el ritmo, nunca el lijado, el tiempo de curado o el descanso de manos y ojos.
- La buena papelería es papel más contención: elige el papel por el tacto, mantén una familia tipográfica y revisa nombres y fechas en voz alta antes de imprimir la tirada.
- El progreso es información, no presión: una semana de taller más lenta es un dato para el plan, y el tiempo de curado y el descanso de manos y ojos van antes que la prisa por la entrega.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu casa, tus planos, tus fotos de la casa o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:49600> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Piezas de papelería planificadas** = `24.0`
- **Ya hecho** = `6.0`
- **Hecho por semana** = `1.0`
- **Semanas del plan** = `8.0`

Salidas:

- **Falta hacer**: `18.0`
- **Necesario por semana**: `2.25`
- **Proyección al plazo**: `14.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4960 demo
Design Stationery Planner
{"agent": "ara4960", "name": "Design Stationery Planner", "inputs": [24.0, 6.0, 1.0, 8.0], "result": [18.0, 2.25, 14.0, 25.0]}
$ ./bin/ara4960 calculate 24.0 6.0 1.0 8.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4960","port":49600}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus planos y fotos de la casa nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo, y los planos y fotos de la casa quedan solo en este dispositivo. Respeta los derechos de diseño; usa planos comerciales bajo su licencia. Estructura, electricidad y gas son trabajo de profesionales habilitados. La buena papelería es papel más contención: elige el papel por el tacto, mantén una familia tipográfica y revisa nombres y fechas en voz alta antes de imprimir la tirada.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (49xx · Diseño, Objetos e Interiores).
