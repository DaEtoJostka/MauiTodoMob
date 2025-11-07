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

A keystore should be created in the `android-signing` directory (this directory is excluded from git):

```bash
mkdir -p android-signing
keytool -genkey -v -keystore android-signing/mauitodo.keystore \
  -alias mauitodo -keyalg RSA -keysize 2048 -validity 10000 \
  -storepass YOUR_STRONG_PASSWORD -keypass YOUR_STRONG_PASSWORD \
  -dname "CN=MauiTodo, OU=Development, O=MauiTodo, L=Unknown, ST=Unknown, C=US"
```

**Important Security Notes:**
- Replace `YOUR_STRONG_PASSWORD` with a strong, secure password
- For development/testing, you can use a simple password like "android"
- For production releases, use a strong password and store it securely (e.g., in a password manager or CI/CD secrets)
- Never commit passwords or keystores to version control

## Building the APK

### Environment Variables (Optional)

For production builds, you can set passwords via environment variables instead of using the default development password:

```bash
export AndroidSigningKeyPass="YOUR_STRONG_PASSWORD"
export AndroidSigningStorePass="YOUR_STRONG_PASSWORD"
```

The project file will use these environment variables if set, otherwise it defaults to "android" for development.

### Release Build

To build a signed Android APK in Release configuration:

```bash
dotnet publish -f net9.0-android -c Release
```

Or with custom passwords:

```bash
dotnet publish -f net9.0-android -c Release \
  /p:AndroidSigningKeyPass="YOUR_PASSWORD" \
  /p:AndroidSigningStorePass="YOUR_PASSWORD"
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
