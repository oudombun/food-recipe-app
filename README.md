<p align="left">
  <img src="docs/assets/chelfy_icon.png" alt="Chelfy" width="64" />
</p>

# Chelfy

[![Google Play](https://img.shields.io/badge/Google_Play-live-2da44e?style=flat&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.oudombun.chelfy)

Food recipe discovery, meal planner, and offline favorites app for Android.

## Screenshots

<p align="center">
  <img src="docs/assets/screenshot_home.webp" alt="Recipes Feed" width="160" />
  <img src="docs/assets/screenshot_detail.webp" alt="Recipe Details" width="160" />
  <img src="docs/assets/screenshot_mealplan.webp" alt="Meal Plan" width="160" />
  <img src="docs/assets/screenshot_favorites.webp" alt="Favorites" width="160" />
</p>

## Features

- UI built with XML, `View Binding`, `Data Binding`, and Material Components
- Navigation with AndroidX Navigation Component and `Safe Args`
- Networking with `Retrofit`, `OkHttp`, and `Gson` (Spoonacular API)
- Offline favorites persistence with `Room DB`
- Default filter preferences stored with `Jetpack DataStore`
- Reactive UI state using `Kotlin Coroutines`, `StateFlow`, and `SharedFlow`
- Image loading with `Coil` and recipe HTML parsing with `Jsoup`
- Hilt DI

## Project Structure

```text
com.oudombun.chelfy/
├── app/
├── core/
│   ├── common/
│   ├── model/
│   └── ui/
├── data/
│   ├── local/
│   ├── preferences/
│   ├── remote/
│   └── repository/
├── di/
└── feature/
    ├── recipes/
    ├── search/
    ├── filters/
    ├── detail/
    ├── cooking/
    ├── favorites/
    └── mealplan/
```
