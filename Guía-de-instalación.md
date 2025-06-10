### Sigue los pasos a continuación para instalar y ejecutar el proyecto localmente:

1. **Descargar el archivo WAR:**

   * [`MalaK_Hotels.war`](#)
     *Este archivo contiene el despliegue del proyecto para el servidor Apache Tomcat.*

2. **Importar en Eclipse:**

   * Abre **Eclipse IDE** (versión JavaSE-21).
   * Importa el archivo `.war` como un proyecto dinámico web.
   * Asegúrate de que la versión de Tomcat está en 10.1

3. **Importar la base de datos:**

   * Descarga el archivo SQL: [`jsp_malakahotels.sql`](#).
   * Abre **MySQL Workbench**.
   * Realiza un **Data Import** desde la pestaña **Server** y ejecuta la creación del esquema en uno nuevo.
   * El nombre del esquema debe ser el mismo: _"jsp_malakhotels"_

4. **Ejecutar el servidor en Eclipse:**

   * Click derecho en el proyecto y selecciona _"Run As > Run on server"_