# How to Install & Run Habit Tracker on Your Phone

## Prerequisites (Install Once)

### 1. Install Flutter SDK
- Go to: https://flutter.dev/docs/get-started/install
- Download "Windows" version
- Extract the zip to a permanent location (e.g., `C:\dev\flutter`)
- Add to PATH:
  - Right-click This PC → Properties → Advanced system settings → Environment Variables
  - Under "System variables", click New
  - Variable name: `PATH`
  - Variable value: `C:\dev\flutter\bin` (or wherever you extracted it)
  - Restart your computer

### 2. Set Up Android Development (for Android phones)
- Install Android Studio: https://developer.android.com/studio
- During installation, select "Android SDK" components
- Enable **USB Debugging** on your phone:
  - Settings → About phone → Tap "Build number" 7 times → Developer mode
  - Settings → System → Developer options → USB Debugging

### 3. Connect Your Phone
- USB cable
- Accept "Allow USB debugging?" prompt on your phone

## Installation Steps

### Step 1: Get the Project Ready
```powershell
# 1. Open PowerShell
# 2. Navigate to project
cd H:\studies\habit_tracker

# 3. Download dependencies
flutter pub get
```

### Step 2: Run the App
```powershell
flutter run
```

- Flutter will install the app on your connected phone
- The app will launch automatically

## First Launch

On first run, the app will:
1. Initialize Hive database
2. Create default categories:
   - Health (green, favorite icon)
   - Fitness (orange, fitness_center icon)
   - Productivity (blue, work icon)
   - Learning (purple, school icon)
   - Mindfulness (cyan, self_improvement icon)
   - Other (grey, more_horiz icon)
3. Show the home screen with empty state

## Using the App

### Creating a Habit
1. Tap the "FAB" (Floating Action Button) with + icon
2. Enter habit name (e.g., "Drink water")
3. Select a category (tap the category field)
4. Tap "Create Habit"
5. The habit appears on home screen

### Marking as Complete
- Tap any habit card → toggles as completed for today
- A green checkmark appears on the checkbox
- Weekly progress ring updates

### Managing Categories
- Tap the category icon in the AppBar (top right) → Category Screen
- Add new categories with name, color, and icon
- Edit or delete existing categories
- Default categories have a lock icon (cannot be deleted)

### Theme Settings
- Tap the settings gear icon → Settings Screen
- Select Light, Dark, or System theme
- Theme persists between app launches

### Swipe to Delete
- Swipe left or right on any habit card
- Red background appears
- Tap "Delete" to confirm
- Or tap "Cancel" to dismiss

## Project Structure Overview

All the Dart code is in `H:\studies\habit_tracker\lib/`:
- `main.dart` - Entry point, initializes Hive
- `providers/habit_provider.dart` - State management with all CRUD operations
- `models/habit.dart` & `models/category.dart` - Data models with Hive annotations
- `models/habit.adapter.dart` & `models/category.adapter.dart` - Hive serialization
- `utils/storage.dart` - Hive box management
- `widgets/` - Reusable UI components
- `screens/` - Fullscreen UI screens

## No Code Changes Needed

✅ The app is 100% complete. After installing Flutter and running `flutter run`, everything works immediately.

## Troubleshooting

### "No devices found"
- Ensure phone is connected via USB
- Run `flutter devices` to list connected devices
- Accept the RSA key fingerprint prompt on your phone

### "Gradle sync error"
- Open Android Studio
- Click "Sync Project with Gradle Files"
- Try running `flutter run` again

### First launch takes a moment
- Hive database is being initialized
- Default categories are being created
- Subsequent launches are instant

## What Data Persists

- ✅ All habits and categories
- ✅ Theme mode preference (light/dark/system)
- ✅ Completion streaks
- ✅ Created categories (even after app restart)

## What This App Does

**Track daily habits** with:
- Category organization
- Streak tracking
- Weekly completion percentages
- Visual progress rings
- Complete local data persistence

No accounts, no cloud, completely private on your phone.

---
*Generated: 2026-08-29*