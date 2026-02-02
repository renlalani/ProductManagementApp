# Product Management App - ASP.NET Core MVC + Web API

A complete CRUD application built with ASP.NET Core 8, featuring a clean separation between MVC frontend and Web API backend.

## Project Architecture

- **Backend**: ASP.NET Core Web API (RESTful JSON API)
- **Frontend**: ASP.NET Core MVC with Razor Views
- **Database**: SQL Server LocalDB with Entity Framework Core
- **Architecture**: MVC controllers call Web API endpoints only (no direct DbContext access)

## Technology Stack

- .NET 8.0
- ASP.NET Core MVC
- ASP.NET Core Web API
- Entity Framework Core 8.0
- SQL Server LocalDB
- HTML5, CSS3, JavaScript (Fetch API)

## Prerequisites

- **Visual Studio 2022** 
  - Workload: ASP.NET and web development
- **.NET 8.0 SDK** 
- **SQL Server LocalDB** 

### Testing API with Browser or Postman

**Get All Products:**
```
GET https://localhost:58xxx/api/products
```

**Get Single Product:**
```
GET https://localhost:58xxx/api/products/1
```

**Create Product:**
```
POST https://localhost:58xxx/api/products
Content-Type: application/json

{
  "name": "Monitor",
  "price": 299.99
}
```

**Update Product:**
```
PUT https://localhost:58xxx/api/products/1
Content-Type: application/json

{
  "id": 1,
  "name": "Updated Laptop",
  "price": 1099.99
}
```

**Delete Product:**
```
DELETE https://localhost:58xxx/api/products/1
```


