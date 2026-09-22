## Architecture Design

ParkU follows a **Client–Server architectural style**. The mobile application acts as the client and contains the user interface, controllers, application services, state management, recommendation logic, navigation logic, and repositories. The server-side responsibilities are delegated to **Supabase**, which provides authentication and persistent data storage. The application also integrates external navigation services such as Google Maps and Waze.

The architecture was designed to maintain a clear separation of responsibilities between presentation, application logic, data access, and external services. This separation supports the quality attributes prioritized for the project: **security, modifiability, and testability**.

### Architectural Style: Client–Server

The system uses a **Client–Server architecture** in which the ParkU Flutter application is deployed on the user's mobile device and communicates with Supabase through HTTPS.

The client is responsible for:
- Rendering the user interface.
- Managing navigation and application state.
- Executing parking session logic.
- Generating parking recommendations.
- Recording analytics events.
- Interacting with device capabilities and external navigation services.

Supabase provides the server-side capabilities required by the application, particularly:
- User authentication.
- Persistent storage.
- Centralized access to application data.

This architecture was selected because it keeps the mobile application independent from the physical persistence infrastructure while allowing data and authentication to be centralized and shared among users.

---

## MVC Architectural Pattern

The internal organization of the Flutter client follows the **Model–View–Controller (MVC)** architectural pattern.

### View

The **View** contains the application's UI and is responsible for presenting information to users and capturing their interactions.

Examples include the Map, Parking List, Parking Details, My Parking, Pickup Time, and End Parking views.

The View delegates user actions to the corresponding controllers instead of directly accessing persistence or external services.

### Controller

The **Controller** layer coordinates interactions between the View and the application logic.

ParkU defines controllers according to the main responsibilities of the application:

- `ParkingController`
- `SessionController`
- `RecommendationController`
- `AnalyticsController`
- `AuthController`
- `NavigationController`

Controllers receive actions from the UI and delegate their execution to the appropriate application services.

### Model

The **Model** contains the application logic, state, repositories, recommendation mechanisms, and integrations required to support the controllers.

Its main elements include:

- `ParkingService`
- `SessionService`
- `RecommendationService`
- `AnalyticsService`
- `NavigationService`
- `Repositories`
- `RecommendationStrategy`

This separation prevents the UI from depending directly on infrastructure concerns and allows application logic to evolve independently from the views.

---

## Architectural and Design Patterns

Several patterns are used to reduce coupling and assign clear responsibilities to different parts of the application.

### Application Service

ParkU uses **Application Services** to encapsulate the main use cases of the application.

Examples include:

- `ParkingService`: manages parking-related operations.
- `SessionService`: manages the lifecycle of an active parking session.
- `RecommendationService`: coordinates parking recommendation logic.
- `AnalyticsService`: records and processes analytics events.
- `NavigationService`: coordinates navigation to external map applications.

Controllers delegate operations to these services instead of implementing business logic directly.

This improves **modifiability**, since application behavior can change without requiring major changes to the UI or controllers.

### Repository Pattern

The **Repository Pattern** abstracts data access from the rest of the application.

The repository component groups repositories such as:

- `ParkingRepository`
- `UserRepository`
- `AnalyticsRepository`

Application services interact with repositories rather than directly accessing Supabase persistence.

This decision improves **modifiability** because the persistence mechanism can be replaced or changed without affecting the application logic. It also improves **testability**, since repositories can be replaced with mock or fake implementations during testing.

### Strategy Pattern

The parking recommendation functionality uses the **Strategy Pattern**.

`RecommendationService` depends on a `RecommendationStrategy` abstraction instead of implementing a single recommendation algorithm.

Different strategies can therefore be provided depending on the context, for example:

- Distance-based recommendation.
- Availability-based recommendation.
- Other recommendation criteria introduced in future versions.

This allows recommendation algorithms to evolve independently and makes the smart feature easier to extend.

### Composite Pattern

The recommendation subsystem also uses the **Composite Pattern** to combine multiple recommendation criteria.

A composite recommendation can combine strategies such as distance and availability to generate a recommendation based on more than one factor.

Conceptually:

```text
Composite Recommendation
├── Distance Manager
└── Availability Manager

## Architecture Diagrams

To represent the proposed architecture of ParkU, two UML diagrams were created: a **Component Diagram** and a **Deployment Diagram**. Together, they describe both the logical organization of the application and the physical environments in which its elements are deployed.

The Component Diagram focuses on the internal structure of the system, responsibilities, dependencies, architectural patterns, and integrations. The Deployment Diagram complements it by showing where these elements execute and how the mobile client communicates with backend and external services.

---

### Component Diagram

<img width="2758" height="1239" alt="diagrama componentes" src="https://github.com/user-attachments/assets/54d12e17-f32c-49d1-8628-08e0dbaca467" />


The Component Diagram describes the logical organization of ParkU and shows how the main responsibilities of the application are separated.

The application is organized according to the **MVC architectural pattern**, represented through three main areas:

- **View:** contains the UI components that display information and receive user interactions.
- **Controller:** coordinates actions coming from the UI through controllers such as `ParkingController`, `SessionController`, `RecommendationController`, `AnalyticsController`, `AuthController`, and `NavigationController`.
- **Model:** contains the application services, repositories, session state, recommendation strategies, and integration logic.

The controllers do not directly access persistence or external APIs. Instead, they delegate operations to application services such as:

- `ParkingService`
- `SessionService`
- `AnalyticsService`
- `RecommendationService`
- `NavigationService`

This separation reduces coupling between presentation and business logic.

The `Repositories` component abstracts access to persistent data and internally represents repositories such as:

- `ParkingRepository`
- `UserRepository`
- `AnalyticsRepository`

These repositories communicate with **Supabase Persistency**, preventing the rest of the application from depending directly on the selected persistence technology.

The recommendation subsystem is represented by `RecommendationService` and `RecommendationStrategy`. Different recommendation mechanisms can implement the strategy contract, including distance-based and availability-based recommendations. A composite recommendation can combine multiple strategies to generate a multi-criteria result.

`SessionState` represents the observable state of the current parking session. Changes produced by `SessionService` can be reflected by the UI without requiring the views to manage the session independently.

`NavigationService` isolates the application's navigation functionality from the particular external provider. Through the Adapter approach, ParkU can interact with **Google Maps** and **Waze** without exposing provider-specific logic to the rest of the application.

Finally, authentication and persistence are represented as external Supabase services, while Google Maps and Waze are modeled as external navigation APIs.

Therefore, the Component Diagram makes the following architectural decisions visible:

| Decision | Representation in the diagram |
|---|---|
| MVC | View, Controller, and Model areas |
| Application Service | Parking, Session, Analytics, Recommendation, and Navigation services |
| Repository | `Repositories` component |
| Strategy | `RecommendationStrategy` |
| Composite | Combined recommendation using distance and availability managers |
| Observer | `SessionState` |
| Adapter | `NavigationService` integration with navigation providers |
| Security | Supabase Auth |
| Persistence | Supabase Persistency |
| External services | Google Maps API and Waze API |

---

### Deployment Diagram

<img width="2636" height="1961" alt="diagrama despliegue" src="https://github.com/user-attachments/assets/a1e87cfc-6b4c-463a-bdf3-8988b6053a3e" />

The Deployment Diagram describes the physical distribution of ParkU and makes the **Client–Server architectural style** explicit.

The main client node is the user's mobile device. The ParkU Flutter application executes on this device and contains:

- UI
- Controllers
- Session state
- Parking services
- Session services
- Analytics services
- Recommendation services and strategies
- Navigation services
- Repositories

This means that most of the application and domain logic is executed locally as part of the Flutter application.

The mobile client communicates through **HTTPS** with **Supabase Cloud**, which provides the remote backend capabilities required by ParkU.

Inside Supabase Cloud, the main deployed services are:

- **Supabase Auth**, responsible for user authentication.
- **Supabase Persistency**, backed by the database and responsible for storing application and analytics data.

This distribution creates a clear separation between the mobile client and centralized backend resources.

ParkU also communicates with external navigation systems:

- **Google Maps API**
- **Waze API**

These services are accessed from the mobile application through the navigation integration represented in the logical architecture.
