# React Native + NativeWind Starter (s1)

This repository (`s1`) is a **starter template** for quickly bootstrapping a React Native app styled with [NativeWind](https://www.nativewind.dev/) (Tailwind CSS for React Native).

It’s designed so you can **clone this repo, rename it, and make it your own project**.

---

## 🚀 Get Started

### 1. Clone this template

```bash
git clone https://github.com/s1-org/s1-react-native.git my-new-app
cd my-new-app
```

### 2. Disconnect from the original repo

```bash
git remote remove origin
```

### 3. Connect to your own GitHub repo

Create a new empty repo on GitHub, then link it:

```bash
git remote add origin https://github.com/your-username/my-new-app.git
git push -u origin main
```

### 4. Rename your project

Rename both iOS and Android versions of the app:

```bash
npx react-native-rename "My New App"
```

#### iOS

```bash
cd ios
pod install
cd ..
```

#### Android

```bash
cd android
./gradlew clean
cd ..
```

> ✅ After this, your project will have your new app name everywhere.

---

### 5. Start the app

```bash
npx expo start
```

You can then open your app in:

* [Development Build](https://docs.expo.dev/develop/development-builds/introduction/)
* [Android Emulator](https://docs.expo.dev/workflow/android-studio-emulator/)
* [iOS Simulator](https://docs.expo.dev/workflow/ios-simulator/)
* [Expo Go](https://expo.dev/go)

You can start developing by editing files inside the **app** directory. This project uses [file-based routing](https://docs.expo.dev/router/introduction).

---

## 🆕 Start Fresh

If you want a **fresh project without starter code**:

```bash
npm run reset-project
```

This moves the starter code to **app-example** and creates a blank **app** folder for development.

---

## 📚 Learn More

* [Expo Documentation](https://docs.expo.dev/) – Guides and fundamentals.
* [Learn Expo Tutorial](https://docs.expo.dev/tutorial/introduction/) – Step-by-step tutorial for Android, iOS, and web.

---

## 💬 Join the Community

* [Expo on GitHub](https://github.com/expo/expo) – Explore and contribute.
* [Expo Discord](https://chat.expo.dev) – Ask questions and chat with other developers.
