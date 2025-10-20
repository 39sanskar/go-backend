## Project Structure

```json

go-backend/
├── api/                             # API versioning (e.g., v1) - good practice for larger projects
│   └── v1/
│       ├── handlers/                # HTTP handlers (formerly "controllers")
│       │   ├── authHandler.go
│       │   ├── customerHandler.go
│       │   ├── dashboardHandler.go  # For aggregated reports/metrics
│       │   ├── foodHandler.go
│       │   ├── inventoryHandler.go
│       │   ├── invoiceHandler.go
│       │   ├── menuHandler.go
│       │   ├── orderHandler.go
│       │   ├── orderItemHandler.go
│       │   ├── reservationHandler.go
│       │   ├── tableHandler.go
│       │   └── userHandler.go
│       └── routes/                  # API routes specific to v1
│           ├── authRoutes.go
│           ├── customerRoutes.go
│           ├── dashboardRoutes.go
│           ├── foodRoutes.go
│           ├── inventoryRoutes.go
│           ├── invoiceRoutes.go
│           ├── menuRoutes.go
│           ├── orderItemRoutes.go
│           ├── orderRoutes.go
│           ├── reservationRoutes.go
│           ├── tableRoutes.go
│           └── userRoutes.go
├── config/                          # Centralized configuration management
│   └── config.go
├── database/
│   ├── migrations/                  # SQL migration scripts (e.g., using Goose, GORM Migrator)
│   │   ├── 001_create_users_table.sql
│   │   ├── ...
│   ├── databaseConnection.go        # Database initialization
│   └── seed/                        # Initial data seeding scripts
│       └── seed.go
├── internal/                        # Internal business logic and domain models
│   ├── models/
│   │   ├── customerModel.go
│   │   ├── foodModel.go
│   │   ├── inventoryModel.go
│   │   ├── invoiceModel.go
│   │   ├── menuModel.go
│   │   ├── noteModel.go
│   │   ├── orderItemModel.go
│   │   ├── orderModel.go
│   │   ├── paymentModel.go          # Detailed payment logs
│   │   ├── reservationModel.go
│   │   ├── tableModel.go
│   │   └── userModel.go
│   ├── repository/                  # Data access layer (interface + implementation)
│   │   ├── customerRepo.go
│   │   ├── foodRepo.go
│   │   ├── inventoryRepo.go
│   │   ├── invoiceRepo.go
│   │   ├── menuRepo.go
│   │   ├── orderRepo.go
│   │   ├── reservationRepo.go
│   │   ├── tableRepo.go
│   │   └── userRepo.go
│   └── service/                     # Business logic layer (orchestrates repositories)
│       ├── customerService.go
│       ├── foodService.go
│       ├── inventoryService.go
│       ├── invoiceService.go
│       ├── menuService.go
│       ├── orderService.go
│       ├── reservationService.go
│       ├── tableService.go
│       └── userService.go
        |__ orderItemService.go
├── pkg/                             # Reusable packages/modules (external facing)
│   ├── auth/                        # Authentication & Authorization logic
│   │   ├── authMiddleware.go
│   │   └── tokenHelper.go
│   ├── errors/                      # Custom error types and handling
│   │   └── errors.go
│   ├── logger/                      # Centralized logging utility
│   │   └── logger.go
│   ├── payment/                     # Payment gateway integration
│   │   ├── paymentGateway.go        # Interface for payment gateways
│   │   ├── stripeGateway.go         # Stripe implementation
│   │   └── paypalGateway.go         # PayPal implementation (example)
│   ├── reports/                     # Reporting generation logic
│   │   └── reportGenerator.go
│   └── utils/                       # General utilities
│       ├── validator.go             # Request payload validation
│       └── httpUtils.go             # HTTP-related helper functions
├── cmd/                             # Application entry points
│   └── server/
│       └── main.go                  # Main application entry point
├── go.mod
├── go.sum
└── README.md

```

# go-backend
