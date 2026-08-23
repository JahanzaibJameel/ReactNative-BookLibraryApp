# 📚 Book Library App

<div align="center">

[![React Native](https://img.shields.io/badge/React%20Native-0.81.1-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactnative.dev/)
[![React](https://img.shields.io/badge/React-19.1.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Platform](https://img.shields.io/badge/Platform-iOS%20%7C%20Android-000000?style=for-the-badge&logo=apple&logoColor=white)](https://reactnative.dev/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

*A modern, sleek, cross-platform mobile application for organizing, discovering, and managing your personal book collection.*

[Key Features](#-key-features) •
[Tech Stack](#%EF%B8%8F-tech-stack) •
[Getting Started](#-getting-started) •
[Project Structure](#-project-structure) •
[Scripts](#-available-scripts) •
[Building for Production](#-building-for-production)

</div>

---

## 📖 Overview

**Book Library App** is a fast, responsive React Native mobile application engineered for seamless cataloging and browsing of book collections across **iOS** and **Android**. Built with modern 2026 mobile standards, it features clean component design, rich metadata rendering, and smooth touch interactions.

---

## ✨ Key Features

- **📚 Curated Book Catalog**: Browse personal collection with interactive card lists displaying titles, authors, star ratings, and genre tags.
- **🔍 Comprehensive Book Details**: Explore high-resolution cover artwork, publishing metadata, page count, and full book descriptions.
- **⚡ Fast Navigation**: Smooth transitions between collection view and detailed book inspection screens.
- **📱 Dynamic Floating Action Button (FAB)**: Quick action trigger for adding new books into your digital library.
- **🎨 Modern UI & Safe Area Support**: Optimized layouts adapted for iOS notch screens and Android status bars.
- **📱 Fully Cross-Platform**: Native Kotlin for Android and Swift for iOS codebase setup with React Native 0.81 support.

---

## 🛠️ Tech Stack

| Domain | Tech / Library | Description |
| :--- | :--- | :--- |
| **Framework** | [React Native 0.81](https://reactnative.dev/) | Cross-platform mobile development framework |
| **Core UI** | [React 19](https://reactjs.org/) | UI components and reactive state management |
| **Language** | [TypeScript 5.8](https://www.typescriptlang.org/) | Type safety and enhanced developer tooling |
| **Navigation** | [React Navigation 7](https://reactnavigation.org/) | Native-stack and screen navigation primitives |
| **Icons & Assets** | [React Native Vector Icons](https://github.com/oblador/react-native-vector-icons) | High-quality customizable icons |
| **Native Optimization**| `react-native-screens` & `safe-area-context` | Hardware-accelerated screen handling & safe inset management |
| **Testing** | [Jest](https://jestjs.io/) & `react-test-renderer` | Automated unit and component integration tests |
| **Code Quality** | [ESLint](https://eslint.org/) & [Prettier](https://prettier.io/) | Code linting, formatting, and standard rules |

---

## 📂 Project Structure

```text
ReactNative-BookLibraryApp/
├── __tests__/                  # Unit and integration tests
│   └── App.test.tsx            # Root component rendering tests
├── android/                    # Android native project files (Kotlin/Gradle)
│   ├── app/                    # Application source, AndroidManifest, resources
│   └── build.gradle            # Project-level Gradle build configuration
├── ios/                        # iOS native project files (Swift/CocoaPods)
│   ├── BookLibraryApp/         # AppDelegate.swift, Info.plist, LaunchScreen
│   └── Podfile                 # CocoaPods dependencies
├── src/                        # Modular source code
│   └── screens/                # Screen components
│       ├── HomeScreen.js       # Main collection list view screen
│       └── BookDetailsScreen.js # Detailed book view screen
├── App.tsx                     # Primary app entry point, state, & UI workflow
├── app.json                    # React Native app configuration
├── index.js                    # Entry registration point
├── package.json                # Project dependencies and script definitions
├── tsconfig.json               # TypeScript configuration settings
└── README.md                   # Project documentation
```

---

## 🚀 Getting Started

Follow these instructions to set up and run **BookLibraryApp** locally on your machine.

### 📋 Prerequisites

Ensure your local development machine satisfies the following environment prerequisites:

- **Node.js**: `^20.0.0` or higher
- **Package Manager**: `npm` (v10+) or `yarn` / `pnpm`
- **JDK**: Java Development Kit 17
- **Android Development**: Android Studio, Android SDK (API 34+), and configured Android Emulator or physical device
- **iOS Development** *(macOS only)*: Xcode 15+, Command Line Tools, and CocoaPods (`gem install cocoapods`)

---

### 💻 Step-by-Step Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/JahanzaibJameel/ReactNative-BookLibraryApp.git
   cd ReactNative-BookLibraryApp
   ```

2. **Install Dependencies**
   ```bash
   npm install --legacy-peer-deps
   # or
   yarn install
   ```

3. **Install Native iOS Dependencies** *(macOS only)*
   ```bash
   cd ios
   bundle install
   bundle exec pod install
   cd ..
   ```

---

### 🏃 Running the Application

#### 1. Start Metro Bundler
In the root directory, start the JavaScript Metro bundler:
```bash
npm start
# or
yarn start
```

#### 2. Launch on Target Platform
Open a secondary terminal window and launch your target platform:

- **Android Emulator / Device**:
  ```bash
  npm run android
  # or
  yarn android
  ```

- **iOS Simulator** *(macOS only)*:
  ```bash
  npm run ios
  # or
  yarn ios
  ```

---

## 📜 Available Scripts

In the project root, you can run the following scripts:

| Command | Action |
| :--- | :--- |
| `npm start` | Launches Metro JavaScript Bundler server |
| `npm run android` | Builds the native Android app and runs it on connected device/emulator |
| `npm run ios` | Builds the native iOS app and runs it on iOS Simulator |
| `npm run test` | Executes Jest unit test suite |
| `npm run lint` | Runs ESLint to check code formatting and style guidelines |

---

## 📱 Screen Breakdown

### 1. Home Collection Screen (`HomeScreen`)
- Displays title header and live count of available books.
- `FlatList` virtualized rendering of all book cards.
- Floating Add (`+`) button for quick catalog additions.

### 2. Book Detail Screen (`BookDetailsScreen`)
- Full-width hero section featuring book cover art, title, and author.
- Interactive stats section displaying rating, genre tag, publication year, and page count.
- Scrollable overview section with complete synopsis.
- Interactive **"Start Reading"** primary action button.

---

## 📦 Building for Production

### 🤖 Android Release Build

To generate an APK or Android App Bundle (AAB) for Google Play release:

1. Navigate to the `android` folder:
   ```bash
   cd android
   ```
2. Generate an APK:
   ```bash
   ./gradlew assembleRelease
   ```
   *(The generated APK will be located at `android/app/build/outputs/apk/release/app-release.apk`)*

3. Generate an Android App Bundle (AAB):
   ```bash
   ./gradlew bundleRelease
   ```
   *(The generated AAB will be located at `android/app/build/outputs/bundle/release/app-release.aab`)*

### 🍎 iOS Release Build

1. Open `ios/BookLibraryApp.xcworkspace` in **Xcode**.
2. Select your signing team under **Target Settings > Signing & Capabilities**.
3. Select **Product > Scheme > Edit Scheme** and change Build Configuration to **Release**.
4. Choose **Product > Archive** to build the bundle for App Store deployment or TestFlight distribution.

---

## 🔧 Troubleshooting

<details>
<summary><b>Metro Bundler Issues / Cache Clear</b></summary>

If Metro fails to start or shows bundle cache conflicts, reset the Metro cache:
```bash
npm start -- --reset-cache
```
</details>

<details>
<summary><b>Android Build Failures</b></summary>

Clean the Android Gradle build cache:
```bash
cd android
./gradlew clean
cd ..
npm run android
```
</details>

<details>
<summary><b>iOS CocoaPods Issues</b></summary>

Reinstall pods and reset cache:
```bash
cd ios
rm -rf Pods Podfile.lock
pod cache clean --all
pod install
cd ..
```
</details>

---

## 🤝 Contributing

Contributions are always welcome! If you have suggestions or bug fixes:

1. Fork the Repository
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

<div align="center">

Made with ❤️ using React Native

</div>
