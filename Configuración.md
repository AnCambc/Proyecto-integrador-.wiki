• markdown
# Configuración del Producto y Requerimientos
La configuración de la aplicación se gestiona principalmente a través de archivos '•properties' y variable:
## Archivo "src/main/resources/application.properties'
Contiene la configuración principal del sistema:
* **Conexión a la base de datos:** URL, usuario y contraseña de MySQL.
* **Servidor web:** puerto y contexto de la aplicación.
* **Configuración de logs:** nivel de registro mediante 'logging.level.root'.
Ejemplo de estructura en 'application properties':
'''properties
spring. datasource.url=jdbc:mysql://localhost:3306/db_estuchado_gloria
spring. datasource.username=TU_USUARIO_DB
spring. datasource.password=TU_CONTRASEÑA_DB
server.port=8080 logging. level.root=INFO