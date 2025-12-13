# 📌 Placement Application

An innovative Flutter application designed to **streamline the placement application process**. Users can effortlessly **save, organize, and manage job advertisements**.

---

## 🚀 Installation & Setup

Follow the steps below to run the project locally.

### 1. Clone or Download the Repository
Visit the GitHub repository: **[PlacementApp](https://github.com/Vegeku/PlacementApp)**

Download the ZIP or clone the project using:
```bash
git clone https://github.com/Vegeku/PlacementApp.git
```
## 2. Install Required Tools

<p>
  <img src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white&style=flat-square" />
  <img src="https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white&style=flat-square" />
</p>

Make sure you have the following installed:

- **Flutter SDK**  
  👉 https://docs.flutter.dev/get-started/install

- **Visual Studio Code (recommended IDE)**  
  👉 https://code.visualstudio.com/Download

- **Android Studio**  
  👉 https://developer.android.com/studio

---

## 3. Set Up VS Code Extensions

Inside Visual Studio Code:

- Install the **Dart** extension  
- Install the **Flutter** extension  
- Restart VS Code after installation

---

## 4. Open the Project in VS Code

1. Go to **File → Open Folder**  
2. Select the directory containing the Flutter project  
3. Click **Open**

---

## 5. Install Dependencies

In the project root, run:

```bash
flutter pub get
```
## 6. Run on a Device or Emulator

### ▶️ Using a Physical Device

1. Connect your device via USB  
2. Check if it’s detected:
```bash
flutter devices
```
3. Run the app:
```bash
flutter run -d <device_id>
```
Example:
```bash
flutter run -d 1ce0420416044f05
```

### ▶️ Using a Physical Device

1. List available emulators:
```bash
flutter emulators
```
2. Launch the emulator and run the app:
```bash
flutter run -d <emulator_id>
```
Example:
```bash
flutter run -d Pixel_3a_API_30
```

## 7. Launch the Application

If only one device is connected, simply run:  
`flutter run`

Once the build completes, the app will launch automatically.

## ✨ Current Features

- Save placement advertisements for quick access  
- Search through stored placement ads  
- View full advertisement details directly inside the app  

---

## 🔮 Planned Features (Future Roadmap)

### 🔐 Authentication
- Email registration & login  
- Google & Apple account sign-in  

### 📄 Placement Management
- Browse & add placement advertisements from within the app  
- Filter saved placements by:
  - Name  
  - Deadline (closest → farthest)  
  - Date range  
  - Alphabetical order  
  - Application progress  

### 🔔 Notifications
- Enable/disable notifications in settings  
- Alerts for deadlines approaching within one week  
- Weekly or monthly reminders if no target placements are added  

### 🎯 Productivity Tools
- Weekly placement target prompts  
- Option to sync deadlines with the user's Google Calendar  
