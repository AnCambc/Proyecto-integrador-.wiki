Para ejecutar, desarrollar o implementar la solución se requieren los siguientes componentes:
* **IDE y Servidor de Aplicaciones / Web:** Apache NetBeans y Apache Tomcat
* **Base de Datos:** MySQL.
* **Lenguaje:** Java Development Kit (JDK) 17
* **Gestor de Construcción y Dependencias:** Apache Maven 3.8.
* **Dependencias Adicionales (`pom.xml`):** Spring Data, Spring Web, MySQL Connector y JUnit 5 

## Instalación del Ambiente de Desarrollo
Para instalar y preparar el entorno local:
1. Clona el repositorio en tu equipo:
   `git clone https://github.com/AnCambc/Proyecto-integrador-.git`
   `cd Proyecto-integrador-`
2. Asegúrate de tener Apache Maven instalado previamente para poder compilar y ejecutar el proyecto:
   `mvn clean install`
3. Crea una base de datos vacía en tu servidor local de MySQL.
4. Configura el producto abriendo `src/main/resources/application.properties` con los datos de conexión de tu base de datos.
5. Ejecuta la aplicación desde Apache NetBeans o con Maven.

## Ejecución de Pruebas Manuales (JUnit)
Las pruebas unitarias se ejecutan con `PedidoServiceTest.java` mediante Maven:
`mvn test`

Al terminar, revisa el reporte generado con los resultados de `Tests run`, `Failures` y `Errors`.

## Implementación en Producción (Ambiente Local con Tomcat)
Para desplegar en un entorno local con Apache Tomcat:
1. Cambia el empaquetado en `pom.xml` a `<packaging>war</packaging>`.
2. Genera el paquete `.war` con Maven:
   `mvn clean package -DskipTests`
3. Copia el archivo `.war` generado dentro de la carpeta `target/` hacia la carpeta `webapps/` de tu instalación de Apache Tomcat e inicia el servidor.

---