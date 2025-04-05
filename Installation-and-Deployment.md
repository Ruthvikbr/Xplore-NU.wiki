This page will guide you on how to run the **Xplore NU Android app** locally or test it on a physical/emulated device.

---

## 1. Clone the Repository

```bash
git clone https://github.com/<your-org>/xplore-nu.git
cd xplore-nu
```

---

## 2. Open in Android Studio

1. Open **Android Studio**.
2. Click **File → Open** and select the cloned `xplore-nu-frontend` folder.
3. Let **Gradle sync** complete.
4. Make sure dependencies are resolved and the project builds successfully.

---

## 3. Run the App

### On Emulator:

- Open **AVD Manager** in Android Studio.
- Create a **Pixel** (or similar) device with **Android 11 or higher**.
- Click **Run** on the `MainActivity` or app module.

### 📲 On Physical Device:

- Enable **Developer Options** and **USB Debugging** on your Android device.
- Connect via USB.
- Select your device in the Android Studio device list.
- Click **Run** to install and launch the app.

---

## 4. Play Store Link

> **Coming soon** – the app is currently in the internal testing phase on Play Store.