# Elffuss for Android

The Android app for [Elffuss](https://elffuss.com), the chat whose AI runs on your own device.

**[Download the APK](https://github.com/utopia-ia/elffuss-android/releases/latest/download/elffuss.apk)** · [elffuss.com](https://elffuss.com) · [Hugging Face](https://huggingface.co/UtopiaIA) · [All our code](https://github.com/utopia-ia)

The app opens elffuss.com full screen in the Chrome already on your phone, as a
[Trusted Web Activity](https://developer.chrome.com/docs/android/trusted-web-activity).
The model runs inside Chrome with WebGPU, exactly as on the web, and your conversations stay on the phone.

## Check what you install

Everything that goes into the APK is in this repository, and you can check every step.

1. **The code.** A handful of files: the manifest, the icons, the Gradle files and Google's
   [androidbrowserhelper](https://github.com/GoogleChrome/android-browser-helper) library. Nothing is shrunk or
   obfuscated.
2. **The build.** GitHub Actions builds the unsigned APK from every commit. The log and the APK are public in the
   [Actions tab](https://github.com/utopia-ia/elffuss-android/actions).
3. **The signature.** Each release is that same CI build plus our signature (APK Signature Scheme v3), so every file
   inside the released APK is byte for byte the one CI built:

   ```sh
   apksigner verify --print-certs elffuss.apk
   # Signer #1 certificate SHA-256 digest:
   # 55cccafc661774dd1221ca1c2c3c18aa28096c346d83c0d7a3b345ae11ff4d83

   unzip -v elffuss.apk           > released.txt
   unzip -v elffuss-unsigned.apk  > ci.txt      # from the Actions run of the release tag
   diff <(awk '{print $7, $8}' released.txt) <(awk '{print $7, $8}' ci.txt)   # CRC and name: identical
   ```

4. **The link to the site.** Chrome only opens the app full screen if elffuss.com vouches for it, and it does with
   the same fingerprint at [elffuss.com/.well-known/assetlinks.json](https://elffuss.com/.well-known/assetlinks.json)
   (a copy is in [`web/assetlinks.json`](web/assetlinks.json)).

## Permissions

None. The app asks Android for no internet, storage, camera, microphone or location access: Chrome does the work,
under the permissions you already gave it. The only entry in the manifest is androidx's internal
`DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`, which only this app itself can hold.

## Build it yourself

JDK 17, Gradle 8.13 and the Android SDK (platform 36):

```sh
gradle assembleRelease
# app/build/outputs/apk/release/app-release-unsigned.apk
```

## License

[Apache-2.0](LICENSE). Copyright 2026 UtopiaIA.
