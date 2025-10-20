# Android Project Kickoff Checklist

## 1. Pre-Development (Planning & Architecture)
- [ ] Define project scope and initial MVP features.
- [ ] Identify minSdk and targetSdk.
- [ ] Choose architecture: Clean Architecture + MVI.
- [ ] Choose module structure (by-feature or by-layer).
- [ ] Select dependency injection framework (Hilt / Koin).
- [ ] Choose networking stack (Ktor / Retrofit).
- [ ] Select local storage solutions (Room, DataStore).
- [ ] Confirm async handling (Coroutines + Flow).
- [ ] Define navigation structure (Single Activity + Compose Navigation).
- [ ] Establish coding conventions and naming guidelines.
- [ ] Determine required background components (Worker, Services, Broadcast Receivers).
- [ ] Document folder responsibilities and domain boundaries.

## 2. Project Setup
- [ ] Create new Android Studio project.
- [ ] Set namespace and base package name.
- [ ] Configure `build.gradle.kts` with essential plugins.
- [ ] Add `libs.versions.toml` or centralized version management file.
- [ ] Setup multi-module structure.
- [ ] Configure build flavors and build types.
- [ ] Add ktlint / detekt / spotless for static code quality.
- [ ] Enable R8 and configure ProGuard rules.
- [ ] Prepare initial CI/CD pipeline (if applicable).

## 3. Core Tech Initialization
- [ ] Initialize Dependency Injection (Hilt/Koin modules).
- [ ] Setup networking client (Ktor/Retrofit with interceptors).
- [ ] Setup Room database and DAOs.
- [ ] Implement DataStore for key-value storage.
- [ ] Create base UseCase classes.
- [ ] Establish MVI structure (State, Intent, Reducer, ViewModel).
- [ ] Setup navigation graph or destination registry.
- [ ] Create core utility classes (Logger, ErrorMapper, NetworkHandler).
- [ ] Implement ApiResult/Resource sealed class.
- [ ] Centralize error handling and define retry strategies.
- [ ] Setup Material 3 Compose theme (colors, typography, shapes).

## 4. Feature Development Cycle (Apply Per Feature Module)
- [ ] Define screen requirements, states, and intents.
- [ ] Implement domain layer (UseCases, Entities, Repository Interfaces).
- [ ] Implement data layer (DTOs, mappers, API, repository implementations).
- [ ] Implement presentation layer (MVI ViewModel).
- [ ] Build UI with Jetpack Compose.
- [ ] Connect feature to navigation.
- [ ] Write unit tests (UseCases, Repositories, ViewModels).
- [ ] Add UI tests if required.

## 5. System-Level Components (If Required)
- [ ] Implement foreground service.
- [ ] Implement background service.
- [ ] Add WorkManager tasks.
- [ ] Register BroadcastReceiver(s).
- [ ] Add necessary permissions in the manifest.

## 6. Testing & Quality Assurance
- [ ] Write unit tests for core logic.
- [ ] Add instrumentation tests.
- [ ] Add Compose UI tests.
- [ ] Mock API responses (e.g., using Ktor MockEngine).
- [ ] Run static analysis (ktlint, detekt, spotless).
- [ ] Conduct performance and startup time checks.

## 7. Deployment & Release Readiness
- [ ] Add app icons and splash screen.
- [ ] Setup signing configuration (debug and release keystore).
- [ ] Define versioning strategy (Semantic Versioning).
- [ ] Add feature flags if necessary.
- [ ] Generate release build.
- [ ] Test on multiple physical/emulated devices.
- [ ] Upload to internal distribution (Firebase App Distribution/Testers).

## 8. Post-Setup Enhancements
- [ ] Add Firebase Analytics and Crashlytics.
- [ ] Document dependency graph.
- [ ] Add README (architecture overview, setup guide).
- [ ] Create internal Wiki for contribution rules and best practices.
- [ ] Setup CI/CD (GitHub Actions / Bitrise / Jenkins).
