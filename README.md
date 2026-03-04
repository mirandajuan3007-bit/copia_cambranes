# 🕹️ Diseño de la base de datos

Sabemos que en una base de datos las tablas deben tener relaciones con otras tablas. Hablando de SQL, más específicamente en MySQL, sabemos que las tablas deben tener primary keys (claves primarias). Esto es muy importante a la hora de diseñar una base de datos. Tener en cuenta esto nos ayudará mucho a hacer un buen diseño.

## 🍿 Objetivo principal
Lo que voy a hacer es el diseño de la base de datos, estableciendo relaciones entre las tablas para que de esta manera sean lo más eficientes posible. Intentando seguir la lógica y que se usen únicamente las tablas necesarias, ni más ni menos, porque al fin y al cabo eso ocupa espacio y tiempo.

## 📋 Clases (tablas en la base de datos)

### User

- id
- name
- email
- password
- role

### Paciente

- id
- name
- folio

### Terapeuta
- id
- user_id
- especialidad
### Room

- id
- name
- Appointment
- id
- paciente_id
- terapeuta_id
- room_id
- fecha_hora
- status
- created_by (secretaria_id)
- created_at
- updated_at
- No se utilizará una tabla llamada appointment_borrados.

### Appointment_Status
- id
- name (ACTIVE, CANCELLED, COMPLETED)

## 2. Relaciones (conceptuales)

- users (1) ─── (N) appointments ← created_by
- patients (1) ─── (N) appointments
- therapists (1) ─── (N) appointments
- rooms (1) ─── (N) appointments
- La tabla appointments conecta patient, therapist y room (cada cita tiene exactamente uno de cada).
 
