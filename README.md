# BookXplorer

**An Android application for exploring books using the Google Books API.**

BookXplorer retrieves book data from Google Books and presents book covers in a responsive grid. The project focuses on API integration, asynchronous operations, and clean separation between networking, data access, and UI layers.

## Features

- Fetch book collections from the Google Books API.
- Retrieve individual book information by ID.
- Display book covers using asynchronous image loading.
- Handle loading, success, and failure UI states.
- Separate API communication from the presentation layer.
- Test repository behavior using fake API implementations.

## Architecture

The application follows a repository-based architecture:

- **Presentation:** Jetpack Compose, ViewModel, and UI state management.
- **Data:** Repository abstraction and network data handling.
- **Networking:** Retrofit, Kotlin Serialization, and OkHttp.
- **Image Loading:** Coil for asynchronous image requests.
- **Concurrency:** Kotlin Coroutines for asynchronous API operations.

## Tech Stack

| Technology | Purpose |
|---|---|
| Kotlin | Primary language |
| Jetpack Compose | Declarative UI |
| Material 3 | UI components |
| Retrofit | REST API communication |
| Kotlin Serialization | JSON parsing |
| Kotlin Coroutines | Asynchronous operations |
| Coil | Image loading |
| JUnit | Unit testing |

## API

BookXplorer uses the [Google Books API](https://developers.google.com/books/docs/v1/using).

## Getting Started

Clone the repository:

```bash
git clone https://github.com/arzhangap/Book_xplorer.git
```

Open the project in Android Studio, sync Gradle, and run the application on an Android device or emulator.

## Project Status

This project was built as a practical exploration of Android development fundamentals and API-driven application architecture.
