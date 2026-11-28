# Student Project Management System

A full-stack application for managing academic projects, student allocations, tasks, scores, departments, users, and role-based access. The system provides separate dashboards and permissions for administrators, faculty, and students.

## Technology stack

| Area | Technology |
| --- | --- |
| Frontend | React 19, Vite 8, React Router, Axios, Tailwind CSS |
| Backend | ASP.NET Core 10 Web API, Entity Framework Core 10 |
| Database | Microsoft SQL Server |
| Authentication | JWT bearer tokens and BCrypt password hashing |
| Validation | FluentValidation |
| API documentation | Swagger UI and Scalar (development environment) |
| Image storage | Cloudinary (profile images) |

## Features

- JWT-based registration, login, logout, current-user profile, and password updates.
- Role-based authorization for **Admin**, **Faculty**, and **Student** users.
- User, role, permission, department, and user-type management.
- Project creation, status tracking, and student/faculty allocation.
- Task assignment, status and priority lookups, student remarks, and earned-score updates.
- Dedicated dashboard statistics for each user role.
- Profile-image upload and removal through Cloudinary.

## Project structure

```text
Student_Project_Management_System/
|-- Backend/                 # ASP.NET Core Web API
|   |-- Controllers/         # REST endpoints
|   |-- Data/                # EF Core DbContext
|   |-- DTOs/                # Request/response contracts
|   |-- Migrations/          # EF Core migrations
|   |-- Models/              # Domain entities and settings models
|   `-- Validators/          # FluentValidation validators
|-- Frontend/                # React + Vite client
|   `-- src/
|       |-- api/             # Axios API clients
|       |-- components/      # Shared UI components
|       |-- context/         # Authentication state
|       |-- pages/           # Application pages
|       `-- routes/          # Routing and protected routes
`-- SPM_DB_Design.pdf        # Database design reference
```

## Prerequisites

- [.NET SDK 10](https://dotnet.microsoft.com/download)
- Node.js 20+ and npm
- SQL Server or SQL Server Express
- A Cloudinary account (only if profile-image uploads are required)

## Configuration

The backend reads its settings from `Backend/appsettings.json`. Do not commit real credentials. For local development, preferably use .NET user secrets or create an ignored local configuration file such as `Backend/appsettings.Development.json`.

Configure the following values:

```json
{
  "ConnectionStrings": {
    "ManavConnection": "Server=YOUR_SERVER;Database=TEST_SPM;Trusted_Connection=True;TrustServerCertificate=True;"
  },
  "JwtSettings": {
    "SecretKey": "use-a-long-random-secret-key",
    "Issuer": "SPMSApi",
    "Audience": "SPMSClient",
    "ExpirationMinutes": "1440"
  },
  "CloudinarySettings": {
    "CloudName": "your-cloud-name",
    "ApiKey": "your-api-key",
    "ApiSecret": "your-api-secret"
  }
}
```

`Backend/appsettings.Example.json` contains the Cloudinary configuration shape. Cloudinary settings are only necessary when using the profile-photo endpoints.

> Security note: if a real connection string, JWT secret, or Cloudinary credential was ever committed or shared, rotate it before deploying the application.

## Run locally

### 1. Start the backend

From the repository root:

```powershell
cd Backend
dotnet restore
dotnet ef database update
dotnet run
```

The default HTTP development URL is `http://localhost:5000`. In Development mode, API documentation is available at:

- Swagger UI: `http://localhost:5000/swagger`
- Scalar: `http://localhost:5000/scalar/v1`

### 2. Start the frontend

Open a second terminal from the repository root:

```powershell
cd Frontend
npm install
npm run dev
```

Open the URL printed by Vite (normally `http://localhost:5173`). The frontend is configured to call `http://localhost:5000/api` in `Frontend/src/api/axios.js`.

## API overview

All API routes begin with `/api`. Except for registration and login, routes require a JWT bearer token.

| Resource | Base route | Purpose |
| --- | --- | --- |
| Authentication | `/api/Auth` | Register, login, profile, password, logout |
| Users | `/api/Users` | User administration and profile images |
| Projects | `/api/Projects` | Project lifecycle and status updates |
| Allocations | `/api/ProjectAllocations` | Student/faculty project allocations |
| Tasks | `/api/Tasks` | Task assignment, progress, remarks, and scores |
| Departments | `/api/Departments` | Department management |
| Roles | `/api/Roles` | Role management |
| Permissions | `/api/Permissions` | Permission lookup and toggling |
| Dashboard | `/api/Dashboard` | Admin, faculty, and student statistics |
| Lookups | `/api/TaskStatus`, `/api/TaskPriority`, `/api/UserTypes` | Supporting lookup data |

For protected requests, include:

```http
Authorization: Bearer <your-jwt-token>
```

## Available scripts

### Frontend

```powershell
cd Frontend
npm run dev       # Start the Vite development server
npm run build     # Create a production build
npm run preview   # Serve the production build locally
npm run lint      # Run Oxlint
```

### Backend

```powershell
cd Backend
dotnet build      # Compile the API
dotnet run        # Run the API
dotnet test       # Run tests when test projects are added
```

## Database migrations

Existing Entity Framework Core migrations are located in `Backend/Migrations`. To create and apply a new migration after changing models:

```powershell
cd Backend
dotnet ef migrations add <MigrationName>
dotnet ef database update
```

## Deployment notes

- Replace local SQL Server settings with environment-specific values.
- Store JWT and Cloudinary secrets in a secure secret store or environment variables.
- Update the CORS policy in `Backend/Program.cs` to include the deployed frontend URL.
- Update the frontend Axios `baseURL` to the deployed API URL.
- Run the EF Core migrations against the target database before serving traffic.

## License

No license has been specified for this repository. Add a license file before distributing or reusing the project publicly.
