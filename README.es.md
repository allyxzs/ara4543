# Guía de Juegos de Estrategia de Tablero · ARA 4543

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4543/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4543/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Guía de Juegos de Estrategia de Tablero logo">

**Guía interactiva de juegos de estrategia de tablero con orientación educativa, mitos y verdades y preguntas frecuentes.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Guía interactiva de juegos de estrategia de tablero con orientación educativa, mitos y verdades y preguntas frecuentes. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Enseña el primer turno, no todo el reglamento: quien llega aprende jugando, con la guía abierta junto al tablero.
- La estrategia es elegir qué ignorar: escoge un motor, aliméntalo cada ronda y deja pasar los desvíos brillantes.
- El progreso es información, no presión: una semana más lenta es un dato para el plan, y la mesa es para las personas primero.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tus juegos o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:45430> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Temas por aprender (partidas de estrategia)** = `28.0`
- **Temas ya cubiertos** = `7.0`
- **Temas por semana** = `1.0`
- **Semanas de estudio** = `9.0`

Salidas:

- **Temas restantes**: `21.0`
- **Necesario por semana**: `2.33`
- **Proyección de cubiertos**: `16.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara4543 demo
Board Strategy Games Guide
{"agent": "ara4543", "name": "Board Strategy Games Guide", "inputs": [28.0, 7.0, 1.0, 9.0], "result": [21.0, 2.33, 16.0, 25.0]}
$ ./bin/ara4543 calculate 28.0 7.0 1.0 9.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara4543","port":45430}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus datos de juego nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin apuestas y sin dinero real, sin cuentas y sin rastreo. El contenido de dados y suerte enseña solo probabilidad y nunca recomienda apostar. La estrategia es elegir qué ignorar: escoge un motor, aliméntalo cada ronda y deja pasar los desvíos brillantes.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (45xx · Juegos de Tablero, RPG y Juegos Analógicos).
