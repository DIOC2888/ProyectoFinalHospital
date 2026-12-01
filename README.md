SIGAH — Sistema de Gestión Administrativa Hospitalaria

SIGAH es una aplicación de escritorio desarrollada en Java que permite administrar pacientes, médicos, especialidades, citas médicas y usuarios de un hospital.

Integrantes:
- Blanca Zeledón
- Denis Ortega
- Joshua Donaire
- Andy Rueda

Funcionalidades

- Registro y gestión de pacientes y médicos.
- Administración de especialidades médicas.
- Programación, actualización y cancelación de citas.
- Inicio de sesión y control de acceso por roles.
- Protección de contraseñas mediante PBKDF2.
- Dashboard con información administrativa.
- Reportes generales e individuales mediante Jaspersoft Studio.

Tecnologías utilizadas

- Java y JavaFX
- FXML y Scene Builder
- PostgreSQL
- JPA e Hibernate
- Maven
- Jaspersoft Studio
- Git y GitHub

Arquitectura

El proyecto utiliza una arquitectura por capas, separando los modelos, vistas, controladores y objetos de acceso a datos (DAO), facilitando el mantenimiento y la reutilización del código.

Configuración

1. Clonar el repositorio.

2. Abrir el proyecto en IntelliJ IDEA.

3. Ejecutar el archivo "Script.sql" en PostgreSQL.

4. Cargar las dependencias mediante Maven.

5. Configurar las variables de entorno:
   
   - "DB_URL": URL de conexión a PostgreSQL.
   - "DB_USER": usuario de PostgreSQL.
   - "DB_PASSWORD": contraseña de PostgreSQL.

6. Ejecutar la aplicación.

Reportes

El proyecto cuenta con dos reportes desarrollados en Jaspersoft Studio:

- Reporte general: listado de citas médicas y estadísticas por estado.
- Reporte individual: información detallada de una cita seleccionada mediante el parámetro "ID_CITA".

Los reportes requieren configurar un Data Adapter conectado a PostgreSQL.

Propósito

Proyecto académico orientado a digitalizar y optimizar los procesos administrativos hospitalarios, garantizando una mejor organización e integridad de la información.
