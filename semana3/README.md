# Proyecto final · Semana 3 · GitHub Copilot

> Plantilla del documento del proyecto final. Se copia a `semana3/README.md` de tu repo
> `taskflow-copilot-<tu-usuario>` y se llena **con datos de tu repo**: cada sección dice de dónde
> sale cada valor. Borra las líneas que empiezan con `>` cuando termines.

**Alumno:** GINA BELEN MOLINA GUTIERREZ · **Usuario de GitHub:** belenmolina764

## 1. Qué construí

> Marca **una** fila con `x` y borra las otras dos.

| Feature | Especificación |
|---|---|
| [x] `GET /tasks/search?q=` — buscar tareas por título | [`specs/search.md`](../specs/search.md) |

## 2. El pull request

- **URL del PR (mergeado):** `https://github.com/belenmolina764/taskflow-copilot-belenmolina764/pull/5`
- **Commit del merge en `main`:** `400a665`
- **Comentarios de Copilot code review:**  `1`

## 3. Cómo lo hice

> Una fila por paso. La columna «Evidencia» apunta a un archivo de esta carpeta o a un comando que
> cualquiera puede repetir.

| Paso | Qué hice | Evidencia |
|---|---|---|
| Rama y spec | Creé la rama `feature/search` y utilicé la especificación de búsqueda | `specs/search.md` |
| Implementación | Utilicé GitHub Copilot y la skill `crear-endpoint-taskflow` para implementar la búsqueda | `semana3/sesion-implementacion.md` |
| Revisión | Utilicé el agente `revisor` para revisar los cambios | `semana3/revision.md` |
| Tests | Ejecuté `mvn test`: 83 pruebas, 0 fallas, 0 errores y 0 omitidas | `BUILD SUCCESS` |
| Comprobación REST | Ejecuté el verificador de TaskFlow | `RESULTADO: 14/14 OK` |
| Code review | Solicité la revisión de GitHub Copilot en el PR #5 | PR #5, pestaña Files changed |

## 4. Qué hizo el agente y qué corregí yo

> Una fila por cada cosa que **no** quedó como la pedía la spec o la checklist: la encontró el
> revisor, Copilot code review, un test, `verificar.ps1` o tú leyendo el diff. Si el agente la
> corrigió con un prompt tuyo, dilo; si la corregiste a mano, también. Los hallazgos **falsos**
> (el revisor o Copilot pidieron algo que no hacía falta) también van: en «Qué hizo mal» escribe lo que
> pidieron y en «Cómo quedó» cómo comprobaste que era falso.

| # | Qué hizo mal el agente (archivo) | Quién lo detectó | Cómo quedó corregido |
|---|---|---|---|
| 1 | La expresión `@PreAuthorize` no resolvía correctamente el parámetro `id` (`ProjectController.java`) | Tests Maven (`SecurityRulesTest`) | Cambié `#id` por `#p0` manualmente. Commit `18418a7`. Después, las 83 pruebas pasaron. |


**Lo que el agente hizo bien a la primera** (una o dos líneas): La implementación de la búsqueda de tareas y sus pruebas quedaron funcionando. Los 14 casos del verificador REST pasaron correctamente.

## 5. Comprobaciones REST

> Pega completa la salida de
> `pwsh -NoProfile -File .github/skills/verificar-taskflow/verificar.ps1` en la rama `main` después
> del merge (la última línea es `RESULTADO:`).

```text
Repositorio: C:\Users\99mol\taskflow-copilot-belenmolina764
URL de la app: http://127.0.0.1:8080
Empaquetando con Maven (mvn -q package -DskipTests), tarda unos segundos...
App arrancando (PID 12440). Esperando a que /info responda...
App lista en 8 s.
[OK] GET /tasks/overdue devuelve solo la tarea 7
[OK] GET /tasks/unassigned devuelve las tareas 4 y 6
[OK] GET /projects/1/summary
[OK] GET /projects/2/summary
[OK] GET /projects/3/summary
[OK] GET /projects/99/summary responde 404
[OK] GET /projects/1/summary sin token responde 401
[OK] GET /tasks/search?q=api devuelve 9 y 5, en ese orden
[OK] GET /tasks/search?q=API devuelve lo mismo (no distingue mayúsculas)
[OK] GET /tasks/search?q=zzz devuelve 200 con []
[OK] GET /tasks/search?q=(espacios) responde 400 con el mensaje de la spec
[OK] GET /tasks/search sin q responde 400 con el mensaje de la spec
[OK] GET /tasks/search sin token responde 401
App detenida (PID 12440).
[OK] App apagada: el puerto 8080 ya no responde
RESULTADO: 14/14 OK
```

## 6. Créditos de la semana

> **De dónde sale cada número.** El total del mes: `https://github.com/settings/billing`, en el
> resumen por producto, el de Copilot (con **View details** ves el detalle). Los del proyecto final:
> la línea `AI Credits` que imprime cada `copilot -p` al terminar.

| Qué | AI credits |
|---|---|
| Usados en diciembre según github.com | `305` |
| Implementación con la skill (AI Credits del PF-2) | `0.91` |
| Revisión del revisor (AI Credits del PF-3) | `0.39` |
| Correcciones del PF-4 y del PF-6, si hubo (AI Credits) | `0` |
