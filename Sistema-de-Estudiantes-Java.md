Sistema de Estudiantes con Spring

Este proyecto salió de las prácticas de Java del cuarto semestre de Debuggers UTN. La idea es llevar un registro de estudiantes desde un menú en la terminal. Se pueden cargar los datos de una persona, buscarla por ID, corregir su información o darla de baja. Los cambios se guardan en MySQL.

En la carpeta quedaron dos versiones del mismo ejercicio. La versión con JDBC escribe las consultas SQL en un DAO. La de Spring Boot conserva el menú y usa Spring Data JPA para acceder a la base. [Ver el proyecto en GitHub](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/tree/main/Sistemas%20Estudiantes%20Spring)

## Cómo funciona la versión con Spring Boot

Cuando elegís una opción, `EstudiantesApplication` lee lo que ingresaste y llama a `EstudianteServicio`. El servicio usa `EstudianteRepositorio` para leer o guardar datos. El repositorio hereda de `JpaRepository`, que ya ofrece métodos como `findAll`, `findById`, `save` y `delete`.

| Parte | Qué hace |
| --- | --- |
| `EstudiantesApplication` | Inicia Spring Boot y muestra el menú con `CommandLineRunner`. |
| `IEstudianteServicio` y `EstudianteServicio` | Definen e implementan las operaciones sobre los estudiantes. El alta y la modificación comparten el método `guardarEstudiante`. |
| `EstudianteRepositorio` | Accede a MySQL mediante Spring Data JPA. |
| `Estudiantes2026` | Representa un registro de la tabla `estudiantes2026`. Usa Lombok para generar métodos como los getters y setters. |

Cada estudiante tiene nombre, apellido, teléfono y correo. MySQL genera el ID al guardar un registro nuevo.

## Preparar la base de datos

Las dos versiones apuntan a la base `estudiantes` en `localhost:3306`. La versión de Spring tiene `spring.jpa.hibernate.ddl-auto=none`, así que la tabla tiene que existir antes de arrancar. El archivo `estudiantes2026.sql` del repo reúne ejemplos de consultas y operaciones sobre una tabla ya creada. [Ver el archivo SQL](<https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/83f5e775766f2768dec36611e3687275dea6af43/Sistemas%20Estudiantes%20Spring/Sistema%20Estudiantes%20Maven/Listado%20de%20estudiantes/estudiantes2026.sql>)

Si empezás desde cero, podés ejecutar este esquema de ejemplo en una instancia local de MySQL 8.4 o posterior.

```sql
CREATE DATABASE IF NOT EXISTS estudiantes CHARACTER SET utf8mb4;
USE estudiantes;

CREATE TABLE IF NOT EXISTS estudiantes2026 (
    idestudiantes2026 INT NOT NULL AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL,
    apellido VARCHAR(100) NOT NULL,
    telefono VARCHAR(30),
    email VARCHAR(255),
    PRIMARY KEY (idestudiantes2026)
);
```

Usá una cuenta de MySQL con permiso para consultar, insertar, actualizar y eliminar filas en esa tabla.

## Ejecutar la versión con Spring Boot

Para estos pasos usá **JDK 26**. El `pom.xml` fija Java 27, pero Spring Boot 4.1.1 trae Lombok 1.18.46 y el soporte para JDK 27 se incorporó en Lombok 1.18.48. El parámetro `-Djava.version=26` ajusta la compilación para esta ejecución. [Configuración del proyecto](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/83f5e775766f2768dec36611e3687275dea6af43/Sistemas%20Estudiantes%20Spring/Sistema%20Estudiantes%20Springboot/estudiantes/pom.xml) · [Versiones de Lombok](https://projectlombok.org/changelog)

Cloná el repo y entrá en la carpeta que contiene `mvnw` y `mvnw.cmd`.

```bash
git clone https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre.git
cd 'DebuggersUTN-Cuarto-Semestre/Sistemas Estudiantes Spring/Sistema Estudiantes Springboot/estudiantes'
```

Comprobá que `JAVA_HOME` apunte al JDK 26 y que `java -version` muestre esa versión. El proyecto trae Maven Wrapper, que descarga la versión de Maven que necesita.

### Windows con PowerShell 7

```powershell
$env:SPRING_DATASOURCE_USERNAME = 'tu_usuario_mysql'
$env:SPRING_DATASOURCE_PASSWORD = Read-Host -MaskInput 'Contraseña de MySQL'
.\mvnw.cmd '-Djava.version=26' '-DskipTests' package
java -jar target/estudiantes-0.0.1-SNAPSHOT.jar
```

### macOS o Linux con Bash

```bash
export SPRING_DATASOURCE_USERNAME='tu_usuario_mysql'
read -r -s -p 'Contraseña de MySQL: ' SPRING_DATASOURCE_PASSWORD
echo
export SPRING_DATASOURCE_PASSWORD
sh ./mvnw -Djava.version=26 -DskipTests package
java -jar target/estudiantes-0.0.1-SNAPSHOT.jar
```

Las variables de entorno toman el lugar de las credenciales del archivo de configuración. Si tu servidor usa otro puerto o nombre de base, configurá también `SPRING_DATASOURCE_URL`. `-DskipTests` deja para después la prueba de arranque del contexto, que puede llegar al menú interactivo. [Ver la prueba del proyecto](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/83f5e775766f2768dec36611e3687275dea6af43/Sistemas%20Estudiantes%20Spring/Sistema%20Estudiantes%20Springboot/estudiantes/src/test/java/UTN/estudiantes/EstudiantesApplicationTests.java)

## Probar el menú

| Opción | Qué hace |
| --- | --- |
| **1. Listar** | Muestra los estudiantes guardados. |
| **2. Buscar** | Pide el ID y muestra el registro si existe. |
| **3. Agregar** | Pide nombre, apellido, teléfono y correo. La base asigna el ID. |
| **4. Modificar** | Busca por ID y, si encuentra el registro, pide los cuatro datos de nuevo. |
| **5. Eliminar** | Busca por ID y borra el registro si existe. |
| **6. Salir** | Cierra el menú. |

Para hacer una prueba completa, cargá un estudiante de ejemplo, listá los registros para anotar su ID y usalo para buscarlo y editarlo. Después eliminá ese mismo registro y comprobá que ya no aparezca. El menú espera números enteros para las opciones y los ID.

Si falla la conexión al iniciar, comprobá que MySQL esté activo y que el usuario pueda entrar a la base `estudiantes`. Si el error aparece al listar y menciona que falta la tabla, revisá que hayas ejecutado el esquema en esa misma base.

## Ejecutar la versión con JDBC

Importá como proyecto Maven el `pom.xml` de `Sistema Estudiantes Maven/Listado de estudiantes/SistemaEstudiantes` en tu IDE y seleccioná JDK 26. Configurá tu usuario y contraseña de MySQL en tu copia local de `UTN.conexion.Conexion`. Después ejecutá la clase `UTN.presentacion.SistemaEstudiantesApp`. [Ver el POM de JDBC](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/83f5e775766f2768dec36611e3687275dea6af43/Sistemas%20Estudiantes%20Spring/Sistema%20Estudiantes%20Maven/Listado%20de%20estudiantes/SistemaEstudiantes/pom.xml)

El menú tiene las mismas seis opciones. En esta versión, `EstudianteDAO` arma y ejecuta las consultas mediante `PreparedStatement`. Podés comparar, por ejemplo, el alta con `INSERT INTO` en el DAO y el alta con `save` en la versión de Spring. [Ver el DAO](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/83f5e775766f2768dec36611e3687275dea6af43/Sistemas%20Estudiantes%20Spring/Sistema%20Estudiantes%20Maven/Listado%20de%20estudiantes/SistemaEstudiantes/src/main/java/UTN/datos/EstudianteDAO.java) · [Ver el servicio de Spring](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/83f5e775766f2768dec36611e3687275dea6af43/Sistemas%20Estudiantes%20Spring/Sistema%20Estudiantes%20Springboot/estudiantes/src/main/java/UTN/estudiantes/servicio/EstudianteServicio.java)
