# Flutter Clean Architecture Specification (GetX Edition)

This document defines the architectural boundaries and dependency flows for Flutter mobile applications using GetX.

---

## Architectural Flow Visualization

The diagram below represents the strict dependency rule: **inner layers (Domain) must not know anything about outer layers (Data, Presentation)**. The only way to interact with low-level details (like network calls, database queries, and background services) is through abstract repository boundaries.

```mermaid
graph TD
    %% Presentation Layer
    subgraph Presentation ["Presentation Layer (UI & State)"]
        UI["Screens (Stateless widgets)"]
        Controller["GetxController (State & Presentation Logic)"]
    end

    %% Domain Layer
    subgraph Domain ["Domain Layer (Core Business Rules)"]
        UseCase["UseCases (implements BaseUseCase)"]
        RepoInterface["Repository Interfaces (Contracts)"]
        Entity["Entities (Simple Equatable Objects)"]
    end

    %% Data Layer
    subgraph Data ["Data Layer (Implementations & Sources)"]
        RepoImpl["Repository Implementations"]
        DataSourceRemote["Remote DataSource (REST API via Dio)"]
        DataSourceLocal["Local DataSource (Local DB)"]
        Service["Services (Auth tokens, Secure storage, Platform details)"]
    end

    %% Dependency flow connections
    UI -->|triggers methods / actions| Controller
    Controller -->|invokes| UseCase
    UseCase -->|calls| RepoInterface
    RepoImpl -->|implements| RepoInterface
    RepoImpl -->|uses| DataSourceRemote
    RepoImpl -->|uses| DataSourceLocal
    RepoImpl -->|uses| Service
    RepoImpl -->|implicit mapping| Entity
```
