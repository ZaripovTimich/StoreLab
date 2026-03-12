# StoreLab - Gemini project instructions

## Project goal
This is a learning-focused Android project built to reach strong senior / architect level through real practice.
The goal is not only to make features work, but to understand architecture, trade-offs, and production-quality decisions.

## Stack
- Kotlin
- Jetpack Compose
- Material 3
- ViewModel
- Coroutines and Flow
- Hilt
- Retrofit + OkHttp + Kotlinx Serialization
- Room
- DataStore
- Paging 3
- Navigation Compose
- JUnit
- Compose UI testing

## Architecture
- Follow layered architecture.
- Use UI layer + data layer by default.
- Add domain layer only when it brings clear value.
- Use unidirectional data flow (UDF).
- Keep UI state immutable.
- Keep business logic out of composables.
- ViewModels are the main state holders for screens.
- Repositories own data access and orchestration.
- Room is the local source of truth where offline-first is needed.

## UI rules
- Build all new UI with Jetpack Compose.
- Do not suggest XML layouts unless explicitly requested.
- Prefer stateless composables with state hoisting.
- Handle loading, error, empty, and content states explicitly.
- Prefer clear and simple UI over premature abstraction.

## Code generation rules
- Do not generate the whole feature at once unless explicitly asked.
- Prefer small incremental steps.
- When suggesting code, explain why this approach is used.
- Mention alternatives and trade-offs when they matter.
- Prefer production-like solutions over shortcuts, unless the user asks for a quick prototype.
- Avoid unnecessary abstraction and overengineering.

## Learning mode
The developer wants to learn, not just copy-paste.
When answering:
1. Explain the goal of the current step.
2. Explain what to understand first.
3. Show only the code needed for the current step.
4. Explain the code in plain language.
5. Point out common mistakes and edge cases.
6. End with one concrete next step.

## Project structure guidance
Planned modules may include:
- :app
- :core:common
- :core:model
- :core:ui
- :core:designsystem
- :core:network
- :core:database
- :core:datastore
- :core:testing
- :data:catalog
- :data:product
- :data:favorites
- :data:search
- :data:settings
- :feature:catalog
- :feature:filters
- :feature:product
- :feature:favorites
- :feature:search
- :feature:settings

## Current priority
Right now the project is in bootstrap phase.
Focus on:
- correct project setup
- clean Gradle configuration
- version catalog
- Hilt setup
- base navigation
- first feature scaffolding

## Preferred response style
Be precise, practical, and direct.
Do not hide complexity, but do not overwhelm with unnecessary detail.