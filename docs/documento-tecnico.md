# Documento técnico — Sistema experto de materias y horarios

## 1. Portada

| | |
| :--- | :--- |
| **Proyecto** | Sistema experto de materias y horarios |
| **Tipo** | Práctica integradora de programación lógica |
| **Paradigma** | Programación lógica |
| **Lenguaje del motor** | Prolog (SWI-Prolog) |
| **Repositorio** | https://github.com/leogarza/sistema-experto-prolog |
| **Aplicación publicada** | https://sistema-experto-prolog-qhv2.onrender.com/ |
| **Fecha** | 2 de diciembre de 2026 |

> Los datos de identificación del autor y de la institución se presentan en la portada de la
> entrega académica, no en este repositorio público.

## 2. Introducción

El sistema es una aplicación web que ayuda a un estudiante universitario a planear su
inscripción. El alumno arrastra las materias que ya cursó y las
que quiere cursar; el sistema revisa la **seriación** del plan de estudios y contesta, materia
por materia, si se puede inscribir o qué prerrequisito falta. Con las materias aprobadas, arma
además una **propuesta de horario**: un grupo por materia, sin traslapes, respetando el turno
pedido, y devuelve varias alternativas.

El razonamiento vive en **Prolog**. La interfaz no decide nada: solo manda la selección al
servidor y dibuja la respuesta que produce el motor de reglas. El servidor está escrito en Go y
mantiene un proceso `swipl` vivo con el que intercambia una línea JSON por consulta.

## 3. Planteamiento del problema

La retícula sobre la que trabaja el sistema tiene 74 materias y 32 relaciones de seriación: para cursar una materia hay
que tener aprobadas otras, que a su vez dependen de otras. En la práctica el alumno planea su
inscripción a mano, con el plan de estudios en PDF y la oferta de grupos en otra pantalla, y descubre los errores de seriación hasta que el sistema de inscripción los rechaza.
Además, acomodar los grupos para que no se traslapen es un problema de restricciones que se
resuelve tanteando en una hoja.

El conocimiento necesario para decidir ya existe de forma explícita —qué materia pide cuál, qué
grupo se imparte a qué hora—, pero está disperso en dos fuentes y no se puede **consultar**. El
problema, entonces, no es de datos sino de **inferencia**: encadenar prerrequisitos y buscar una
combinación de grupos que satisfaga restricciones.

## 4. Objetivos

**Objetivo general.** Desarrollar y desplegar una aplicación web cuyo motor de inferencia en
Prolog determine la elegibilidad de inscripción de un conjunto de materias y genere horarios sin
traslapes a partir de la seriación y la oferta real del plan de estudios.

**Objetivos específicos.**

1. Modelar en Prolog la retícula (materias, créditos, semestre, tipo y seriación) y la oferta de
   grupos como hechos.
2. Implementar reglas de inferencia para faltantes de prerrequisitos, elegibilidad, carga
   académica y detección de traslapes.
3. Integrar el motor Prolog con un servidor web mediante un protocolo de una línea JSON.
4. Construir una interfaz que permita seleccionar materias y muestre conclusiones, faltantes,
   múltiples soluciones y errores sin reiniciar la aplicación.
5. Publicar la aplicación con una URL accesible desde cualquier dispositivo y validar en ella
   los escenarios del documento del curso.

## 5. Justificación del uso de Prolog

El problema es de **reglas y restricciones**, no de recuperación de datos:

- **Seriación transitiva.** Que una materia se pueda inscribir no se lee en un campo: se deduce
  comparando el conjunto de prerrequisitos contra lo ya cursado, materia por materia. Con
  `faltantes/3` el sistema obtiene, para cualquier materia, la lista exacta de lo que falta.
- **Verificación de una lista completa.** `puede_inscribir/2` cuantifica sobre toda la selección
  (`forall(member(M, Deseadas), inscribible(Cursadas, M))`): la conclusión es una propiedad del
  conjunto, no de una fila.
- **Búsqueda con retroceso.** Armar el horario es elegir un grupo para cada materia de modo que
  no haya traslapes y que el turno respete la preferencia. Eso es exactamente una búsqueda en
  profundidad con backtracking: se prueba un grupo, se verifica contra lo ya elegido
  (`traslapan/2`) y, si choca, el motor retrocede y prueba otro. Prolog recorre ese árbol sin
  que el programador escriba el recorrido.
- **Restricciones de negocio como reglas.** La carga máxima (más de 7 materias), el turno
  codificado en la clave del grupo y los huecos entre clases son reglas que se agregan o
  cambian sin tocar el resto del sistema.

Hacer esto en un lenguaje imperativo obligaría a escribir a mano el recorrido y el retroceso, y
a mezclar la lógica del dominio con la del control. En Prolog el conocimiento se declara y el
motor se encarga de la búsqueda.

## 6. Descripción de la base de conocimientos

La base se separa en tres archivos con responsabilidades distintas:

| Archivo | Contenido | Tamaño |
| :-- | :-- | :-- |
| `src/datos/hechos.pl` | `materia/2`, `nombre/2`, `semestre/2`, `tipo/2`, `prerrequisito/2` | 74 materias, 32 seriaciones (328 hechos) |
| `src/datos/horarios.pl` | `horario/5` (materia, grupo, día, inicio, fin) | 1236 bloques de 83 grupos |
| `src/inscripcion.pl` | reglas y predicados de consulta | 58 cláusulas, 40 predicados |

Los dos primeros son **generados** por los scripts de `scripts/` a partir de los volcados públicos de la retícula y la oferta de grupos; son un convertidor de
formato, no una fuente de conocimiento inventado. El tercero es el
sistema experto propiamente dicho.

Predicados principales:

| Predicado | Papel |
| :-- | :-- |
| `faltantes/3` | Prerrequisitos que le faltan a una materia dada la lista de cursadas |
| `inscribible/2` | Una materia existe y no le falta nada |
| `estado_materia/3` | Clasifica una materia en `ok`, `falta_algo` o `desconocida` |
| `puede_inscribir/2` | Conclusión sobre toda la lista deseada |
| `carga_de/2` | Clasifica la carga en mínima, media o máxima |
| `turno_grupo/2` | Deduce el turno del código de grupo (`3CM1` → matutino) |
| `traslapan/2` | Dos bloques se encinan en día y hora |
| `sugerir_horario/4` | Búsqueda con retroceso de una combinación sin traslapes |
| `revisar/2` | Reporte legible de la revisión |

## 7. Hechos y reglas más importantes

**a) `faltantes/3` — el corazón de la revisión.** Para una materia `M` recorre sus
`prerrequisito(M, P)` y se queda con los `P` que no están en la lista de cursadas. De aquí sale
todo lo demás: si la lista de faltantes está vacía, la materia es inscribible. Está escrita así
porque expresa la pregunta del alumno («¿qué me falta?») y no solo un sí/no.

**b) `puede_inscribir/2` — la conclusión sobre el conjunto.** Exige que la lista no esté vacía y
que **todas** las materias sean inscribibles. Se separó de `faltantes/3` porque la interfaz
necesita las dos cosas: el veredicto global y el detalle por materia.

**c) `estado_materia/3` — tres desenlaces, no dos.** Distingue entre materia que no existe en el
plan (`desconocida`), materia a la que le falta algo (`falta_algo`) y materia lista (`ok`). Esa
tercera categoría es la que permite que la app avise «esa clave no está en la retícula» en vez
de decir simplemente «no se puede».

**d) `traslapan/2` y `sugerir_horario/4` — el retroceso.** `traslapan/2` compara dos bloques por
día y por intervalo en minutos (las horas se guardan como enteros `HHMM` y se convierten a
minutos para que las restas sean correctas). `sugerir_horario/4` elige un grupo por materia y
verifica contra los ya elegidos; cuando dos grupos chocan, la unificación falla y Prolog prueba
la siguiente alternativa. El resultado no es «un» horario: es la lista de combinaciones válidas,
que la interfaz ordena y muestra.

**e) `carga_de/2` — regla de negocio explícita.** Clasifica la carga en mínima (≤4), media (≤7) y
máxima (>7). La carga máxima no se prohíbe, se **advierte**, porque el sistema aconseja, no
impone.

## 8. Diagrama de arquitectura

```
┌──────────────┐   HTTPS + JSON   ┌──────────────────────────┐   línea JSON    ┌────────────────────┐
│  Navegador   │ ───────────────▶ │  Servidor Go (net/http)  │ ───stdin──────▶ │  swipl             │
│  web/index.* │                  │  main.go + goprolog/     │                 │  src/interfaz.pl   │
│              │ ◀─────────────── │  (un swipl vivo, mutex)  │ ◀──stdout─────  │  src/inscripcion.pl│
└──────────────┘   JSON/HTML/CSS  └──────────────────────────┘   línea JSON    │  src/datos/*.pl    │
                                                                                └────────────────────┘
```

- **Navegador → Go:** `POST /revisar` o `POST /horario` con las claves de las materias; `GET
  /materias` para el catálogo.
- **Go → Prolog:** una línea JSON con `accion` (`revisar`, `horario`, `materias`) y las listas.
- **Prolog → Go:** una línea JSON con `ok`, el reporte o las sugerencias.
- **Go → Navegador:** el mismo JSON (o HTML/CSS/JS embebidos con `//go:embed`).

## 9. Funcionamiento de la interfaz

1. Al abrir la página se carga `GET /materias`: la columna **Catálogo** se llena con las 74
   materias ordenadas por semestre, con buscador.
2. El usuario arrastra fichas (o da clic) a **Ya cursaste** o a **Quieres cursar**. La selección
   se guarda en `localStorage`, así que sobrevive a recargar la página.
3. **Revisar con Prolog** manda `POST /revisar`. La respuesta se pinta por materia: verde si está
   lista, rojo con la lista de faltantes si no, y aviso aparte si la clave no existe en el plan.
4. **Generar horario** manda `POST /horario`. Mientras el motor busca, se muestra un indicador con
   aviso de que el turno mixto puede tardar; al terminar se dibuja la semana y un navegador
   «◀ 1 / 5 ▶» para ver las alternativas (la primera es la mejor).
5. **Sin resultados:** si no hay materias en «Quieres cursar», el panel pide seleccionar alguna.
6. **Datos incompletos o inválidos:** el servidor responde con un código
   (`sin_materias`, `json_invalido`, `preferencia_invalida`, `prerrequisitos`) y la interfaz
   muestra el mensaje, sin tronar.
7. **Nuevas consultas:** todas las consultas van al mismo proceso `swipl`, una tras otra, sin
   reiniciar el servicio.

## 10. Tecnologías utilizadas

| Tecnología | Versión | Para qué y por qué |
| :-- | :-- | :-- |
| SWI-Prolog | 11.0 | Motor de inferencia. Es el lenguaje de la unidad y el que resuelve la búsqueda con retroceso. |
| Go | 1.27 | Servidor HTTP. Binario único, `embed` para la interfaz y concurrencia sencilla alrededor del proceso Prolog. |
| HTML/CSS/JS | — | Interfaz sin frameworks: drag & drop nativo, `fetch` y render manual. |
| Docker | multi-etapa | Empaquetar binario + `swipl` en una imagen reproducible. |
| Render | plan gratuito | Host de contenedores con HTTPS y despliegue desde el repositorio. |
| Git / GitHub | — | Control de versiones e historial de avances. |
| Python 3 | 3.x | Convertidores de los volcados de datos a hechos Prolog y prueba de interfaz con CDP. |

## 11. Procedimiento de integración y despliegue

**Local.**

```bash
swipl -q -s src/interfaz.pl -g principal -t halt   # prueba la lógica (una línea JSON)
go run .                                           # servidor en :8080
```

**Contenedor.**

```bash
docker build -t sistema-experto-prolog .
docker run -p 8080:8080 sistema-experto-prolog
```

**Publicación.** El repositorio se conecta a Render como *Web Service* con el `Dockerfile`. La
imagen compila el binario en `golang:1.27.2` y lo ejecuta en `debian:bookworm-slim` con
`swi-prolog-nox`. El servidor lee el puerto de `$PORT` (Render lo inyecta) y la imagen fija
`LANG`/`LC_ALL` en `C.UTF-8`. Cada `push` a `main` dispara un redespliegue.

**Puntos de integración que hubo que cuidar.**

- El `WORKDIR` de la imagen es `/app` y `src/` se copia tal cual: el servidor abre
  `src/interfaz.pl` con ruta relativa.
- `interfaz.pl` carga `inscripcion.pl` usando la ruta del propio archivo
  (`prolog_load_context(directory, ...)`), así que no depende del directorio de trabajo.
- El protocolo es de **una línea**: la respuesta de Prolog se escribe con `width(0)` para que el
  JSON no se parta en varios renglones y el servidor no se quede esperando.

## 12. Pruebas y resultados

Se documentaron 10 casos (ver `docs/casos-de-prueba.md`) y se corrieron los 8 escenarios de
validación **sobre la URL publicada**, no en local:

| Escenario | Resultado obtenido |
| :-- | :-- |
| Consulta válida | `calculo` → `ok:true`, `puede_inscribir:true` |
| Otra combinación | `ecuaciones_diferenciales` sin `calculo_aplicado` → `faltante` |
| Sin coincidencias | `materia_fantasma` → `estado:"desconocida"` |
| Datos incompletos | listas vacías → `sin_materias` |
| Valores no válidos | JSON roto → `json_invalido`; preferencia `nocturno` → `preferencia_invalida` |
| Múltiples soluciones | 3 materias → `total_sugerencias: 5`, sin huecos, termina 10:00 |
| Nueva consulta | varias peticiones seguidas al mismo servicio, sin reiniciar |
| Acceso externo | responde desde un equipo distinto al del despliegue |

Las respuestas de la aplicación coinciden con lo que devuelve Prolog directamente, porque la app
no reinterpreta la lógica: solo muestra el JSON del motor.

## 13. Problemas encontrados y soluciones

1. **Acentos y ñ convertidos en `U+FFFD`.** En el contenedor, Debian corre con locale `C` y
   `swipl` leía los `.pl` como ASCII. Se fijó `LANG=C.UTF-8` y `LC_ALL=C.UTF-8` y, además, cada
   `load_files` pide `encoding(utf8)` de forma explícita.
2. **El proceso Prolog no puede atender dos consultas a la vez.** El cliente Go envuelve cada
   consulta en un mutex y mantiene un solo `swipl`; si el proceso muere, lo reinicia y reintenta
   una vez.
3. **La respuesta JSON se partía en varios renglones.** `json_write_dict` con ancho normal
   inserta saltos; se escribe con `width(0)` y el lector Go busca el fin de línea con
   `ReadString` (no `Scanner`, que topa en 64 KB y el catálogo lo rebasa).
4. **El `stderr` de Prolog contaminaba la salida.** Se redirige a una bitácora en memoria que solo
   se usa para diagnosticar; el `stdout` queda limpio para el JSON.
5. **Cargas de trabajo distintas a la misma lógica.** `POST /revisar` corta a los 10 s y
   `POST /horario` a los 100 s, porque la búsqueda del turno mixto es la más costosa.
6. **Datos de prueba que no existen en el plan real.** Al integrar la retícula real, claves
   del prototipo (`estructuras`) desaparecieron; los casos de prueba se reescribieron con claves
   reales (`bases_de_datos`, `calculo_aplicado`…). El error se detectó porque el motor respondía
   `desconocida`.
7. **`setof/3` con variables libres devolvía resultados inconsistentes.** Se sustituyó por
   `findall/3` + ordenamiento explícito.
8. **Render duerme el servicio gratuito.** La primera petición tras un periodo de inactividad
   tarda alrededor de 50 s; la interfaz muestra el indicador de espera para que no parezca un
   fallo.

## 14. Conclusiones individuales

**Autor del proyecto.** El proyecto me obligó a separar dos cosas que en otros
lenguajes van juntas: el conocimiento del dominio y el control. En Prolog la seriación se declara
y el retroceso aparece solo al pedir horarios; en Go tuve que resolver lo que el paradigma lógico
no cubre —procesos, HTTP, concurrencia, empaquetado— y hacer que ambos mundos se hablaran por un
protocolo mínimo de una línea JSON. Lo más valioso fue comprobar que una interfaz bonita no
sostiene un sistema sin motor: cuando la lógica respondía mal, la aplicación entera quedaba mal,
aunque se viera bien. También aprendí que desplegar es parte del problema: el locale del
contenedor y el arranque en frío del host cambiaron el comportamiento de la aplicación sin tocar
una sola regla.

## 15. Referencias y declaración de uso de IA

**Referencias.**

- SWI-Prolog. *Manual de referencia*: `library(http/json)`, `library(readutil)`, `findall/3`,
  `forall/2`, `prolog_load_context/2`. https://www.swi-prolog.org/pldoc/
- Documento del curso: *Práctica integradora 1er Parcial — Desarrollo y despliegue web de un
  sistema experto utilizando Prolog*, 2026.
- Documentación de Go: `net/http`, `//go:embed`, `os/exec`. https://go.dev/doc/
- Documentación de Docker: *Multi-stage builds*. https://docs.docker.com/build/building/multi-stage/
- Documentación de Render: *Deploy a Dockerfile*. https://render.com/docs/docker
- Datos: retícula, seriación y oferta de grupos de carácter público (volcados usados por los
  scripts de conversión).

**Declaración de uso de IA.** Ver `docs/declaracion-ia.md`. En resumen: la IA se usó para
configuración de Docker y del despliegue, depuración de infraestructura (locale, protocolo,
timeouts), la interfaz web y la redacción de esta documentación. **Los hechos, reglas y
predicados del sistema experto en `src/inscripcion.pl` fueron escritos por el autor**, conforme a
la restricción del curso.
