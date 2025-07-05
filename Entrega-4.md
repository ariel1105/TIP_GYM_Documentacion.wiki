## Diagrama de Casos de Uso

<div align="center">
  <img src="https://github.com/user-attachments/assets/1d5e88b5-7c40-48af-ba48-899215baba27" alt="Diagrama-casos-de-uso" height="400px">
</div>

> 🟠 Funcionalidades editadas  
> 🟢 Funcionalidades nuevas  
> ⚪ Funcionalidades sin modificación

---

## 🟢 Gestionar Plan Body Building

### Suscribirse a Plan Body Building

- **Actor:** Miembro registrado  
- **Descripción:**  
  El miembro selecciona la cantidad de días por semana que desea entrenar musculación y confirma su suscripción.
  
- **Resultado esperado:**  
  El sistema registra la suscripción con la frecuencia semanal seleccionada y notifica al miembro que la suscripción fue exitosa.

- **Excepcion:**
  Si ya existe una suscripción activa, el sistema informa al miembro que no puede realizar una nueva suscripción hasta que la actual expire.


###  Visualizar Plan Body Building

- **Actor:** Miembro registrado  
- **Descripción:**  
  El miembro puede consultar los detalles de su plan activo de musculación, incluyendo la fecha de inicio, la fecha de vencimiento y la frecuencia semanal contratada.
  
- **Resultado esperado:**  
  El sistema muestra la información vigente y actualizada del plan de musculación contratado por el miembro.


###  Visualizar Historial de ingresos a Body Building

- **Actor:** Miembro registrado  
- **Descripción:**  
  El miembro puede consultar el historial mensual de sus ingresos al sector de musculación para revisar su asistencia.
  
- **Resultado esperado:**  
  El sistema muestra un calendario mensual con las fechas y horas de los ingresos registrados.

---

## 🟢 Registrar ingresos a Musculación

- **Actor:** Admin
- **Descripción:**  
  El Admin utiliza el sistema para registrar el ingreso de un miembro al sector de Body Building mediante reconocimiento facial. El sistema identifica al miembro por su rostro, verifica que tenga una suscripción activa y días disponibles para ingresar esa semana, y registra el ingreso si cumple las condiciones.
  
- **Resultado esperado:**  
El sistema reconoce correctamente al miembro.
El sistema valida que el miembro tiene una suscripción activa y que no ha superado el límite de días permitidos para ingresar en la semana actual.
Se registra el ingreso del miembro.
Se confirma que el ingreso fue registrado exitosamente.

- **Excepciones:**
El rostro no corresponde a ningún miembro registrado (usuario no reconocido).
El miembro no tiene una suscripción activa vigente.
El miembro ya registró ingreso en el día actual.
El miembro ya utilizó todos los días de ingreso permitidos para la semana.

---

## 🟠 Publicar turno

**Actor:** Admin
**Descripción:** El admin publica nuevos turnos disponibles.

**Resultado esperado:**  
Los usuarios suscriptos a la actividad reciben una notificacion de nuevos turnos disponibles.
