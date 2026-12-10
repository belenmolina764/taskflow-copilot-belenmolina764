# Copilot CLI Session

> [!NOTE]
> - **Session ID:** `b41ac4c3-749f-44ce-b64a-9cde3c76b1bf`  
> - **Started:** 10/12/2026, 10:27:21 a.m.  
> - **Duration:** 1m 34s  
> - **Exported:** 10/12/2026, 10:28:56 a.m.  

---

<sub>3s</sub>

### User

Lee specs/summary.md, la sección Casos sin test de evidencia/dia4/revision.md y los tests de GET /projects/{id}/summary. Escribe los tests que falten y corre mvn -q test.

---

<sub>4s</sub>

### `skill`

**verificar-taskflow**

<details>
<summary>Arguments</summary>

```json
{
  "skill": "verificar-taskflow"
}
```

</details>

```
Skill "verificar-taskflow" loaded successfully. Follow the instructions in the skill context.

[cost: 0% used · $0.30 left]
```


---

<sub>6s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\specs\\summary.md.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\specs\summary.md`

<details>
<summary>53 lines</summary>

````
## Qué se pide

Un endpoint nuevo, `GET /projects/{id}/summary`, que resume un proyecto: **cuántas tareas tiene en
cada estado y cuántas están vencidas**. Sirve para pintar un tablero sin descargar todas las tareas del
proyecto. Pide el token de `POST /auth/login`, como todo lo que no es público.

## Respuesta 200

```json
{
  "projectId": 2,
  "projectName": "App Móvil",
  "totalTasks": 4,
  "byStatus": { "TODO": 1, "IN_PROGRESS": 2, "DONE": 1 },
  "overdue": 1
}
```

| Campo | Tipo | Qué es |
|---|---|---|
| `projectId` | número | el `id` del proyecto pedido |
| `projectName` | texto | el `name` del proyecto |
| `totalTasks` | número | cuántas tareas tiene el proyecto |
| `byStatus` | objeto | una clave por cada valor de `TaskStatus` (`TODO`, `IN_PROGRESS`, `DONE`), **siempre las tres**, aunque valgan 0 |
| `overdue` | número | cuántas tareas del proyecto cumplen `Task.estaVencida()` |

## Reglas

1. **Vencida** es exactamente lo que ya dice `Task.estaVencida()`: tiene fecha límite, la fecha ya pasó y
   el estado no es `DONE`. Se reutiliza ese método; no se reescribe la regla en el servicio.
2. Un proyecto **sin tareas** responde 200 con `totalTasks` 0, las tres claves de `byStatus` en 0 y `overdue` 0.
3. Un proyecto **que no existe** responde **404** con el `ErrorResponse` uniforme de siempre
   (`ProjectNotFoundException`, igual que `GET /projects/{id}`).
4. **Sin token** responde **401**, como todo lo que no es público.
5. Cualquier usuario autenticado puede pedir el resumen de cualquier proyecto (igual que `GET /projects/{id}/tasks`).

## Resultado esperado con la semilla del perfil `h2`

| Petición | `totalTasks` | `byStatus` | `overdue` |
|---|---|---|---|
| `GET /projects/1/summary` | 5 | `TODO` 3 · `IN_PROGRESS` 1 · `DONE` 1 | 0 (la tarea 2 tiene fecha pasada, pero está `DONE`) |
| `GET /projects/2/summary` | 4 | `TODO` 1 · `IN_PROGRESS` 2 · `DONE` 1 | 1 (la tarea 7) |
| `GET /projects/3/summary` | 0 | `TODO` 0 · `IN_PROGRESS` 0 · `DONE` 0 | 0 |
| `GET /projects/99/summary` | — | — | 404 |

Si antes de probar creaste tareas en un proyecto (por la UI o con el servidor MCP), `totalTasks` y
`TODO` de ese proyecto suben en la misma cantidad. Al reiniciar la app con el perfil `h2` vuelven a
ser los de la tabla.

## Cómo se construye (convenciones de TaskFlow)

- DTO de salida: un `record` en `com.taskflow.dto`, `ProjectSummaryResponse`.
- La lógica de conteo va en el servicio (`ProjectService`), no en el controller.
- El controller solo traduce HTTP: busca el proyecto (404 si no existe) y delega.
- Tests:
  - **unit** del servicio con Mockito: un proyecto con tareas en los tres estados y una vencida; un proyecto sin tareas.
  - **slice** `@WebMvcTest` del controller: 200 con el JSON de arriba y 404 con un proyecto inexistente.
- `mvn -q test` en verde al terminar, sin modificar tests existentes.

## Criterios de aceptación

- [ ] `GET /projects/2/summary` con el token de `ana` devuelve el JSON del ejemplo.
- [ ] `GET /projects/3/summary` devuelve ceros en los cinco números.
- [ ] `GET /projects/99/summary` devuelve 404.
- [ ] `mvn -q test` en verde: los tests de antes más los nuevos.


[cost: 1% used · $0.30 left]
````

</details>


---

<sub>6s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\evidencia\\dia4\\revision.md.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\evidencia\dia4\revision.md`

```
File too large to read at once (71.8 KB). Consider using the rg tool to search within the file, or view with view_range to read specific sections.

[cost: 1% used · $0.30 left]
```


---

<sub>7s</sub>

### `glob`

**src/test/java/\*\*/\*{Project,Summary}\***

`"src/test/java/**/*{Project,Summary}*"`

```
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\unit\ProjectSummaryServiceTest.java
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectControllerTest.java
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java

[cost: 1% used · $0.30 left]
```


---

<sub>7s</sub>

### `rg`

**summary|Summary|resumen**

`"summary|Summary|resumen" in *.java (src\test\java)`

```
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\unit\ProjectSummaryServiceTest.java
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java

[cost: 1% used · $0.30 left]
```


---

<sub>9s</sub>

### `rg` — Failed

**Casos sin test**

`"Casos sin test" (~\taskflow-copilot-belenmol764\evidencia\dia4\revision.md)`

```
Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.
```


---

<sub>9s</sub>

### `view` — Failed

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmol764\\src\\test\\java\\com\\taskflow\\unit\\ProjectSummaryServiceTest.java.**

`C:\Users\99mol\taskflow-copilot-belenmol764\src\test\java\com\taskflow\unit\ProjectSummaryServiceTest.java`

```
Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.
```


---

<sub>9s</sub>

### `view` — Failed

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmol764\\src\\test\\java\\com\\taskflow\\slice\\ProjectSummaryControllerTest.java.**

`C:\Users\99mol\taskflow-copilot-belenmol764\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java`

```
Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.
```


---

<sub>9s</sub>

### `view` — Failed

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmol764\\src\\test\\java\\com\\taskflow\\slice\\ProjectControllerTest.java.**

`C:\Users\99mol\taskflow-copilot-belenmol764\src\test\java\com\taskflow\slice\ProjectControllerTest.java`

```
Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.
```


---

<sub>12s</sub>

### `rg`

**Casos sin test**

`"Casos sin test" in revision.md (evidencia\dia4)`

<details>
<summary>10 matches</summary>

```
C:\Users\99mol\taskflow-copilot-belenmolina764\evidencia\dia4\revision.md-Los demás puntos revisados cumplen: el alcance coincide con la especificación, no se modificaron tests existentes, se reutiliza `Task.estaVencida()`, el DTO y la ruta respetan el contrato, y hay pruebas unitarias para proyectos con y sin tareas, además de slice para 200 y 404.
C:\Users\99mol\taskflow-copilot-belenmolina764\evidencia\dia4\revision.md-
C:\Users\99mol\taskflow-copilot-belenmolina764\evidencia\dia4\revision.md:**Casos sin test:** `GET /projects/{id}/summary` sin token → 401.
C:\Users\99mol\taskflow-copilot-belenmolina764\evidencia\dia4\revision.md-
C:\Users\99mol\taskflow-copilot-belenmolina764\evidencia\dia4\revision.md-Veredicto: APROBADO
C:\Users\99mol\taskflow-copilot-belenmolina764\evidencia\dia4\revision.md-
C:\Users\99mol\taskflow-copilot-belenmolina764\evidencia\dia4\revision.md----
C:\Users\99mol\taskflow-copilot-belenmolina764\evidencia\dia4\revision.md-
C:\Users\99mol\taskflow-copilot-belenmolina764\evidencia\dia4\revision.md-<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>12s</sub>

### `view` — Failed

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmol764\\src\\test\\java\\com\\taskflow\\unit\\ProjectSummaryServiceTest.java.**

`C:\Users\99mol\taskflow-copilot-belenmol764\src\test\java\com\taskflow\unit\ProjectSummaryServiceTest.java (lines 1-200)`

```
Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.
```


---

<sub>16s</sub>

### `rg` — Failed

**^**

`"^" in ProjectSummaryControllerTest.java (~\taskflow-copilot-belenmol764\src\test\java\com\taskflow\slice)`

```
Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.
```


---

<sub>19s</sub>

### `rg` — Failed

**WebMvcTest|AutoConfigureMockMvc|MockitoBean|Test|summary|Security|status|MockMvc**

`"WebMvcTest|AutoConfigureMockMvc|MockitoBean|Test|summary|Security|status|MockMvc" in *.java (~\taskflow-copilot-belenmol764\src\test\java\com\taskflow\slice)`

```
Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.
```


---

<sub>26s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\src\\main\\java\\com\\taskflow\\controller\\ProjectController.java.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\controller\ProjectController.java`

<details>
<summary>134 lines</summary>

```
package com.taskflow.controller;

import com.taskflow.dto.ProjectRequest;
import com.taskflow.dto.ProjectResponse;
import com.taskflow.dto.ProjectSummaryResponse;
import com.taskflow.dto.TaskResponse;
import com.taskflow.exception.ProjectNotFoundException;
import com.taskflow.mapper.ProjectMapper;
import com.taskflow.mapper.TaskMapper;
import com.taskflow.model.Project;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.service.ProjectService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.security.access.prepost.PreAuthorize;
import org.springframework.security.core.Authentication;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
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
 * ProjectController — la puerta HTTP de los proyectos: CRUD completo, en DTOs
 * (ProjectRequest / ProjectResponse); las tareas de un proyecto salen como TaskResponse.
 *
 * Repetición deliberada del patrón de TaskController: mismos gestos (201 + Location, @Valid, 404 vía
 * orElseThrow -> advice). Con el lado Project queda completa la tabla de endpoints de la API (menos /auth/*).
 */
@RestController
@Tag(name = "Projects", description = "CRUD de proyectos y sus tareas. Borrar un proyecto arrastra sus tareas (cascada).")
public class ProjectController {

    private final ProjectService projectService;

    public ProjectController(ProjectService projectService) {
        this.projectService = projectService;
    }

    /** GET /projects — todos los proyectos como ProjectResponse. */
    @Operation(summary = "Lista todos los proyectos",
            description = "Devuelve todos los proyectos como ProjectResponse (lista vacía si no hay ninguno).")
    @GetMapping("/projects")
    public List<ProjectResponse> getProjects() {
        return projectService.listar().stream()
                .map(ProjectMapper::aResponse)
                .toList();
    }

    /** GET /projects/{id} — 200 con ProjectResponse; 404 uniforme si no existe. */
    @Operation(summary = "Obtiene un proyecto por id",
            description = "200 con el ProjectResponse; 404 uniforme si el id no existe.")
    @GetMapping("/projects/{id}")
    public ProjectResponse getProject(@PathVariable("id") Long id) {
        Project proyecto = projectService.buscarPorId(id)
                .orElseThrow(() -> new ProjectNotFoundException(id));
        return ProjectMapper.aResponse(proyecto);
    }

    /**
     * GET /projects/{id}/tasks — las tareas de un proyecto como TaskResponse. Distinción clave:
     * proyecto inexistente -> 404 (orElseThrow); proyecto sin tareas -> 200 con []. El filtro
     * ?status= es opcional (mismo enum que /tasks). Delega en ProjectService.tareasDe.
     */
    @Operation(summary = "Lista las tareas de un proyecto",
            description = "Tareas del proyecto como TaskResponse; 404 si el proyecto no existe, 200 con [] si no tiene tareas. Filtro opcional ?status=.")
    @GetMapping("/projects/{id}/tasks")
    public List<TaskResponse> getTareasDeProyecto(
            @PathVariable("id") Long id,
            @RequestParam(name = "status", required = false) TaskStatus status) {   // status: opcional
        projectService.buscarPorId(id)
                .orElseThrow(() -> new ProjectNotFoundException(id));
        List<Task> tareas = projectService.tareasDe(id);
        if (status != null) {                          // filtro opcional por estado
            tareas = tareas.stream().filter(t -> t.getStatus() == status).toList();
        }
        return tareas.stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /projects/{id}/summary — resumen de tareas; 404 uniforme si el proyecto no existe. */
    @Operation(summary = "Obtiene el resumen de un proyecto",
            description = "Cuenta las tareas por estado y las vencidas. 404 si el proyecto no existe.")
    @GetMapping("/projects/{id}/summary")
    public ProjectSummaryResponse getResumen(@PathVariable("id") Long id) {
        Project proyecto = projectService.buscarPorId(id)
                .orElseThrow(() -> new ProjectNotFoundException(id));
        return projectService.resumen(proyecto);
    }

    /**
     * POST /projects — 201 + Location a /projects/{id}. @Valid dispara Bean Validation (400 si falla).
     * El owner sale del JWT — el Authentication (inyectado por Spring Security) trae el username
     * del token; el service lo resuelve a ownerId. El dueño es QUIEN crea, no una constante.
     */
    @Operation(summary = "Crea un proyecto",
            description = "El owner se toma del usuario autenticado (el username del JWT).")
    @PostMapping("/projects")
    public ResponseEntity<ProjectResponse> createProject(@Valid @RequestBody ProjectRequest request,
                                                         Authentication authentication) {
        Project creado = projectService.crear(request, authentication.getName());
        URI location = ServletUriComponentsBuilder.fromCurrentContextPath()
                .path("/projects/{id}")
                .buildAndExpand(creado.getId())
                .toUri();
        return ResponseEntity.created(location).body(ProjectMapper.aResponse(creado));
    }

    /** PUT /projects/{id} — reemplazo COMPLETO. 200 con ProjectResponse; 404 si no existe. */
    @Operation(summary = "Reemplaza un proyecto",
            description = "Conserva id, owner y createdAt; name y description vienen del cuerpo.")
    @PutMapping("/projects/{id}")
    public ProjectResponse updateProject(@PathVariable("id") Long id,
                                         @Valid @RequestBody ProjectRequest request) {
        Project actualizado = projectService.reemplazar(id, request);
        return ProjectMapper.aResponse(actualizado);
    }

    /**
     * DELETE /projects/{id} — 204 No Content; 404 si no existe. Borra en cascada las tareas del
     * proyecto (regla "no Task sin Project").
     *
     * La regla de negocio, aplicada: @PreAuthorize se evalúa ANTES del método: pasa si el
     * usuario es ADMIN o es el owner del proyecto (bean @projectSecurity, data-driven). Un USER que no
     * es owner -> 403 (la API SÍ sabe quién es, por eso 403 y no 401). Proyecto inexistente ->
     * esOwner devuelve true a propósito para que hable el 404 del servicio.
     */
    @Operation(summary = "Borra un proyecto y sus tareas",
            description = "Solo ADMIN o el owner. Un USER no-owner recibe 403.")
    @PreAuthorize("hasRole('ADMIN') or @projectSecurity.esOwner(#id, authentication.name)")
    @DeleteMapping("/projects/{id}")
    public ResponseEntity<Void> deleteProject(@PathVariable("id") Long id) {
        projectService.eliminar(id);
        return ResponseEntity.noContent().build();
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>26s</sub>

### `glob` — Failed

**src/main/java/\*\*/\*{Security,Jwt,ProjectController}\*.java**

`"src/main/java/**/*{Security,Jwt,ProjectController}*.java" in ~\taskflow-copilot-belenmol764`

```
Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.
```


---

<sub>29s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\src\\test\\java\\com\\taskflow\\slice\\ProjectSummaryControllerTest.java.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java`

<details>
<summary>55 lines</summary>

```
package com.taskflow.slice;

import com.taskflow.controller.ProjectController;
import com.taskflow.dto.ProjectSummaryResponse;
import com.taskflow.model.Project;
import com.taskflow.model.TaskStatus;
import com.taskflow.security.JwtAuthenticationFilter;
import com.taskflow.service.ProjectService;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.util.Map;
import java.util.Optional;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(ProjectController.class)
@AutoConfigureMockMvc(addFilters = false)
class ProjectSummaryControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private ProjectService projectService;

    @MockitoBean
    private JwtAuthenticationFilter jwtAuthenticationFilter;

    @Test
    void getResumen_proyectoExistente_devuelve200ConCadaCampo() throws Exception {
        when(projectService.buscarPorId(2L))
                .thenReturn(Optional.of(new Project(2L, "App Móvil", "d", 1L, null)));
        when(projectService.resumen(any(Project.class))).thenReturn(new ProjectSummaryResponse(
                2L, "App Móvil", 4,
                Map.of(TaskStatus.TODO, 1L, TaskStatus.IN_PROGRESS, 2L, TaskStatus.DONE, 1L), 1));

        mockMvc.perform(get("/projects/2/summary"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.projectId").value(2))
                .andExpect(jsonPath("$.projectName").value("App Móvil"))
                .andExpect(jsonPath("$.totalTasks").value(4))
                .andExpect(jsonPath("$.byStatus.TODO").value(1))
                .andExpect(jsonPath("$.byStatus.IN_PROGRESS").value(2))
                .andExpect(jsonPath("$.byStatus.DONE").value(1))
                .andExpect(jsonPath("$.overdue").value(1));
    }

    @Test
    void getResumen_proyectoInexistente_devuelve404() throws Exception {
        when(projectService.buscarPorId(99L)).thenReturn(Optional.empty());

        mockMvc.perform(get("/projects/99/summary"))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.status").value(404));
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>32s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\src\\main\\java\\com\\taskflow\\config\\SecurityConfig.java.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\config\SecurityConfig.java`

<details>
<summary>165 lines</summary>

```
package com.taskflow.config;

import com.taskflow.security.JwtAuthenticationFilter;
import jakarta.servlet.DispatcherType;
import java.util.List;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.CorsConfigurationSource;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.http.HttpMethod;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.security.authentication.AuthenticationManager;
import org.springframework.security.config.annotation.authentication.configuration.AuthenticationConfiguration;
import org.springframework.security.config.annotation.method.configuration.EnableMethodSecurity;
import org.springframework.security.config.annotation.web.builders.HttpSecurity;
import org.springframework.security.config.annotation.web.configuration.EnableWebSecurity;
import org.springframework.security.config.http.SessionCreationPolicy;
import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
import org.springframework.security.crypto.password.PasswordEncoder;
import org.springframework.security.web.AuthenticationEntryPoint;
import org.springframework.security.web.access.AccessDeniedHandler;
import org.springframework.security.web.SecurityFilterChain;
import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;

/**
 * SecurityConfig — la configuración de seguridad de la API. Reemplaza CADA default de
 * spring-boot-starter-security:
 *   - la SecurityFilterChain por defecto -> nuestra chain con lambda DSL (moderna: el
 *     WebSecurityConfigurerAdapter MURIÓ en Spring Security 6, los tutoriales viejos no compilan);
 *   - el usuario en memoria -> la tabla users (vía JpaUserDetailsService);
 *   - Basic Auth -> JWT stateless (nuestro JwtAuthenticationFilter).
 *
 * @EnableMethodSecurity habilita @PreAuthorize (la regla de owner en el DELETE de proyectos).
 * Decisión de diseño: reglas por URL para lo GRUESO (aquí) + UN @PreAuthorize para lo DATA-DRIVEN.
 */
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {

    private final JwtAuthenticationFilter jwtAuthenticationFilter;

    public SecurityConfig(JwtAuthenticationFilter jwtAuthenticationFilter) {
        this.jwtAuthenticationFilter = jwtAuthenticationFilter;
    }

    /**
     * La SecurityFilterChain. ORDEN de los matchers: de lo específico a lo general, y
     * anyRequest().authenticated() SIEMPRE al final (declararlo antes de un permitAll ->
     * IllegalStateException y la app NI ARRANCA).
     */
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
                // CSRF deshabilitado: protege apps con SESIÓN/cookies (un atacante forja requests que
                // viajan con tu cookie). Con token en header no hay cookie que forjar. En una app
                // server-side con sesión NO se deshabilita.
                .csrf(csrf -> csrf.disable())
                // CORS ANTES que todo lo demas: sin esto, un frontend servido en otro origen
                // (localhost:5173, :3000, :4200...) ni siquiera llega. El navegador manda primero
                // un OPTIONS de preflight, ese OPTIONS no lleva token, cae en
                // anyRequest().authenticated() -> 401, y el navegador cancela la peticion real.
                // El sintoma que ve quien programa el front es un error de CORS que no menciona
                // autenticacion por ningun lado. Con .cors(), Spring Security atiende el preflight
                // ANTES de la cadena de autenticacion.
                .cors(cors -> cors.configurationSource(corsConfigurationSource()))
                .authorizeHttpRequests(auth -> auth
                        // ERROR primero, y no es un detalle: cuando Spring no encuentra un handler
                        // responde 404 y REENVIA a /error. Ese reenvio vuelve a pasar por esta cadena,
                        // /error no estaba permitido, y el resultado era un 401 "No autenticado" para
                        // CUALQUIER ruta mal escrita. Quien se equivocaba en una letra de la URL se
                        // ponia a arreglar su login, que no era el problema. Permitiendo el dispatch
                        // de ERROR, el codigo real (404) llega intacto al cliente.
                        .dispatcherTypeMatchers(DispatcherType.ERROR).permitAll()
                        // La UI estática (index.html, register.html,
                        // projects.html, project.html, help.html y sus css/js), que vive
                        // en src/main/resources/static/. Sin esta línea, anyRequest()
                        // .authenticated() devuelve 401 hasta para "/" y el navegador no
                        // llega ni a pintar el login: la UI no se puede servir desde aquí.
                        // Solo GET, y solo la raíz o rutas con extensión — el API no usa
                        // extensiones, así que no hay forma de que choquen.
                        .requestMatchers(HttpMethod.GET,
                                "/", "/*.html", "/css/**", "/js/**", "/favicon.ico").permitAll()
                        // Público: login/registro y las herramientas de doc/consola.
                        .requestMatchers("/auth/**").permitAll()
                        // /info: metadatos del servicio (nombre + versión) — PÚBLICO para el smoke
                        // test de un despliegue (curl http://<host>:8080/info). Sin esta línea
                        // heredaría anyRequest().authenticated() -> 401 sin token, y el smoke test
                        // no podría distinguir "no desplegado" de "desplegado y pidiendo login".
                        .requestMatchers("/info").permitAll()
                        .requestMatchers("/swagger-ui/**", "/swagger-ui.html", "/v3/api-docs/**").permitAll()
                        .requestMatchers("/h2-console/**").permitAll()
                        // Todo lo demás exige autenticación (sin token -> 401).
                        .anyRequest().authenticated())
                // Stateless: el servidor no guarda sesión; cada request se autoexplica con su token.
                .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                // Sin este entry point, el anónimo recibiría 403; lo forzamos a 401 JSON (la
                // distinción 401 vs 403 depende de esto).
                .exceptionHandling(eh -> eh
                        .authenticationEntryPoint(restAuthenticationEntryPoint())
                        .accessDeniedHandler(restAccessDeniedHandler()))
                // La consola H2 se pinta en un <frame>: permitir same-origin para que no salga en blanco.
                .headers(h -> h.frameOptions(f -> f.sameOrigin()))
                // Nuestro filtro JWT ANTES del de user/password: si hay Bearer válido, ya deja autenticado.
                .addFilterBefore(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class);
        return http.build();
    }

    /**
     * CORS para frontends servidos en otro origen. Origen abierto A PROPOSITO: cada frontend corre en
     * su propio puerto (Vite 5173, CRA 3000, Angular 4200...) y mantener una lista de orígenes
     * sería pelearse con ella a cada cambio.
     *
     * allowCredentials queda en FALSE, y por eso "*" es admisible: el token viaja en la cabecera
     * Authorization, no en una cookie. Si algun dia se pasara a cookies, "*" dejaria de estar
     * permitido por la propia especificacion y habria que enumerar los origenes.
     */
    @Bean
    public CorsConfigurationSource corsConfigurationSource() {
        CorsConfiguration cfg = new CorsConfiguration();
        cfg.setAllowedOriginPatterns(List.of("*"));
        cfg.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
        cfg.setAllowedHeaders(List.of("*"));
        cfg.setAllowCredentials(false);
        cfg.setMaxAge(3600L);   // el navegador cachea el preflight una hora
        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", cfg);
        return source;
    }

    /** BCrypt: salt automático + factor de costo. El mismo password da hashes DISTINTOS -> matches(). */
    @Bean
    public PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }

    /**
     * AuthenticationManager: Spring lo arma a partir de los
     * beans presentes (nuestro UserDetailsService + PasswordEncoder) en un DaoAuthenticationProvider.
     * Lo usa AuthService.login para verificar credenciales.
     */
    @Bean
    public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
        return config.getAuthenticationManager();
    }

    /**
     * Entry point: responde 401 JSON cuando un request SIN autenticación toca un endpoint
     * protegido. "No sé quién eres" -> 401 (autenticación), distinto del 403 (autorización).
     */
    @Bean
    public AuthenticationEntryPoint restAuthenticationEntryPoint() {
        return (request, response, authException) -> {
            response.setStatus(HttpStatus.UNAUTHORIZED.value());
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("{\"status\":401,\"message\":\"No autenticado: falta un token válido.\"}");
        };
    }

    /**
     * Access denied handler: 403 JSON cuando un usuario AUTENTICADO no tiene permiso
     * (la regla @PreAuthorize del owner al borrar un proyecto ajeno). Distinto del 401.
     */
    @Bean
    public AccessDeniedHandler restAccessDeniedHandler() {
        return (request, response, ex) -> {
            response.setStatus(HttpStatus.FORBIDDEN.value());
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("{\"status\":403,\"message\":\"Sin permiso para esta operación.\"}");
        };
    }
}


[cost: 2% used · $0.30 left]
```

</details>


---

<sub>32s</sub>

### `glob`

**src/main/java/com/taskflow/security/\*.java**

`"src/main/java/com/taskflow/security/*.java"`

```
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\security\JwtService.java
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\security\JwtAuthenticationFilter.java
C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\security\ProjectSecurity.java

[cost: 2% used · $0.30 left]
```


---

<sub>32s</sub>

### `glob`

**src/test/java/com/taskflow/slice/\*Security\*Test.java**

`"src/test/java/com/taskflow/slice/*Security*Test.java"`

```
No files matched the pattern.

[cost: 2% used · $0.30 left]
```


---

<sub>32s</sub>

### `view`

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmolina764\\src\\main\\java\\com\\taskflow\\security\\JwtAuthenticationFilter.java.**

`C:\Users\99mol\taskflow-copilot-belenmolina764\src\main\java\com\taskflow\security\JwtAuthenticationFilter.java`

<details>
<summary>76 lines</summary>

```
package com.taskflow.security;

import io.jsonwebtoken.JwtException;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.security.authentication.UsernamePasswordAuthenticationToken;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.security.core.userdetails.UserDetails;
import org.springframework.security.core.userdetails.UserDetailsService;
import org.springframework.security.core.userdetails.UsernameNotFoundException;
import org.springframework.security.web.authentication.WebAuthenticationDetailsSource;
import org.springframework.stereotype.Component;

import java.io.IOException;

/**
 * JwtAuthenticationFilter — la LÓGICA CENTRAL de la autenticación JWT. Corre UNA vez por request
 * (OncePerRequestFilter) ANTES del UsernamePasswordAuthenticationFilter: si el request trae un
 * "Bearer <token>" válido, autentica al usuario en el SecurityContext para que el resto de la cadena
 * (autorización por URL y @PreAuthorize) lo vea.
 *
 * Contraste clave: este filtro corre ANTES del DispatcherServlet, así que el
 * @ControllerAdvice (GlobalExceptionHandler) NO ve las excepciones que aquí se lancen. Por eso un token
 * corrupto se atrapa AQUÍ con try/catch y se responde 401 a mano — si no, el parser lanzaría y el
 * usuario vería un 500 en vez del 401 que corresponde.
 */
@Component
public class JwtAuthenticationFilter extends org.springframework.web.filter.OncePerRequestFilter {

    private final JwtService jwtService;
    private final UserDetailsService userDetailsService;

    public JwtAuthenticationFilter(JwtService jwtService, UserDetailsService userDetailsService) {
        this.jwtService = jwtService;
        this.userDetailsService = userDetailsService;
    }

    @Override
    protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        final String header = request.getHeader(HttpHeaders.AUTHORIZATION);

        // 1) Sin header o sin prefijo "Bearer ": request ANÓNIMO. Se deja pasar (chain.doFilter) y que
        //    la cadena decida (los endpoints públicos como /auth/** siguen; los protegidos darán 401).
        //    OJO: si aquí hiciéramos substring sin este guard, un /auth/register sin token daría NPE->500.
        if (header == null || !header.startsWith("Bearer ")) {
            chain.doFilter(request, response);
            return;
        }

        final String token = header.substring(7);   // quita "Bearer "
        try {
            // 2) Extraer el username del token (VERIFICA la firma; si está corrupto/expirado, lanza).
            final String username = jwtService.extractUsername(token);

            // 3) Si hay username y aún no hay autenticación en el contexto, cargar el UserDetails de la BD.
            if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
                UserDetails userDetails = userDetailsService.loadUserByUsername(username);

                // 4) Si el token es válido para ese usuario, construir la Authentication CON sus
                //    authorities (los roles) y colocarla en el SecurityContext.
                if (jwtService.isTokenValid(token, userDetails)) {
                    UsernamePasswordAuthenticationToken authToken = new UsernamePasswordAuthenticationToken(
                            userDetails, null, userDetails.getAuthorities());
                    authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                    SecurityContextHolder.getContext().setAuthentication(authToken);
                }
            }
        } catch (JwtException | UsernameNotFoundException e) {
            // OJO: el advice NO ve esto (corremos antes del DispatcherServlet).
            // Respondemos 401 JSON aquí mismo y CORTAMOS la cadena (no llamamos chain.doFilter).
            SecurityContextHolder.clearContext();
            response.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
            response.setContentType(MediaType.APPLICATION_JSON_VALUE);
            response.getWriter().write("{\"status\":401,\"message\":\"Token inválido o expirado.\"}");
            return;
        }

        // 5) Continuar la cadena (autenticado o no: los endpoints públicos no exigen token).
        chain.doFilter(request, response);
    }
}


[cost: 2% used · $0.30 left]
```

</details>


---

<sub>40s</sub>

### `rg`

**doAnswer|FilterChain|JwtAuthenticationFilter|AutoConfigureMockMvc\\(addFilters**

`"doAnswer|FilterChain|JwtAuthenticationFilter|AutoConfigureMockMvc\(addFilters" in *.java (src\test\java)`

<details>
<summary>13 matches</summary>

```
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java:7:import com.taskflow.security.JwtAuthenticationFilter;
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java:26:@AutoConfigureMockMvc(addFilters = false)
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectSummaryControllerTest.java:36:    private JwtAuthenticationFilter jwtAuthenticationFilter;
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectControllerTest.java:9:import com.taskflow.security.JwtAuthenticationFilter;
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectControllerTest.java:49:@AutoConfigureMockMvc(addFilters = false)
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectControllerTest.java:59:    private JwtAuthenticationFilter jwtAuthenticationFilter;
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\TaskControllerTest.java:11:import com.taskflow.security.JwtAuthenticationFilter;
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\TaskControllerTest.java:50: *   3. @AutoConfigureMockMvc(addFilters = false) -> la seguridad NO se prueba en el slice: se prueba
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\TaskControllerTest.java:53: * Tropiezo típico: el slice ESCANEA los Filter @Component, y JwtAuthenticationFilter arrastra
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\TaskControllerTest.java:55: * @MockitoBean JwtAuthenticationFilter (se mockea el filtro para que el slice no cargue sus dependencias).
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\TaskControllerTest.java:63:@AutoConfigureMockMvc(addFilters = false)
C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\TaskControllerTest.java:77:    private JwtAuthenticationFilter jwtAuthenticationFilter;

[cost: 2% used · $0.29 left]
```

</details>


---

<sub>39s</sub>

### `view` — Failed

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmol764\\src\\test\\java\\com\\taskflow\\slice\\ProjectControllerTest.java.**

`C:\Users\99mol\taskflow-copilot-belenmol764\src\test\java\com\taskflow\slice\ProjectControllerTest.java`

```
Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.
```


---

<sub>39s</sub>

### `view` — Failed

**view the file at C:\\Users\\99mol\\taskflow-copilot-belenmol764\\pom.xml.**

`C:\Users\99mol\taskflow-copilot-belenmol764\pom.xml (lines 1-30)`

```
Permission denied because no interactive user response was available. Retry in an interactive session so the user can approve it, or try an alternative that does not require this permission.
```


---

<sub>51s</sub>

### Copilot

La revisión señala un único caso faltante: el resumen sin token debe responder 401. Lo cubriré en una clase slice separada con los filtros de seguridad activos; el slice existente los desactiva y no puede verificar esa regla.

---

<sub>51s</sub>

### `apply_patch`

<details>
<summary>Arguments</summary>

```json
"*** Begin Patch\n*** Add File: src/test/java/com/taskflow/slice/ProjectSummarySecurityControllerTest.java\n+package com.taskflow.slice;\n+\n+import com.taskflow.controller.ProjectController;\n+import com.taskflow.security.JwtAuthenticationFilter;\n+import com.taskflow.service.ProjectService;\n+import jakarta.servlet.FilterChain;\n+import jakarta.servlet.ServletRequest;\n+import jakarta.servlet.ServletResponse;\n+import org.junit.jupiter.api.Test;\n+import org.springframework.beans.factory.annotation.Autowired;\n+import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;\n+import org.springframework.test.context.bean.override.mockito.MockitoBean;\n+import org.springframework.test.web.servlet.MockMvc;\n+\n+import static org.mockito.ArgumentMatchers.any;\n+import static org.mockito.Mockito.doAnswer;\n+import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;\n+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;\n+\n+@WebMvcTest(ProjectController.class)\n+class ProjectSummarySecurityControllerTest {\n+\n+    @Autowired\n+    private MockMvc mockMvc;\n+\n+    @MockitoBean\n+    private ProjectService projectService;\n+\n+    @MockitoBean\n+    private JwtAuthenticationFilter jwtAuthenticationFilter;\n+\n+    @Test\n+    void getResumen_sinToken_devuelve401() throws Exception {\n+        doAnswer(invocation -> {\n+            FilterChain chain = invocation.getArgument(2);\n+            chain.doFilter(invocation.getArgument(0), invocation.getArgument(1));\n+            return null;\n+        }).when(jwtAuthenticationFilter).doFilter(any(ServletRequest.class),\n+                any(ServletResponse.class), any(FilterChain.class));\n+\n+        mockMvc.perform(get(\"/projects/2/summary\"))\n+                .andExpect(status().isUnauthorized());\n+    }\n+}\n*** End Patch\n"
```

</details>

```
Added 1 file(s): C:\Users\99mol\taskflow-copilot-belenmolina764\src\test\java\com\taskflow\slice\ProjectSummarySecurityControllerTest.java

[cost: 2% used · $0.29 left]
```


---

<sub>1m 30s</sub>

### `powershell`

**Ejecuta la suite Maven**

<details>
<summary>Arguments</summary>

```json
{
  "command": "mvn -q test",
  "description": "Ejecuta la suite Maven",
  "initial_wait": 120,
  "mode": "sync"
}
```

</details>

<details>
<summary>7 lines</summary>

```
Output too large to read at once (31.7 KB). Saved to: C:\Users\99mol\AppData\Local\Temp\1796920130249-copilot-tool-output-10824-0e03cfea-0a12-4246-8173-cb1cf4f722df.txt
Consider using tools like rg (for searching), head/tail (for viewing start/end), view with view_range (for specific sections), or jq (for JSON) to examine portions of the output.

Preview (first 500 chars):
10:28:28.505 [main] INFO org.springframework.test.context.support.AnnotationConfigContextLoaderUtils -- Could not detect default configuration classes for test class [com.taskflow.integration.AuthControllerTest]: AuthControllerTest does not declare any static, non-private, non-final, nested classes annotated with @Configuration.
10:28:28.945 [main] INFO org.springframework.boot.test.context.SpringBootTestContextBootstrapper -- Found @SpringBootConfiguration com.taskflow.TaskflowApiApplication fo
<shellId: 0 completed with exit code 0>

[cost: 3% used · $0.29 left]
```

</details>


---

<sub>1m 34s</sub>

### Copilot

Añadí el caso faltante: `GET /projects/{id}/summary` sin token devuelve 401, cubierto por `ProjectSummarySecurityControllerTest.getResumen_sinToken_devuelve401`. La suite `mvn -q test` pasó.

---

<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>
