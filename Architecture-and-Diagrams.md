This section showcases key architectural and design diagrams used to build the **Xplore NU** app. Each diagram represents a core aspect of system planning, behavior, or implementation patterns.

---

## Use Case Diagram

This diagram illustrates how different types of users (visitor, student) interact with the system. It shows how users register, log in, access tours, events, and the chatbot. External services such as Mapbox, Gemini, and Authentication API are also shown.

![usecase](https://github.com/user-attachments/assets/c54854bd-d258-4084-8b93-48f42a07ecb7)

---

## Activity Diagrams

### Tour Flow

Outlines the flow of a self-guided campus tour—from user authentication to map synchronization and POI interaction.

![activitytour](https://github.com/user-attachments/assets/7191f929-bc0a-4baa-8071-8c02e2fbdd47)

### Event Flow

Depicts how users view event listings and fetch details after authenticating. Includes retrieval and presentation steps.

![activityevent](https://github.com/user-attachments/assets/9c0b2bc7-9814-4c2d-9afc-6dbc17514f61)

---

## Class Diagram

This UML diagram breaks down the backend models (User, Building, Event), Android MVVM components (ViewModels, Repositories), and navigation/event management logic.

![class](https://github.com/user-attachments/assets/631b6bfd-ef76-4b9d-9a49-cc9a929c1925)

---

## Sequence Diagrams

### Event Flow

Shows the interaction between frontend components and backend controllers when loading events and viewing details.

![sequence](https://github.com/user-attachments/assets/61366593-a6b1-4f06-9023-5a26e7da4197)

### Tour Flow

Depicts how data is fetched and displayed for a self-guided POI-based tour. Includes fetching POI data and navigating to detail views.

![sequencetour](https://github.com/user-attachments/assets/cac66864-fe62-4f40-875c-010faabd5184)

---

## State Machine Diagram

Visualizes how user session states are managed (login, logout, expire), how tour and event features change state, and how the chatbot session behaves.

![statemachibne](https://github.com/user-attachments/assets/7693e09b-41db-4c41-bb3b-73e81fc82b11)

---

## Application Architecture - Landscape View

The backend follows a **Monolithic Architecture** where all APIs (auth, events, tour) are served by a unified Node.js app. This structure offers simplicity, fast development, and centralized deployment.

![landscape](https://github.com/user-attachments/assets/a46b0fee-2c0d-47c8-9077-925c22b0cff7)

---

## 🧩 Layered Architecture

The app follows a **layered architecture** with clear separation of concerns:
- Presentation Layer (UI)
- Application Layer (ViewModels)
- Domain/Business Layer
- Persistence & Network Layer

This ensures modularity, testability, and maintainability.

![layered](https://github.com/user-attachments/assets/914b2888-76e6-49d1-9c98-db6b7526b470)

---

## MVVM Architecture

The frontend uses the **Model-View-ViewModel** pattern with:
- `ViewModel` managing UI logic and state
- `Repository` handling data access
- `UI Composables` observing state from the ViewModel

![mvvm](https://github.com/user-attachments/assets/5594a771-0842-4409-ae25-5f3ff1adf073)

---

## Design Patterns Used

### Singleton Pattern (Database)

Ensures a single instance of Room database is used across the app for consistency and performance.

![singleton](https://github.com/user-attachments/assets/b18afb10-2cd4-4f24-a9a3-4cebf89f4608)

---

### Observer Pattern (StateFlow)

Enables UI screens (Activities) to observe LiveData/StateFlow emitted by ViewModels for reactive updates.

![observor](https://github.com/user-attachments/assets/67bec567-80b7-40ae-b500-54c26c6fe4aa)

---

### Adapter Pattern (Repository Layer)

Transforms raw API responses into domain models usable by the rest of the app (ViewModel/UI layers).

![adapter](https://github.com/user-attachments/assets/cac8e2ac-94da-46ea-8fb1-973ecf752ffe)

---