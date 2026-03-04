# 🕹️ Diseño de la base de datos

sabemos que la base de datos las tabals deben de tener relaciones con las otras tablas, hablando de sql, mas especificamente en mysql, por lo que sabemos que las tablas deben tenr prymary keys,esto es muy importante a la hora de diseñar una base de datos, tener ne cuenta esto nos ayudara mucho a hcer el    diseño 

## 🍿 objetivo principal
lo que voy hacer el diseño de la base de datos, haciendo relacaiones entre ellas para de esta manera sean lo mas eficiente posible, intenatn seguir la ligica, y que se usen las tablas necesarias y qu eno haya ni mas ni menso, porque al finy al cabo eso ocupa espacio y tiempo.

## 📋 clases (tablas en la base de datos)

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

### Appointment

- id
- paciente_id
- terapeuta_id
- room_id
- fecha_hora
- status
- created_by (secretaria_id)
- created_at
- updated_at
- Sin tabla appointment_borrados.

### Appointment_Status

- id
- name (ACTIVE, CANCELLED, COMPLETED)

## 2. relaciones (conceptual)

- users (1) ─── (N) appointments ← created_by
- patients (1) ─── (N) appointments
- therapists (1) ─── (N) appointments
- rooms (1) ─── (N) appointments
- appointments conecta patient, therapist, room (cada cita tiene exactamente 1 de cada)

