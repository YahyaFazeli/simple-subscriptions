# Simple Subscriptions 💳

A small subscription-management API built with **.NET 8 Minimal APIs**. It demonstrates a layered, Clean Architecture-inspired design for managing subscription plans and a user's active subscription.

> This repository is a focused reference implementation, not a production-ready billing platform.

## Features ✨

- List available subscription plans.
- Activate a subscription for a user.
- Retrieve a user's active subscription.
- Cancel an active subscription.
- Validate requests with FluentValidation.
- Expose interactive API documentation through Scalar and OpenAPI.

## Technology Stack 🛠️

- .NET 8 / ASP.NET Core Minimal APIs
- Entity Framework Core InMemory
- FluentValidation
- Scalar / OpenAPI

## Architecture 🏗️

The solution separates responsibilities into four projects:

```text
src/
├── SubscriptionService.API/            # HTTP endpoints and application configuration
├── SubscriptionService.Application/    # Services, DTOs, and validators
├── SubscriptionService.Domain/         # Core models, enums, and domain rules
└── SubscriptionService.Infrastructure/ # EF Core InMemory and repositories
```

The main design choices are intentionally straightforward:

| Decision | Purpose |
|---|---|
| Layered architecture | Separate API, application, domain, and infrastructure concerns |
| Minimal APIs | Keep endpoint definitions lightweight |
| `Result<T>` pattern | Make application outcomes and error handling explicit |
| FluentValidation | Keep request validation focused and readable |
| EF Core InMemory | Allow reviewers to run the sample without provisioning a database |
| Scalar + OpenAPI | Provide discoverable, interactive API documentation |

## API Endpoints 🔌

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/subscriptions/plans` | List available plans |
| `GET` | `/api/subscriptions/{userId}` | Get a user's active subscription |
| `POST` | `/api/subscriptions` | Activate a subscription |
| `DELETE` | `/api/subscriptions/{userId}` | Cancel a subscription |

## Getting Started 🚀

### Requirements 📋

- .NET 8 SDK

### Run the API ▶️

```bash
git clone https://github.com/YahyaFazeli/simple-subscriptions.git
cd simple-subscriptions/src/SubscriptionService.API
dotnet run
```

Open the Scalar UI at `/scalar` while the application is running. The OpenAPI document is exposed by the API in development mode.

## Scope and Limitations ⚠️

The project intentionally keeps infrastructure simple so the application design can be reviewed without external dependencies.

- **In-memory persistence:** data is not durable and is lost when the process stops.
- **Authentication and authorization:** not implemented.
- **Automated tests:** a placeholder test project is present, but automated tests have not yet been implemented.
- **Production concerns:** recurring billing, payment-provider integration, subscription renewal, pricing history, multi-tenancy, distributed messaging, and production observability are outside the current scope.

For a production implementation, the persistence layer should be replaced with a durable database and the missing operational and security concerns should be designed according to the product requirements.

## License 📄

This project is licensed under the [MIT License](LICENSE).
