# Casos de prueba

Todos los resultados de esta tabla se obtuvieron el **2026-12-02** contra la aplicación
publicada, no en local: **https://sistema-experto-prolog-qhv2.onrender.com/**

Las claves usadas son del plan real (74 materias), no del prototipo.

## Tabla de casos

| # | Tipo | Entrada (lo que hace el usuario) | Consulta equivalente en Prolog | Resultado esperado | Resultado obtenido | ✔ |
| :-: | :-- | :-- | :-- | :-- | :-- | :-: |
| 1 | Válido | «Ya cursaste» vacío; «Quieres cursar» `calculo`; **Revisar** | `revisar([], [calculo])` | Se puede inscribir; sin faltantes | `ok:true`, `puede_inscribir:true`, estado `ok` | ✅ |
| 2 | Válido con prerrequisito | «Ya cursaste» `matematicas_discretas`; «Quieres cursar» `bases_de_datos` | `revisar([matematicas_discretas], [bases_de_datos])` | Se puede inscribir | `ok:true`, `puede_inscribir:true` | ✅ |
| 3 | Válido con **múltiples soluciones** | 3 materias del 3er semestre; **Generar horario** turno matutino | `sugerir_horario(Cursadas, Deseadas, matutino, Sel)` | Varias combinaciones sin traslapes | `total_sugerencias:5`, resumen: 3 materias, 0 huecos, termina 10:00 | ✅ |
| 4 | Válido distinto | Cursadas del 1.º al 4.º semestre; deseadas `bases_de_datos`, `paradigmas_de_programacion`, `fundamentos_de_diseno_digital` | `revisar(Cursadas, Deseadas)` | Las tres se pueden inscribir | `puede_inscribir:true`, las 3 en `ok` | ✅ |
| 5 | Negativo (no cumple) | Cursadas vacías; deseada `bases_de_datos` | `revisar([], [bases_de_datos])` | No se puede: falta `matematicas_discretas` | `puede_inscribir:false`, `faltantes:["matematicas_discretas"]` | ✅ |
| 6 | Negativo encadenado | Cursadas `calculo`, `fundamentos_de_programacion`; deseada `ecuaciones_diferenciales` | `revisar([calculo, fundamentos_de_programacion], [ecuaciones_diferenciales])` | No se puede: falta `calculo_aplicado` | `puede_inscribir:false`, `faltantes:["calculo_aplicado"]` | ✅ |
| 7 | **Sin resultados** | Deseada `materia_fantasma` (clave que no está en el plan) | `revisar([], [materia_fantasma])` | Avisa que la materia no existe | `estado:"desconocida"`, `puede_inscribir:false` | ✅ |
| 8 | **Datos incompletos** | **Revisar** sin ninguna materia seleccionada | — (rechazo en el servidor antes de Prolog) | Avisa que falta información, no truena | `ok:false`, `error:"sin_materias"` con mensaje claro | ✅ |
| 9 | **Valor inválido** | Petición con JSON roto; y horario con preferencia `nocturno` | — | Mensaje adecuado, sin caída | `json_invalido` / `preferencia_invalida` | ✅ |
| 10 | Repetición (nueva consulta) | Después del caso 3, cambiar selección y volver a **Revisar** y **Generar horario** | — | Responde distinto sin reiniciar el servicio | Ambas consultas responden en el mismo proceso `swipl` | ✅ |

### Salidas reales (recortadas)

**Caso 1**

```json
{"ok":true,"accion":"revisar","carga":{"cantidad":1,"clase":"minima"},
 "reporte":[{"materia":"calculo","nombre":"Calculo","estado":"ok","faltantes":[]}],
 "puede_inscribir":true}
```

**Caso 5**

```json
{"ok":true,"accion":"revisar","carga":{"cantidad":1,"clase":"minima"},
 "reporte":[{"materia":"bases_de_datos","nombre":"Bases de Datos",
             "estado":"faltante","faltantes":["matematicas_discretas"]}],
 "puede_inscribir":false}
```

**Caso 7**

```json
{"ok":true,"accion":"revisar",
 "reporte":[{"materia":"materia_fantasma","nombre":"materia_fantasma",
             "estado":"desconocida","faltantes":[]}],
 "puede_inscribir":false}
```

**Caso 8**

```json
{"ok":false,"error":"sin_materias",
 "mensaje":"debes enviar al menos una materia en 'cursadas' o 'deseadas'"}
```

**Caso 9**

```json
{"ok":false,"error":"json_invalido","mensaje":"unexpected EOF"}
{"ok":false,"error":"preferencia_invalida",
 "mensaje":"preferencia debe ser '', 'matutino', 'vespertino' o 'mixto'"}
```

**Caso 3** (resumen de la primera sugerencia)

```json
{"total_sugerencias":5,
 "resumen":{"materias":3,"huecos_minutos":0,"termina":"10:00",
            "matutinas":3,"vespertinas":0}}
```

## Escenarios de validación en la versión publicada

| Escenario | Comportamiento esperado | ¿Cumple? | Cómo se comprobó |
| :-- | :-- | :-: | :-- |
| Consulta válida | Devuelve una conclusión congruente | ✅ | Caso 1 |
| Otra combinación de datos | Conclusión diferente cuando las reglas lo permiten | ✅ | Casos 2 y 6 |
| Consulta sin coincidencias | Informa que no se encontró solución | ✅ | Caso 7 |
| Datos incompletos | Pide información o avisa insuficiencia | ✅ | Caso 8 |
| Valores no válidos | No truena; mensaje adecuado | ✅ | Caso 9 |
| Múltiples soluciones | Presenta todos los resultados relevantes | ✅ | Caso 3 (5 alternativas navegables) |
| Nueva consulta | Funciona sin reiniciar el servicio | ✅ | Caso 10 |
| Acceso externo | Funciona desde otro dispositivo | ✅ | Se ejecutó desde un equipo distinto al del despliegue |

## Evidencia

- [ ] Captura de la app publicada con una consulta válida (caso 1)
- [ ] Captura de un caso negativo con la lista de faltantes (caso 5)
- [ ] Captura del horario con el navegador «1 / 5» de alternativas (caso 3)
- [ ] Captura del aviso de lista vacía (caso 8)
- [ ] Captura de la misma consulta corrida en consola de `swipl` (para demostrar que coincide)
- [ ] Captura del repositorio en GitHub y del servicio en Render

> Las capturas que ya existen en la raíz del repositorio son `captura-interfaz.png` y
> `captura-horario.png`. Faltan las de consola, repositorio y despliegue.
