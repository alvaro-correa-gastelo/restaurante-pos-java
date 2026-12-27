# Sabor Peruano: punto de venta para restaurante

Aplicación de escritorio en Java para manejar la carta, el personal, los insumos y las ventas de un restaurante. Lo hice para aprender análisis y diseño de sistemas; no está pensado para un negocio real.

![Módulo de ventas](docs/images/ventas.png)

## Qué hace

- Ingreso con usuario y contraseña
- Registro de ventas y su detalle
- Gestión de la carta, los insumos y los trabajadores
- Historial de ventas con filtro por fechas
- Reporte de ventas en PDF con JasperReports

| Ingreso | Historial de ventas | Reporte en PDF |
|---|---|---|
| ![Ingreso](docs/images/login.png) | ![Historial](docs/images/estadisticas-ventas.png) | ![Reporte](docs/images/reporte-ventas-jasper.png) |

## Cómo está hecho

Java 19, Swing con FlatLaf, MySQL por JDBC, Maven y JasperReports.

El código separa pantallas (`Views`), lógica (`Controllers`), acceso a datos (`DAO`) y modelos (`Models`). Cada DAO cumple una interfaz (`Interfaces`).

## Para ejecutarlo

1. Instala JDK 19, Maven y MySQL 8.
2. Crea la base `bd_saborperuano`. **El script de la base no está en el repositorio**, así que hay que armar las tablas a partir de los DAO.
3. Pon tus datos de conexión en `src/main/resources/properties.properties`.
4. Abre el proyecto en tu IDE y ejecuta `com.saborperuano.sistema.LanzadorApp`.

Varias dependencias del `pom.xml`, como JasperReports 6.0.0, se instalaron a mano en mi Maven local. En otra computadora hay que instalarlas igual o reemplazarlas por las versiones públicas.

## Qué mejoraría

- Incluir el script de la base con datos de ejemplo
- Agregar pruebas automáticas
- Usar solo dependencias públicas de Maven

## Autor

Álvaro Correa · [LinkedIn](https://www.linkedin.com/in/alvarocorreagastelo/)
