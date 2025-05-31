## Diagrama de Casos de Uso

<div align="center">
  <img src="https://github.com/user-attachments/assets/2d01d754-a114-4853-8362-1583f39c9a8f" alt="Diagrama-casos-de-uso" height="400px">
</div>

> 🟠 Funcionalidades editadas  
> 🟢 Funcionalidades nuevas  
> ⚪ Funcionalidades sin modificación

---

## 🟢 Gestionar Vouchers

### Adquirir vouchers

**Actor:** Usuario  
**Descripción:** El usuario puede seleccionar cuántos vouchers desea adquirir por actividad. Una vez confirmados, quedan disponibles para su uso inmediato.

**Flujo principal:**  
1. El usuario ingresa a la pantalla de **Vouchers** desde la Home.  
2. Visualiza todas las actividades disponibles.  
3. Selecciona la cantidad de vouchers deseada para cada una.  
4. Presiona el botón **"Confirmar"**.  
5. Si no está logueado, se muestra un modal solicitando inicio de sesión.  
6. Si está logueado, se realiza la adquisición y se muestra un modal de éxito.  
7. El usuario puede acceder directamente a **"Mis vouchers"** desde el modal.

**Excepciones:**  
- Si la solicitud para obtener vouchers falla, se muestra un mensaje de error y la pantalla no se renderiza.

---

### Ver mis vouchers

**Actor:** Usuario  
**Descripción:** Desde la sección **"Mis vouchers"**, el usuario puede ver todos los vouchers adquiridos, agrupados por actividad, fecha y motivo de adquisición.

**Flujo principal:**  
1. El usuario accede a **Mis vouchers** desde su perfil.  
2. El sistema muestra una lista agrupada de vouchers adquiridos.  
3. Cada voucher muestra:  
   - Actividad  
   - Fecha de adquisición  
   - Motivo de adquisición (compra o cancelación de turno)  
   - Cantidad de clases restantes  
4. Al presionar sobre un voucher, se abre un modal para confirmar su uso.

---

### Usar voucher

**Actor:** Usuario  
**Descripción:** El usuario puede usar un voucher para reservar una actividad. Si posee un voucher válido, se redirige a la pantalla de reservas.

**Flujo principal:**  
1. El usuario accede a **Mis vouchers**.  
2. Selecciona un voucher específico.  
3. Se muestra un modal preguntando si desea usar el voucher.  
4. Al confirmar, el sistema redirige a la pantalla de reservas de la actividad correspondiente.

---

## 🟠 Gestionar Turnos

### Reservar actividad

**Actor:** Usuario  
**Descripción:** Confirma la reserva de una actividad para los días seleccionados, utilizando vouchers disponibles.

**Flujo principal:**  
1. El usuario accede a la lista de actividades.  
2. Selecciona una actividad para verla en detalle.  
3. Si tiene vouchers disponibles, puede seleccionar días y confirmar la reserva.  
4. Al confirmar:  
   - Se descuentan los vouchers correspondientes.  
   - Se registra la reserva en la base de datos.  
5. Se muestra un mensaje de éxito: **"¡Ya tenés tu turno reservado!"**, con opciones:  
   - **Cerrar:** Cierra el mensaje.  
   - **Ver inscripción:** Redirige a la página de inscripciones.

**Excepciones:**  
- Si el usuario no está logueado, al intentar reservar se muestra un alert:  
  **"Debes loguearte para realizar esta acción"**  
  - **Cancelar:** Cierra el alert.  
  - **Loguearme:** Redirige al login.  
- Si no tiene vouchers disponibles, se muestra el mensaje:  
  **"No tenés vouchers disponibles para esta actividad."**

---

### Seleccionar turno en calendario semanal

**Actor:** Usuario  
**Descripción:** El usuario selecciona un turno desde el calendario semanal.

**Flujo principal:**  
1. El usuario toca una actividad en el calendario semanal.  
2. Se muestra un alert:  
   **"¿Querés inscribirte?"**, con la info del turno (nombre, fecha, hora) y dos opciones:  
   - **Cancelar:** Cierra el alert.  
   - **Confirmar:**  
     - Si el usuario está logueado y tiene vouchers:  
       - Se registra la inscripción.  
       - Se descuenta el voucher.  
       - Se muestra alert de éxito con opciones:  
         - **Cerrar**  
         - **Ver inscripción**  
     - Si no tiene vouchers:  
       - Se muestra el mensaje:  
         **"No tenés vouchers disponibles para esta actividad."**

**Excepciones:**  
- Si no está logueado y presiona "Confirmar":  
  - **"Debes loguearte para realizar esta acción"**  
  - **Cancelar / Loguearme**  
- Si falla la carga de turnos semanales, se muestra un mensaje de error y no se renderiza la pantalla.

---

### Cancelar un turno

**Actor:** Usuario  
**Descripción:** Desde la sección **Inscripciones**, el usuario puede cancelar un turno previamente reservado. Al cancelar, se genera automáticamente un voucher con las clases restantes.

**Flujo principal:**  
1. El usuario accede a su perfil y entra en **Inscripciones**.  
2. Se solicitan las reservas al backend.  
3. Se muestra el calendario con los turnos registrados.  
4. El usuario selecciona un turno específico.  
5. Se abre un modal con la información del turno.  
6. El modal ofrece las opciones: **"Cancelar turno"** y **"Cerrar"**.  
7. Si cancela:  
   - Se envía la solicitud al backend.  
   - Si es exitosa:  
     - Se actualiza el estado global (el turno se remueve).  
     - Se agrega el nuevo voucher devuelto por el backend.  
     - Se muestra un modal con datos del voucher: actividad, clases restantes, fecha de adquisición.  
8. Si selecciona **"Cerrar"**, no se realizan cambios.

**Excepciones:**  
- Si la solicitud al backend falla al obtener inscripciones o al cancelar, se muestra un mensaje de error y no se actualiza la interfaz.

---
