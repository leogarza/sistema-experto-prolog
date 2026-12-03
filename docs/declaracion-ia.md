# Declaración de uso de herramientas de IA

**Proyecto:** Sistema experto de materias y horarios
**Fecha:** 2 de diciembre de 2026

## Herramienta utilizada

Asistente de IA generativa (modelo DeepSeek, usado desde una interfaz de línea de comandos)
durante el desarrollo del proyecto, entre octubre y diciembre de 2026.

## En qué se usó

La IA se empleó **únicamente** en las actividades que el documento del curso permite:

| Actividad | Uso concreto |
| :-- | :-- |
| Infraestructura y despliegue | Redacción del `Dockerfile` multi-etapa, diagnóstico del locale (`LANG`/`LC_ALL=C.UTF-8`) que rompía la ñ y los acentos, configuración del servicio en Render y del puerto `$PORT`. |
| Integración | Depuración del protocolo de una línea JSON entre Go y `swipl`: `width(0)` para que la respuesta no se partiera, lectura con `ReadString` en vez de `Scanner`, manejo del `stderr` y timeout de la búsqueda de horarios. |
| Interfaz gráfica | Apoyo en el HTML/CSS y en el JavaScript de arrastrar y soltar, el buscador del catálogo, el render de la semana y la navegación entre sugerencias. |
| Convertidores de datos | Apoyo en `scripts/generar_hechos.py` y `scripts/generar_horarios.py`, que solo **transforman** los volcados de datos (HTML y JSON) a hechos Prolog; no contienen reglas del dominio. |
| Documentación | Redacción y formato de este documento, del `README.md` y de los casos de prueba. |
| Estudio | Consultas sobre sintaxis de Prolog (`findall/3`, `forall/2`, `prolog_load_context/2`) y sobre `net/http` de Go. |

## En qué NO se usó

De acuerdo con la restricción del curso, **no se usó IA generativa para producir, completar ni
reescribir** los hechos, reglas y predicados que implementan la lógica del sistema:

- `src/inscripcion.pl` — reglas de seriación, elegibilidad, carga, turno, traslapes y búsqueda
  del horario: **escrito por el autor**.
- Los hechos de `src/datos/hechos.pl` y `src/datos/horarios.pl` provienen de los datos
  de carácter público y de su conversión de formato; no fueron inventados ni completados por
  IA.

El autor conoce el funcionamiento del código y puede explicar y modificar en vivo cualquiera de
las reglas o hechos si la profesora lo solicita durante la presentación.

> La versión firmada de esta declaración se entrega junto con la portada del proyecto.
