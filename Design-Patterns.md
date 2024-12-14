# CRUD API with Cosmos DB using Domain-Driven Design (DDD)

This project is a sample CRUD API built with ASP.NET Core 8 and Azure Cosmos DB. The application is structured using Domain-Driven Design (DDD) principles for better separation of concerns, maintainability, and scalability. It demonstrates how to interact with Cosmos DB and perform CRUD operations using a well-organized codebase.

## Project Structure

The application is divided into several layers to adhere to the principles of Domain-Driven Design (DDD). Here's an overview of the folder structure:

```
CarParkingSystem/
│
├── src/
│   ├── CarParkingSystem.Domain/   (Domain Layer)
│   │   ├── Entities/
│   │   │   ├── Car.cs
│   │   │   ├── ParkingSlot.cs
│   │   │   └── Reservation.cs
│   │   ├── ValueObjects/
│   │   │   └── CarSize.cs
│   │   ├── Interfaces/
│   │   │   ├── IParkingSlotRepository.cs
│   │   │   └── IReservationRepository.cs
│   │   └── Services/
│   │       └── IParkingService.cs
│   │
│   ├── CarParkingSystem.Application/ (Application Layer)
│   │   ├── Services/
│   │   │   └── ParkingService.cs
│   │   └── Dtos/
│   │       └── ParkingSlotDto.cs
│   │
│   ├── CarParkingSystem.Infrastructure/ (Infrastructure Layer)
│   │   ├── Repositories/
│   │   │   ├── ParkingSlotRepository.cs
│   │   │   └── ReservationRepository.cs
│   │   └── ParkingLotDbContext.cs
│   │
│   ├── CarParkingSystem.Api/  (API Layer)
│   │   └── Controllers/
│   │       └── ParkingController.cs
│   └── CarParkingSystem.sln

```


### Layer Breakdown

1. **Domain Layer**: 
   - Contains the business logic and core domain models.
   - Includes entities (`Product`), value objects (`Price`), and interfaces for repositories (`IProductRepository`).

2. **Application Layer**: 
   - Contains services (use cases) that orchestrate the domain logic.
   - The `ProductService` handles the core logic related to products, while the DTOs (Data Transfer Objects) are used to transfer data between the layers.

3. **Infrastructure Layer**: 
   - Implements the repository pattern to interact with the Cosmos DB.
   - The `ProductRepository` implements the `IProductRepository` interface and performs CRUD operations with Cosmos DB.

4. **API Layer**:
   - Contains the ASP.NET Core API controllers which handle HTTP requests and interact with the application services.

Antoher reference for the DTO's -> never mind
```MyApp/
├── Domain/
│   ├── Entities/
│   │   └── Product.cs
│   ├── ValueObjects/
│   │   └── Price.cs
│   └── Repositories/
│       └── IProductRepository.cs
│
├── Application/
│   ├── Services/
│   │   └── ProductService.cs
│   ├── Dtos/                       <-- DTOs are placed here
│   │   ├── ProductDto.cs
│   │   └── CreateProductDto.cs
│   ├── Interfaces/
│   │   └── IProductService.cs
│   └── Mappings/                    <-- Optionally, mappings from domain to DTO
│       └── ProductMapper.cs
│
├── Infrastructure/
│   ├── Repositories/
│   │   └── ProductRepository.cs
│   └── Data/
│       └── CosmosDbContext.cs
│
├── API/
│   ├── Controllers/
│   │   └── ProductController.cs
│   └── Program.cs
```
