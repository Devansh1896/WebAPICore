
# Employee Management REST API

An ASP.NET Core Web API application built using C# and Entity Framework Core, demonstrating employee management operations with Microsoft SQL Server.

## Features

- Retrieve all employee records
- Retrieve employee details by ID
- Add new employee records
- Update existing employee records
- Delete employee records
- Separate controller, service interface and service implementation layers

## Technology Stack

- C#
- ASP.NET Core 3.1
- Entity Framework Core 5.0.10
- Microsoft SQL Server
- REST API
- Dependency Injection

## Project Architecture

- **Controllers:** Handle incoming HTTP requests.
- **IServices:** Define employee service operations.
- **Services:** Implement employee-related database operations.
- **Models:** Define the employee data structure.
- **APICoreDBContext:** Manages database access through Entity Framework Core.

## Employee Model

The Employee entity includes:

- Id
- Name
- Department
- Salary

## API Endpoints

| HTTP Method | Endpoint | Description |
|---|---|---|
| GET | `/api/Employee/GetEmployee` | Retrieve all employees |
| GET | `/api/Employee/GetEmployeeId/{id}` | Retrieve employee by ID |
| POST | `/api/Employee/AddEmployee` | Add an employee |
| PUT | `/api/Employee/EditEmployee` | Update an employee |
| DELETE | `/api/Employee/DeleteEmployee/{id}` | Delete an employee |

## Database Configuration

The application uses Microsoft SQL Server with Entity Framework Core.

Configure the `DbConnection` value in `appsettings.json` with your own SQL Server connection string before running the application.

## Framework

This project targets .NET Core 3.1 and uses Entity Framework Core 5.0.10.
