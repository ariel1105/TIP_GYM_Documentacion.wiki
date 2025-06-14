## Diagrama de Casos de Uso

<div align="center">
  <img src="https://github.com/user-attachments/assets/0b10fa34-a2a4-4dba-99c8-5b57ce29a6da" alt="Diagrama-casos-de-uso" height="400px">
</div>

> 🟠 Funcionalidades editadas  
> 🟢 Funcionalidades nuevas  
> ⚪ Funcionalidades sin modificación

---

## 🟠 Gestionar Turnos

### Publicar turno

**Actor:** Usuario
**Descripción:** El usuario publica nuevos turnos disponibles.

**Flujo principal:**  
1. El usuario publica nuevos turnos disponibles para una actividad
2. El usuario suscripto a la actividad recibe una notificacion de nuevos turnos disponibles.

---

## 🟠 Gestionar Vouchers

### Adquirir vouchers

**Actor:** Usuario  
**Descripción:** Al confirmar los vouchers se redirige a la aplicacion de Mercado Pago.

**Flujo principal:**  
1. El usuario confirma los voucher a adquirir
2. El usuario realiza el pago desde la aplicacion de Mercado Pago

**Excepciones:**  
- Si la solicitud para obtener vouchers falla, se muestra un mensaje de error.

---

## 🟠 Gestionar Actividades

### Suscribirse a notificacion de actividades

**Actor:** Usuario  
**Descripción:** El usuario se suscribe a una actividad para recibir notificaciones cuando hay turnos nuevos de esa actividad.

**Flujo principal:**  
1. El usuario ingresa a la pantalla de actividades.
2. Desde la vista "Lista": el usuario presiona la campanita para suscribirse.
Desde la vista "Semanal": el usuario presiona una de las actividades y luego presiona la campanita para suscribirse.

---