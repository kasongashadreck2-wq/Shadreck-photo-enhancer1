# Shadreck Photo Enhancer — Android APK project

This is an Android Studio project that packages the existing offline photo-enhancement interface inside a native Android app.

## What it does
- Opens photos from the phone using Android's photo picker.
- Adjusts brightness, contrast, colour saturation and sharpness locally on the device.
- Saves the enhanced JPEG into `Pictures/Shadreck Photo Enhancer`.
- Does not upload photos, require an account, use credits, or require a subscription.
- The app does not generate a new face or replace the background. It applies pixel-level adjustments to the original image.

**Honest limitation:** this first APK is a free offline photo-enhancement editor, not a generative AI restoration model. Very blurry or damaged details cannot be truly reconstructed. Strong adjustments can still change how a face or background looks, so use modest settings and compare the preview before saving.

## Build an APK using GitHub (works from a phone)
1. Sign in to GitHub or create a free account.
2. Create a new repository named `ShadreckPhotoEnhancer`.
3. Upload the contents of this project ZIP into the repository (not the ZIP file itself). Make sure `.github/workflows/build-apk.yml` is included.
4. Open the repository's **Actions** tab.
5. Select **Build Android APK**, tap **Run workflow**, then wait for the green successful check.
6. Open the completed workflow run and download the artifact named `Shadreck-Photo-Enhancer-APK`.
7. Extract the downloaded artifact ZIP. Tap `app-debug.apk` on your Android phone and allow installation from that source if Android asks.

## Build using Android Studio
Open this folder in Android Studio and build with **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

Package: `com.shadreck.photoenhancer.debug` for debug builds.
Minimum Android version: Android 6.0 (API 23).

## Privacy
Image processing is done locally. The app does not include analytics, advertising SDKs, cloud uploads or payment services.
