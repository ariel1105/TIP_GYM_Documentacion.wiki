## Diagrama de Arquitectura - Visualización de Inscripciones del Usuario

![Diagrama-de-arquitectura](https://github.com/user-attachments/assets/a16cccd7-4dc4-4cb5-a1a0-f3bae15f6165)

Este diagrama describe el flujo técnico completo de cómo se visualizan las inscripciones del usuario dentro de la aplicación. Se separan los componentes del frontend y backend, detallando sus responsabilidades específicas.

---

### 📱 Frontend

#### `Profile.tsx`
Pantalla de perfil del usuario. Muestra su nombre y un botón que redirige a la pantalla de inscripciones (`Enrollments`).

#### `Enrollments.tsx`
Pantalla que carga al ingresar desde el perfil. Llama a `Api.getRegistrations(memberId)` y muestra en un calendario semanal los turnos a los que el usuario está inscripto.

#### `Api.getRegistrations(memberId)`
Función del frontend ubicada en `Api.ts`. Realiza una solicitud HTTP `GET` al endpoint `/member/registrations/{memberId}` para obtener las inscripciones del usuario.

---

### 🧠 Backend

#### `MemberController.getRegistrations(memberId)`
Controlador que maneja la solicitud de obtener las inscripciones del usuario. Llama al `MemberService` y transforma los resultados a objetos `RegistrationDTO`, que incluyen:
- ID del turno
- Nombre de la actividad
- Fecha y hora de conienzo del turno (de momento, se suponen turnos de 1 hora)

#### `MemberService.getMemberRegistrations(memberId)`
Servicio que delega al repositorio `MemberRepository` la consulta de las inscripciones. Se asegura de obtener los datos completos y estructurados correctamente para su presentación en el frontend.

#### `MemberRepository.getMemberRegistrations(memberId)`
Consulta custom con anotación `@Query`, que realiza un `JOIN FETCH` entre las siguientes entidades:
- `Registration`
- `Turn`
- `Activity`

De esta forma se obtiene toda la información necesaria en una única consulta eficiente.

---

### 🔌 Conexión con la Base de Datos (JPA)

`MemberRepository` extiende de `JpaRepository<Member, Long>` y define la consulta `getMemberRegistrations`, que obtiene todas las inscripciones (`Registration`) de un usuario. Usa una query JPQL con `JOIN FETCH` para traer también la información del turno (`Turn`) y la actividad (`Activity`) asociada,.

---

### 🗄️ Base de Datos

Las tablas involucradas en esta operación son:
- **`Registrations`**: representa las inscripciones de los usuarios.
- **`Turn`**: contiene datos del turno como fecha, hora y actividad.
- **`Activity`**: nombre y descripción de la actividad correspondiente.
