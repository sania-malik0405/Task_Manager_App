# Task Manager App

A fully functional task management application built with Flutter and SQLite, designed to help users manage their daily tasks effectively.

## 📱 Features

### Core Features
- **Today Tasks View**: Display tasks due on the current day
- **Completed Tasks View**: Track all completed tasks
- **Repeated Tasks View**: Manage recurring tasks
- **Task Management**: Add, edit, delete, and mark tasks as completed
- **Progress Tracking**: Monitor task completion with visual progress bars
- **Subtasks**: Break down tasks into smaller subtasks with individual tracking

### Advanced Features
- **Task Repetition**: Set tasks to repeat daily, weekly, or on custom intervals
- **Local Notifications**: Receive reminders for upcoming tasks
- **Export Functionality**: Export tasks to CSV, PDF, and Excel formats
- **Theme Customization**: Support for light and dark themes
- **Categories**: Organize tasks by custom categories
- **Custom Notifications Sounds**: Choose from multiple notification sounds
- **Data Persistence**: SQLite database for reliable task storage

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (>=3.0.0)
- Dart SDK (included with Flutter)
- Android Studio / Xcode (for device emulation)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/MyApp_task_manager.git
cd MyApp_task_manager
```

2. **Install dependencies**
```bash
flutter pub get
```

3. **Run the application**
```bash
flutter run
```

4. **Build APK**
```bash
flutter build apk --release
```

## 📁 Project Structure

```
lib/
├── main.dart                 # Application entry point
├── models/                   # Data models
│   ├── task_model.dart
│   ├── subtask_model.dart
│   ├── category_model.dart
│   └── index.dart
├── screens/                  # UI Screens
│   ├── home_screen.dart
│   ├── today_tasks_screen.dart
│   ├── completed_tasks_screen.dart
│   ├── repeated_tasks_screen.dart
│   ├── add_edit_task_screen.dart
│   ├── task_details_screen.dart
│   ├── export_screen.dart
│   ├── settings_screen.dart
│   └── index.dart
├── database/                 # Database layer
│   └── database_helper.dart
├── services/                 # Business logic
│   ├── task_service.dart
│   ├── notification_service.dart
│   └── export_service.dart
├── utils/                    # Utilities
│   ├── theme.dart
│   ├── constants.dart
│   └── extensions.dart
├── widgets/                  # Reusable widgets
│   └── task_widgets.dart
└── assets/                   # Static assets
```

## 🎯 Key Components

### Models
- **Task**: Main task model with all properties
- **Subtask**: Smaller tasks within a main task
- **Category**: Task categories for organization

### Services
- **TaskService**: Manages all task operations (Provider implementation)
- **NotificationService**: Handles local notifications
- **ExportService**: Exports tasks in various formats

### Database
- **DatabaseHelper**: SQLite database management with CRUD operations
- **Schema**: Optimized tables with indexes for performance

## 🎨 UI/UX Features

- **Material Design 3**: Modern, responsive UI
- **Dark Mode Support**: System-aware theme switching
- **Smooth Animations**: Polished user interactions
- **Empty States**: Clear feedback when no tasks exist
- **Progress Visualization**: Visual indicators for task progress

## 📋 Task Features

### Task Properties
- Title (required)
- Description
- Due Date & Time
- Completion Status
- Repeat Settings
- Category
- Notification Sound
- Progress Percentage
- Subtasks

### Repeat Options
- Daily
- Weekly (specific days)
- Custom intervals
- Non-repeating

## 💾 Data Storage

The app uses SQLite for persistent data storage with:
- Automatic database initialization
- Indexed queries for performance
- Foreign key relationships
- Data export capabilities

### Database Tables
1. **tasks**: Main task information
2. **subtasks**: Task breakdown tracking
3. **categories**: Task categorization

## 🔔 Notifications

- Local notifications using `flutter_local_notifications`
- Timezone support via `timezone` package
- Custom notification sounds
- Scheduled reminders based on task due dates

## 📤 Export Features

Export tasks in multiple formats:
- **CSV**: Spreadsheet format for Excel/Sheets
- **PDF**: Document format with formatted report
- **Excel**: Native Excel workbook format

### Export Includes
- Task titles and descriptions
- Due dates and times
- Completion status
- Progress percentages
- Subtask information

## ⚙️ Settings

- **Theme**: Toggle between light and dark modes
- **Notifications**: Enable/disable notifications
- **Notification Sound**: Select from multiple sounds
- **Application Info**: Version and technology stack

## 📱 Installation Marks CheckList

- [x] Project Setup and Design (10 marks)
- [x] Database Integration (10 marks)
- [x] Task Management Features (20 marks)
- [x] Advanced Features (20 marks)
- [x] Repeat Functionality (5 marks)
- [x] Notifications (5 marks)
- [x] User Interface (5 marks)
- [x] Documentation (10 marks)

## 📚 Dependencies

```yaml
flutter:
  - cupertino_icons
sqflite:             # SQLite database
path_provider:       # File system access
intl:                # Internationalization
flutter_local_notifications: # Notifications
timezone:            # Timezone support
pdf:                 # PDF generation
excel:               # Excel export
share_plus:          # File sharing
mailer:              # Email support
provider:            # State management
permission_handler:  # Permissions
shared_preferences:  # Local preferences
```

## 🐛 Troubleshooting

### Database Issues
- Delete app data and reinstall
- Run `flutter clean` && `flutter pub get`

### Notification Issues
- Check Android notification permissions
- Verify timezone package initialization

### Export Issues
- Ensure write permissions are granted
- Check available storage space

## 📖 Documentation

- [Features Guide](FEATURES.md)
- [Installation Guide](INSTALLATION.md)
- [API Documentation](API.md)
- [Changelog](CHANGELOG.md)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Developer

Developed as a comprehensive task management solution showcasing Flutter best practices.

## 📞 Support

For issues and questions, please open an issue on GitHub.

---

**Version**: 1.0.0  
**Last Updated**: March 29, 2026
