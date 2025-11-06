# UESAN Logística - Backend API

Backend API para el sistema de gestión logística de UESAN, desarrollado con ASP.NET Core.

## 🚀 Tecnologías

- ASP.NET Core 8.0
- Entity Framework Core
- SQL Server
- C#

## 📋 Requisitos Previos

- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- [SQL Server](https://www.microsoft.com/sql-server) o SQL Server Express
- Visual Studio 2022 o Visual Studio Code (recomendado)

## ⚙️ Configuración

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/[tu-usuario]/UESAN.Logistica.Backend.git
   cd UESAN.Logistica.Backend
   ```

2. **Configurar la base de datos**
   
   Edita el archivo `UESAN.Logistica.API/appsettings.json` y configura tu cadena de conexión:
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Server=localhost;Database=LogisticaDB;Trusted_Connection=True;TrustServerCertificate=True"
     }
   }
   ```

3. **Restaurar dependencias**
   ```bash
   dotnet restore
   ```

4. **Aplicar migraciones de base de datos**
   ```bash
   cd UESAN.Logistica.API
   dotnet ef database update
   ```

## 🏃‍♂️ Ejecución

### Usando .NET CLI

```bash
cd UESAN.Logistica.API
dotnet run
```

La API estará disponible en: `http://localhost:5000`

### Usando Visual Studio

1. Abre el archivo `UESAN.Logistica.sln`
2. Presiona F5 o haz clic en "Run"

## 📚 Documentación de la API

Una vez que la aplicación esté corriendo, puedes acceder a:

- Swagger UI: `http://localhost:5000/swagger`

## 🗂️ Estructura del Proyecto

```
UESAN.Logistica.API/
├── Controllers/        # Controladores de la API
├── Data/              # Contexto de base de datos y modelos
├── Models/            # Modelos de datos
├── Services/          # Lógica de negocio
├── Program.cs         # Punto de entrada de la aplicación
└── appsettings.json   # Configuración
```

## 🔐 Endpoints de Autenticación

### Registro
```
POST /api/auth/register
Content-Type: application/json

{
  "firstName": "Juan",
  "lastName": "Pérez",
  "email": "juan@example.com",
  "password": "Password123!"
}
```

### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "juan@example.com",
  "password": "Password123!"
}
```

## 📦 Endpoints de Productos

### Listar productos
```
GET /api/products
Authorization: Bearer {token}
```

### Crear producto
```
POST /api/products
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Producto 1",
  "description": "Descripción",
  "price": 100.00,
  "stock": 50
}
```

## 🤝 Contribución

1. Fork el proyecto
2. Crea tu rama de feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

## 📝 Licencia

Este proyecto es privado y pertenece a UESAN.

## 👥 Autores

- Tu Nombre - [GitHub](https://github.com/tu-usuario)

## 📧 Contacto

Para consultas, contacta a: [tu-email@uesan.edu.pe]
