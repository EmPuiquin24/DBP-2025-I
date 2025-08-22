# 📝 **Práctica Calificada 4 – Desarrollo Basado en Plataformas**

## ⚙️ **Contexto del desafío**

Una empresa de servicios TI requiere desarrollar un sistema backend para la **gestión, seguimiento y resolución de
tickets de soporte técnico**. El sistema debe permitir el registro de incidentes, asignación a técnicos especialistas,
seguimiento del estado de resolución y manejo de la base de conocimiento (KB) para soluciones comunes, todo garantizando
la calidad de servicio según los SLA (Service Level Agreements) establecidos.

## 📌 **Requisitos del modelo `Ticket`**

Tu modelo de datos deberá cumplir con lo siguiente:

- **Número de ticket**: Campo obligatorio, generado automáticamente e **inmutable**. Será tu clave primaria.
- **Título y Descripción**: Campos obligatorios, editables mediante endpoint dedicado.
- **Fecha de apertura**: Campo automático e **inmutable**, registra la fecha de creación del ticket.
- **Fecha de cierre**: Campo opcional que se actualiza cuando se resuelve el ticket.
- **Prioridad**: Campo editable (BAJA, MEDIA, ALTA, CRÍTICA) que determina la urgencia de resolución.
- **Categoría**: Campo editable que indica el tipo de incidente (RED, HARDWARE, SOFTWARE, SEGURIDAD, ACCESOS, etc.).
- **Estado**: Campo que refleja la etapa actual del incidente (ABIERTO, ASIGNADO, EN_PROCESO, RESUELTO, CERRADO,
  REABIERTO).
- **Solicitante**: Campo obligatorio con la información del usuario que reporta el incidente.
- **Correo de contacto**: Campo obligatorio para comunicaciones. Debe validarse con formato de email estándar.
- Cada ticket debe tener un **técnico asignado**, que es un especialista registrado en el sistema.
- Cada ticket puede tener múltiples **comentarios** y **archivos adjuntos** como parte del seguimiento.

## 📌 **Requisitos del modelo `Técnico`**

- **Código de técnico**: Campo obligatorio e **inmutable**. Será tu clave primaria.
- **Nombres y Apellidos**: Editables mediante endpoint dedicado.
- **Especialidades**: Lista de categorías en las que está capacitado para resolver incidentes.
- **Nivel**: Campo que indica el nivel de experiencia (JUNIOR, SENIOR, EXPERTO).
- **Estado**: Modificable (DISPONIBLE, OCUPADO, AUSENTE, INACTIVO).
- **Correo corporativo**: Campo obligatorio para comunicaciones. Debe validarse con formato de email estándar.
- Un técnico puede tener múltiples tickets asignados simultáneamente.

## 🚫 **Restricciones para Asignación de Tickets**

El sistema deberá validar automáticamente impedimentos antes de asignar un ticket. Está **prohibido** asignar un ticket
en los siguientes casos:

- **Técnico no disponible**: Un técnico con estado diferente a "DISPONIBLE" no puede recibir nuevas asignaciones.
- **Incompatibilidad de especialidad**: Un técnico solo puede ser asignado a tickets de categorías en las que está
  especializado.
- **Sobrecarga de trabajo**: Un técnico no puede tener más de 8 tickets activos simultáneamente.
- **Conflicto de prioridad**: Un técnico que ya tiene asignado un ticket de prioridad CRÍTICA no puede recibir otros
  tickets hasta resolver el crítico.
- **SLA incompatible**: Para tickets de prioridad ALTA o CRÍTICA, solo se pueden asignar técnicos de nivel SENIOR o
  EXPERTO.

## 📡 **Endpoints Obligatorios (14 en total)**

A continuación, encontrarás los endpoints que deben ser implementados exactamente como se especifican. Recuerda que cada
endpoint tiene restricciones según roles asignados a los usuarios del sistema.

| #  | Método | Endpoint                            | Descripción                                                                 | Roles Permitidos                  |
|----|--------|-------------------------------------|-----------------------------------------------------------------------------|-----------------------------------|
| 1  | POST   | /tickets                            | Crear un nuevo ticket de soporte en el sistema.                             | ADMIN, OPERADOR, USUARIO          |
| 2  | GET    | /tickets/{numero}                   | Consultar todos los datos de un ticket por su número.                       | ADMIN, OPERADOR, TECNICO, USUARIO |
| 3  | PUT    | /tickets/{numero}/descripcion       | Actualizar título y descripción de un ticket.                               | ADMIN, OPERADOR                   |
| 4  | PUT    | /tickets/{numero}/tecnico           | Asignar o reasignar un técnico a un ticket.                                 | ADMIN, OPERADOR                   |
| 5  | DELETE | /tickets/{numero}                   | Eliminar un ticket del sistema (solo si está en estado CERRADO).            | ADMIN                             |
| 6  | GET    | /tickets                            | Listar tickets, con filtros opcionales por estado, prioridad o categoría.   | ADMIN, OPERADOR, TECNICO          |
| 7  | POST   | /tickets/{numero}/comentarios       | Agregar un comentario al seguimiento de un ticket.                          | ADMIN, OPERADOR, TECNICO, USUARIO |
| 8  | GET    | /tickets/validar/{numero}/{tecnico} | Verificar si es válido asignar un ticket a un técnico.                      | ADMIN, OPERADOR                   |
| 9  | GET    | /tecnicos/{codigo}/carga            | Consultar la carga actual de trabajo de un técnico.                         | ADMIN, OPERADOR, TECNICO          |
| 10 | PUT    | /tickets/{numero}/estado            | Actualizar el estado de un ticket.                                          | ADMIN, OPERADOR, TECNICO          |
| 11 | POST   | /auth/register                      | Registrar un nuevo usuario en el sistema.                                   | ADMIN                             |
| 12 | POST   | /auth/login                         | Iniciar sesión y obtener un token JWT.                                      | PUBLIC                            |
| 13 | GET    | /auth/me                            | Obtener la información del usuario autenticado actual.                      | ADMIN, OPERADOR, TECNICO, USUARIO |
| 14 | GET    | /kbase/buscar/{categoria}/{keyword} | Buscar soluciones en la base de conocimiento por categoría y palabra clave. | ADMIN, OPERADOR, TECNICO, USUARIO |

## 🔐 **Roles y permisos del sistema**

El sistema de gestión de incidentes tendrá varios niveles de acceso claramente diferenciados:

- **Administración del sistema**:
    - `ADMIN`: Puede realizar cualquier acción sobre el sistema (crear, actualizar, eliminar, consultar).
    - `OPERADOR`: Puede registrar tickets, actualizar información y asignar técnicos. No puede eliminar tickets.

- **Resolución y seguimiento**:
    - `TECNICO`: Puede consultar tickets asignados, actualizar estado, agregar comentarios y soluciones. No puede
      reasignar tickets.
    - `USUARIO`: Acceso limitado a crear tickets, consultar sus propios tickets y agregar comentarios.

> **Importante**: Debes asegurar la protección estricta de los endpoints según estos roles asignados.

## ⚠️ **Requisitos Técnicos Adicionales**

- Usa relaciones `@OneToMany`, `@ManyToOne` y `@ManyToMany` correctamente en JPA para modelar la relación entre tickets
  y técnicos.
- Implementa consultas avanzadas exclusivamente con métodos JPA (`@Query` o métodos derivados de JpaRepository).
- Debes implementar DTO claramente definidos y excepciones personalizadas con manejo global (`@ControllerAdvice`).
- Seguridad obligatoria con roles (`ADMIN`, `OPERADOR`, `TECNICO`, `USUARIO`). Define adecuadamente la protección de
  endpoints según rol.
- 🛠️ **Variables de entorno**:
  Todos los valores sensibles y configuraciones como credenciales de base de datos, puertos
  y claves secretas (por ejemplo, para JWT) deben manejarse exclusivamente mediante **variables de entorno**.
  No se
  permite hardcodear ningún dato sensible en el código fuente.
- 🐘 **Base de datos PostgreSQL usando Docker**:
  La base de datos del sistema deberá ser **PostgreSQL** y debe correr
  dentro de un contenedor Docker.

## 🔎 **Criterios de Evaluación**

- Claridad, consistencia y complejidad del modelo de datos (relaciones y entidades).
- Cumplimiento correcto de reglas y validaciones solicitadas.
- Implementación efectiva y limpia de capas Repository y Service.
- Eficacia del manejo de excepciones globales y validaciones.
- Implementación adecuada de seguridad basada en roles.
- Código ordenado, legible y uso correcto de las mejores prácticas.

⏳ **Tiempo límite**: 2 horas.

🤖 **Uso de IA**: Permitido como asistente, pero se evaluará tu comprensión y aplicación práctica.

¡Éxitos! 🚀

