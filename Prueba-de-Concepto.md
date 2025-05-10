## Diagrama de Casos de Uso

<div align="center">
  <img src="https://github.com/user-attachments/assets/59956e54-9078-4f1b-8a68-1fbaa5d9482e" alt="Diagrama-casos-de-uso" height="500px">
</div>

> 🟠 Funcionalidades editadas
> 🟢 Funcionalidades nuevas
> ⚪ Funcionalidades sin modificacion

---

## Casos de Uso

### 🟢 Ver actividades disponibles

**Actor:** Usuario  
**Descripción:** El usuario puede ver una lista de actividades ofrecidas por el gimnasio (por ejemplo: yoga, spinning, musculación).  
**Flujo principal:**
1. Usuario entra a la pantalla de Actividades desde la home.
2. La app solicita las actividades al backend.
3. Se renderiza una lista con las actividades disponibles.

---

### 🟢 Seleccionar actividad

**Actor:** Usuario  
**Descripción:** El usuario selecciona una actividad y accede a su calendario de horarios disponibles.  
**Flujo principal:**
1. Usuario toca una actividad.
2. El sistema muestra un calendario con horarios disponibles.

---

### 🟢 Seleccionar días y horarios

**Actor:** Usuario  
**Descripción:** Permite seleccionar días específicos o repetir horarios (por ejemplo: todos los martes).  
**Flujo principal:**
1. Usuario selecciona uno o más días y horarios.
2. Se guarda la selección para confirmar la reserva.

---

### 🟢 Reservar actividad

**Actor:** Usuario  
**Descripción:** Confirma la reserva de la actividad para los días seleccionados.  
**Flujo principal:**
1. Usuario confirma la reserva.
2. Se registra en la base de datos.
3. Se muestra un mensaje de éxito.

---

### 🟢 Ver inscripciones

**Actor:** Usuario  
**Descripción:** Desde su perfil, el usuario puede ver en un calendario semanal las actividades que tiene reservadas.  
**Flujo principal:**
1. Usuario entra a su perfil > inscripciones.
2. Se consulta al backend por sus reservas.
3. Se renderiza el calendario con sus inscripciones.

---