# Day Calculator - Flutter App

A Flutter Android app for calculating daily salary based on month selection, total salary, and number of working days.

## Features

- **Dashboard**: Main screen with navigation buttons
- **Day Calculation**: Calculate salary based on:
  - Month selection (automatically determines days in month)
  - Total salary amount
  - Number of days worked
  - Real-time calculation display in large digital font

## Calculation Logic

- Daily Salary = Total Salary / Days in Selected Month
- Calculated Amount = Daily Salary × Days Worked

Example:
- Month: January (31 days)
- Salary: 5000 TK
- Days Worked: 5
- Daily Salary: 5000 / 31 = 161.29 TK
- Calculated Amount: 161.29 × 5 = 806.45 TK

## Getting Started

### Prerequisites

- Flutter SDK (3.0.0 or higher)
- Android Studio or VS Code with Flutter extensions
- Android device or emulator

### Installation

1. Clone or navigate to this project directory
2. Install dependencies:
   ```bash
   flutter pub get
   ```
3. Run the app:
   ```bash
   flutter run
   ```

## Project Structure

```
lib/
  ├── main.dart                 # App entry point
  └── screens/
      ├── dashboard.dart        # Dashboard screen
      └── day_calculation.dart  # Day calculation screen
```

## Usage

1. Launch the app to see the Dashboard
2. Tap "Day Calculation" button
3. Select a month from the dropdown
4. Enter your total salary
5. Enter the number of days worked
6. View the calculated amount displayed in large digital font
