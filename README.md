# <Prototipo> – Diseño de Frontend

Frontend del sistema **<Clinic System>** para **registro de pacientes y gestión de citas**, diseñado para operación real en clínica con **Dos roles**:
- **Secretaria**: agenda “a click”, registra/selecciona pacientes y gestiona citas.
- **Coordinador**: Tendra la misma capacidad que la secretaria solo que con diferente nivel de privilegio en algunas Zonas.

## Objetivo
- Proveer una interfaz **rápida y clara** para **citas + pacientes**.
- Separar funcionalidades por **rol** (evitar confusión y errores).
- Asegurar el flujo :
    - **Primera vez**: paciente se registra → se guarda en BD → ya puede ser seleccionado.
    - **Segunda cita**: paciente ya existe en BD → secretaria lo selecciona y agenda sin duplicar.

---

### Secretaria y coordinador actividades operativas a su disposicion
- Dashboard operativo
- Crear cita (selección paciente + fecha/hora + motivo)
- Buscar/seleccionar paciente existente
- Registrar paciente nuevo
- Gestionar listado de pacientes
- Editar/cancelar cita (según reglas de nuestro  proyecto)


## Algunos Wireframes (descripción textual)

### 1) Login (`/login`)
- Card centrada
- Inputs: correo/usuario + contraseña
- Botón: “Entrar”
- Link: “Registrarme”
- Mensajes de error simples (credenciales inválidas / campos vacíos)

### 2) Registro paciente (`/registro`)
- Datos mínimos: nombre, apellidos, teléfono, correo, contraseña
- Validaciones: requeridos + formato correo + contraseña mínima
- Confirmación: “Registro exitoso” → redirección a login o app

### 3) Citas (`/app/citas`)
- Tabla/listado:
    - Fecha, hora, estatus
    - Si es secretaria: también “Paciente”
- Acciones:
    - Ver detalle
    - (Secretaria) Editar/Cancelar
    - (Secretaria) Botón “Crear cita”
- Crear cita:
    - Buscar paciente (autocompletar)
    - Fecha/hora
    - Motivo/observaciones
    - Guardar

---

## Flujos principales

### Flujo A: Paciente nuevo (primera vez)
1. Paciente entra a `/registro`
2. Completa formulario → se crea registro
3. Desde ese momento queda en BD (ya es seleccionable por secretaria)

### Flujo B: Secretaria agenda cita (paciente existente)
1. Secretaria entra a `/app/citas` → “Crear cita”
2. Busca y selecciona paciente existente
3. Define fecha/hora + motivo
4. Guarda cita → aparece en listado

---

## Estructura sugerida del proyecto

- `src/`
    - `pages/` pantallas
    - `components/` componentes reutilizables (tablas, inputs, modales)
    - `layouts/` sidebar/topbar/layout principal
    - `auth/` sesión, roles, rutas protegidas
    - `services/` llamadas HTTP (API)
    - `utils/` helpers/formatos (fechas, validaciones)
- `docs/` documentación de diseño (si aplica)

---