# MUNDORA — Desarrollo del proyecto

## ¿Qué es MUNDORA?

MUNDORA es un proyecto académico de comercio electrónico orientado a productos de diseño argentino para el hogar: mesas, sillas, cuadros, jarrones, macetas, lámparas y cortinas, entre otros.

La propuesta parte de un negocio ficticio que comenzó vendiendo por redes sociales y en ferias. A medida que aumentaron las ventas, aparecieron dificultades para mantener actualizado el stock, organizar los pedidos y comunicar el estado de las compras.

El proyecto busca resolver esas necesidades mediante una plataforma que reúna el catálogo, la gestión de tiendas, las compras, los pagos y el seguimiento de pedidos.

Su identidad se resume en el lema:

> Diseño argentino, para tu día a día.

## Objetivos

- Mostrar los productos en un catálogo público organizado.
- Permitir que cada usuario cree y administre su cuenta.
- Ofrecer herramientas para que los vendedores gestionen sus tiendas y productos.
- Incorporar un carrito de compras y un proceso de compra por etapas.
- Integrar Mercado Pago para realizar pagos de prueba.
- Actualizar las compras y los pedidos a partir de la confirmación del pago.
- Controlar el stock y los cambios de estado de los pedidos.
- Mantener una identidad visual común en toda la plataforma.
- Documentar la instalación y el funcionamiento del proyecto.

## Tecnologías utilizadas

| Tecnología | Uso |
|---|---|
| Python | Desarrollo de la lógica del sistema. |
| Django | Modelos, vistas, formularios, autenticación, permisos y administración. |
| MySQL | Almacenamiento de los datos. |
| HTML y plantillas de Django | Estructura de las páginas y presentación de información dinámica. |
| CSS | Diseño visual, distribución de contenido y temas claro y oscuro. |
| JavaScript | Comportamientos de la interfaz, como el cambio de tema. |
| Mercado Pago | Integración del proceso de pago en un entorno de pruebas. |
| ngrok | Acceso público temporal al servidor local y recepción de notificaciones. |
| Git y GitHub | Control de versiones y organización del trabajo. |

## Organización de la plataforma

MUNDORA contempla tres formas principales de uso.

### Comprador

Puede consultar el catálogo, registrarse, iniciar sesión, administrar sus datos, agregar productos al carrito, realizar una compra y consultar sus pedidos.

### Vendedor

Puede gestionar su tienda, cargar productos, definir variantes, administrar imágenes y consultar los pedidos correspondientes a sus ventas.

### Administrador

Utiliza el panel de administración para gestionar los datos y revisar tiendas y productos.

Las operaciones se restringen según el usuario autenticado, sus permisos y la propiedad de los registros.

## Forma de trabajo

El desarrollo se organizó en once sprints, numerados del 0 al 10.

Se comenzó por la estructura del proyecto y el modelo de datos. Luego se incorporaron las cuentas, el catálogo, el carrito y los pedidos. Una vez construido ese recorrido, se completó la integración de pagos y se trabajó sobre la presentación visual y la documentación.

Cada etapa incluyó comprobaciones de las funciones incorporadas y correcciones sobre los problemas encontrados. Se combinaron pruebas manuales desde la interfaz con consultas desde la terminal y pruebas automatizadas en puntos concretos.

Los avances se registraron mediante commits para conservar el historial de cambios.

La siguiente descripción refleja el recorrido realizado. Algunas funciones se revisaron en más de un sprint a medida que se integraban con el resto del sistema.

---

## Sprint 0 — Preparación del proyecto

### Objetivo

Establecer la estructura inicial y preparar el entorno de desarrollo.

### Trabajo realizado

- Creación del entorno virtual.
- Instalación de Django y las dependencias iniciales.
- Creación del proyecto y organización de sus aplicaciones.
- Configuración inicial del servidor de desarrollo.
- Preparación de las variables de entorno.
- Configuración de `.gitignore` para excluir credenciales y archivos locales.
- Inicio del control de versiones.

### Resultado

Se obtuvo una base ejecutable sobre la cual construir las funciones del comercio electrónico.

---

## Sprint 1 — Base de datos y estructura comercial

### Objetivo

Representar las entidades principales del negocio y conectarlas con MySQL.

### Trabajo realizado

- Configuración de la conexión a MySQL.
- Definición de modelos iniciales para tiendas y categorías.
- Organización de categorías mediante relaciones jerárquicas.
- Incorporación de identificadores para las URL.
- Creación y aplicación de migraciones.
- Registro de modelos en el administrador de Django.
- Configuración de nombres y descripciones en español.

También se definieron decisiones del negocio, como la relación de una tienda con su propietario y el uso de una ubicación de despacho por tienda.

### Resultado

La plataforma contó con una estructura persistente para organizar las tiendas y clasificar los productos.

---

## Sprint 2 — Productos, variantes e imágenes

### Objetivo

Permitir la carga de productos y sus distintas presentaciones.

### Trabajo realizado

- Desarrollo de los modelos y formularios de productos.
- Asociación de cada producto con su tienda y categoría.
- Incorporación de variantes con características como color, material y medidas.
- Gestión de precios y unidades disponibles.
- Incorporación de imágenes y galería.
- Validación de archivos para evitar la carga de contenido que no fuera una imagen.
- Validación de combinaciones repetidas de variantes.
- Corrección del tratamiento de filas vacías en los formularios.
- Incorporación de controles para eliminar variantes existentes.

### Resultado

Los vendedores pudieron representar productos con distintas características y acompañarlos con imágenes.

Esta etapa requirió revisar especialmente las validaciones para evitar registros duplicados o incompletos.

---

## Sprint 3 — Cuentas, permisos y revisión

### Objetivo

Incorporar la identificación de usuarios y controlar el acceso a las operaciones.

### Trabajo realizado

- Creación del usuario personalizado.
- Desarrollo del registro de cuentas.
- Incorporación de datos personales, teléfono y domicilio.
- Inicio de sesión con nombre de usuario o correo electrónico.
- Cierre de sesión.
- Creación de la sección “Mi cuenta”.
- Validación de contraseñas y datos de registro.
- Restricción de operaciones según el usuario y la propiedad de los registros.
- Desarrollo del circuito de revisión de tiendas y productos.
- Presentación de estados y observaciones de revisión.

Se contemplaron estados como pendiente, aprobada y rechazada, junto con avisos que permiten distinguir las publicaciones que todavía están en revisión.

### Resultado

La plataforma pudo diferenciar usuarios y aplicar controles sobre las funciones de comprador, vendedor y administrador.

---

## Sprint 4 — Catálogo público

### Objetivo

Ofrecer una interfaz para explorar los productos disponibles.

### Trabajo realizado

- Desarrollo del listado público de productos.
- Creación de la página de detalle.
- Presentación de imágenes, precios y variantes.
- Incorporación de herramientas de búsqueda y filtrado.
- Implementación de la paginación.
- Ajuste del listado para mostrar 30 productos por página.
- Aplicación de reglas de visibilidad según el estado de las publicaciones.
- Desarrollo de la estructura visual compartida.
- Incorporación de los temas claro y oscuro.

### Resultado

Se construyó el recorrido público de navegación: ingresar al catálogo, explorar productos y consultar sus detalles antes de comprar.

---

## Sprint 5 — Carrito y creación de compras

### Objetivo

Conectar la selección de productos con el inicio de una compra.

### Trabajo realizado

- Incorporación de productos y variantes al carrito.
- Gestión de cantidades y eliminación de artículos.
- Cálculo de importes.
- Validación de disponibilidad.
- Desarrollo de la revisión previa a la compra.
- Creación de compras pendientes.
- Organización de los pedidos correspondientes a cada tienda.

Durante esta etapa se consolidó la diferencia entre una compra y un pedido: una compra reúne la operación del comprador y puede generar pedidos para distintas tiendas.

### Resultado

El comprador pudo seleccionar artículos, revisar su selección y generar una compra pendiente para continuar con el pago.

---

## Sprint 6 — Confirmación de compras y control de stock

### Objetivo

Preparar la lógica interna que se ejecuta cuando una compra recibe la confirmación del pago.

### Trabajo realizado

- Organización de las reglas de negocio en servicios.
- Validación de los cambios de estado de las compras.
- Desarrollo de la actualización de los pedidos asociados.
- Incorporación del control de stock vinculado a la confirmación.
- Tratamiento de verificaciones repetidas para evitar duplicar efectos.
- Incorporación de una prueba automatizada del flujo de pago acreditado.
- Ajuste de los permisos de la base de datos para ejecutar las pruebas.

### Resultado

Se estableció la lógica que permite pasar de una compra pendiente a una confirmada y actualizar sus registros relacionados.

Esta base se utilizó posteriormente al conectar la confirmación real del proveedor en el entorno de pruebas.

---

## Sprint 7 — Gestión de pedidos y modalidades de entrega

### Objetivo

Completar la organización de los pedidos y las opciones para recibir los productos.

### Trabajo realizado

- Incorporación de las modalidades de envío y retiro.
- Presentación de los datos necesarios para cada modalidad.
- Desarrollo de las vistas de pedidos para compradores y vendedores.
- Gestión de los cambios de estado durante la preparación y entrega.
- Incorporación de validaciones sobre las acciones disponibles.
- Revisión de los flujos de cancelación y sus efectos.
- Comprobación de la coherencia entre compras, pedidos y stock.

### Resultado

Los usuarios pudieron consultar cómo recibir sus productos y seguir el avance de los pedidos, mientras que los vendedores contaron con herramientas para gestionar su preparación.

---

## Sprint 8 — Integración de Mercado Pago y pruebas completas

### Objetivo

Completar el recorrido desde la compra pendiente hasta la acreditación del pago y su actualización en MUNDORA.

### Trabajo realizado

- Incorporación de un simulador propio de costos de envío.
- Inclusión del costo de entrega en el total de la compra.
- Configuración de las credenciales de prueba mediante variables de entorno.
- Integración con la API de órdenes de Mercado Pago.
- Creación del enlace para realizar el pago.
- Configuración de las direcciones de regreso a MUNDORA.
- Implementación del endpoint de notificaciones o webhooks.
- Uso de ngrok para que Mercado Pago pudiera comunicarse con el servidor local.
- Validación de la firma de las notificaciones.
- Consulta del estado de la orden al proveedor.
- Comprobación de la referencia de la compra y de los importes.
- Actualización automática de la compra y sus pedidos después de la acreditación.

### Problemas resueltos

La integración requirió distinguir entre la creación de una orden y la acreditación de un pago. Una respuesta `201 Created` confirmaba que la orden se había creado, pero no que estuviera pagada.

También se corrigieron problemas de configuración del entorno de pruebas y de validación de notificaciones.

En las pruebas realizadas, el correo del comprador debía utilizar el dominio `@testuser.com` para que el flujo lo reconociera como un usuario de prueba.

Para validar la firma de las notificaciones de órdenes, se corrigió la normalización del identificador utilizado en el cálculo HMAC, convirtiéndolo a minúsculas.

### Resultado

Se verificó el circuito completo en el entorno de pruebas:

1. Crear una compra en MUNDORA.
2. Acceder al pago en Mercado Pago.
3. Completar el pago de prueba.
4. Regresar a MUNDORA.
5. Recibir y validar la notificación.
6. Confirmar automáticamente la compra y actualizar los pedidos.

El simulador de envío permite estimar costos dentro del proyecto; no representa una integración con una empresa de logística.

---

## Sprint 9 — Interfaz y administración de la cuenta

### Objetivo

Unificar el diseño y mejorar las pantallas utilizadas por compradores y vendedores.

### Trabajo realizado

- Aplicación de estilos al inicio de sesión y al registro.
- Rediseño de la sección “Mi cuenta”.
- Incorporación de la edición de datos personales.
- Incorporación de la eliminación de cuenta con confirmación y restricciones.
- Aplicación de estilos al panel del vendedor.
- Mejoras en las páginas de creación y edición de productos.
- Mejoras en la administración de variantes y galería.
- Rediseño de los accesos al catálogo, cuenta, carrito y compras.
- Ajuste del control de tema claro y oscuro.
- Unificación de botones y acciones.
- Reorganización de la información de las compras pendientes.
- Revisión de textos para hacerlos más directos y evitar repeticiones.
- Adaptación visual del administrador a la identidad de MUNDORA.

### Resultado

Se consiguió una presentación más consistente entre las distintas secciones y se ampliaron las herramientas de administración de la cuenta.

La eliminación de cuentas quedó sujeta a restricciones para conservar registros relacionados con la actividad comercial.

---

## Sprint 10 — Documentación, entrega y revisión final

### Objetivo

Preparar el proyecto para su instalación, revisión y presentación.

### Trabajo realizado

- Redacción del README.
- Documentación de los pasos de instalación.
- Organización de las dependencias.
- Preparación de un archivo de ejemplo para las variables de entorno.
- Documentación de la configuración de MySQL.
- Registro de las indicaciones para utilizar Mercado Pago y ngrok.
- Preparación del guion de exposición.
- Organización de la presentación por sprints, con referencias al código y a las pantallas.
- Revisión de detalles visuales pendientes.
- Incorporación de la redirección desde la ruta principal hacia el catálogo.
- Registro de los cambios finales mediante commits.
- Entrega al equipo para una revisión funcional más amplia.

### Ajustes durante la revisión

El acceso público con ngrok permitió detectar errores de configuración relacionados con:

- `ALLOWED_HOSTS`, que define los dominios aceptados por Django.
- `CSRF_TRUSTED_ORIGINS`, que define los orígenes de confianza para el envío de formularios.
- La escritura exacta del dominio utilizado por el túnel.

Estos ajustes forman parte de la preparación del entorno de demostración.

### Resultado

El proyecto quedó preparado para la revisión del equipo y la presentación académica, con documentación de instalación y un guion de exposición.

Las observaciones que surjan de esa revisión se utilizan para realizar correcciones puntuales.

---

## Aprendizajes del desarrollo

### Integración entre módulos

Una función no termina cuando funciona de manera aislada. El carrito, las compras, los pedidos, el stock y los pagos deben mantener datos y estados coherentes entre sí.

### Confirmación de pagos

El regreso del navegador desde Mercado Pago no constituye por sí mismo una confirmación. La actualización de la compra debe apoyarse en la información verificada del proveedor.

### Validación de datos

Las validaciones en formularios y modelos ayudan a evitar variantes duplicadas, archivos incorrectos, cantidades inválidas y operaciones que no corresponden al usuario.

### Configuración del entorno

Las credenciales, los dominios públicos y las variables de entorno influyen directamente en el funcionamiento de la integración. Un error pequeño en una dirección puede impedir el acceso o bloquear un formulario.

### Experiencia de uso

La revisión visual permitió detectar pantallas que funcionaban, pero todavía necesitaban una mejor distribución, separación entre elementos o textos más claros.

## Alcance de la entrega

MUNDORA integra un catálogo público, cuentas de usuario, gestión de tiendas y productos, carrito, compras, pedidos y pagos de prueba mediante Mercado Pago.

La entrega corresponde a un proyecto académico. Los pagos se verificaron en un entorno de pruebas, los costos de envío se calculan mediante un simulador propio y ngrok se utiliza para exponer temporalmente el servidor local durante las demostraciones.

La revisión del equipo continúa como parte del cierre, con correcciones sobre los problemas que se detecten.