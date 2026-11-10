<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Tienda de Libros</span></h1><p><strong><span>Tienda de Libros</span></strong><span> es una aplicación de escritorio desarrollada por el grupo Debuggers UTN para administrar el catálogo y las existencias de una librería. Desde una ventana se pueden consultar los libros registrados, agregar títulos, actualizar sus datos y eliminar registros. Los cambios se guardan en MySQL. </span><a href="https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/tree/main/Tienda_Libros"><span>Código fuente del proyecto</span></a></p><h2><span>Índice</span></h2><ul><li><p><a href="app://-/index.html#funciones"><span>Funciones</span></a></p></li><li><p><a href="app://-/index.html#modelo-de-datos"><span>Modelo de datos</span></a></p></li><li><p><a href="app://-/index.html#arquitectura"><span>Arquitectura</span></a></p></li><li><p><a href="app://-/index.html#configuraci%C3%B3n-y-ejecuci%C3%B3n"><span>Configuración y ejecución</span></a></p></li><li><p><a href="app://-/index.html#prueba-r%C3%A1pida"><span>Prueba rápida</span></a></p></li></ul><h2><span>Funciones</span></h2>
Operación | Cómo se usa
-- | --
Listar | Al iniciar, la aplicación muestra los libros registrados con su ID, título, autor, precio y existencias.
Agregar | Completá los campos del formulario y presioná Agregar.
Modificar | Seleccioná una fila para cargar sus datos en el formulario, editá los campos y presioná Modificar.
Eliminar | Seleccioná una fila y presioná Eliminar. La aplicación borra el registro seleccionado.

<p><span>Por ejemplo, al presionar </span><strong><span>Agregar</span></strong><span>, la vista construye un objeto </span><code><span>Libro</span></code><span> con los datos del formulario. El servicio lo pasa al repositorio para guardarlo en MySQL. Luego, la vista consulta el catálogo actualizado y lo muestra en la tabla. </span><a href="https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/tree/main/Tienda_Libros/src/main/java/utn/tienda_libros"><span>Paquetes del proyecto</span></a></p><h2><span>Configuración y ejecución</span></h2><ol start="1"><li><p><span>Cloná el repositorio y entrá en la carpeta del proyecto.</span></p><pre><code><span>git clone https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre.git
cd DebuggersUTN-Cuarto-Semestre/Tienda_Libros</span></code></pre></li><li><p><span>Abrí </span><code><span>Tienda_Libros</span></code><span> en IntelliJ IDEA como proyecto Maven, seleccioná </span><strong><span>JDK 21</span></strong><span> y habilitá el complemento </span><strong><span>Swing UI Designer</span></strong><span>. El archivo </span><code><span>LibroFrom.form</span></code><span> se compila con el constructor de IntelliJ. En </span><strong><span>Settings → Build, Execution, Deployment → Build Tools → Maven → Runner</span></strong><span>, dejá desmarcada la opción </span><strong><span>Delegate IDE build/run actions to Maven</span></strong><span>. </span><a href="https://support.jetbrains.com/hc/en-us/articles/40253687792402-How-to-configure-GUI-forms-compilation-when-using-Gradle-or-Maven"><span>Guía de JetBrains sobre compilación de formularios</span></a></p></li><li><p><span>Iniciá MySQL y ajustá </span><code><span>spring.datasource.username</span></code><span> y </span><code><span>spring.datasource.password</span></code><span> en </span><code><span>src/main/resources/application.properties</span></code><span> con las credenciales de tu entorno. La conexión apunta a </span><code><span>localhost:3306</span></code><span> y a la base </span><code><span>tienda_libros</span></code><span>. La configuración permite crear la base si falta, siempre que el usuario tenga permisos, y Hibernate actualiza el esquema al arrancar. </span><a href="https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/resources/application.properties"><span>Configuración de la base de datos</span></a></p></li><li><p><span>Ejecutá el método </span><code><span>main</span></code><span> de </span><code><span>TiendaLibrosApplication</span></code><span> desde IntelliJ IDEA. Spring Boot se inicia en modo de escritorio y abre la ventana de Swing. </span><a href="https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/java/utn/tienda_libros/TiendaLibrosApplication.java"><span>Clase de arranque</span></a></p></li></ol><h2><span>Prueba rápida</span></h2><ol start="1"><li><p><span>Agregá un libro de prueba con precio </span><code><span>12500.50</span></code><span> y </span><code><span>5</span></code><span> unidades.</span></p></li><li><p><span>Seleccioná su fila, cambiá las existencias a </span><code><span>8</span></code><span> y presioná </span><strong><span>Modificar</span></strong><span>.</span></p></li><li><p><span>Cerrá y volvé a abrir la aplicación. Comprobá que el registro conserve las </span><code><span>8</span></code><span> unidades.</span></p></li><li><p><span>Seleccioná el libro de prueba y presioná </span><strong><span>Eliminar</span></strong><span>. Verificá que desaparezca de la tabla.</span></p></li></ol></body></html><!--EndFragment-->
</body>
</html># Tienda de Libros

**Tienda de Libros** es una aplicación de escritorio desarrollada por el grupo Debuggers UTN para administrar el catálogo y las existencias de una librería. Desde una ventana se pueden consultar los libros registrados, agregar títulos, actualizar sus datos y eliminar registros. Los cambios se guardan en MySQL. [[Código fuente del proyecto](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/tree/main/Tienda_Libros)](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/tree/main/Tienda_Libros)

## Índice

- [[Funciones](app://-/index.html#funciones)](#funciones)
- [[Modelo de datos](app://-/index.html#modelo-de-datos)](#modelo-de-datos)
- [[Arquitectura](app://-/index.html#arquitectura)](#arquitectura)
- [[Configuración y ejecución](app://-/index.html#configuraci%C3%B3n-y-ejecuci%C3%B3n)](#configuración-y-ejecución)
- [[Prueba rápida](app://-/index.html#prueba-r%C3%A1pida)](#prueba-rápida)

## Funciones

| Operación | Cómo se usa |
| --- | --- |
| **Listar** | Al iniciar, la aplicación muestra los libros registrados con su ID, título, autor, precio y existencias. |
| **Agregar** | Completá los campos del formulario y presioná **Agregar**. |
| **Modificar** | Seleccioná una fila para cargar sus datos en el formulario, editá los campos y presioná **Modificar**. |
| **Eliminar** | Seleccioná una fila y presioná **Eliminar**. La aplicación borra el registro seleccionado. |

Después de cada cambio, la aplicación limpia el formulario y vuelve a consultar la base de datos para actualizar la tabla. Para cargar un precio decimal, usá punto como separador, por ejemplo `12500.50`. Las existencias se ingresan como un número entero. [[Implementación de la ventana](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/java/utn/tienda_libros/vista/LibroFrom.java)](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/java/utn/tienda_libros/vista/LibroFrom.java)

## Modelo de datos

La entidad `Libro` representa cada registro del catálogo. JPA vincula sus campos con la base de datos y MySQL genera el identificador al crear un registro. [[Clase ](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/java/utn/tienda_libros/modelo/Libro.java)`[Libro](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/java/utn/tienda_libros/modelo/Libro.java)`](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/java/utn/tienda_libros/modelo/Libro.java)

| Campo | Tipo Java | Descripción |
| --- | --- | --- |
| `idLibro` | `Integer` | Identificador único generado al guardar un libro nuevo. |
| `nombreLibro` | `String` | Título del libro. |
| `autor` | `String` | Nombre del autor. |
| `precio` | `Double` | Precio registrado. |
| `existencias` | `Integer` | Cantidad de unidades disponibles. |

## Arquitectura

El proyecto usa **Java 21**, **Swing** para la interfaz gráfica y **Spring Boot 4.1.1** para iniciar la aplicación y conectar sus componentes. **Spring Data JPA** se encarga del acceso a MySQL, **Maven** administra las dependencias y **Lombok** genera métodos y constructores del modelo. [[Configuración de Maven](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/pom.xml)](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/pom.xml)

| Capa | Componente | Responsabilidad |
| --- | --- | --- |
| Vista | `LibroFrom.java` y `LibroFrom.form` | Muestran el catálogo y reciben las acciones del usuario. |
| Servicio | `ILibroServicio` y `LibroServicio` | Exponen las operaciones para listar, buscar por ID, guardar y eliminar libros. |
| Repositorio | `LibroRepositorio` | Extiende `JpaRepository<Libro, Integer>` y realiza las operaciones de persistencia. |
| Modelo | `Libro` | Define los datos que se guardan para cada libro. |

Por ejemplo, al presionar **Agregar**, la vista construye un objeto `Libro` con los datos del formulario. El servicio lo pasa al repositorio para guardarlo en MySQL. Luego, la vista consulta el catálogo actualizado y lo muestra en la tabla. [[Paquetes del proyecto](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/tree/main/Tienda_Libros/src/main/java/utn/tienda_libros)](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/tree/main/Tienda_Libros/src/main/java/utn/tienda_libros)

## Configuración y ejecución

1. Cloná el repositorio y entrá en la carpeta del proyecto.

   ```bash
   git clone https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre.git
   cd DebuggersUTN-Cuarto-Semestre/Tienda_Libros
   ```

2. Abrí `Tienda_Libros` en IntelliJ IDEA como proyecto Maven, seleccioná **JDK 21** y habilitá el complemento **Swing UI Designer**. El archivo `LibroFrom.form` se compila con el constructor de IntelliJ. En **Settings → Build, Execution, Deployment → Build Tools → Maven → Runner**, dejá desmarcada la opción **Delegate IDE build/run actions to Maven**. [[Guía de JetBrains sobre compilación de formularios](https://support.jetbrains.com/hc/en-us/articles/40253687792402-How-to-configure-GUI-forms-compilation-when-using-Gradle-or-Maven)](https://support.jetbrains.com/hc/en-us/articles/40253687792402-How-to-configure-GUI-forms-compilation-when-using-Gradle-or-Maven)
3. Iniciá MySQL y ajustá `spring.datasource.username` y `spring.datasource.password` en `src/main/resources/application.properties` con las credenciales de tu entorno. La conexión apunta a `localhost:3306` y a la base `tienda_libros`. La configuración permite crear la base si falta, siempre que el usuario tenga permisos, y Hibernate actualiza el esquema al arrancar. [[Configuración de la base de datos](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/resources/application.properties)](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/resources/application.properties)
4. Ejecutá el método `main` de `TiendaLibrosApplication` desde IntelliJ IDEA. Spring Boot se inicia en modo de escritorio y abre la ventana de Swing. [[Clase de arranque](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/java/utn/tienda_libros/TiendaLibrosApplication.java)](https://github.com/HotCode2025/DebuggersUTN-Cuarto-Semestre/blob/main/Tienda_Libros/src/main/java/utn/tienda_libros/TiendaLibrosApplication.java)

## Prueba rápida

1. Agregá un libro de prueba con precio `12500.50` y `5` unidades.
2. Seleccioná su fila, cambiá las existencias a `8` y presioná **Modificar**.
3. Cerrá y volvé a abrir la aplicación. Comprobá que el registro conserve las `8` unidades.
4. Seleccioná el libro de prueba y presioná **Eliminar**. Verificá que desaparezca de la tabla.