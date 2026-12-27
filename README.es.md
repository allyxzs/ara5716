# Organizador de Genealogía Familiar · ARA 5716

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5716/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5716/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Organizador de Genealogía Familiar logo">

**Organizador de genealogía familiar con fichas, colecciones, registros y reparto de responsabilidades.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Organizador de genealogía familiar con fichas, colecciones, registros y reparto de responsabilidades. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Todo en su carpeta: nombra cajas, escaneos y fichas una vez y la búsqueda deja de comerse la primera media hora de cada visita.
- La genealogía es evidencia, no leyenda: cada nombre pide una fuente, cada fecha un documento y cada conjetura su etiqueta de conjetura.
- El progreso es información, no presión: una semana de archivo más lenta es un dato para el plan, y el cuidado con originales frágiles va antes que la prisa por el plazo.
- Todo queda en este dispositivo: exporta una copia JSON local bajo tu control; nada sobre tu archivo, nombres, fechas o ti se envía a ningún lugar.

![Screenshot](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:57160> — EN por defecto, PT/ES en el selector (preferencia guardada).

## Ejemplo real (demo determinista)

Entradas (ver `exemplo/entrada.json`):

- **Elementos por organizar (ramas del árbol genealógico)** = `22.0`
- **Ya organizados** = `5.5`
- **Organizados por semana** = `2.0`
- **Semanas disponibles** = `9.0`

Salidas:

- **Falta organizar**: `16.5`
- **Necesario por semana**: `1.83`
- **Proyección de organizados**: `22.0`
- **Progreso hasta aquí (%)**: `25.0`

```console
$ ./bin/ara5716 demo
Family Genealogy Organizer
{"agent": "ara5716", "name": "Family Genealogy Organizer", "inputs": [22.0, 5.5, 2.0, 9.0], "result": [16.5, 1.83, 22.0, 25.0]}
$ ./bin/ara5716 calculate 22.0 5.5 2.0 9.0 1
```

![Cifra principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interfaz web trilingüe |
| `GET /api/health` | `{"ok":true,"agent":"ara5716","port":57160}` |
| `GET /api/demo` | Demo determinista en JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib ligado solo a `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y los specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tu archivo, nombres y notas nunca salen de esta máquina; exportar e importar son archivos JSON locales bajo tu control.

## Límites honestos

Herramienta educativa y local: sin cuentas, sin rastreo, nada sale de este dispositivo. Los archivos personales y familiares quedan solo en este dispositivo: nombres, fechas, escaneos y notas nunca se suben. Comparte solo lo que es tuyo compartir, con consentimiento de las personas vivas nombradas. La genealogía es evidencia, no leyenda: cada nombre pide una fuente, cada fecha un documento y cada conjetura su etiqueta de conjetura.

## Pruebas

`make check` ejecuta `crystal tool format --check`, `crystal spec` (matemática del núcleo con caso verificado a mano, factor de ritmo, validación, límites educativos en los tres idiomas, export/import local, página trilingüe, ejemplo de accesibilidad - enlace de salto, foco visible, aria-live, movimiento reducido, texto alternativo - READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Parte de la familia ARA (57xx · Memoria, Archivos y Preservación Digital).
