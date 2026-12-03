# Sistema experto de materias y horarios

Práctica integradora de **programación lógica**: una aplicación web que consulta un **motor de
inferencia en SWI-Prolog** para resolver dos preguntas sobre una retícula universitaria.

1. **¿Puedo inscribir estas materias?** Compara las materias deseadas contra la seriación del
   plan y contra lo que el alumno ya cursó, y dice materia por materia qué falta.
2. **¿Qué horario me queda?** Con las materias que sí se pueden inscribir, arma la semana con
   un grupo por materia y sin traslapes, respetando el turno pedido, y devuelve varias
   alternativas ordenadas de mejor a peor.

Aplicación publicada: **https://sistema-experto-prolog-qhv2.onrender.com/**

> El razonamiento **no** está en JavaScript: la interfaz solo manda la selección y pinta lo que
> contesta un motor **SWI-Prolog** que corre como proceso vivo en el servidor.

## Arquitectura

```
navegador  ──HTTP/JSON──▶  servidor Go (net/http)  ──una línea JSON por stdin──▶  swipl
    ▲                            │                                                   │
    └──────── HTML/CSS/JS ◀──────┘◀────────────── una línea JSON por stdout ──────────┘
         (embebidos con //go:embed)
```

- **Go** sirve la interfaz (archivos de `web/`, embebidos en el binario) y expone la API.
- **SWI-Prolog** corre `src/interfaz.pl`, una capa que lee una petición JSON por línea, consulta
  los hechos y reglas de `src/inscripcion.pl` y contesta otra línea JSON.
- El cliente Go (`goprolog/`) mantiene **un solo** `swipl` vivo, serializa las consultas con un
  mutex, manda el `stderr` del Prolog a una bitácora aparte y lo reinicia si se muere.

## Estructura

```
.
├── main.go                 # servidor HTTP, sirve web/ y expone /revisar y /horario
├── goprolog/               # cliente Go que habla con swipl por stdin/stdout
│   ├── cliente.go
│   └── tipos.go
├── src/
│   ├── inscripcion.pl      # hechos + reglas + predicados de consulta  ← el sistema experto
│   ├── interfaz.pl         # capa JSON ↔ Prolog
│   └── datos/
│       ├── hechos.pl       # 74 materias, 32 seriaciones (datos de la retícula)
│       └── horarios.pl     # 1236 bloques de 83 grupos (oferta de horarios)
├── web/                    # index.html, estilos.css, index.js
├── scripts/                # convertidores de datos y prueba de interfaz
├── docs/                   # documento técnico, casos de prueba, declaración de IA
├── Dockerfile
└── .gitignore
```

## Cómo correrlo en local

Requisitos: **Go 1.27+** y **SWI-Prolog 9+** (`swipl --version`).

```bash
# 1. probar la lógica sin interfaz (lo primero que hay que validar)
swipl -q -s src/interfaz.pl -g principal -t halt
{"accion":"revisar","cursadas":[],"deseadas":["calculo"]}

# 2. levantar la aplicación
go run .
# abre http://localhost:8080
```

La lógica también se puede consultar directo en `swipl`:

```prolog
?- ['src/inscripcion.pl'].
?- revisar([], [bases_de_datos]).
?- puede_inscribir([matematicas_discretas], [bases_de_datos]).
?- sugerir_horario([], [calculo, algebra_lineal], matutino, Sel).
```

## API

| Método | Ruta | Qué hace |
| :-- | :-- | :-- |
| `GET` | `/` | Sirve la interfaz |
| `GET` | `/status` | Salud del servicio (`ok`) |
| `GET` | `/materias` | Catálogo: 74 materias con créditos, semestre, tipo, prerrequisitos y grupos |
| `POST` | `/revisar` | Revisa seriación de las materias deseadas |
| `POST` | `/horario` | Arma horarios sin traslapes y devuelve alternativas |

```bash
curl -X POST https://sistema-experto-prolog-qhv2.onrender.com/revisar \
  -H 'Content-Type: application/json' \
  -d '{"cursadas":[],"deseadas":["bases_de_datos"]}'
```

```json
{
  "ok": true,
  "accion": "revisar",
  "carga": {"cantidad": 1, "clase": "minima"},
  "reporte": [
    {"materia": "bases_de_datos", "nombre": "Bases de Datos",
     "estado": "faltante", "faltantes": ["matematicas_discretas"]}
  ],
  "puede_inscribir": false
}
```

Códigos de error (`ok: false`): `sin_materias`, `json_invalido`, `prerrequisitos`,
`materia_repetida`, `preferencia_invalida`, `carga_maxima`, `sin_grupo`, `sin_solucion`.

## Docker

```bash
docker build -t sistema-experto-prolog .
docker run -p 8080:8080 sistema-experto-prolog
```

Imagen multi-etapa: compila en `golang:1.27.2` y corre en `debian:bookworm-slim` con
`swi-prolog-nox`. Se fija `LANG=C.UTF-8` porque con locale `C` el `swipl` lee los `.pl` como
ASCII y la ñ y los acentos se vuelven `U+FFFD`.

## Despliegue

Publicado en **Render** como servicio web desde este repositorio con el `Dockerfile`.
El servidor escucha en `$PORT` (Render lo inyecta; en local cae a `8080`).

> El plan gratuito de Render **duerme** el servicio: la primera petición después de un rato
> puede tardar ~50 s en despertar. El usuario lo ve como un arranque lento, no como un error.

## Datos

`src/datos/hechos.pl` y `src/datos/horarios.pl` **no se editan a mano**: los generan
`scripts/generar_hechos.py` y `scripts/generar_horarios.py` a partir de los volcados públicos de
la retícula, la seriación y la oferta de grupos. Son un **convertidor de formato**, no una fuente
de conocimiento: los datos no se inventan.

## Pruebas

- 10 casos documentados en [`docs/casos-de-prueba.md`](docs/casos-de-prueba.md), corridos sobre
  la URL pública.
- Prueba automatizada de interfaz con Chromium headless:
  `python3 scripts/prueba_interfaz.py` (requiere el servidor local en `PORT=8091`).

## Nota sobre el uso de IA

El trabajo prohíbe usar IA generativa para **producir, completar o reescribir** los hechos,
reglas y predicados del sistema experto. El modelo lógico de `src/inscripcion.pl` fue escrito por
el autor; la IA se usó en infraestructura, interfaz, despliegue y documentación, y así se declara
en [`docs/declaracion-ia.md`](docs/declaracion-ia.md).

## Licencia

MIT (ver `LICENSE`).
