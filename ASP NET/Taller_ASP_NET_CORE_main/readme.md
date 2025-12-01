Proyecto ASP.NET Core – Lista de Tareas

Este proyecto fue creado durante el taller titulado "Uso de ASP.NET Core" y se trata de una aplicación web que implementa el patrón Modelo-Vista-Controlador (MVC).

Funcionalidades

Aplicación web desarrollada con ASP.NET Core MVC.

Registro y autenticación de usuarios.

Listas de tareas personalizadas para cada usuario.

Operaciones CRUD sobre tareas: crear, visualizar, actualizar y eliminar.

Filtrado y ordenamiento de tareas según prioridad.

Instrucciones para ejecutar el proyecto
1. Clonar el repositorio
git clone https://github.com/EdgarIvanDelAngel/U7-A1-Pr-ctica-de-taller-Uso-de-ASP.NET-Core-

2. Abrir el proyecto

Inicie la solución en Visual Studio.

3. Configurar la base de datos

Modifique la cadena de conexión en appsettings.json.

Ejecute las migraciones:

dotnet ef database update

4. Ejecutar la aplicación
dotnet run
Acceda a la aplicación en: https://localhost:7236

5. Pasos para el registro
Dentro de la página, debe registrarse como un nuevo usuario y proporcionar un correo electrónico junto con una contraseña válida. Una vez registrado, podrá iniciar sesión con el usuario creado.

Tecnologías empleadas

ASP.NET Core 7.0

Entity Framework Core

SQL Server

Bootstrap (diseño responsivo)