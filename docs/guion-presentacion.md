# Guion de presentación: SocioClub

Grupo N.º 5. Taller de Construcción de Software, Universidad Siglo 21.

Formato: sin diapositivas. Se muestra el proyecto funcionando y la base de datos, y cada integrante habla unos 2 a 3 minutos sobre su tema. Duración total estimada: 15 minutos.

| # | Tema | Integrante | Tiempo |
|---|---|---|---|
| 1 | Introducción y arquitectura | Manuela Marin | 2-3 min |
| 2 | Base de datos | Paula Gimenez | 2 min |
| 3 | Backend: Spring Boot y Java | Naim Corujo | 3 min |
| 4 | API REST | Demian Giaiprone | 2-3 min |
| 5 | Frontend: sitio público y app "Mi Club" | Santiago Perez | 3 min |
| 6 | Pruebas, conclusiones e IA | Benjamín Armitano Carol | 2-3 min |

## Preparación antes de empezar

Dejar todo corriendo antes de que arranque la presentación, para no perder tiempo en vivo:

1. Base de datos: `cd backend && docker compose up -d` (MySQL en el puerto 3306).
2. Backend: `cd backend && mvn spring-boot:run` (puerto 8080). Al arrancar recrea las tablas y carga los datos de prueba.
3. App React: `cd app-socios && npm start` (puerto 3000).
4. Sitio público: abrir `sitio-publico/index.html` en el navegador.
5. Postman: importar `backend/postman/SocioClub.postman_collection.json`.
6. Pestañas abiertas y en este orden: README del repositorio, cliente MySQL, el IDE con el backend, Postman, sitio público, app React (`http://localhost:3000`) y backoffice (`http://localhost:8080/actividades`).

Datos de prueba a mano (todos existen en la base inicial):

| Caso | Socio | DNI | Actividad |
|---|---|---|---|
| Inscripción exitosa | Mateo Gómez | 40111001 | Fútbol infantil |
| Sin cupo (RN1) | Sabrina Quiroga | 39333015 | Yoga (15 de 15) |
| Edad fuera de rango (RN3) | Tomás Acosta | 40111005 | Vóley mixto |
| Moroso (RN4) | Nicolás Peralta | 37333008 | Fútbol infantil |
| Máximo de 3 (RN5) | Laura Fernández | 28333001 | Vóley mixto |

---

## 1. Introducción y arquitectura (Manuela)

**Objetivo:** que el público entienda qué es el sistema y cómo encajan sus partes, en 2 o 3 minutos.

| Momento | Qué mostrar | Qué decir |
|---|---|---|
| 0:00 | README del repositorio, título y tabla de integrantes | "Somos el grupo 5. Les presentamos SocioClub, un sistema web para gestionar socios, actividades e inscripciones del Club Social y Deportivo Los Algarrobos, de Córdoba." |
| 0:30 | Tabla "Estructura del repositorio" | "El sistema tiene tres caras. Una es el sitio público, para el vecino que quiere conocer el club. Otra es el backoffice, para la secretaría que administra los datos. La tercera es la app React "Mi Club", para que el socio gestione sus actividades desde el celular." |
| 1:15 | Diagrama de arquitectura del README | "Las tres caras comparten un solo backend Spring Boot y una sola base de datos MySQL. El sitio público es estático y no se conecta al backend. El backoffice y la app sí." |
| 2:00 | Señalar en el diagrama la capa de servicio compartida | "Lo importante es que el backoffice y la app usan la misma capa de servicio, así que una inscripción se valida igual venga de la secretaría o del socio." |
| 2:30 | Terminal con `docker compose up` ya corriendo | "Para levantar todo usamos Docker para la base de datos y Maven para el backend. Ahora Paula nos cuenta cómo está armada la base." |

**Si preguntan:** el sitio público no usa el backend porque el enunciado define la Parte A como estática, con el catálogo en JavaScript y la validación solo en el cliente.

---

## 2. Base de datos (Paula)

**Objetivo:** explicar el modelo de datos con tres tablas y por qué `inscripcion` es una tabla propia.

| Momento | Qué mostrar | Qué decir |
|---|---|---|
| 0:00 | Cliente MySQL conectado a la base `socioclub`, comando `SHOW TABLES;` | "La base se llama socioclub y tiene tres tablas: socio, actividad e inscripcion." |
| 0:20 | `SELECT * FROM socio LIMIT 5;` | "Socio guarda el DNI, que es único, el nombre, la fecha de nacimiento y el estado de la cuota, que puede ser al día o moroso. La fecha de nacimiento sirve para calcular la edad, y el estado de cuota para saber si puede inscribirse." |
| 0:50 | `SELECT nombre, edad_minima, edad_maxima, cupo_maximo, cuota_mensual FROM actividad;` | "Actividad tiene el rango de edad permitido, el cupo máximo y la cuota mensual. Cargamos 8 actividades y 24 socios de prueba." |
| 1:10 | `SELECT * FROM inscripcion LIMIT 5;` | "Un socio puede estar en muchas actividades y una actividad tiene muchos socios. Esa relación de muchos a muchos se resuelve con la tabla inscripcion, que además tiene datos propios: la fecha y el estado." |
| 1:35 | Mostrar una fila con estado `BAJA` | "La baja es lógica: no borramos la fila, la pasamos a estado BAJA. Así queda el historial." |
| 1:50 | `SELECT a.nombre, a.cupo_maximo - COUNT(i.id) AS disponibles FROM actividad a LEFT JOIN inscripcion i ON i.actividad_id = a.id AND i.estado = 'ACTIVA' GROUP BY a.id;` | "El cupo disponible no es una columna, se calcula: cupo máximo menos las inscripciones activas. Yoga está llena a propósito para poder demostrar la regla de cupo." |

**Si preguntan:**
- ¿Por qué `inscripcion` es entidad y no una tabla intermedia común? Porque tiene atributos propios (fecha y estado).
- ¿Quién crea las tablas? La aplicación al arrancar (`ddl-auto=create`) y también existe el script `database/socioclub.sql`. Cada arranque recrea las tablas.

---

## 3. Backend: Spring Boot y Java (Naim)

**Objetivo:** mostrar la organización en capas, dónde viven las reglas de negocio y dos decisiones técnicas.

| Momento | Qué mostrar | Qué decir |
|---|---|---|
| 0:00 | IDE con el árbol de paquetes `ar.edu.siglo21.socioclub` | "El backend es un proyecto Spring Boot con Java 17, organizado en capas. `model` tiene las entidades JPA, `repository` accede a la base con Spring Data, `service` tiene las reglas de negocio, y `controller` y `api` son las puertas de entrada." |
| 0:35 | Abrir `controller/InscripcionController` y `api/InscripcionRestController` uno al lado del otro | "Tenemos dos entradas al mismo caso de uso: los controladores MVC con Thymeleaf para la secretaría y los controladores REST para la app. Ninguno tiene lógica: solo adaptan el formato y llaman al servicio." |
| 1:10 | Abrir `service/InscripcionService`, método `inscribir` | "Acá viven las cinco reglas: el socio no puede estar moroso, no puede estar ya inscripto, tiene un máximo de tres actividades, su edad debe estar en el rango y la actividad debe tener cupo. Si una falla, se lanza una excepción y la transacción se revierte." |
| 1:50 | Señalar el orden de las reglas y `@Transactional` | "Las evaluamos en ese orden a propósito: primero las baratas que solo dependen del socio, y al final la que cuenta las inscripciones de la actividad." |
| 2:10 | Abrir la carpeta `dto` | "Devolvemos DTOs y no las entidades. Socio e Inscripcion se apuntan entre sí, y serializar la entidad producía un bucle infinito. Los DTOs cortan el ciclo y fijan el contrato del JSON." |
| 2:30 | Abrir `config/ClockConfig` y la parte del servicio que calcula la edad | "La fecha de hoy sale de un `Clock` inyectado. Así en las pruebas podemos fijar el día y probar casos de borde, como alguien que cumple años mañana." |
| 2:50 | Abrir `ApiExceptionHandler` | "Y este manejador traduce las excepciones a códigos HTTP: 409 si se rompe una regla, 404 si no existe el recurso y 400 si los datos son inválidos. Ahora Demian lo muestra funcionando." |

**Si preguntan:**
- ¿Por qué las reglas están en el servicio? Porque el backoffice y la API son dos entradas al mismo caso de uso. Si estuvieran en un controlador habría que duplicarlas y con el tiempo divergirían. Además el servicio se prueba con Mockito sin levantar Spring ni la base.
- ¿Qué limitación tiene el cupo? El control cuenta y luego inserta, así que no es seguro ante concurrencia: dos pedidos simultáneos por el último lugar podrían pasar ambos. En producción se usaría un bloqueo pesimista sobre la actividad o una restricción en la base.
- ¿Por qué relaciones LAZY y `open-in-view=false`? Para evitar consultas ocultas desde la vista. Las consultas que necesitan socio o actividad los traen de forma explícita con `join fetch` o `@EntityGraph`.

---

## 4. API REST (Demian)

**Objetivo:** mostrar 5 requests en Postman (carpeta DEMO de la colección `SocioClub-Demo`), unos 30 segundos cada uno.

| Momento | Qué mostrar | Qué decir |
|---|---|---|
| 0:00 | Postman, colección `SocioClub - Demo presentación`, carpeta DEMO | "La API tiene tres recursos: actividades, socios e inscripciones. Armamos una colección de Postman con casos exitosos y de error. Les muestro cinco pedidos." |
| 0:20 | Request 1: `GET /api/socios/dni/40111001` (200) | "Este es el ingreso de la app: el socio escribe su DNI y la API devuelve sus datos." |
| 0:50 | Request 2: `POST /api/inscripciones` con `{"socioId": 1, "actividadId": 1}` (201) | "Para inscribirse enviamos el id del socio y el de la actividad. Responde 201, creado, con la inscripción en estado ACTIVA." |
| 1:20 | Request 3: repetir el mismo POST (409, RN2) | "Si repito el pedido, la API responde 409, conflicto, con el mensaje 'El socio ya está inscripto en esta actividad' y el código de regla RN2." |
| 1:50 | Request 4: Sabrina en Yoga (409, RN1) | "Y acá otra regla: Yoga está llena, así que responde 409 por falta de cupo. Las cinco reglas de negocio responden con este mismo formato." |
| 2:15 | Request 5: `PUT /api/inscripciones/{id}/baja` (200) | "Para darse de baja usamos este endpoint: es una baja lógica, la inscripción pasa a BAJA y libera el cupo." |
| 2:35 | Pestaña Test Results o el resumen de la colección | "Cada request tiene un test automático que verifica el código esperado." |

**Si preguntan por otras reglas:** la carpeta EXTRA de la colección tiene RN3 (edad), RN4 (moroso), RN5 (máximo de 3), datos incompletos (400) y socio inexistente (404).

**Códigos HTTP a recordar:**

| Código | Cuándo |
|---|---|
| 200 / 201 / 204 | Operación correcta, recurso creado, borrado sin contenido |
| 400 | Datos inválidos o JSON mal formado |
| 404 | El recurso no existe |
| 409 | Se incumplió una regla de negocio |

**Si preguntan:** el 409 devuelve un cuerpo `{"error": "...", "regla": "RN1"}`. La app muestra ese mensaje tal cual, así que no duplica el texto de las reglas.

---

## 5. Frontend: sitio público y app "Mi Club" (Santiago)

**Objetivo:** mostrar las dos interfaces de cara al usuario y hacer la demo en vivo de la inscripción.

| Momento | Qué mostrar | Qué decir |
|---|---|---|
| 0:00 | Sitio público, página de inicio | "El sitio público es para el vecino. Está hecho con HTML5, CSS3 y JavaScript, sin frameworks, y es responsive con tres media queries." |
| 0:30 | Página de actividades: usar los filtros por disciplina y por edad | "El catálogo se genera con JavaScript a partir de una clase `Actividad`. Filtramos por disciplina y por edad." |
| 1:00 | Formulario de preinscripción con un error de validación | "El formulario valida en el cliente y muestra el error junto a cada campo, sin usar alert." |
| 1:20 | App React, pantalla de ingreso con DNI 40111001 | "Ahora la app para el socio. Ingresa con su DNI, sin contraseña, como pedía el enunciado. Está hecha en React con Axios y React Router." |
| 1:50 | Lista de actividades y detalle de Fútbol infantil | "Ve las actividades con su cupo. Si el cupo es cero, muestra 'Sin cupo' y deshabilita el botón." |
| 2:15 | Tocar "Inscribirme" | "Me inscribo y aparece 'Inscripción realizada'. El cupo se actualiza." |
| 2:30 | "Mis actividades" y el resumen de cuota | "En Mis actividades vemos la inscripción y la cuota mensual estimada, con 10 % de descuento por dos actividades y 15 % por tres." |
| 2:45 | Intentar inscribirse otra vez, o entrar con Nicolás Peralta (DNI 37333008) | "Y si el socio es moroso, la app muestra el mensaje que devuelve el backend: 'Debe regularizar su cuota en secretaría'." |

**Si preguntan:**
- ¿Cómo comparten el socio las pantallas? Con Context de React (`ContextoSocio`). Las rutas protegidas redirigen al ingreso si no hay socio, y la sesión se guarda en `sessionStorage` para sobrevivir al refresco.
- ¿Hay autenticación real? No, el ingreso es solo por DNI. Es una limitación conocida y documentada.

---

## 6. Pruebas, conclusiones e IA (Benjamín)

**Objetivo:** mostrar cómo se verificó el sistema y cerrar con lo aprendido y el uso responsable de la IA.

| Momento | Qué mostrar | Qué decir |
|---|---|---|
| 0:00 | Terminal con `mvn test` terminando en verde | "Probamos el sistema en varios niveles. El backend tiene 78 pruebas automáticas con JUnit, Mockito y MockMvc, y usa H2 en memoria solo para las pruebas." |
| 0:30 | Tabla de resultados de la sección 6.2 del informe | "El sitio público tiene 99 pruebas con Jest y la app React tiene 22 con React Testing Library. La colección de Postman tiene 26 requests y 38 aserciones, sin fallas." |
| 1:00 | Tabla de casos de sistema (sección 6.1) | "Además hicimos seis casos de sistema a mano contra MySQL, backend y app reales: una inscripción exitosa y un caso por cada regla de negocio. Elegimos los datos para que cada caso fallara por la regla que queríamos demostrar." |
| 1:40 | Sección 8.1 del informe | "Aprendimos varias cosas. Centralizar las reglas en un solo servicio evitó duplicar código. Los DTOs resolvieron el ciclo del JSON. Y el desarrollo guiado por pruebas encontró errores reales, como un mensaje de éxito viejo que quedaba visible junto al error de una inscripción repetida." |
| 2:10 | Sección 8.2, limitaciones | "También dejamos documentado lo que no resolvimos: el cupo no es seguro ante concurrencia, no hay autenticación real y la base se recrea en cada arranque. Preferimos decirlo antes que ocultarlo." |
| 2:30 | Sección 9, bitácora de IA | "Usamos IA como herramienta durante el desarrollo y llevamos una bitácora de qué le pedimos, qué devolvió, qué estaba mal y qué cambiamos. Cada integrante puede defender lo que está escrito ahí." |
| 2:50 | Cierre | "Eso fue SocioClub. Quedamos a disposición para preguntas." |

**Antes de presentar:** completar la reflexión del grupo (sección 8.3 del informe) y sumar acá una o dos frases propias del equipo.

---

## Consejos para todos

- Hablar por encima: cada uno cuenta su parte con sus palabras, sin leer este guion textualmente.
- Cada integrante debe saber cuál es el paso siguiente y dar el pase con una frase ("ahora Paula nos cuenta...").
- Si algo falla en vivo, seguir explicando con el código o las capturas de `docs/img/`.
- Tener cada uno su pestaña lista y la sesión de cada herramienta abierta de antemano.
- Si sobra tiempo, el panel de ocupación del backoffice (`/ocupacion`) es un extra vistoso para mostrar.
