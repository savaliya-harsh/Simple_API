# Simple API with Copilot

## Project Overview
This is a Simple RESTful API built with ASP.NET Core Web API, demonstrating CRUD operations for a Product management system. This project was developed using GitHub Copilot assistance.

## Features
- **GET** all products
- **GET** product by ID
- **POST** create new product
- **PUT** update existing product
- **DELETE** remove product
- **Swagger UI** for interactive API testing

## Technologies Used
- ASP.NET Core 8.0
- C#
- Swagger / OpenAPI
- GitHub Copilot (AI-assisted development)

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /api/products | Get all products |
| GET | /api/products/{id} | Get product by ID |
| POST | /api/products | Create new product |
| PUT | /api/products/{id} | Update product |
| DELETE | /api/products/{id} | Delete product |

## How GitHub Copilot Helped
- Generated boilerplate controller code
- Suggested CRUD operation implementations
- Auto-completed model properties
- Recommended Swagger integration setup

## Running the Project
1. Install .NET 8 SDK
2. Clone the repository
3. Run `dotnet run`
4. Open browser at `https://localhost:5001/swagger`
