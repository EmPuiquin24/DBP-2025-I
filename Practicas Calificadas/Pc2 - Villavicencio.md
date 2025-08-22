# Prueba Práctica: Sistema de Calificaciones

**Tiempo:** 90 minutos  
**Recursos:** Internet, IA, documentación  
**Evaluación:** Individual  

---

## Descripción
Desarrolle un sistema de gestión de calificaciones que permita a los administradores académicos registrar notas, ver reportes de rendimiento estudiantil y gestionar el historial académico.  
Se utilizará una **API RESTful con autenticación mediante API key** e implementación en **React**.

---

## Requisitos Técnicos
- Implementar la aplicación usando **React con componentes funcionales**  
- Crear **componentes reutilizables** (tarjetas, tablas, etc.)  
- Implementar **sistema de rutas** con React Router  
- Manejar estados con **hooks** (`useState`, `useEffect`, `useContext`)  
- Consumir la API con **fetch o axios**  
- Implementar **validación de formularios con retroalimentación visual**  
- **Protección de rutas**: no se puede acceder sin API key válida  

---

## Estructura de Componentes
Se deben crear al menos los siguientes componentes:

1. **Login**: Formulario para ingreso de API key  
2. **Navbar**: Barra de navegación con opciones del sistema 
3. **Dashboard**: Vista principal con estadísticas generales  
4. **GradeForm**: Formulario multi-paso para registrar calificaciones  
5. **GradesList**: Lista de calificaciones con filtros avanzados  
6. **StudentGrades**: Vista de calificaciones por estudiante  
7. **SubjectGrades**: Vista de calificaciones por materia  
8. **GradeStatistics**: Estadísticas y gráficos  
9. **GradeHistory**: Historial completo de calificaciones  
10. **ProtectedRoute**: Componente HOC para proteger rutas  

---

## Sistema de Rutas
Rutas a implementar con React Router:

- `/login` → Página de autenticación  
- `/dashboard` → Dashboard principal con estadísticas  
- `/grades` → Lista general de calificaciones  
- `/grades/new` → Formulario para registrar nueva calificación  
- `/grades/student/:id` → Calificaciones de un estudiante  
- `/grades/subject/:id` → Calificaciones de una materia  
- `/reports` → Reportes y estadísticas académicas  
- `/history` → Historial completo de calificaciones  

---

## Endpoints Disponibles
- `GET /students/` → Listar estudiantes  
- `GET /students/{student_id}/` → Obtener perfil de estudiante  
- `GET /students/{student_id}/grades/` → Obtener calificaciones de un estudiante  
- `GET /subjects/` → Listar materias  
- `GET /grades/` → Listar calificaciones (filtros: `student_id`, `subject_id`)  
- `GET /enrollments/?student_id={id}` → Verificar materias del estudiante  
- `GET /enrollments/?subject_id={id}` → Obtener estudiantes de una materia  
- `POST /grades/` → Registrar nueva calificación  

**Autenticación:** Todas las peticiones deben incluir el header `x-api-key` con el valor proporcionado.

## Funcionalidades Requeridas

1. Página de Login
   - Formulario para ingresar la **API key**
   - Almacenar la API key en `localStorage` para persistencia
   - Redirigir al **dashboard** tras autenticación exitosa

2. Dashboard de Calificaciones
   - Estadísticas generales del sistema:
     - Total de calificaciones
     - Promedio general
   - Gráfico de distribución de notas por rangos (0-10, 11-15, 16-20)
   - Lista de estudiantes con **mejores y peores promedios**
   - Accesos rápidos a las funciones principales

3. Registro de Calificaciones (Formulario multi-paso)
   1. **Seleccionar estudiante** de una lista  
   2. **Seleccionar materia** (solo mostrar materias en las que está inscrito)  
   3. **Ingresar calificación** (nota, puntaje máximo, comentarios)  
   4. **Confirmar y registrar**
   - Validar que la nota esté dentro del rango permitido (0 a puntaje máximo)

4. Vista de Calificaciones
   - Lista de todas las calificaciones con filtros por:
     - Estudiante (selector desplegable)
     - Materia (selector desplegable)
     - Rango de fechas
     - Rango de calificaciones
   - Mostrar: estudiante, materia, nota, puntaje máximo, porcentaje, fecha, comentarios
   - Ordenamiento por diferentes criterios

5. Reportes Académicos
   - **Reporte por Estudiante**: Mostrar todas las calificaciones con promedio general
   - **Reporte por Materia**: Estadísticas de una materia (promedio, nota más alta/baja)
   - **Ranking de Estudiantes**: Lista ordenada por promedio general
   - **Gráficos de Rendimiento**: Visualización de tendencias y distribuciones

6. Verificaciones del Sistema
   - Comprobar que el estudiante esté **matriculado** en la materia antes de registrar nota
   - Validar rangos numéricos de las calificaciones
   - Prevenir **notas duplicadas** en el mismo día para la misma materia
   - Mostrar **alertas de confirmación** para operaciones importantes

## Flujo de la Aplicación
   1. Usuario ingresa la **API key** en la página de login
   2. Tras autenticación exitosa, se redirige al **dashboard con estadísticas**
   3. Desde el dashboard puede:
      - Ver estadísticas generales del sistema
      - Navegar al registro de nuevas calificaciones
      - Consultar calificaciones existentes
      - Generar reportes académicos
   4. En el registro de calificaciones:
      - Proceso guiado paso a paso
      - Validaciones en tiempo real
      - Confirmación antes de guardar
   5. En consultas y reportes:
      - Filtros avanzados para búsquedas específicas
      - Visualización de estadísticas y gráficos
      - Exportación de datos (opcional)

## Consideraciones Adicionales
   - Se proporcionan **150 llamadas a la API** para completar la prueba.  
     Si se agotan, se descontarán 5 puntos por reiniciar el contador.
   - Puede utilizar el endpoint `/docs` para explorar la API completa
   - Enfóquese en la **funcionalidad** y en la **estructura de componentes** más que en el diseño elaborado
   - Implemente **validaciones robustas** para evitar errores en los datos
   - Considere la **usabilidad** al mostrar grandes cantidades de datos
   - Use bibliotecas de gráficos si están disponibles (ejemplo: **Recharts**)

## Link para el Backend
Ya no funciona :'v
