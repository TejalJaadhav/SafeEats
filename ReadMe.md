# SafeEats

An Android app that helps users make safer food choices by detecting allergens in food and recipes.

---

## Overview

SafeEats is designed for people with food allergies. The app allows users to search for food, view ingredients, and get warnings if any allergens are present based on their personal preferences.

---

## Features

* Search food and recipes
* View ingredients and cooking instructions
* Track personal allergens (add or remove)
* Detect allergens in ingredients
* Show warning or safe-to-eat message
* Store allergens locally for reuse

---

## Tech Stack

* Java (Android)
* Android Studio
* Retrofit (API integration)
* RecyclerView
* SharedPreferences (local storage)

---

## APIs Used

* TheMealDB API – used for searching recipes, ingredients, and instructions
* OpenFoodFacts API – used for additional food data and testing integration

---

## How It Works

1. User searches for a food item
2. App fetches recipe data using API
3. Ingredients are displayed
4. App compares ingredients with user allergens
5. Shows:

   * Warning if allergen is detected
   * Safe if no allergen is found

---

## Project Structure

```
activities/    → App screens (UI logic)  
adapters/      → RecyclerView adapters  
models/        → Data models  
network/       → API calls (Retrofit)  
storage/       → Local data (SharedPreferences)  
```

---

## How to Run

1. Open the project in Android Studio
2. Let Gradle build the project
3. Run on emulator or physical device

---

## Challenges Faced

* Debugging crashes during development
* Integrating multiple APIs
* Matching allergens correctly without false detection
* Managing user data across screens

---

## Future Improvements

* Barcode scanning for packaged food
* Improved allergen detection
* Cloud storage for user data
* UI improvements

---

## Author

Tejal Jadhav
