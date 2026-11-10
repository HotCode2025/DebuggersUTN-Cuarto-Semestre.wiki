# Sistema de Estudiantes

Proyecto del grupo Debuggers UTN para administrar estudiantes desde un menú de consola. Incluye dos implementaciones del mismo sistema. La primera accede a MySQL con Java y JDBC, y la segunda usa Spring Boot con Spring Data JPA. Las dos trabajan con los mismos datos y ofrecen las mismas operaciones de alta, baja, modificación y consulta (CRUD). [Repositorio de Debuggers UTN](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre)

## Menú de la aplicación

| Opción | Operación |
| --- | --- |
| 1 | Listar los estudiantes registrados. |
| 2 | Buscar un estudiante por su ID. |
| 3 | Agregar un estudiante con nombre, apellido, teléfono y correo electrónico. |
| 4 | Modificar los datos de un estudiante por su ID. |
| 5 | Eliminar un estudiante por su ID. |
| 6 | Salir de la aplicación. |

## 1. Versión manual con Java y JDBC

Maven compila el proyecto y descarga MySQL Connector/J. El programa se encarga de abrir la conexión, preparar las consultas SQL y convertir las filas devueltas por MySQL en objetos Java. [Carpeta de la versión manual](Sistema%20Estudiantes%20Maven/Listado%20de%20estudiantes/SistemaEstudiantes)

| Clase | Responsabilidad |
| --- | --- |
| `SistemaEstudiantesApp` | Muestra el menú, lee la entrada con `Scanner` y llama al DAO según la opción elegida. |
| `Estudiante` | Representa un registro con ID, nombre, apellido, teléfono y correo electrónico. |
| `EstudianteDAO` | Implementa el acceso a datos con JDBC. Escribe las consultas, asigna los parámetros con `PreparedStatement`, lee los resultados y cierra la conexión. |
| `Conexion` | Carga el controlador de MySQL y abre la conexión con `DriverManager`. |

Por ejemplo, al buscar un estudiante, el menú le pasa el ID al DAO. El DAO ejecuta un `SELECT` con ese ID y, si encuentra una fila, carga sus datos en el objeto `Estudiante`.

## 2. Versión con Spring Boot y Spring Data JPA

Spring Boot inicia el contexto de la aplicación, configura la conexión a MySQL e inyecta el servicio y el repositorio. El menú se ejecuta mediante `CommandLineRunner` y la aplicación funciona en modo de consola. [Carpeta de la versión con Spring Boot](Sistema%20Estudiantes%20Springboot/estudiantes)

| Clase o archivo | Responsabilidad |
| --- | --- |
| `EstudiantesApplication` | Inicia Spring Boot y ejecuta el menú. Cada opción llama al servicio correspondiente. |
| `Estudiantes2026` | Entidad JPA asociada a la tabla `estudiantes2026`. MySQL genera el ID al insertar y Lombok genera métodos como los getters y setters. |
| `IEstudianteServicio` y `EstudianteServicio` | Definen e implementan las operaciones que usa el menú. El servicio delega el acceso a los datos al repositorio. |
| `EstudianteRepositorio` | Extiende `JpaRepository` y hereda `findAll`, `findById`, `save` y `delete`. Hibernate se encarga de traducir las operaciones a SQL. |
| `application.properties` | Configura la conexión a MySQL, el manejo del esquema y el modo de consola. |

Para la misma búsqueda por ID, el menú llama al servicio y este usa `findById` del repositorio. Si el registro existe, el menú recibe una entidad con sus datos. Para modificarlo, la aplicación busca primero el registro, actualiza sus campos y lo guarda con `save`.

## Preparar la base de datos

Las dos versiones apuntan por defecto a `localhost:3306` y usan la base `estudiantes` y la tabla `estudiantes2026`. Spring espera que la tabla exista, porque la configuración tiene `spring.jpa.hibernate.ddl-auto=none`. El archivo SQL del repositorio contiene ejemplos de consultas para esa tabla. [Ver consultas de ejemplo](Sistema%20Estudiantes%20Maven/Listado%20de%20estudiantes/estudiantes2026.sql)

Con MySQL iniciado, ejecutá este esquema de ejemplo para crear la base y la tabla si todavía no existen.

```sql
CREATE DATABASE IF NOT EXISTS estudiantes CHARACTER SET utf8mb4;
USE estudiantes;

CREATE TABLE IF NOT EXISTS estudiantes2026 (
    idestudiantes2026 INT NOT NULL AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(255),
    apellido VARCHAR(255),
    telefono VARCHAR(255),
    email VARCHAR(255)
);
```

## Ejecutar el proyecto

Cloná el repositorio y entrá en la carpeta que contiene las dos versiones. La primera compilación requiere acceso a Internet para descargar las dependencias.

```bash
git clone https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre.git
cd "DebuggersUTN-Cuarto-Semestre/Sistemas Estudiantes Spring"
```

### Java y JDBC

La versión manual usa Java 26 y MySQL Connector/J 26.7.0. Para compilarla, necesitás JDK 26 y Maven. [Ver configuración de Maven](Sistema%20Estudiantes%20Maven/Listado%20de%20estudiantes/SistemaEstudiantes/pom.xml)

Abrí `src/main/java/UTN/conexion/Conexion.java` dentro del proyecto Maven y ajustá `usuario` y `password` a tu instalación de MySQL. Si usás otro host o puerto, ajustá también `url`.

Desde `Sistemas Estudiantes Spring`, ejecutá estos comandos en PowerShell.

```powershell
cd "Sistema Estudiantes Maven/Listado de estudiantes/SistemaEstudiantes"
mvn compile dependency:copy-dependencies
java -cp "target/classes;target/dependency/*" UTN.presentacion.SistemaEstudiantesApp
```

En Linux o macOS, usá `java -cp "target/classes:target/dependency/*" UTN.presentacion.SistemaEstudiantesApp` después de compilar.

### Spring Boot

Esta versión usa Java 27 y Spring Boot 4.1.1. Necesitás JDK 27. El proyecto incluye Maven Wrapper para descargar la versión de Maven que necesita. [Ver configuración de Maven](Sistema%20Estudiantes%20Springboot/estudiantes/pom.xml)

Dentro del proyecto Spring, ajustá `spring.datasource.username` y `spring.datasource.password` en `src/main/resources/application.properties`. Si tu servidor usa otro host o puerto, actualizá `spring.datasource.url`.

Desde `Sistemas Estudiantes Spring`, ejecutá estos comandos en PowerShell.

```powershell
cd "Sistema Estudiantes Springboot/estudiantes"
.\mvnw.cmd -DskipTests package
java -jar target/estudiantes-0.0.1-SNAPSHOT.jar
```

En Linux o macOS, reemplazá `.\mvnw.cmd -DskipTests package` por `sh ./mvnw -DskipTests package`.

### Probar ambas versiones con los mismos datos

Agregá un estudiante con la opción **3** en una versión y usá la opción **1** para ver el ID asignado. Cerrala con la opción **6**, abrí la otra versión y buscá ese ID con la opción **2**. Si las dos apuntan a la misma base, vas a encontrar el mismo registro.
