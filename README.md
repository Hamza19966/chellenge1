# Challenge1

A modern, offline-first Android calendar application built with Jetpack Compose and Material3 Adaptive layouts. Challenge1 empowers users to manage complex schedules, track personal availability, and visualize appointments with a responsive interface that adapts seamlessly from phones to large-screen devices.

## Tech Stack

- **UI**: [Jetpack Compose](https://developer.android.com/jetpack/compose) for a modern, declarative UI.
- **Navigation**: [Navigation3](https://developer.android.com/jetpack/androidx/releases/navigation) for flexible and type-safe routing.
- **Database**: [Room](https://developer.android.com/training/data-storage/room) for local persistence.
- **Networking**: [Retrofit](https://square.github.io/retrofit/) for API communication.
- **Adaptive Layouts**: [Material3 Adaptive](https://developer.android.com/develop/ui/compose/layouts/adaptive) for responsive design across different screen sizes (List/Detail Pane Scaffold).
- **Architecture**: MVVM (Model-View-ViewModel) with a Repository pattern.
- **Serialization**: Kotlin Serialization for type-safe navigation arguments.

## Project Structure

```text
com.example.chellenge1/
├── data/
│   ├── local/          # Room Database and DAOs
│   ├── model/          # Data entities (Appointment, Availability)
│   ├── remote/         # Retrofit API services
│   └── repository/     # Single source of truth for data
├── navigation/         # Route definitions and navigation logic
├── ui/
│   ├── screens/        # Compose screens (Calendar, Schedule, Availability)
│   ├── viewmodel/      # UI logic and state management
│   └── theme/          # Material3 design tokens
└── MainActivity.kt     # App entry point and navigation hosting
```

## Key Features & Functionality

### Calendar & Appointment Management
- **View Appointments**: Access a chronological list of all scheduled events, synchronized with the local database.
- **Schedule New Events**: Add new appointments with specific start and end times.
- **Dynamic Updates**: Real-time UI updates using Kotlin Flows whenever the database changes.
- **Manage Entries**: Ability to delete or modify existing appointments to keep the schedule current.

### Availability Tracking
- **Configure Time Slots**: Set and manage periods of availability for better time management.
- **Persistence**: All availability data is stored locally via Room, ensuring offline access.

### Adaptive User Experience
- **Responsive Layouts**: Utilizing `NavigableListDetailPaneScaffold`, the app automatically adjusts between single-pane (phones) and multi-pane (tablets/foldables) views.
- **Modern Navigation**: Type-safe routing between Calendar, Schedule, and Availability views using the latest Navigation3 library.

## Configuration & Environment

To set up the development environment correctly, ensure you have the following configurations:

### Environment Requirements
- **Android Studio**: Ladybug (2024.2.1) or newer recommended.
- **JDK**: Java 11 or higher.
- **Android SDK**: 
  - `compileSdk`: 37
  - `minSdk`: 24
  - `targetSdk`: 37

## Getting Started

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   ```
2. **Open in Android Studio**:
   - Open Android Studio (Ladybug or newer recommended).
   - Select `File > Open` and navigate to the project folder.
3. **Build & Run**:
   - Let Gradle sync complete.
   - Select the `app` configuration and click the **Run** button.

##  License

This project is licensed under the MIT License - see the LICENSE file for details.
