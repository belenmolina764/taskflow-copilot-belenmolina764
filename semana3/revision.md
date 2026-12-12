# Copilot CLI Session

> [!NOTE]
> - **Session ID:** `1a9a6562-cdfc-4b43-9e7b-9104de707aaa`  
> - **Started:** 11/12/2026, 5:26:51 p.m.  
> - **Duration:** 19s  
> - **Exported:** 11/12/2026, 5:27:11 p.m.  

---

<sub>2s</sub>

### Warning

MCP servers: 2 still pending (taskflow, playwright). Open /mcp for details.

---

<sub>2s</sub>

### User

Revisa semana3/proyecto-final.diff contra la especificación specs/search.md.

---

<sub>4s</sub>

### `skill`

**crear-endpoint-taskflow**

<details>
<summary>Arguments</summary>

```json
{
  "skill": "crear-endpoint-taskflow"
}
```

</details>

```
Skill "crear-endpoint-taskflow" loaded successfully. Follow the instructions in the skill context.

[cost: 0% used · $0.30 left]
```


---

<sub>5s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\semana3\\proyecto-final.diff.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\semana3\proyecto-final.diff`

<details>
<summary>197 lines</summary>

```diff
diff --git a/src/main/java/com/taskflow/controller/TaskController.java b/src/main/java/com/taskflow/controller/TaskController.java
index 85f9740..ac031f8 100644
--- a/src/main/java/com/taskflow/controller/TaskController.java
+++ b/src/main/java/com/taskflow/controller/TaskController.java
@@ -88,6 +88,15 @@ public class TaskController {
         return taskService.sinResponsable().stream().map(TaskMapper::aResponse).toList();
     }
 
+    /** GET /tasks/search — busca por título sin distinguir mayúsculas y minúsculas. */
+    @Operation(summary = "Busca tareas por título",
+            description = "Busca tareas cuyo título contiene el parámetro q, sin distinguir mayúsculas y minúsculas.")
+    @GetMapping("/tasks/search")
+    public List<TaskResponse> searchTasks(@RequestParam(name = "q", required = false) String q)
+            throws TaskValidationException {
+        return taskService.buscarPorTitulo(q).stream().map(TaskMapper::aResponse).toList();
+    }
+
     /** GET /tasks/{id} — 200 con TaskResponse, o 404 uniforme (orElseThrow -> advice). */
     @Operation(summary = "Obtiene una tarea por id",
             description = "200 con el TaskResponse; 404 uniforme si el id no existe.")
diff --git a/src/main/java/com/taskflow/service/TaskService.java b/src/main/java/com/taskflow/service/TaskService.java
index 208fa3f..23d8206 100644
--- a/src/main/java/com/taskflow/service/TaskService.java
+++ b/src/main/java/com/taskflow/service/TaskService.java
@@ -120,6 +120,20 @@ public class TaskService {
                 .toList();
     }
 
+    /** Busca por fragmento de título, recortando la consulta y ordenando alfabéticamente. */
+    public List<Task> buscarPorTitulo(String q) throws TaskValidationException {
+        if (q == null) {
+            throw new TaskValidationException("El parámetro 'q' es obligatorio.");
+        }
+        String consulta = q.strip();
+        if (consulta.isEmpty()) {
+            throw new TaskValidationException("El parámetro 'q' es obligatorio.");
+        }
+        return repository.findByTitleContainingIgnoreCase(consulta).stream()
+                .sorted(TaskOrders.POR_TITULO)
+                .toList();
+    }
+
     /** Filtra las tareas por estado (?status=). '==' entre enums es seguro. */
     public List<Task> porEstado(TaskStatus status) {
         return repository.findAll().stream()
diff --git a/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java b/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
new file mode 100644
index 0000000..8edf6ae
--- /dev/null
+++ b/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
@@ -0,0 +1,66 @@
+package com.taskflow.slice;
+
+import com.taskflow.controller.TaskController;
+import com.taskflow.exception.TaskValidationException;
+import com.taskflow.model.Priority;
+import com.taskflow.model.TaskStatus;
+import com.taskflow.security.JwtAuthenticationFilter;
+import com.taskflow.service.ProjectService;
+import com.taskflow.service.TaskService;
+import org.junit.jupiter.api.Test;
+import org.springframework.beans.factory.annotation.Autowired;
+import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
+import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
+import org.springframework.test.context.bean.override.mockito.MockitoBean;
+import org.springframework.test.web.servlet.MockMvc;
+
+import java.util.List;
+
+import static org.mockito.Mockito.when;
+import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
+
+@WebMvcTest(TaskController.class)
+@AutoConfigureMockMvc(addFilters = false)
+class BusquedaTareasControllerTest {
+
+    @Autowired
+    private MockMvc mockMvc;
+
+    @MockitoBean
+    private TaskService taskService;
+
+    @MockitoBean
+    private ProjectService projectService;
+
+    @MockitoBean
+    private JwtAuthenticationFilter jwtAuthenticationFilter;
+
+    @Test
+    void buscarTareas_conCoincidencias_devuelveIdsYTitulosEnOrden() throws Exception {
+        when(taskService.buscarPorTitulo("api")).thenReturn(List.of(
+                new com.taskflow.model.Task(9L, "Documentar la API con Swagger", "Descripción",
+                        TaskStatus.TODO, Priority.MED, 1L, null, null),
+                new com.taskflow.model.Task(5L, "Optimizar consultas de la API", "Descripción",
+                        TaskStatus.TODO, Priority.MED, 1L, null, null)));
+
+        mockMvc.perform(get("/tasks/search").param("q", "api"))
+                .andExpect(status().isOk())
+                .andExpect(jsonPath("$.length()").value(2))
+                .andExpect(jsonPath("$[0].id").value(9))
+                .andExpect(jsonPath("$[0].title").value("Documentar la API con Swagger"))
+                .andExpect(jsonPath("$[1].id").value(5))
+                .andExpect(jsonPath("$[1].title").value("Optimizar consultas de la API"));
+    }
+
+    @Test
+    void buscarTareas_sinConsulta_devuelve400ConMensajeUniforme() throws Exception {
+        when(taskService.buscarPorTitulo(null))
+                .thenThrow(new TaskValidationException("El parámetro 'q' es obligatorio."));
+
+        mockMvc.perform(get("/tasks/search"))
+                .andExpect(status().isBadRequest())
+                .andExpect(jsonPath("$.message").value("El parámetro 'q' es obligatorio."));
+    }
+}
diff --git a/src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java b/src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java
new file mode 100644
index 0000000..5d8d518
--- /dev/null
+++ b/src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java
@@ -0,0 +1,75 @@
+package com.taskflow.unit;
+
+import com.taskflow.exception.TaskValidationException;
+import com.taskflow.model.Priority;
+import com.taskflow.model.Task;
+import com.taskflow.model.TaskStatus;
+import com.taskflow.repository.TaskRepository;
+import com.taskflow.service.TaskService;
+import org.junit.jupiter.api.Test;
+import org.junit.jupiter.api.extension.ExtendWith;
+import org.mockito.InjectMocks;
+import org.mockito.Mock;
+import org.mockito.junit.jupiter.MockitoExtension;
+
+import java.util.List;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+import static org.junit.jupiter.api.Assertions.assertThrows;
+import static org.mockito.Mockito.verify;
+import static org.mockito.Mockito.verifyNoInteractions;
+import static org.mockito.Mockito.when;
+
+@ExtendWith(MockitoExtension.class)
+class BusquedaTareasServiceTest {
+
+    @Mock
+    private TaskRepository repository;
+
+    @InjectMocks
+    private TaskService service;
+
+    @Test
+    void buscarPorTitulo_ordenaPorTitulo() throws TaskValidationException {
+        Task zeta = tarea(1L, "Zeta");
+        Task alfa = tarea(2L, "Alfa");
+        when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of(zeta, alfa));
+
+        assertEquals(List.of(alfa, zeta), service.buscarPorTitulo("api"));
+    }
+
+    @Test
+    void buscarPorTitulo_recortaConsultaAntesDeBuscar() throws TaskValidationException {
+        when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of());
+
+        service.buscarPorTitulo("  api ");
+
+        verify(repository).findByTitleContainingIgnoreCase("api");
+    }
+
+    @Test
+    void buscarPorTitulo_consultaNula_lanzaExcepcionSinConsultarRepositorio() {
+        TaskValidationException exception = assertThrows(TaskValidationException.class,
+                () -> service.buscarPorTitulo(null));
+
+        assertEquals("El parámetro 'q' es obligatorio.", exception.getMessage());
+        verifyNoInteractions(repository);
+    }
+
+    @Test
+    void buscarPorTitulo_consultaEnBlanco_lanzaExcepcionSinConsultarRepositorio() {
+        TaskValidationException exception = assertThrows(TaskValidationException.class,
+                () -> service.buscarPorTitulo("   "));
+
+        assertEquals("El parámetro 'q' es obligatorio.", exception.getMessage());
+        verifyNoInteractions(repository);
+    }
+
+    private Task tarea(Long id, String titulo) {
+        try {
+            return new Task(id, titulo, "Descripción", TaskStatus.TODO, Priority.MED, 1L, null, null);
+        } catch (TaskValidationException e) {
+            throw new IllegalStateException("dato de prueba inválido", e);
+        }
+    }
+}


[cost: 0% used · $0.30 left]
```

</details>


---

<sub>5s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\specs\\search.md.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\specs\search.md`

<details>
<summary>70 lines</summary>

````
# Especificación — `GET /tasks/search?q=`

## Qué

Un endpoint que busca tareas por su título, en todos los proyectos, para encontrar una tarea sin
recorrer la lista completa. «api» encuentra «Documentar la API con Swagger».

```
GET /tasks/search?q=api
Authorization: Bearer <token>
```

## Reglas

1. Coincide toda tarea cuyo `title` **contiene** `q`, sin distinguir mayúsculas de minúsculas. La
   consulta ya existe en el repositorio: `TaskRepository.findByTitleContainingIgnoreCase(String)`.
   Úsala; no escribas SQL, `@Query` ni un filtro sobre `findAll()`.
2. Antes de buscar, `q` se recorta con `strip()`: `"  api "` busca `"api"`.
3. `q` es obligatorio. Si falta, o si después de recortarlo queda vacío, responde **`400`** con el
   `ErrorResponse` uniforme de siempre y el mensaje `El parámetro 'q' es obligatorio.`. Para eso el
   servicio lanza `TaskValidationException`, que el `GlobalExceptionHandler` ya convierte en 400.
4. Orden: alfabético por título, con el comparador que ya existe, `TaskOrders.POR_TITULO`.
5. Respuesta: `200` con una lista de `TaskResponse` (el mismo DTO que `GET /tasks`, con el mapper que
   ya existe, `TaskMapper.aResponse`). Si nada coincide, `200` con `[]`.
6. Seguridad: igual que el resto de `/tasks` (sin token → `401`). No cambies `SecurityConfig`.

## Dónde

- **Sin DTO ni mapper nuevos**: la respuesta es una lista del `TaskResponse` que ya existe.
- Método nuevo en `TaskService`:
  `public List<Task> buscarPorTitulo(String q) throws TaskValidationException`.
- Endpoint nuevo en `TaskController`: `@GetMapping("/tasks/search")`, con
  `@RequestParam(name = "q", required = false) String q`. El `required = false` es a propósito: así
  el «falta `q`» llega al servicio y sale con el mismo 400 uniforme que el «`q` vacío».
- Hoy `GET /tasks/search` responde `400` con «El parámetro 'id' tiene un valor ilegible»: lo atrapa
  `GET /tasks/{id}`. Con el endpoint nuevo, Spring prefiere la ruta literal `/tasks/search` sin
  importar en qué orden declares los métodos. No escribas un comentario que diga lo contrario.

> **Por qué no se reutiliza `ReportService.buscarPorTitulo`**, que hace casi lo mismo: habría que
> inyectar `ReportService` en `TaskController`, y el slice `TaskControllerTest` (que no puedes tocar)
> dejaría de arrancar. Medido: sus 10 tests fallan con `No qualifying bean of type
> 'com.taskflow.service.ReportService'`. Es la regla «no agregues dependencias nuevas al constructor
> de un controller que ya existe» de la skill `crear-endpoint-taskflow`.

## Tests que deben existir al terminar

Los dos en **clases nuevas** (las que ya existen no se tocan):

- **Unit** `src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java`, con
  `@Mock TaskRepository` e `@InjectMocks TaskService`:
  - el repositorio devuelve dos tareas en orden **no** alfabético y el servicio las regresa ordenadas
    por título (el test falla si quitas el orden);
  - `"  api "` llama al repositorio con `"api"` (`verify`);
  - `null` y `"   "` lanzan `TaskValidationException` y el repositorio **nunca** se llama.
- **Slice** `src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java`, con
  `@WebMvcTest(TaskController.class)`, `@AutoConfigureMockMvc(addFilters = false)` y `@MockitoBean`
  de `TaskService`, `ProjectService` (el constructor de `TaskController` recibe los dos) y
  `JwtAuthenticationFilter`:
  - `GET /tasks/search?q=api` → `200` y el JSON trae los ids y títulos que devolvió el servicio, en
    ese orden;
  - `GET /tasks/search` sin `q`, con el servicio lanzando `TaskValidationException` → `400` y
    `$.message` = `El parámetro 'q' es obligatorio.`.

## Resultado esperado con la semilla

Con la app arrancada con el perfil `h2` y el token de `ana`:

| Petición | Resultado |
|---|---|
| `GET /tasks/search?q=api` | `200`, ids `[9, 5]`: «Documentar la API con Swagger» y «Optimizar consultas de la API», en ese orden |
| `GET /tasks/search?q=API` | lo mismo: `[9, 5]` |
| `GET /tasks/search?q=zzz` | `200` con `[]` |
| `GET /tasks/search?q=%20%20` | `400` con `message` = `El parámetro 'q' es obligatorio.` |
| `GET /tasks/search` | `400` con el mismo mensaje |
| `GET /tasks/search?q=api` sin token | `401` |

## Restricciones para el agente

- No modifiques, borres ni desactives ningún test existente.
- No toques archivos fuera de `TaskService.java`, `TaskController.java` y las dos clases de test
  nuevas.
- Al terminar, `mvn -q test` tiene que pasar completo.

El pull request del proyecto final lleva además `semana3/`, `.github/skills/verificar-taskflow/casos-search.ps1`
y una línea nueva en `verificar.ps1`. Esos archivos los agregas tú en el proceso (PF-2 a PF-7 de la guía),
no el agente: no cuentan contra esta restricción.


[cost: 0% used · $0.30 left]
````

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\src\\main\\java\\com\\taskflow\\controller\\TaskController.java.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\TaskController.java`

<details>
<summary>150 lines</summary>

```
package com.taskflow.controller;

import com.taskflow.dto.TaskRequest;
import com.taskflow.dto.TaskResponse;
import com.taskflow.dto.TaskStatusUpdateRequest;
import com.taskflow.exception.ProjectNotFoundException;
import com.taskflow.exception.TaskNotFoundException;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.mapper.TaskMapper;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.service.ProjectService;
import com.taskflow.service.TaskService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;
import java.util.List;

/**
 * TaskController — la PUERTA HTTP de las tareas: CRUD completo, y la entidad Task NO sale por la
 * puerta: toda firma habla en DTOs (TaskRequest / TaskResponse).
 *
 * Contrato de responsabilidades: el controller traduce HTTP <-> dominio y delega. Además de
 * TaskService, inyecta ProjectService para el cableo Task↔Project (validar que el
 * proyecto exista al crear una tarea bajo su path).
 *
 * La checked TaskValidationException se declara con throws y SUBE al GlobalExceptionHandler (que la
 * mapea a 400). No se atrapa aquí porque tiene un handler global esperándola: una excepción se
 * maneja en la capa que PUEDE hacer algo con ella, y ésa es el advice.
 */
@RestController
@Tag(name = "Tasks", description = "CRUD de tareas: crear bajo un proyecto, leer, reemplazar, cambiar estado y borrar.")
public class TaskController {

    private final TaskService taskService;
    private final ProjectService projectService;

    public TaskController(TaskService taskService, ProjectService projectService) {
        this.taskService = taskService;
        this.projectService = projectService;
    }

    /** GET /tasks — todas o filtradas por ?status= / ?priority=. Devuelve TaskResponse. */
    @Operation(summary = "Lista tareas",
            description = "Todas las tareas, o filtradas por ?status= / ?priority=. Devuelve TaskResponse.")
    @GetMapping("/tasks")
    public List<TaskResponse> getTasks(
            @RequestParam(name = "status", required = false) TaskStatus status,
            @RequestParam(name = "priority", required = false) Priority priority) {
        List<Task> tareas;
        if (status != null) {
            tareas = taskService.porEstado(status);
        } else if (priority != null) {                 // mismo patrón que ?status=
            tareas = taskService.porPrioridad(priority);
        } else {
            tareas = taskService.listar();
        }
        return tareas.stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /tasks/overdue — tareas vencidas en orden de fecha límite ascendente. */
    @Operation(summary = "Lista tareas vencidas",
            description = "Devuelve las tareas vencidas, de la fecha límite más antigua a la más reciente.")
    @GetMapping("/tasks/overdue")
    public List<TaskResponse> getOverdueTasks() {
        return taskService.vencidas().stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /tasks/unassigned — tareas sin responsable, ordenadas por fecha límite ascendente. */
    @Operation(summary = "Lista tareas sin responsable",
            description = "Devuelve las tareas que no tienen responsable, ordenadas por fecha límite.")
    @GetMapping("/tasks/unassigned")
    public List<TaskResponse> getUnassignedTasks() {
        return taskService.sinResponsable().stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /tasks/search — busca por título sin distinguir mayúsculas y minúsculas. */
    @Operation(summary = "Busca tareas por título",
            description = "Busca tareas cuyo título contiene el parámetro q, sin distinguir mayúsculas y minúsculas.")
    @GetMapping("/tasks/search")
    public List<TaskResponse> searchTasks(@RequestParam(name = "q", required = false) String q)
            throws TaskValidationException {
        return taskService.buscarPorTitulo(q).stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /tasks/{id} — 200 con TaskResponse, o 404 uniforme (orElseThrow -> advice). */
    @Operation(summary = "Obtiene una tarea por id",
            description = "200 con el TaskResponse; 404 uniforme si el id no existe.")
    @GetMapping("/tasks/{id}")
    public TaskResponse getTaskPorId(@PathVariable("id") Long id) {
        Task task = taskService.buscarPorId(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        return TaskMapper.aResponse(task);
    }

    /**
     * POST /projects/{projectId}/tasks — crea una tarea bajo un proyecto. 201 + header Location
     * apuntando a donde el recurso SE LEE (/tasks/{id}), no a la URL de creación. @Valid dispara Bean
     * Validation (400 si falla). Cableo: si el proyecto no existe -> 404 (ProjectNotFoundException).
     */
    @Operation(summary = "Crea una tarea dentro de un proyecto",
            description = "El proyecto debe existir (404 si no). La tarea nace en estado TODO.")
    @PostMapping("/projects/{projectId}/tasks")
    public ResponseEntity<TaskResponse> createTask(@PathVariable("projectId") Long projectId,
                                                   @Valid @RequestBody TaskRequest request)
            throws TaskValidationException {
        projectService.buscarPorId(projectId)
                .orElseThrow(() -> new ProjectNotFoundException(projectId));
        Task creada = taskService.crear(request, projectId);
        URI location = ServletUriComponentsBuilder.fromCurrentContextPath()
                .path("/tasks/{id}")
                .buildAndExpand(creada.getId())
                .toUri();
        return ResponseEntity.created(location).body(TaskMapper.aResponse(creada));
    }

    /** PUT /tasks/{id} — reemplazo COMPLETO. 200 con TaskResponse; 404 si no existe. */
    @Operation(summary = "Reemplaza una tarea por completo",
            description = "Semántica PUT: conserva id, status y projectId; el resto viene del cuerpo.")
    @PutMapping("/tasks/{id}")
    public TaskResponse updateTask(@PathVariable("id") Long id,
                                   @Valid @RequestBody TaskRequest request)
            throws TaskValidationException {
        Task actualizada = taskService.reemplazar(id, request);
        return TaskMapper.aResponse(actualizada);
    }

    /** DELETE /tasks/{id} — 204 No Content; 404 uniforme si no existe (advice). */
    @Operation(summary = "Borra una tarea",
            description = "204 No Content; 404 uniforme si la tarea no existe.")
    @DeleteMapping("/tasks/{id}")
    public ResponseEntity<Void> deleteTask(@PathVariable("id") Long id) {
        taskService.eliminar(id);
        return ResponseEntity.noContent().build();
    }

    /**
     * PATCH /tasks/{id}/status — cambia SOLO el estado. 200 con TaskResponse; 404 si no existe; y
     * 422 si la regla de estado lo prohíbe (DONE sin assignee), vía TaskStateException.
     */
    @Operation(summary = "Cambia el estado de una tarea",
            description = "TODO/IN_PROGRESS/DONE. Pasar a DONE sin responsable responde 422.")
    @PatchMapping("/tasks/{id}/status")
    public TaskResponse patchStatus(@PathVariable("id") Long id,
                                    @Valid @RequestBody TaskStatusUpdateRequest request) {
        Task actualizada = taskService.cambiarStatus(id, request.status());
        return TaskMapper.aResponse(actualizada);
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\src\\main\\java\\com\\taskflow\\service\\TaskService.java.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\service\TaskService.java`

<details>
<summary>139 lines</summary>

```
package com.taskflow.service;

import com.taskflow.dto.TaskRequest;
import com.taskflow.exception.TaskNotFoundException;
import com.taskflow.exception.TaskStateException;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.mapper.TaskMapper;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.repository.TaskRepository;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

/**
 * TaskService — la capa de negocio de las tareas. Orquesta; las reglas viven en Task (título 3-120,
 * projectId obligatorio, dueDate no en el pasado al crear, no DONE sin assignee).
 *
 * Piezas clave:
 *   - crear(...) recibe el projectId del PATH (no un id fijo) y arma la entidad con el TaskMapper
 *     (que pasa por la factory Task.crear).
 *   - reemplazar (PUT), eliminar (DELETE) y cambiarStatus (PATCH); completar(...) DELEGA en
 *     cambiarStatus.
 *   - cambiarStatus TRADUCE la checked TaskValidationException que lanza setStatus a la unchecked
 *     TaskStateException -> el advice la mapea a 422. Sin tocar el dominio.
 *
 * La existencia del proyecto al crear (404) se valida en el controller (contra ProjectService): este
 * service no depende del repositorio de proyectos, y así el filtrado por proyecto vive solo en
 * ProjectService.tareasDe.
 */
@Service
public class TaskService {

    private final TaskRepository repository;

    public TaskService(TaskRepository repository) {
        this.repository = repository;
    }

    /**
     * Crea una tarea a partir del DTO de entrada y el projectId del PATH. El TaskMapper pasa por la
     * factory Task.crear (status=TODO, id=null, regla "dueDate no en el pasado"); el repositorio le
     * asigna el id en save. La checked sube al advice si el título o la fecha no cumplen (-> 400).
     */
    public Task crear(TaskRequest request, Long projectId) throws TaskValidationException {
        Task nueva = TaskMapper.aEntidadNueva(request, projectId);
        return repository.save(nueva);
    }

    /**
     * Reemplazo COMPLETO (PUT): busca la tarea (404 si no existe), y arma una tarea rehidratada con el
     * MISMO id, conservando status y projectId actuales; el resto viene del request. save hace upsert.
     */
    public Task reemplazar(Long id, TaskRequest request) throws TaskValidationException {
        Task actual = repository.findById(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        Task reemplazo = TaskMapper.aReemplazo(id, actual.getStatus(), actual.getProjectId(), request);
        return repository.save(reemplazo);
    }

    /**
     * Elimina una tarea (DELETE): existe -> borra (204 en el controller); no existe -> TaskNotFound
     * -> el advice responde 404. El findById previo hace explícito el "no existe" (vía Optional).
     */
    public void eliminar(Long id) {
        repository.findById(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        repository.deleteById(id);
    }

    /**
     * Cambia el estado (PATCH): busca la tarea (404 si no existe) y aplica setStatus, que puede lanzar
     * la CHECKED TaskValidationException por la regla "no DONE sin assignee". La CAPTURA y la TRADUCE
     * a la unchecked TaskStateException -> el advice la mapea a 422. El dominio (setStatus) no se toca.
     */
    public Task cambiarStatus(Long id, TaskStatus nuevoStatus) {
        Task task = repository.findById(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        try {
            task.setStatus(nuevoStatus);
        } catch (TaskValidationException e) {
            throw new TaskStateException(e.getMessage());
        }
        return repository.save(task);
    }

    /**
     * Completa una tarea (la pasa a DONE). DELEGA en cambiarStatus(id, DONE): un
     * solo camino para "cambiar de estado", que además hereda la traducción a 422.
     */
    public Task completar(Long id) {
        return cambiarStatus(id, TaskStatus.DONE);
    }

    /**
     * Lista todas las tareas ordenadas con la estrategia POR_URGENCIA (reuso LITERAL de la Strategy de
     * TaskOrders): vencidas primero, luego prioridad HIGH->LOW, luego fecha ascendente (nulls al final).
     */
    public List<Task> listar() {
        return repository.findAll().stream()
                .sorted(TaskOrders.POR_URGENCIA)
                .toList();
    }

    /** Lista las tareas vencidas, de la fecha límite más antigua a la más reciente. */
    public List<Task> vencidas() {
        return repository.findAll().stream()
                .filter(Task::estaVencida)
                .sorted(TaskOrders.POR_FECHA)
                .toList();
    }

    /** Lista las tareas sin responsable, ordenadas por fecha límite ascendente. */
    public List<Task> sinResponsable() {
        return repository.findAll().stream()
                .filter(ReportService.SIN_ASIGNAR)
                .sorted(TaskOrders.POR_FECHA)
                .toList();
    }

    /** Busca por fragmento de título, recortando la consulta y ordenando alfabéticamente. */
    public List<Task> buscarPorTitulo(String q) throws TaskValidationException {
        if (q == null) {
            throw new TaskValidationException("El parámetro 'q' es obligatorio.");
        }
        String consulta = q.strip();
        if (consulta.isEmpty()) {
            throw new TaskValidationException("El parámetro 'q' es obligatorio.");
        }
        return repository.findByTitleContainingIgnoreCase(consulta).stream()
                .sorted(TaskOrders.POR_TITULO)
                .toList();
    }

    /** Filtra las tareas por estado (?status=). '==' entre enums es seguro. */
    public List<Task> porEstado(TaskStatus status) {
        return repository.findAll().stream()
                .filter(t -> t.getStatus() == status)
                .toList();
    }

    /** Busca una tarea por id: delega en el repositorio y deja subir el Optional TAL CUAL. */
    public Optional<Task> buscarPorId(Long id) {
        return repository.findById(id);
    }

    /** Filtro por prioridad (?priority=): MISMO patrón que porEstado. */
    public List<Task> porPrioridad(Priority priority) {
        return repository.findAll().stream()
                .filter(t -> t.getPriority() == priority)
                .toList();
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\src\\test\\java\\com\\taskflow\\slice\\BusquedaTareasControllerTest.java.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\BusquedaTareasControllerTest.java`

<details>
<summary>55 lines</summary>

```
package com.taskflow.slice;

import com.taskflow.controller.TaskController;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.model.Priority;
import com.taskflow.model.TaskStatus;
import com.taskflow.security.JwtAuthenticationFilter;
import com.taskflow.service.ProjectService;
import com.taskflow.service.TaskService;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.util.List;

import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(TaskController.class)
@AutoConfigureMockMvc(addFilters = false)
class BusquedaTareasControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private TaskService taskService;

    @MockitoBean
    private ProjectService projectService;

    @MockitoBean
    private JwtAuthenticationFilter jwtAuthenticationFilter;

    @Test
    void buscarTareas_conCoincidencias_devuelveIdsYTitulosEnOrden() throws Exception {
        when(taskService.buscarPorTitulo("api")).thenReturn(List.of(
                new com.taskflow.model.Task(9L, "Documentar la API con Swagger", "Descripción",
                        TaskStatus.TODO, Priority.MED, 1L, null, null),
                new com.taskflow.model.Task(5L, "Optimizar consultas de la API", "Descripción",
                        TaskStatus.TODO, Priority.MED, 1L, null, null)));

        mockMvc.perform(get("/tasks/search").param("q", "api"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.length()").value(2))
                .andExpect(jsonPath("$[0].id").value(9))
                .andExpect(jsonPath("$[0].title").value("Documentar la API con Swagger"))
                .andExpect(jsonPath("$[1].id").value(5))
                .andExpect(jsonPath("$[1].title").value("Optimizar consultas de la API"));
    }

    @Test
    void buscarTareas_sinConsulta_devuelve400ConMensajeUniforme() throws Exception {
        when(taskService.buscarPorTitulo(null))
                .thenThrow(new TaskValidationException("El parámetro 'q' es obligatorio."));

        mockMvc.perform(get("/tasks/search"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.message").value("El parámetro 'q' es obligatorio."));
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\src\\test\\java\\com\\taskflow\\unit\\BusquedaTareasServiceTest.java.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\unit\BusquedaTareasServiceTest.java`

<details>
<summary>60 lines</summary>

```
package com.taskflow.unit;

import com.taskflow.exception.TaskValidationException;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.repository.TaskRepository;
import com.taskflow.service.TaskService;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.verifyNoInteractions;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class BusquedaTareasServiceTest {

    @Mock
    private TaskRepository repository;

    @InjectMocks
    private TaskService service;

    @Test
    void buscarPorTitulo_ordenaPorTitulo() throws TaskValidationException {
        Task zeta = tarea(1L, "Zeta");
        Task alfa = tarea(2L, "Alfa");
        when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of(zeta, alfa));

        assertEquals(List.of(alfa, zeta), service.buscarPorTitulo("api"));
    }

    @Test
    void buscarPorTitulo_recortaConsultaAntesDeBuscar() throws TaskValidationException {
        when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of());

        service.buscarPorTitulo("  api ");

        verify(repository).findByTitleContainingIgnoreCase("api");
    }

    @Test
    void buscarPorTitulo_consultaNula_lanzaExcepcionSinConsultarRepositorio() {
        TaskValidationException exception = assertThrows(TaskValidationException.class,
                () -> service.buscarPorTitulo(null));

        assertEquals("El parámetro 'q' es obligatorio.", exception.getMessage());
        verifyNoInteractions(repository);
    }

    @Test
    void buscarPorTitulo_consultaEnBlanco_lanzaExcepcionSinConsultarRepositorio() {
        TaskValidationException exception = assertThrows(TaskValidationException.class,
                () -> service.buscarPorTitulo("   "));

        assertEquals("El parámetro 'q' es obligatorio.", exception.getMessage());
        verifyNoInteractions(repository);
    }

    private Task tarea(Long id, String titulo) {
        try {
            return new Task(id, titulo, "Descripción", TaskStatus.TODO, Priority.MED, 1L, null, null);
        } catch (TaskValidationException e) {
            throw new IllegalStateException("dato de prueba inválido", e);
        }
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>13s</sub>

### `rg`

**searchTasks|buscarPorTitulo|findByTitleContainingIgnoreCase**

`"searchTasks|buscarPorTitulo|findByTitleContainingIgnoreCase" (src\main\java\com\taskflow\controller\TaskController.java)`

<details>
<summary>10 matches</summary>

```
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\TaskController.java-92-    @Operation(summary = "Busca tareas por título",
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\TaskController.java-93-            description = "Busca tareas cuyo título contiene el parámetro q, sin distinguir mayúsculas y minúsculas.")
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\TaskController.java-94-    @GetMapping("/tasks/search")
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\TaskController.java:95:    public List<TaskResponse> searchTasks(@RequestParam(name = "q", required = false) String q)
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\TaskController.java-96-            throws TaskValidationException {
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\TaskController.java:97:        return taskService.buscarPorTitulo(q).stream().map(TaskMapper::aResponse).toList();
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\TaskController.java-98-    }
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\TaskController.java-99-
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\TaskController.java-100-    /** GET /tasks/{id} — 200 con TaskResponse, o 404 uniforme (orElseThrow -> advice). */

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>13s</sub>

### `rg`

**buscarPorTitulo|search\\(|/tasks/search**

`"buscarPorTitulo|search\(|/tasks/search" (src\main\java\com\taskflow\service\TaskService.java, src\test\java\com\taskflow\slice\BusquedaTareasControllerTest.java, src\test\java\com\taskflow\unit\BusquedaTareasServiceTest.java)`

<details>
<summary>59 matches</summary>

```
[grep content: 13 matches across 3 file(s) under C:/Users/99mol/taskflow-copilot-belenmolina764/src; delimited groups]

main/java/com/taskflow/service/TaskService.java (1 match(es)):
  122- 
  123-     /** Busca por fragmento de título, recortando la consulta y ordenando alfabéticamente. */
  124:     public List<Task> buscarPorTitulo(String q) throws TaskValidationException {
  125-         if (q == null) {
  126-             throw new TaskValidationException("El parámetro 'q' es obligatorio.");

test/java/com/taskflow/slice/BusquedaTareasControllerTest.java (4 match(es)):
  40-     @Test
  41-     void buscarTareas_conCoincidencias_devuelveIdsYTitulosEnOrden() throws Exception {
  42:         when(taskService.buscarPorTitulo("api")).thenReturn(List.of(
  43-                 new com.taskflow.model.Task(9L, "Documentar la API con Swagger", "Descripción",
  44-                         TaskStatus.TODO, Priority.MED, 1L, null, null),
  46-                         TaskStatus.TODO, Priority.MED, 1L, null, null)));
  47- 
  48:         mockMvc.perform(get("/tasks/search").param("q", "api"))
  49-                 .andExpect(status().isOk())
  50-                 .andExpect(jsonPath("$.length()").value(2))
  57-     @Test
  58-     void buscarTareas_sinConsulta_devuelve400ConMensajeUniforme() throws Exception {
  59:         when(taskService.buscarPorTitulo(null))
  60-                 .thenThrow(new TaskValidationException("El parámetro 'q' es obligatorio."));
  61- 
  62:         mockMvc.perform(get("/tasks/search"))
  63-                 .andExpect(status().isBadRequest())
  64-                 .andExpect(jsonPath("$.message").value("El parámetro 'q' es obligatorio."));

test/java/com/taskflow/unit/BusquedaTareasServiceTest.java (8 match(es)):
  31- 
  32-     @Test
  33:     void buscarPorTitulo_ordenaPorTitulo() throws TaskValidationException {
  34-         Task zeta = tarea(1L, "Zeta");
  35-         Task alfa = tarea(2L, "Alfa");
  36-         when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of(zeta, alfa));
  37- 
  38:         assertEquals(List.of(alfa, zeta), service.buscarPorTitulo("api"));
  39-     }
  40- 
  41-     @Test
  42:     void buscarPorTitulo_recortaConsultaAntesDeBuscar() throws TaskValidationException {
  43-         when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of());
  44- 
  45:         service.buscarPorTitulo("  api ");
  46- 
  47-         verify(repository).findByTitleContainingIgnoreCase("api");
  49- 
  50-     @Test
  51:     void buscarPorTitulo_consultaNula_lanzaExcepcionSinConsultarRepositorio() {
  52-         TaskValidationException exception = assertThrows(TaskValidationException.class,
  53:                 () -> service.buscarPorTitulo(null));
  54- 
  55-         assertEquals("El parámetro 'q' es obligatorio.", exception.getMessage());
  58- 
  59-     @Test
  60:     void buscarPorTitulo_consultaEnBlanco_lanzaExcepcionSinConsultarRepositorio() {
  61-         TaskValidationException exception = assertThrows(TaskValidationException.class,
  62:                 () -> service.buscarPorTitulo("   "));
  63- 
  64-         assertEquals("El parámetro 'q' es obligatorio.", exception.getMessage());

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>19s</sub>

### Copilot

| # | Gravedad | Archivo:línea | Punto de la checklist | Qué pasa | Qué harías |
|---|---|---|---|---|---|
| 1 | Sugerencia | `BusquedaTareasControllerTest.java:48,62` | Tests que prueban algo | Los tests cubren búsqueda con resultados y `q` ausente, pero no los casos de la tabla de resultados esperados para `q=API`, `q=zzz` (lista vacía) ni búsqueda sin token. | Añadir pruebas para esos casos si se busca cubrir también los ejemplos y la seguridad de la especificación. |

**Casos sin test:** `q=API` devuelve `[9, 5]`; `q=zzz` devuelve `200` con `[]`; sin token devuelve `401`.

Veredicto: APROBADO

---

<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>
