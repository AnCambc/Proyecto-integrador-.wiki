
¡Gracias por tu interés! Para contribuir a este proyecto, sigue el flujo de trabajo de GitHub:
1. **Reportar issue:** si encuentras un error o tienes una sugerencia de mejora, crea un nuevo *Issue* en el repositorio.
2. **Clonar repositorio:** clona el repositorio en tu entorno local para trabajar en una solución:
   ```bash
   git clone https://github.com/AnCambc/Proyecto-integrador-.git.
3. **Crear una nueva rama (*branch*):** crea una rama local en tu espacio de trabajo utilizando un nombre descriptivo, por ejemplo `feature/reporte-diario` o `fix/validacion-cantidad` (`git checkout -b feature/nueva-caracteristica`).
4. **Desarrollar y realizar pruebas:** realiza tus cambios en el código asegurándote de no romper la funcionalidad existente ejecutando las pruebas unitarias (`mvn test`).
5. **Hacer commit:** realiza *commits* con mensajes claros y concisos (`git commit -m "feat: Agrega funcionalidad de registro de nuevo pedido"`).
6. **Subir cambios (*push*):** sube tu rama a tu *fork* remoto o al repositorio principal de GitHub (`git push origin feature/nueva-caracteristica`).
7. **Enviar pull request:**
   * Ve al repositorio principal en GitHub.
   * Crea un *Pull Request* desde tu rama y haz clic en **Compare & pull request**.
   * Describe los cambios realizados y referencia el *Issue* que soluciona.
   * El equipo revisa tu PR y se responde a los comentarios hasta que sea aprobado.
   * Una vez aprobado, se realiza el **Merge** de tu rama.

---

## Fortalezas del Proyecto
* **Arquitectura en capas:** separación clara entre controladores web, lógica de negocio (`PedidoService`), acceso a datos y base de datos relacional.
* **Trazabilidad y control de estados:** seguimiento estructurado del ciclo de vida de cada pedido (`REGISTRADO`, `EN PROCESO`, `COMPLETADO`) para evitar duplicidad y retrasos.
* **Validación y calidad de código:** reglas de negocio centralizadas y respaldadas por pruebas unitarias automatizadas con JUnit 5 (`PedidoServiceTest`).
* **Flujo colaborativo e Integración Continua:** control de versiones con Git/GitHub mediante ramas, *Issues*, *Pull Requests* y ejecución automatizada de pruebas con Maven.



---

## Roadmap
Para implementar nuevos requerimientos en el futuro se planean las siguientes mejoras y futuras versiones del sistema:
* **V1.1 (Reportes y Dashboard):** implementar gráficos estadísticos de producción y tiempos de ciclo donde indiquen tiempo de trabajo y producción hasta la entrega.
* **V1.2 (Notificaciones):** integración con sistema de correo electrónico para notificar al área de despacho cuando un pedido pase a estado `"Completado"`.
* **V2.0 (Integración ERP):** automatizar la recepción de pedidos mediante integración con un sistema ERP.
* **Gestión de Materia Prima:** contar con un módulo para vincular el consumo de cada producto por cada orden de producción.