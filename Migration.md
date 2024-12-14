```
ParkingManagement/
├── ParkingManagement.Infrastructure/
│   ├── Repositories/
│   │   ├── ParkingSlotRepository.cs
│   │   └── CosmosParkingSlotRepository.cs
│   ├── Configurations/
│   │   ├── ParkingSlotConfiguration.cs      // EF Core or SQL-specific configuration.
│   │   └── CosmosDbConfiguration.cs         // Cosmos-specific configuration.
│   ├── Database/
│   │   ├── Sql/                             // SQL-specific scripts
│   │   │   ├── Migrations/
│   │   │   │   ├── 20240101_Initial.sql     // SQL migration scripts.
│   │   │   │   └── 20240115_AddColumns.sql
│   │   │   ├── Schema/
│   │   │   │   └── ParkingSchema.sql        // Full SQL schema definition.
│   │   │   └── Seed/
│   │   │       └── SeedParkingSlots.sql     // SQL seed data.
│   │   ├── CosmosDb/                        // Cosmos DB-specific artifacts
│   │       ├── Scripts/
│   │       │   ├── CreateContainer.js       // JavaScript for Cosmos container creation.
│   │       │   └── TriggerOnInsert.js       // Stored procedure or trigger.
│   │       ├── SampleData/
│   │       │   ├── SampleParkingSlots.json  // JSON for Cosmos DB seed data.
│   │       │   └── SampleReservations.json
│   │       └── Schema/
│   │           └── ParkingContainerSchema.json // Cosmos DB container schema.
│   └── ParkingLotDbContext.cs               // EF Core DbContext for SQL database.

```

This the example file path for SQL and COSMOS DB