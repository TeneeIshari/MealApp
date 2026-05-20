# Meal Preparation App 🍲

## Overview

The Meal Preparation App is a mobile application developed using Kotlin and Jetpack Compose. The application allows users to search, view, and store meal information using both a local Room database and an online meal web service API.

The app was designed with a focus on usability, responsive UI design, and efficient data handling using coroutines and asynchronous programming.

---

# Features

## 1. Add Meals to Database

* Predefined hardcoded meals are inserted into the local Room database.
* Meals are stored using Room persistence library.
* A Toast message confirms successful insertion.

## 2. Search Meals by Ingredient

* Users can search meals using an ingredient name.
* Data is retrieved from TheMealDB web API.
* Matching meals are displayed with details.
* Retrieved meals can be saved into the local database.

## 3. Search Meals from Local Database

* Users can search meals stored in the local database.
* Search is case-insensitive.
* Meals can be searched using meal names or ingredients.
* Results include:

  * Meal Name
  * Instructions
  * Ingredients
  * Measurements
  * Area
  * Thumbnail Image

## 4. Search Meals from Web Service

* Users can search meals directly from the online API using meal names.
* Results are retrieved dynamically from the web service.
* Meal details and thumbnail images are displayed.

## 5. Custom User Interface

* Implemented using Jetpack Compose.
* Custom color themes defined globally in colors.xml.
* Rounded buttons and styled text fields improve usability.
* CircularProgressIndicator used during API loading.

---

# Technologies Used

* Kotlin
* Jetpack Compose
* Room Database
* Coroutines
* KSP (Kotlin Symbol Processing)
* JSON Parsing
* HTTPURLConnection
* Material Design 3

---

# Architecture and Components

## Room Database

Room was used as an abstraction layer over SQLite.

### Main Components:

### Entity Class

Defines the database table structure and columns.

### DAO (Data Access Object)

Contains database operations such as:

* Insert meals
* Search meals
* Retrieve meals

### AppDatabase

Main database configuration class.

---

# Coroutines and Suspend Functions

Suspend functions were used for:

* API requests
* Database operations
* Image loading

These operations run asynchronously using coroutines to avoid blocking the main UI thread.

## Dispatchers.IO

Used for:

* Network operations
* Database access
* Heavy background tasks

## rememberCoroutineScope

Used because the coroutine scope is attached to the composable lifecycle and automatically cancels when the composable leaves the screen.

---

# Navigation

Navigation was implemented using state-based navigation.

A variable called currentScreen is used with a when statement to switch between composable screens.

Example screens:

* Main Screen
* Ingredient Search Screen
* Local Search Screen
* Web Name Search Screen

---

# State Management

rememberSaveable was used to preserve UI state during configuration changes such as screen rotation.

Examples:

* Search text
* Current screen
* Retrieved meal lists

---

# Error Handling

Try-catch blocks were used throughout the application to prevent crashes caused by:

* Network failures
* JSON parsing issues
* Image loading failures

Graceful error handling was implemented by returning:

* null objects
* Empty strings
* Empty lists

This prevents application crashes and improves stability.

---

# API and JSON Handling

The application retrieves data from TheMealDB API.

Process:

1. Connect to the API using HttpURLConnection
2. Read data using BufferedReader and InputStreamReader
3. Convert the response into a String
4. Parse the JSON data using JSONObject
5. Convert JSON objects into Meal objects

---

# UI Components

## CustomMealButton

Reusable styled button used throughout the app.

## CustomTextField

Reusable outlined text field with custom colors.

## CircularProgressIndicator

Displays loading feedback while API requests are in progress.

## MaterialTheme

Used for applying consistent colors and styles globally.

---

# Image Handling

Meal thumbnail images are downloaded from URLs and converted into Bitmap/ImageBitmap objects before being displayed in Jetpack Compose.

LaunchedEffect was used to asynchronously load images whenever the meal thumbnail changes.

---

# Learning Outcomes

Through this project, the following concepts were learned and implemented:

* Mobile application development using Kotlin
* Jetpack Compose UI development
* State management in Compose
* Room database integration
* API integration and JSON parsing
* Coroutines and asynchronous programming
* Error handling
* Material Design principles
* Reusable composable components

---

# Conclusion

The Meal Preparation App successfully combines local database storage and online API integration to provide a responsive and user-friendly meal management application. The project demonstrates modern Android development
