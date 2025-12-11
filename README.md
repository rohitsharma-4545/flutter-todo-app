# 📚 Flutter Hive Todo App

A simple, modern Todo application built using the Flutter framework and the Hive local database for fast, key-value data storage.

## ✨ Features

- **Offline Data Storage:** Utilizes Hive, a lightweight and fast NoSQL database, for persistent local storage.
- **Swipe Actions:** Easily manage tasks with swipe-to-delete functionality.
- **Clean Architecture:** Clear separation of UI (Views) and data logic (Services/Models).
- **Modern UI:** Intuitive and responsive design.

## 🚀 Getting Started

Follow these steps to get the project up and running on your local machine.

### Prerequisites

Ensure you have the following installed:

- **Flutter SDK** (Stable Channel)
- **Git**

### Installation and Setup

1.  **Clone the repository:**

    ```bash
    git clone [https://github.com/rohitsharma-4545/flutter-todo-app.git](https://github.com/rohitsharma-4545/flutter-todo-app.git)
    cd Flutter-Hive-Todo-App
    ```

2.  **Install Dependencies:**

    Fetch all the necessary packages (including Hive and the updated date picker replacement).

    ```bash
    flutter pub get
    ```

    _Note: This project requires minor code fixes (like updating TextTheme references and replacing the old date picker package) to run on modern Flutter SDKs. These steps are assumed to be complete._

3.  **Run the Application:**

    First, check your available devices:

    ```bash
    flutter devices
    ```

    Then, run the app on your preferred platform (e.g., Chrome or Windows Desktop):

    ```bash
    # To run on Chrome
    flutter run -d chrome

    # To run on Windows Desktop
    flutter run -d windows
    ```

The app should compile and launch, allowing you to start managing your tasks!

## 📦 Dependencies

The core functionality of this project relies on the following key packages:

| Package                        | Description                                                   |
| :----------------------------- | :------------------------------------------------------------ |
| `hive`                         | A fast, reliable NoSQL database for Flutter.                  |
| `flutter_datetime_picker_plus` | Modern, compatible date and time picker.                      |
| `flutter_slidable`             | Widgets for creating swipeable list item actions.             |
| `lottie`                       | Used to display engaging animations (e.g., for empty states). |
