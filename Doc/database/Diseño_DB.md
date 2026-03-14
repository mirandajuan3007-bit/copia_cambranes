# Visión general

La base de datos modela un sistema de gestión de citas clínicas.
Entidades principales: users (secretarias, terapeutas, admins), patients, rooms, therapists (metadatos), appointments.
Se evita tener una tabla separada para "citas borradas": se usa soft-delete / status en appointments y una tabla audit_logs para trazabilidad.

**Principios:**

- Appointment es la entidad central que relaciona paciente, terapeuta y room.
- Mantener historial y auditabilidad (no borrar físicamente).


## 2. relaciones 

- users (1) ─── (N) appointments ← created_by
- patients (1) ─── (N) appointments
- therapists (1) ─── (N) appointments
- rooms (1) ─── (N) appointments
- appointments conecta patient, therapist, room (cada cita tiene exactamente 1 de cada)

## 3. Descripcion de entidades

### 3.1. users![alt text](image.png)

Representa a las personas que usan el sistema (no los pacientes).

Ejemplos:

- Secretaria
- Terapeuta
- Administrador

Responsabilidad:

- Autenticacion (login)
- Control de acceso (roles)
- Identidad digital dentro del sistema

Por que existe separada:

- Distingue entre personas que usan el sistema y personas que reciben servicio (pacientes).
- Un paciente no necesita iniciar sesion para que el sistema funcione, una secretaria si.

Que problema resuelve:

- Evita duplicacion de datos.
- Permite manejar roles (SECRETARY, THERAPIST, ADMIN) y agregar permisos en el futuro.
- Escala el sistema sin romper el modelo.

### 3.2. patients

Representa a la persona que recibe la atencion clinica.

Responsabilidad:

- Informacion medica/administrativa basica (nombre, contacto, folio unico, datos personales).

Por que esta separada de users:

- Un paciente no necesariamente tiene cuenta, accede al sistema o tiene credenciales.
- Un usuario puede ser terapeuta o secretaria, pero un paciente es otra entidad distinta.

Que problema resuelve:

- Gestionar historial de citas.
- Aplicar regla de maximo 3 citas.
- Generar folio unico.
- Llevar trazabilidad independiente del personal administrativo.

### 3.3. therapists

Representa a un terapeuta dentro del sistema.

Responsabilidad:

- Extiende a users con informacion profesional (especialidad, notas clinicas).
- Configuracion futura de disponibilidad.

Por que no es solo un role en users:

- Un terapeuta puede necesitar informacion adicional que una secretaria no necesita.
- Separa identidad (users) de metadatos profesionales (therapists).

Que problema resuelve:

- Relacionar citas con terapeutas.
- Agregar disponibilidad.
- Manejar reglas especificas del terapeuta.

### 3.4. rooms

Representa el espacio fisio donde ocurre la cita.

Responsabilidad:

- Evitar dobles reservas.
- Saber donde sera la cita.
- Controlar disponibilidad de espacios fisicos.

Por que no es solo un campo texto en appointments:

- No se controla duplicidad ni capacidad.
- No se puede escalar ni hacer reportes confiables.

Como entidad independiente permite:

- Gestion de infraestructura.
- Control de disponibilidad.
- Posible expansion a multiples sedes.

Que problema resuelve:

- Evita que dos citas usen la misma habitacion al mismo tiempo.
- Mantiene trazabilidad fisica del servicio.

### 3.5. appointments

Representa la relacion entre paciente, terapeuta, room y fecha.

Responsabilidad:

- Controla quien sera atendido, por quien, donde, en que horario y en que estado.

Por que es una tabla independiente:

- Modela una relacion N:M entre pacientes y terapeutas.

Que problema resuelve:

- Sin esta tabla no hay sistema, ni gestion de agenda, ni validacion de conflictos.
- Es la entidad puente del modelo.

### 3.6. appointment_statuses

Representa los posibles estados de una cita (ACTIVE, CANCELLED, COMPLETED, EXPIRED).

Responsabilidad:

- Indicar en que fase esta la cita.

Por que no usar solo texto:

- Evita errores tipograficos.
- Normaliza la base de datos.
- Permite validaciones mas furetes.

Que problema resuelve:

- Reemplaza la idea de appointment_borrados.
- Todo vive en una sola tabla con distintos estados.

## 4. Esquema 

### 4.1. Tabla users

Usuarios del sistema (secretaria, terapeuta, admin).

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  full_name VARCHAR(255) NOT NULL,
  role VARCHAR(50) NOT NULL, 
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

Nota: los terapeutas tendran una fila en therapists con user_id referencianndo esta tabla.

### 4.2. Tabla patients

```sql
CREATE TABLE patients (
  id SERIAL PRIMARY KEY,
  folio VARCHAR(50) UNIQUE, 
  full_name VARCHAR(255) NOT NULL,
  phone VARCHAR(50),
  email VARCHAR(255),
  birth_date DATE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

### 4.3. Tabla therapists

Metadatos del terapeuta.

```sql
CREATE TABLE therapists (
  id SERIAL PRIMARY KEY,
  user_id INT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  specialty VARCHAR(255),
  notes TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

### 4.4. Tabla rooms

```sql
CREATE TABLE rooms (
  id SERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  location VARCHAR(255),
  capacity INT DEFAULT 1,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

### 4.5. Tabla appointment_statuses (opcional, explicito)

```sql
CREATE TABLE appointment_statuses (
  id SMALLINT PRIMARY KEY,
  code VARCHAR(50) UNIQUE NOT NULL, 
  description TEXT
);
```

-- poblar con: (1,'ACTIVE'), (2,'CANCELLED'), (3,'COMPLETED'), (4,'EXPIRED')

### 4.6. Tabla appointments (nodo central)

```sql
CREATE TABLE appointments (
  id BIGSERIAL PRIMARY KEY,
  patient_id INT NOT NULL REFERENCES patients(id) ON DELETE RESTRICT,
  therapist_id INT NOT NULL REFERENCES therapists(id) ON DELETE RESTRICT,
  room_id INT NOT NULL REFERENCES rooms(id) ON DELETE RESTRICT,
  start_at TIMESTAMP WITH TIME ZONE NOT NULL,
  end_at TIMESTAMP WITH TIME ZONE NOT NULL,
  duration_minutes INT NOT NULL,
  status_id SMALLINT NOT NULL REFERENCES appointment_statuses(id),
  created_by INT REFERENCES users(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT now(),
  cancelled_reason TEXT,
  deleted_at TIMESTAMP WITH TIME ZONE NULL 
);
```

Recomendaciones:

- start_at y end_at forman la ventana de la cita.
- duration_minutes redundante para consultas rapidas (se puede derivar).
- status_id controla el estado (ACTIVE, CANCELLED, etc.).

### 4.7. Tabla audit_logs

```sql
CREATE TABLE audit_logs (
  id BIGSERIAL PRIMARY KEY,
  entity_type VARCHAR(100) NOT NULL,
  entity_id BIGINT NOT NULL,
  action VARCHAR(100) NOT NULL, -- 'CREATE','UPDATE','CANCEL','DELETE','RESCHEDULE'
  payload JSONB, 
  performed_by INT REFERENCES users(id),
  performed_at TIMESTAMP WITH TIME ZONE DEFAULT now()
);
```

### 4.8. Tabla therapist_availabilities (opcional)

Si es necesario modelar horarios/rotaciones del terapeuta (recomendado para reglas robustas):

```sql
CREATE TABLE therapist_availabilities (
  id SERIAL PRIMARY KEY,
  therapist_id INT REFERENCES therapists(id) ON DELETE CASCADE,
  room_id INT REFERENCES rooms(id) NULL,
  weekday SMALLINT NOT NULL,
  start_time TIME NOT NULL,
  end_time TIME NOT NULL,
  start_date DATE NULL,
  end_date DATE NULL
);
```

## 5. Restricciones y reglas criticas

Debe prohibirse que exista solapamiento de citas por:

- mismo therapist_id (un terapeuta no puede atender dos citas a la vez)
- mismo room_id (una room no puede hospedar dos citas a la vez)
- mismo patient_id (un paciente no puede tener dos citas en el mismo horario)

## 6. Seguridad y buenas prácticas

- Nunca guardar contraseñas en texto: almacenar password_hash con bcrypt/argon2.
- Gestionar secrets (DB credentials) con variables de entorno / secreto manager.
- Proteger endpoints que manipulan citas (authentication + authorization).
- Auditar cambios sensibles en audit_logs.



