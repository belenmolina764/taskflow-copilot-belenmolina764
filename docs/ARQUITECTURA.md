# Arquitectura de TaskFlow

Esta guía presenta la estructura de la API y sigue una petición real para que puedas ubicar cada responsabilidad antes de cambiar el código. La aplicación arranca desde `TaskflowApiApplication`, en `src/main/java/com/taskflow/TaskflowApiApplication.java`, y organiza el código bajo `com.taskflow`.

## Capas y paquetes

El recorrido habitual es **HTTP → servicio → repositorio → JPA/base de datos**. Las entidades del modelo representan el dominio y pueden aplicar sus propias reglas; los DTOs definen el contrato público de la API.

| Paquete | Responsabilidad |
| --- | --- |
| `com.taskflow.controller` | Endpoints HTTP y conversión entre parámetros HTTP y llamadas a servicios. Incluye `TaskController`, `ProjectController` y `AuthController`. |
| `com.taskflow.service` | Casos de uso y coordinación de repositorios y modelo. Por ejemplo, `TaskService`, `ProjectService` y `AuthService`. |
| `com.taskflow.repository` | Interfaces de Spring Data JPA, como `TaskRepository`, `ProjectRepository` y `UserRepository`; sus operaciones CRUD se implementan como proxies de Spring. |
| `com.taskflow.model` | Entidades y tipos del dominio: `Task`, `Project`, `User`, `TaskStatus`, `Priority` y `Role`. `Task` contiene comportamiento además de persistencia. |
| `com.taskflow.dto` y `com.taskflow.dto.auth` | Contratos de entrada y salida, principalmente records. Incluye `TaskRequest` y `TaskResponse`; no se exponen entidades JPA directamente. |
| `com.taskflow.mapper` | Conversión manual entre DTOs y entidades. `TaskMapper` también dirige la creación de tareas a la fábrica del dominio. |
| `com.taskflow.security` | Validación de JWT y controles de autorización específicos, a través de `JwtAuthenticationFilter`, `JwtService` y `ProjectSecurity`. |
| `com.taskflow.config` | Configuración de Spring y componentes de arranque, como `SecurityConfig` y `DataSeeder`. |
| `com.taskflow.advice` y `com.taskflow.exception` | Traducción centralizada de excepciones a respuestas HTTP y excepciones de dominio, como `GlobalExceptionHandler` y `TaskValidationException`. |

La configuración de base de datos y de la aplicación está en `src/main/resources/application.yml`; el perfil de pruebas está en `src/main/resources/application-test.yml`. Los recursos de la interfaz web se sirven desde `src/main/resources/static`.

## Recorrido de `POST /projects/{projectId}/tasks`

1. **Seguridad antes del controlador.** Spring Security evalúa la petición en `SecurityConfig`, configurado en `src/main/java/com/taskflow/config/SecurityConfig.java`. La ruta no es pública, así que requiere autenticación. `JwtAuthenticationFilter`, en `src/main/java/com/taskflow/security/JwtAuthenticationFilter.java`, lee `Authorization: Bearer <token>`. `JwtService`, en `src/main/java/com/taskflow/security/JwtService.java`, verifica firma y expiración y extrae el usuario; `JpaUserDetailsService`, en `src/main/java/com/taskflow/service/JpaUserDetailsService.java`, carga sus datos y authorities. Si el token es válido, el filtro deja la autenticación en el contexto de Spring Security para que la petición continúe.
2. **Validación y búsqueda del proyecto.** `TaskController.createTask`, en `src/main/java/com/taskflow/controller/TaskController.java`, recibe `projectId` y el cuerpo como `TaskRequest`, en `src/main/java/com/taskflow/dto/TaskRequest.java`. `@Valid` aplica las restricciones del contrato —por ejemplo, título de 3 a 120 caracteres y prioridad obligatoria—. El controlador comprueba que el proyecto exista con `ProjectService.buscarPorId`; si no existe, lanza `ProjectNotFoundException` y la respuesta será 404.
3. **Conversión a entidad.** Una vez comprobado el proyecto, `TaskController.createTask` delega en `TaskService.crear`, de `src/main/java/com/taskflow/service/TaskService.java`, pasando el DTO y el `projectId` de la ruta. `TaskService.crear` convierte el DTO a entidad con `TaskMapper.aEntidadNueva`, en `src/main/java/com/taskflow/mapper/TaskMapper.java`, que invoca `Task.crear`. La tarea nueva empieza con estado `TODO` y sin id asignado.
4. **Reglas del dominio.** `Task.crear` valida las reglas de creación: título válido, proyecto asociado y fecha límite no anterior a hoy. Las invariantes y el comportamiento del estado viven en `Task`, en `src/main/java/com/taskflow/model/Task.java`; por ejemplo, pasar a `DONE` requiere responsable. El DTO valida la forma de la petición, pero las reglas de negocio no deben duplicarse en el controlador.
5. **Persistencia.** `TaskService.crear` guarda la entidad mediante `TaskRepository.save`, cuya interfaz está en `src/main/java/com/taskflow/repository/TaskRepository.java`. Spring Data JPA delega la persistencia a Hibernate: `Task`, mapeada a la tabla `tasks`, se inserta en la base de datos y esta genera el id. El campo `projectId` se persiste como `project_id`; los enums se guardan como texto.
6. **Respuesta.** `TaskController.createTask` recibe la entidad guardada, construye `201 Created` con `Location` apuntando a `/tasks/{id}` y devuelve `TaskMapper.aResponse(creada)` como cuerpo `TaskResponse`. Si la validación del cuerpo o del dominio falla, `GlobalExceptionHandler` produce una respuesta 400 uniforme; las excepciones de recurso inexistente se traducen a 404.

## Reglas de negocio y seguridad

Las reglas propias de una tarea pertenecen a `Task`: la fábrica `Task.crear` define cómo nace y `setStatus` protege las transiciones. `TaskService` coordina operaciones y traducciones entre capas, pero no sustituye al modelo. Las restricciones de formato que pertenecen al contrato HTTP se expresan en los DTOs, como `TaskRequest`.

La autenticación es **sin estado**: el servidor no conserva una sesión y cada llamada protegida debe incluir su JWT en la cabecera `Authorization`. El cliente obtiene un token con `POST /auth/login`; `AuthController` delega en `AuthService`, que autentica las credenciales y usa `JwtService` para emitir el token. Las contraseñas se guardan con BCrypt, no en texto plano. En cada petición, el filtro vuelve a verificar el token y carga las authorities del usuario desde la base de datos.

`SecurityConfig` permite sin token las rutas de autenticación, documentación, información del servicio, consola H2 y recursos estáticos; el resto exige usuario autenticado. La ausencia de credenciales o un JWT inválido da 401. Una operación que un usuario autenticado no puede realizar da 403. La regla de autorización basada en propietario se aplica al borrado de proyectos mediante `@PreAuthorize` y `ProjectSecurity`; la creación de tareas requiere autenticación, pero no tiene una regla adicional de rol o propietario.

## Organización de los tests

Los tests están bajo `src/test/java/com/taskflow`, separados por nivel:

- **Unitarios (`unit`)**: prueban lógica sin levantar Spring y usan Mockito para aislar colaboradores. `TaskServiceTest`, en `src/test/java/com/taskflow/unit/TaskServiceTest.java`, prueba la orquestación del servicio; `TaskValidationTest`, en `src/test/java/com/taskflow/unit/TaskValidationTest.java`, cubre reglas del dominio.
- **Slices (`slice`)**: prueban una capa concreta. `TaskControllerTest`, en `src/test/java/com/taskflow/slice/TaskControllerTest.java`, usa `@WebMvcTest` y servicios simulados, sin base de datos ni filtros de seguridad reales. `TaskRepositoryTest`, en `src/test/java/com/taskflow/slice/TaskRepositoryTest.java`, usa `@DataJpaTest` con una base H2 aislada para el mapeo y las consultas JPA.
- **Integración (`integration`)**: `@SpringBootTest` levanta el contexto completo y usa el perfil H2 de pruebas. `FlujoCompletoE2ETest`, en `src/test/java/com/taskflow/integration/FlujoCompletoE2ETest.java`, recorre autenticación y operaciones de extremo a extremo; `SecurityRulesTest`, en `src/test/java/com/taskflow/integration/SecurityRulesTest.java`, comprueba el comportamiento de seguridad con JWT reales.
- **Integración opcional con PostgreSQL**: `TaskRepositoryPostgresIT`, en `src/test/java/com/taskflow/integration/TaskRepositoryPostgresIT.java`, ejecuta pruebas de repositorio con Testcontainers. Es la excepción a la corrida normal: requiere Docker y se activa con `mvn test -Ddocker.tests=true`.

La suite habitual se ejecuta con `mvn -q test`. Los tests `*IT.java` de Testcontainers no forman parte de esa ejecución por defecto.

La fábrica `Task.crear` valida que la fecha límite no sea anterior a hoy.
