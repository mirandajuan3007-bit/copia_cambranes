## Requisitos del Proyecto

Sistema web para gestión de citas en una clínica (UI HTML/CSS + API REST + MySQL en Railway).

---

### Requisitos Funcionales (RF)

#### RF-01. Gestión de Citas (SCRUM-5)
- Organizar y administrar las citas de los pacientes.
- Permitir al personal (secretaría/coordinador) **crear, ver, reprogramar y cancelar** citas.
- Definir cómo se notifican las citas a los usuarios.
- Autenticar usuarios y determinar su rol dentro del sistema.

**Subtareas:**
- SCRUM-33: Interfaz de calendario y vista responsiva
- SCRUM-34: Notificaciones por correo
- SCRUM-35: Autenticación y roles (login + RBAC)

#### RF-02. Catálogos (Catalog Controller)
- Consultar catálogos relacionados (por ejemplo: servicios/estados).
- Administrar catálogos (agregar/editar) según permisos del rol.

---

### Requisitos No Funcionales (RNF)

#### RNF-01. Seguridad de Credenciales (SCRUM-15)
**Objetivo:** evitar exponer credenciales en el repositorio.
- El sistema **no debe contener** credenciales (usuario/password de MySQL) escritas en el código fuente.
- Es vital porque si se sube una contraseña al repo público, GitHub puede emitir alertas y se pone en riesgo la base de datos.

**Subtareas:**
- SCRUM-27: Eliminar credenciales existentes del código
- SCRUM-28: Verificar que no existan credenciales en el proyecto
- SCRUM-29: Documentar el proceso seguro de manejo de credenciales

#### RNF-02. Resiliencia de Conexión a MySQL (SCRUM-30/31/32)
**Objetivo:** reconectar automáticamente si MySQL pierde conexión o “se duerme”.
- La aplicación debe poder reconectarse automáticamente para evitar errores tipo
  `Error 500: Connection Refused` por inactividad.

**Subtareas:**
- SCRUM-30: Manejo de errores para fallos de conexión
- SCRUM-31: Pruebas de desconexión y reconexión
- SCRUM-32: Actualizar documentación técnica

#### RNF-03. Integridad de Datos (SCRUM-46/47/48)
**Objetivo:** que los datos del sistema sean consistentes y válidos.
- El sistema debe **validar los datos** antes de guardar una cita.
- Evitar registros incompletos o inconsistentes para una correcta gestión de la agenda.

**Subtareas:**
- SCRUM-46: Implementar validaciones
- SCRUM-47: Verificar que no se registren citas con datos inválidos
- SCRUM-48: Probar manejo de errores en el sistema

#### RNF-04. Capacidad del Sistema (SCRUM-50/51/52)
**Objetivo:** soportar uso concurrente real.
- La aplicación debe soportar varios usuarios registrando o consultando citas al mismo tiempo.
- Evitar bloqueos o fallos cuando el sistema se use con frecuencia.

**Subtareas:**
- SCRUM-50: Pruebas con múltiples registros
- SCRUM-51: Evaluar comportamiento con varios usuarios
- SCRUM-52: Ajustar configuración del servidor si es necesario

#### RNF-05. Rendimiento / Latencia (SCRUM-71)
**Objetivo:** mantener tiempos de respuesta aceptables bajo carga.
- El sistema debe soportar al menos **20 usuarios concurrentes** realizando consultas y registros.
- Tiempo de respuesta máximo: **2 segundos por petición**.
- Evitar bloqueos de tablas en MySQL en horas pico.

**Subtareas:**
- SCRUM-72: Configurar índices (indexes)
- SCRUM-73: Implementar optimizaciones necesarias
- SCRUM-74: Realizar pruebas de carga

#### RNF-06. Compatibilidad con Dispositivos (SCRUM-62/64/66)
**Objetivo:** UI usable en diferentes pantallas.
- La interfaz web debe adaptarse a distintos tamaños de pantalla (diseño responsive).
- Experiencia consistente en distintos equipos/dispositivos.

**Subtareas:**
- SCRUM-62: Probar interfaz en diferentes computadoras/dispositivos
- SCRUM-64: Ajustar estilos CSS para diseño adaptable
- SCRUM-66: Ajustar tamaños de texto e imágenes

#### RNF-07. Buena Arquitectura (SCRUM-36)
**Objetivo:** sistema mantenible que no envejezca rápido.
- Arquitectura modular y mantenible.
- Interfaz de usuario intuitiva.
- Facilitar operaciones y mantenimiento.

**Subtareas:**
- SCRUM-37: Arquitectura modular y mantenible (limpieza)
- SCRUM-38: Accesibilidad y diseño UI coherente (UX)
- SCRUM-39: Observabilidad, logging y recuperación

#### RNF-08. Usabilidad y Diseño Coherente (SCRUM-41/42/43)
**Objetivo:** mejorar la experiencia del módulo de citas.
- Flujo claro para **crear/ver/reprogramar**.
- Consistencia visual (botones, formularios, mensajes).
- Adaptación a desktop evitando pantallas confusas.
- Incluir guía de estilo mínima para mantener diseño uniforme.

**Subtareas:**
- SCRUM-41: Flujo ideal y simple
- SCRUM-42: Estilo y componentes exactos
- SCRUM-43: (pendiente)

#### RNF-09. Control de Acceso y Privacidad (SCRUM-56/57/59)
**Objetivo:** proteger el acceso y los datos.
- Solo usuarios autorizados (secretaría/coordinador) acceden al sistema y realizan acciones por rol.
- Evitar que una sesión abierta permita ver/editar citas o datos de pacientes.
- Proteger datos personales en la UI y en la comunicación con el backend.

**Subtareas:**
- SCRUM-56: Login y permisos por rol
- SCRUM-57: Sesión segura (logout + expiración)
- SCRUM-59: Privacidad básica en UI

#### RNF-10. Trazabilidad y Auditoría de Cambios (SCRUM-67)
**Objetivo:** saber quién hizo qué y cuándo.
- Cada vez que se cree, edite o cancele una cita, registrar automáticamente:
  usuario, fecha/hora exacta y acción realizada.
- Evitar cambios sin rastro y permitir auditorías ante reclamos.

**Subtareas:**
- SCRUM-68: Diseñar tabla `audit_logs`
- SCRUM-69: Implementar registro de auditoría
- SCRUM-70: Crear vista básica de auditoría

#### RNF-11. Estándares de Código y Documentación (SCRUM-21/22/23/24)
**Objetivo:** legibilidad y mantenimiento (proyecto académico).
- Mantener estándares de código.
- Aplicar **JavaDoc** en interfaces de Servicios y Controladores, documentando
  parámetros de entrada/salida de cada endpoint.

**Subtareas:**
- SCRUM-21: Guía de buenas prácticas
- SCRUM-22: Revisar cumplimiento de estándares
- SCRUM-23: JavaDoc en interfaces
- SCRUM-24: JavaDoc en interfaces de Servicios

---
