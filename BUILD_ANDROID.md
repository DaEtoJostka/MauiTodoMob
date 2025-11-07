# Building Android APK for MauiTodo

This document describes how to build the Android APK file for the MauiTodo application.

## Prerequisites

1. .NET 9.0 SDK or later
2. .NET MAUI workload for Android
3. Java Development Kit (JDK) with keytool

## Setup Steps

### 1. Install MAUI Android Workload

```bash
dotnet workload install maui-android
```

### 2. Create Android Signing Keystore

A keystore has been created in the `android-signing` directory (this directory is excluded from git):

```bash
keytool -genkey -v -keystore android-signing/mauitodo.keystore \
  -alias mauitodo -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass android -keypass android \
  -dname "CN=MauiTodo, OU=Development, O=MauiTodo, L=Unknown, ST=Unknown, C=US"
```

**Note:** For production releases, use a strong password and store it securely. The current password is "android" for development purposes only.

## Building the APK

### Release Build

To build a signed Android APK in Release configuration:

```bash
dotnet publish -f net9.0-android -c Release
```

### Output Location

The signed APK will be located at:
```
bin/Release/net9.0-android/publish/dev.stekl0.mauitodo-Signed.apk
```

Additional files generated:
- `dev.stekl0.mauitodo-Signed.aab` - Android App Bundle (signed)
- `dev.stekl0.mauitodo.aab` - Android App Bundle (unsigned)

## Project Configuration

The project has been configured to:

1. **Platform-specific targeting**: On Linux, only the Android target is built. On other platforms, both Android and MacCatalyst targets are available.

2. **Android signing**: The APK is automatically signed during the build process using the keystore configured in the project file.

## Installing the APK

To install the APK on an Android device or emulator:

```bash
adb install bin/Release/net9.0-android/publish/dev.stekl0.mauitodo-Signed.apk
```

## Distribution

- **Testing/Internal**: Use the `.apk` file
- **Google Play Store**: Use the `.aab` (Android App Bundle) file

## Troubleshooting

### Error: Workload not found
Run: `dotnet workload install maui-android`

### Error: Keystore not found
Make sure the `android-signing/mauitodo.keystore` file exists or regenerate it using the command in step 2.

### Warning: 16 KB page sizes
This is a warning about future Android 16 compatibility. It doesn't affect current Android versions but may need attention in the future.

## Security Notes

- The `android-signing` directory is added to `.gitignore` to prevent committing signing keys
- For production builds, use a secure keystore with strong passwords
- Never commit keystores or passwords to version control
- Store production keystores in a secure location with backup
