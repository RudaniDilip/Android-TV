# Android-TV

**CineScreen** (Gradle root project name: `MoviesApp`) is a multi-module **Android TV** application for browsing movies by genre and watching movie trailers from the **TMDB API**, built with **Kotlin**, **Jetpack Compose for TV**, **Dagger Hilt**, **Retrofit**, and **Paging 3**.

## Features

- Featured TV `Carousel` displaying top movies with indicator row
- Genre filter chip bar fetched dynamically from TMDB
- Paginated horizontal movie row (`TvLazyRow` + Paging 3)
- Movie trailer playback screen using `androidyoutubeplayer`
- Multi-module Clean Architecture with Hilt dependency injection

## Screenshots

![CineScreen TV App](s1.png)

## Architecture & Modules

```mermaid
flowchart TD
    app[":app"] --> home[":feature:home"]
    app --> details[":feature:details"]
    app --> search[":feature:search"]
    app --> common[":common"]
    home --> common
    details --> common
    search --> common
```

| Module | Package / Namespace | Responsibility |
| --- | --- | --- |
| `:app` | `com.mobilebreakero.moviesapp` | Entry point (`ApplicationClass`, `MainActivity`), `AnimatedNavHost` navigation graph, Hilt DI modules (`AppModule`, `NetworkModule`), and Android TV manifest (`LEANBACK_LAUNCHER`, landscape orientation). |
| `:common` | `com.mobilebreakero.common` | Shared Clean Architecture layers: Retrofit API (`MoviesApi`), DTOs, mappers, repository interfaces & implementations, domain models, `MoviesPaginationSource`, use cases (`CategoriesUseCase`, `MoviesUseCase`, `VideosUseCase`), and `Resource`/state wrappers. |
| `:feature:home` | `com.mobilebreakero.home` | Home screen (`HomeScreen`), TV carousel (`TopCarousel`), genre filter chips (`CategoriesList`, `Chip`), paginated movie row (`MovieList`, `MoviesItem`), `CategoriesViewModel`, and `MoviesViewModel`. |
| `:feature:details` | `com.mobilebreakero.details` | Trailer screen (`DetailsScreen`), embedded YouTube player (`TrailsVideos`), and `VideosViewModel`. |
| `:feature:search` | `com.mobilebreakero.search` | Placeholder module (`SearchScreen` is currently an empty stub). |

## Navigation Routes

Defined in `app/src/main/java/com/mobilebreakero/moviesapp/Navigation.kt`:

- `HomeScreen` (start destination)
- `SearchScreen` (registered, not yet linked from UI)
- `DetailsScreen?movieId={movieId}` (opened when selecting a movie card)

## API Endpoints

Base URL: `https://api.themoviedb.org/3/` (`NetworkModule.kt`)  
Image Base URL: `https://image.tmdb.org/t/p/original/` (`feature/home/Constants.kt`)

| Method & Path | Purpose |
| --- | --- |
| `GET genre/movie/list` | Fetch movie genres/categories |
| `GET discover/movie` | Fetch paginated movies filtered by `with_genres` |
| `GET movie/{movie_id}/videos` | Fetch trailer video keys for a movie |

> **Security Note:** The TMDB API key is currently stored in `common/src/main/java/com/mobilebreakero/common/data/Constants.kt`. Replace it with your own key loaded from `local.properties` / `BuildConfig` for production use.

## Tech Stack & Versions

From `gradle/libs.versions.toml`:

- **Android Gradle Plugin:** `8.3.2` (updated from `8.1.0` for JDK 21 & `compileSdk 34` compatibility)
- **Kotlin:** `1.9.24` (updated from `1.9.0` for JDK 21 Kapt compatibility)
- **Compose Compiler Extension:** `1.5.14`
- **SDK Levels:** `compileSdk 34`, `targetSdk 34`, `minSdk 24`
- **UI:** Jetpack Compose BOM `2023.06.01`, Material 3, Compose for TV (`tv-foundation` / `tv-material` `1.0.0-alpha08`), Accompanist Navigation Animation `0.31.0-alpha`, Coil `2.4.0`
- **DI & Async:** Dagger Hilt `2.47`, Kotlin Coroutines `1.7.3`
- **Networking & Paging:** Retrofit `2.9.0` + Gson, Paging 3 `3.2.0`
- **Video Playback:** `com.pierfrancescosoffritti.androidyoutubeplayer:core:12.1.0`

## Recent Build Compatibility Updates

The following changes were applied so the project builds cleanly on modern JDK 21 + Android SDK 34 environments:

1. **`feature/search/build.gradle.kts`:** Removed duplicate dynamic `implementation("androidx.core:core-ktx:+")` (which resolved `1.20.0`, requiring AGP 9.1 / `compileSdk 37`) and aligned `compileSdk` from `33` to `34`.
2. **`gradle/libs.versions.toml`:** Updated `androidGradlePlugin` from `8.1.0` to `8.3.2` (fixes JDK 21 `jlink` `ModuleTarget is malformed` error).
3. **`gradle/libs.versions.toml` & Compose modules:** Updated Kotlin `1.9.0` → `1.9.24` and `kotlinCompilerExtensionVersion` `1.5.1` → `1.5.14` (fixes JDK 21 `NoSuchMethodError: KaptTreeMaker.Import`).

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/RudaniDilip/Android-TV.git
   ```
2. Open the project in Android Studio and ensure `local.properties` points to your Android SDK (`sdk.dir=...`).
3. Build the debug APK:
   ```bash
   ./gradlew :app:assembleDebug
   ```
   *(If building with JDK 21, Gradle 8.13+ is recommended — the wrapper in `gradle-wrapper.properties` currently specifies Gradle 8.0.)*
4. Install and launch on an Android TV emulator/device (or via ADB on a phone):
   ```bash
   adb install -r app/build/outputs/apk/debug/app-debug.apk
   adb shell am start -n com.mobilebreakero.moviesapp/.MainActivity
   ```
   > Because `AndroidManifest.xml` requires `android.software.leanback` and only registers `LEANBACK_LAUNCHER`, non-TV phones won't show a launcher icon and must be launched via Android Studio or `adb shell am start`.

## Verification Status & Known Issues

Tested on a physical device (`CPH2781`, Android 17 / API 37):

- `:app:assembleDebug` succeeds and generates `app/build/outputs/apk/debug/app-debug.apk`.
- App installs and launches cleanly with zero crashes; TMDB genres, carousel, and paginated movie posters load properly.
- **Known issues:**
  - `testDebugUnitTest` fails in `:common` because `common/build.gradle.kts` is missing `testImplementation(libs.junit)` for `ExampleUnitTest.kt`.
  - Embedded YouTube player on `DetailsScreen` currently displays `Error code: 152 - 4` ("This video is unavailable") with `androidyoutubeplayer:core:12.1.0`.
  - `CategoriesList.kt` calls `setSelectedGenre(...)` and `getMoviesByCategory(...)` directly during composition instead of inside `LaunchedEffect` / event callbacks.
  - `SearchScreen` is an unimplemented stub and is not yet navigated to from `HomeScreen`.
  - `TopCarousel.kt` hardcodes `IndicatorRow(itemCount = 10)` and loads full-resolution `/t/p/original/` images, causing slow initial carousel loads.
  - `Constants.kt` contains a hardcoded TMDB API key.
  - `common/build.gradle.kts` targets Java 1.8 while the other modules target Java 17.
  - Only default template `ExampleUnitTest` / `ExampleInstrumentedTest` files are present.

## License

This project is open source. See the repository for details.
