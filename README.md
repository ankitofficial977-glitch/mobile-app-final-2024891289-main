# Food Treasure

A Flutter recipe app for the Mobile App Design final project.

## Student Information

- **Name:** Pun Ankit
- **Student ID:** 2024891289
- **App Name:** Food Treasure
- **Flutter Version:** 3.50.1
- **Dart Version:** 3.14.0

## App Features

- View different food categories.
- Browse meals by category.
- View complete recipe details.
- Search recipes by name.
- Add and remove favorite recipes.
- Save favorites on the device.
- Navigate using Home, Search, and Favorites tabs.
- Show loading and error messages with a Retry button.
- View student information on the About screen.

## How to Run

Open the project folder in VS Code and run:

```bash
flutter pub get
flutter run
```

To run the app in Chrome:

```bash
flutter run -d chrome
```

## Packages Used

- **http:** To get recipe information from the API.
- **shared_preferences:** To save favorite recipes.
- **Flutter Material:** To design the app interface.

## Project Structure

- `models` – Recipe and category data.
- `services` – API and favorite storage.
- `screens` – App screens.
- `widgets` – Reusable UI components.

## Screenshots

Add screenshots of your app below:

### Home Screen
![Home](docs/screenshots/home.png)

### Recipe Details
![Recipe Details](docs/screenshots/recipe.png)

### Favorites
![Favorites](docs/screenshots/favorites.png)

## Data Source

Recipe information and images are provided by [TheMealDB](https://www.themealdb.com/api.php).

## Testing

Run the following commands to check the project:

```bash
flutter analyze
flutter test
```

**Latest reported results:**
- Flutter Analyze: No issues found.
- Flutter Test: 5 tests passed.

## Optional Features

No optional extensions implemented.
