 # Recipe App

An app built with **Kotlin and Jetpack Compose** that loads meal categories from a public REST API ([TheMealDB](https://www.themealdb.com)) and shows them in a grid with images.

This is a course project from *The Complete Android 14 & Kotlin Development Masterclass* (Denis Panjuta). I wrote it step by step while learning networking in Android.

## Features

- Fetch categories from the API with Retrofit
- Show a loading indicator while the data loads, and an error message if the request fails
- Show the categories in a `LazyVerticalGrid` with images loaded by Coil

## My Changes to the Course Version

- The error state shows the real error message in the center of the screen instead of a fixed text.

## What I practiced
- Retrofit with the Gson converter and a `suspend` API function
- MVVM: `MainViewModel` holds one state object (`loading`, `list`, `error`) and the screen only reads it
- Coroutines with `viewModelScope.launch` and `try/catch`
- Data classes that match the JSON response
