## Diagrama de Casos de Uso

<div align="center">
  <img src="https://github.com/user-attachments/assets/0109ae72-3064-4896-b464-acbf4de5fe6c" alt="Diagrama-casos-de-uso" height="400px">
</div>

> 🟠 Funcionalidades editadas
> 🟢 Funcionalidades nuevas
> ⚪ Funcionalidades sin modificacion

---

## 🟠 Explorar actividades

- ### Ver actividades disponibles

**Actor:** Usuario  
**Descripción:** El usuario puede ver las actividades ofrecidas por el gimnasio, ya sea en formato de lista o en un calendario semanal.  

**Flujo principal:**  
1. El usuario ingresa a la pantalla de **Actividades** desde la Home.  
2. La app solicita las actividades al backend.  
3. Se renderiza una lista con las actividades disponibles.  
4. El usuario puede alternar entre la vista en **Lista** o en **Vista semanal** mediante un toggle.  
5. En la vista **Lista**, el usuario puede ver las actividades disponibles por nombre 
6. En la vista **Vista semanal**, se muestran las actividades organizadas por día y hora.  

**Excepciones:**  
- Si la solicitud para obtener actividades falla, se muestra un mensaje de error y la pantalla no se renderiza.  
- Si no hay turnos disponibles para una actividad, que se selecciona desde la vista de Lista, se muestra un alert con el mensaje: **No hay turnos disponibles para esta actividad**

---

## 🟠 Gestionar turnos

- ### Reservar actividad

**Actor:** Usuario  
**Descripción:** Confirma la reserva de la actividad para los días seleccionados.  
**Flujo principal:**
1. Usuario confirma la reserva desde la vista de Lista de actividades.
2. Se registra en la base de datos.
3. Se muestra un mensaje de éxito.
**Excepciones:**  
- Si el usuario no está logueado y selecciona un turno para inscribirse, se muestra un alert con el mensaje: **"Debes loguearte para realizar esta accion"** y dos opciones:  
  - **Cancelar:** Cierra el alert y permite seguir navegando.  
  - **Loguearme:** Redirige al usuario a la pantalla de Login.  

- ### Seleccionar turno en calendario semanal

**Actor:** Usuario  
**Descripción:** El usuario selecciona un turno en el calendario semanal
**Flujo principal:**
1. Usuario toca una actividad del calendario semanal
2. se muestra un alert con el mensaje: **"¿Querés inscribirte?"**, incluyendo la información del turno (nombre, fecha, hora) y dos opciones:  
   - **Cancelar:** Cierra el alert y permite seguir navegando.  
   - **Confirmar:** Si el usuario está logueado, muestra otro alert con el mensaje: **"¡Ya tenes tu turno reservado!"** y dos opciones:  
     - **Cerrar:** Cierra el alert.  
     - **Ver inscripcion:** Redirige al usuario a la página de inscripciones.  

**Excepciones:**  
- Si el usuario no está logueado y presiona el boton "Confirmar", se muestra un alert con el mensaje: **"Debes loguearte para realizar esta accion"** y dos opciones:  
  - **Cancelar:** Cierra el alert y permite seguir navegando.  
  - **Loguearme:** Redirige al usuario a la pantalla de Login.  
- Si la solicitud para obtener turnos semanales falla, se muestra un mensaje de error y la pantalla no se renderiza.  

- ### Cancelar un turno

**Actor:** Usuario  
**Descripción:** El usuario puede cancelar un turno previamente reservado, por ejemplo, si ya no puede asistir desde la página de sus inscripciones.  

**Flujo principal:**  
1. El usuario ingresa a su perfil y selecciona la sección de **Inscripciones**.  
2. Se envía una solicitud al backend para obtener todas las reservas del usuario.  
3. Se renderiza el calendario con las inscripciones del usuario, mostrando los turnos registrados.  
4. El usuario selecciona un turno específico presionando sobre el evento correspondiente en el calendario.  
5. Se muestra un modal con la información del turno, incluyendo actividad, fecha y hora.  
6. El modal presenta dos opciones: **"Cancelar turno"** y **"Cerrar"**.  
7. Si el usuario selecciona **"Cancelar turno"**, se envía una solicitud al backend para anular la inscripción del turno.  
8. El backend procesa la solicitud y, si es exitosa, se actualiza la lista de inscripciones del usuario y se cierra el modal.  
9. Si el usuario selecciona **"Cerrar"**, el modal se cierra sin realizar cambios.  

**Excepciones:**  
- Si la solicitud al backend para obtener inscripciones falla, se muestra un mensaje de error y el calendario no se renderiza.  
- Si la solicitud para cancelar el turno falla (por ejemplo, por problemas de conexión o permisos), se muestra un mensaje de error en el modal.  

---

## 🟢 Autenticacion

- ### Registrar un usuario

**Actor:** Usuario  
**Descripción:** El usuario puede registrarse creando una nueva cuenta ingresando su nombre, username y password.  

**Flujo principal:**  
1. El usuario ingresa a la página de **Registro**.  
2. Completa los campos obligatorios:  
   - **Nombre:** Cualquier combinación de caracteres.  
   - **Username:** Debe ser único y solo puede contener letras, números y guiones bajos (`_`).  
   - **Password:** Debe tener más de 6 caracteres.  
3. El usuario hace clic en el botón **Registrarse**.  
4. Se envían los datos al backend para crear la cuenta.  

**Excepciones:**  
- Si los datos son válidos, el usuario es registrado y redirigido a la **Home**.  
- Si el **username** ya está en uso, se muestra un mensaje de error.  
- Si alguno de los campos no cumple con las validaciones, se muestra un mensaje de error.  

**Flujo alternativo:**  
- Si el usuario ya tiene una cuenta, puede hacer clic en **Iniciar sesión** para ser redirigido a la pantalla de Login.  

- ### Iniciar sesión

**Actor:** Usuario  
**Descripción:** El usuario puede iniciar sesión ingresando su username y password.  

**Flujo principal:**  
1. El usuario ingresa a la página de **Login**.  
2. Completa los campos obligatorios:  
   - **Username:** Debe coincidir con un usuario registrado.  
   - **Password:** Debe coincidir con la contraseña registrada.  
3. El usuario hace clic en el botón **Iniciar sesión**.  
4. Se envían los datos al backend para autenticación.  
5. Si las credenciales son correctas, el usuario es autenticado y redirigido a la **Home**.  

**Excepciones:**  
- Si el **username** o la **password** no son correctos, se muestra un mensaje de error.  

**Flujo alternativo:**  
- Si el usuario no tiene una cuenta, puede hacer clic en **Registrarse** para ser redirigido a la pantalla de Registro.  
- Si el usuario no desea iniciar sesión, puede hacer clic en **Continuar sin cuenta**, accediendo a la Home sin autenticación.  

- ### Cerrar sesión

**Actor:** Usuario  
**Descripción:** El usuario puede cerrar sesión desde su perfil, volviendo a la página de inicio sin estar autenticado.  

**Flujo principal:**  
1. El usuario ingresa a su **Perfil**.  
2. Presiona el botón **Cerrar sesión**.  
3. Se redirige a la pantalla inicial de Login

---

## 🟢 Personalizar interfaz

- ### Alternar modo claro/oscuro

**Actor:** Usuario  
**Descripción:**  
El usuario puede alternar entre el modo claro y oscuro para ajustar la apariencia de la aplicación según su preferencia.  

**Flujo principal:**  
1. El usuario ingresa a cualquier pantalla de la aplicación.  
2. En la parte superior de la pantalla, el usuario encuentra el toggle para alternar entre **modo claro** y **modo oscuro**.  
3. El usuario toca el toggle para cambiar el modo de visualización.  
4. La interfaz cambia instantáneamente al modo seleccionado.   