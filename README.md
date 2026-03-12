# Diseño básico del Frontend
## Descripción general
El frontend del sistema está diseñado para apoyar la **operación real de una clínica** en el proceso de **registro de pacientes** y **gestión de citas**. La interfaz está pensada para ser **rápida, clara y fácil de usar**, priorizando tareas operativas de recepción y coordinación.
El sistema contempla **dos roles internos**:

- **Secretaria:** registra pacientes, busca pacientes existentes, crea citas y gestiona citas según las reglas definidas.
- **Coordinador/Administrador:** puede realizar las mismas acciones base que la secretaria, pero cuenta con permisos adicionales en determinadas secciones o acciones del sistema.

## Alcance del frontend
El frontend cubrirá las funciones necesarias para el flujo operativo principal de la clínica:

- acceso al sistema por rol
- registro de pacientes
- búsqueda y selección de pacientes existentes
- creación de citas
- visualización de citas
- edición o cancelación de citas según permisos
- consulta básica del listado de pacientes

No se contempla en esta fase un portal para pacientes, ni un sistema completo de autenticación avanzada. El acceso se manejará como un **control de acceso básico por rol**, suficiente para distinguir entre secretaria y coordinador dentro del sistema.

## Objetivo del diseño
El objetivo del frontend es:

- permitir que el personal trabaje con rapidez en recepción y coordinación
- reducir errores al separar acciones según el rol
- evitar duplicidad de pacientes
- facilitar el flujo de registro y agendamiento en pocos pasos
- mostrar solo la información necesaria para cada tarea

## Enfoque general de diseño
El diseño del frontend se basa en cuatro criterios:

### 1. Claridad
Cada pantalla debe mostrar únicamente lo necesario para completar la tarea actual.

### 2. Rapidez operativa
Las acciones frecuentes, como buscar paciente o crear cita, deben realizarse en pocos pasos.

### 3. Separación por rol
Aunque ambos roles comparten gran parte de las funciones, la interfaz debe controlar qué acciones o secciones puede usar cada uno.

### 4. Consistencia
Botones, formularios, tablas y mensajes deben mantener la misma estructura visual en todas las pantallas.

# Roles del sistema

## Secretaria
Puede:
- registrar pacientes nuevos
- buscar pacientes existentes
- crear citas
- consultar citas
- editar o cancelar citas, si la regla del sistema lo permite

## Coordinador
Puede:
- realizar las mismas acciones operativas base que la secretaria
- acceder a funciones o zonas con mayor nivel de privilegio, según las reglas del proyecto

# Estructura general del frontend

## 1. Pantalla de acceso

### Propósito
Permitir la entrada al sistema del personal interno, identificando si el usuario es secretaria o coordinador.

### Elementos principales
- card centrada
- campo de usuario o correo
- campo de contraseña
- botón **Entrar**
- mensaje de error si faltan campos o las credenciales no coinciden

### Consideración importante
Esta pantalla no debe presentarse como un sistema de autenticación complejo, sino como un **acceso básico por roles** para uso interno del sistema.

## 2. Dashboard principal
### Propósito
Servir como punto de entrada después del acceso, mostrando las opciones principales del sistema.

### Elementos principales
- menú lateral o superior
- acceso a módulo de pacientes
- acceso a módulo de citas
- acceso a acciones rápidas
- botón de cerrar sesión

### Accesos sugeridos
- Registrar paciente
- Buscar paciente
- Crear cita
- Ver citas del día
- Listado de pacientes

## 3. Módulo de pacientes

### Propósito
Permitir registrar nuevos pacientes y consultar pacientes existentes.

### Vista principal
Tabla o listado con información básica del paciente:
- nombre completo
- teléfono
- correo, si aplica
- acciones disponibles

### Acciones principales
- registrar paciente nuevo
- buscar paciente
- seleccionar paciente
- ver detalle básico

### Criterio de diseño
En listados y búsquedas se debe mostrar únicamente la información necesaria para identificar al paciente y evitar exposición innecesaria de datos.

## 4. Formulario de registro de paciente

### Propósito
Registrar a un paciente que acude por primera vez.

### Datos mínimos sugeridos
- nombre
- apellidos
- teléfono
- correo, si aplica
- datos adicionales mínimos que el proyecto haya definido

### Validaciones
- campos obligatorios
- formato correcto en correo, si se solicita
- validación básica de teléfono
- mensaje claro de confirmación al guardar

### Resultado esperado
Una vez registrado, el paciente queda disponible para ser buscado y seleccionado al momento de crear una cita.

### Aclaración importante
Este registro **no es una cuenta del paciente para iniciar sesión**. Es un **registro administrativo interno** hecho por el personal del sistema.

## 5. Módulo de citas
### Propósito
Visualizar, crear, editar y cancelar citas según permisos.

### Vista principal
Tabla o listado con información como:
- fecha
- hora
- paciente
- motivo
- estatus
- acciones disponibles

### Acciones principales
- crear cita
- ver detalle
- editar cita
- cancelar cita

### Criterio de visualización
La información debe presentarse de forma rápida y ordenada para que el personal pueda identificar citas sin saturar la pantalla.

## 6. Formulario para crear cita
### Propósito
Permitir agendar una cita para un paciente ya registrado.

### Campos principales
- búsqueda y selección de paciente existente
- fecha
- hora
- motivo de la cita
- observaciones, si aplica

### Comportamiento esperado
- si el paciente ya existe, se selecciona desde búsqueda
- no debe registrarse nuevamente si ya está en la base de datos
- al guardar, la cita debe aparecer en el listado de citas

## 7. Detalle o edición de cita

### Propósito
Consultar la información de una cita y, si está permitido, modificarla o cancelarla.

### Acciones posibles
- ver datos completos de la cita
- cambiar fecha u hora
- cambiar observaciones
- cancelar cita

### Restricción
Las acciones visibles deben depender del rol y de las reglas definidas en el sistema.
# Flujos principales del sistema

## Flujo 1: Registro de paciente nuevo
1. El personal ingresa al sistema.
2. Entra al módulo de pacientes.
3. Selecciona **Registrar paciente**.
4. Captura los datos mínimos requeridos.
5. Guarda el registro.
6. El paciente queda almacenado y disponible para futuras citas.

### Resultado
El paciente ya existe en la base de datos y no debe volver a registrarse si regresa después.

## Flujo 2: Agendar cita para paciente existente
1. El personal entra al módulo de citas.
2. Selecciona **Crear cita**.
3. Busca al paciente existente.
4. Lo selecciona.
5. Define fecha, hora y motivo.
6. Guarda la cita.
7. La cita aparece en el listado.

### Resultado
Se agenda la cita sin duplicar información del paciente.

## Flujo 3: Consulta y gestión de citas
1. El usuario entra al listado de citas.
2. Consulta la agenda.
3. Selecciona una cita.
4. Ve el detalle y, si aplica, la edita o cancela.
### Resultado
El sistema permite dar seguimiento  a las citas ya registradas.




