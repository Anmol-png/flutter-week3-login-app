# Task Manager Pro 📝

A beautiful and intuitive task management application built with Flutter. Organize your daily tasks, set priorities, and boost your productivity!

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)

## ✨ Features

### 🔐 Authentication System
- **User Registration** - Create your account with name, email, and password
- **Secure Login** - Password-protected access with validation
- **Session Management** - Stay logged in automatically
- **Easy Logout** - Sign out with confirmation dialog

### 📋 Task Management
- **Create Tasks** - Add tasks with title, description, and priority levels
- **Edit Tasks** - Update task details anytime
- **Mark Complete** - Check off completed tasks
- **Delete Tasks** - Remove tasks you no longer need
- **Priority Levels** - Organize with High, Medium, and Low priorities

### 🎯 Smart Filtering
- **All Tasks** - View your complete task list
- **Active Tasks** - See only pending tasks
- **Completed Tasks** - Review finished tasks

### 📊 Dashboard Statistics
- **Total Tasks** - See your overall task count
- **Active Tasks** - Track pending work
- **Completed Tasks** - Monitor your progress

### 🎨 Beautiful UI
- Modern gradient design
- Smooth animations
- Card-based layouts
- Color-coded priorities
- Responsive interface

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (3.0 or higher)
- Dart SDK (3.0 or higher)
- Android Studio / VS Code with Flutter extensions
- An emulator or physical device

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/task-manager-pro.git
cd task-manager-pro
```

2. **Install dependencies**
```bash
flutter pub get
```

3. **Run the app**
```bash
flutter run
```

## 📱 How to Use

### First Time Setup

1. **Launch the App**
   - Wait for the splash screen animation
   - You'll see the welcome screen

2. **Create an Account**
   - Tap "Sign Up"
   - Enter your full name
   - Provide a valid email address
   - Create a password (minimum 6 characters)
   - Confirm your password
   - Tap "Sign Up" button

3. **Login**
   - Enter your registered email
   - Enter your password
   - Tap "Login" button

### Managing Tasks

#### Adding a Task
1. Tap the **"+ Add Task"** button (bottom right)
2. Enter task title (required)
3. Add description (optional)
4. Select priority: High, Medium, or Low
5. Tap **"Add"**

#### Editing a Task
1. Tap the **three dots menu** on any task
2. Select **"Edit"**
3. Modify the details
4. Tap **"Save"**

#### Completing a Task
- Simply tap the **checkbox** next to the task
- Task will be marked with a strikethrough

#### Deleting a Task
1. Tap the **three dots menu** on any task
2. Select **"Delete"**
3. Task will be removed immediately

#### Filtering Tasks
1. Tap the **filter icon** (top right)
2. Choose:
   - **All Tasks** - Shows everything
   - **Active** - Shows incomplete tasks only
   - **Completed** - Shows finished tasks only

## 🏗️ Project Structure

```
lib/
├── main.dart                    # App entry point
├── Models/
│   ├── User                     # User data model
│   └── Task                     # Task data model
├── Services/
│   ├── StorageService          # Data persistence
│   └── AuthService             # Authentication logic
├── Screens/
│   ├── SplashScreen            # Animated splash
│   ├── WelcomeScreen           # Landing page
│   ├── LoginScreen             # User login
│   ├── SignupScreen            # User registration
│   └── TaskManagerHome         # Main dashboard
└── Widgets/
    └── AddTaskDialog           # Task creation/editing
```

## 🎨 Color Scheme

- **Primary Color**: Blue (`Colors.blue`)
- **High Priority**: Red (`Colors.red`)
- **Medium Priority**: Orange (`Colors.orange`)
- **Low Priority**: Green (`Colors.green`)
- **Background**: Blue Gradient

## 💾 Data Storage

The app uses **in-memory storage** for simplicity:
- User data is stored per session
- Tasks are saved separately for each user
- Data persists while the app is running
- **Note**: Data will be cleared when the app is closed

### Storage Keys
- `users` - All registered users
- `currentUser` - Currently logged-in user
- `tasks_{userId}` - Tasks for specific user

## 🔧 Technical Details

### Dependencies
```yaml
dependencies:
  flutter:
    sdk: flutter
  # No external packages required - uses built-in Flutter widgets
```

### Minimum Requirements
- **Flutter**: 3.0.0
- **Dart**: 3.0.0
- **Android**: API 21 (Lollipop) or higher
- **iOS**: 11.0 or higher

## 📸 Screenshots

### Welcome Screen
Beautiful gradient background with app logo and action buttons.

### Login Screen
Clean form with email and password fields, validation included.

### Signup Screen
User registration with name, email, password, and confirmation.

### Dashboard
- Statistics cards showing total, active, and completed tasks
- Task list with checkboxes and priority badges
- Filter and logout options in app bar

### Task Dialog
Simple form to add or edit tasks with title, description, and priority.

## 🛠️ Customization

### Change Theme Colors
Edit the `MaterialApp` theme in `main.dart`:
```dart
theme: ThemeData(
  primarySwatch: Colors.purple, // Change to your color
  colorScheme: ColorScheme.fromSeed(
    seedColor: Colors.purple,
  ),
),
```

### Modify Priority Levels
Update the dropdown in `AddTaskDialog`:
```dart
items: ['Urgent', 'High', 'Medium', 'Low']
```

### Add More Fields
Extend the `Task` model in the Task class:
```dart
class Task {
  // ... existing fields
  DateTime? dueDate;
  String? category;
}
```

## 🐛 Troubleshooting

### App crashes on startup
- Run `flutter clean`
- Run `flutter pub get`
- Restart your IDE

### Tasks not saving
- Check if you're logged in
- Verify StorageService is working
- Check console for errors

### UI not displaying correctly
- Update Flutter to the latest version
- Check device/emulator resolution
- Verify Material 3 support


### 📱 Download & Try

Clone this repo and run on your device to experience seamless task management!

```bash
flutter run
```

**Made with ❤️ using Flutter**
