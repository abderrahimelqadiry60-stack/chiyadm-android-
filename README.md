
name: Build Chiyadm Android APK

on:
  workflow_dispatch:
  push:
    branches:
      - main

permissions:
  contents: read
  actions: read

jobs:
  build:
    name: Build Chiyadm APK
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Install Android SDK packages
        run: sdkmanager "platform-tools" "platforms;android-35" "build-tools;35.0.0"

      - name: Extract Chiyadm source archive
        run: |
          test -f Chiyadm_Source_v34.zip
          mkdir -p source
          unzip -q Chiyadm_Source_v34.zip -d source
          test -f source/chiyadm_work/package.json

      - name: Verify project source
        working-directory: source/chiyadm_work
        run: node scripts/verify-project.mjs

      - name: Install app dependencies
        working-directory: source/chiyadm_work
        run: npm install --no-audit --no-fund

      - name: Build Android auth bridge
        working-directory: source/chiyadm_work
        run: npm run build:auth

      - name: Create Android project
        working-directory: source/chiyadm_work
        run: npx cap add android

      - name: Sync web app into Android
        working-directory: source/chiyadm_work
        run: npx cap sync android

      - name: Configure Android permissions and auth deep link
        working-directory: source/chiyadm_work
        run: |
          python3 - <<'PY'
          from pathlib import Path

          p = Path('android/app/src/main/AndroidManifest.xml')
          s = p.read_text()

          marker = '<manifest xmlns:android="http://schemas.android.com/apk/res/android">'

          permissions = [
              'android.permission.INTERNET',
              'android.permission.CAMERA',
              'android.permission.RECORD_AUDIO',
              'android.permission.READ_MEDIA_IMAGES',
              'android.permission.READ_MEDIA_VIDEO',
          ]

          additions = ''.join(
              f'\n    <uses-permission android:name="{permission}" />'
              for permission in permissions if permission not in s
          )

          if additions:
              if marker not in s:
                  raise SystemExit('AndroidManifest marker not found')
              s = s.replace(marker, marker + additions + '\n')

          p.write_text(s)
          PY
          python3 scripts/patch-android-manifest.py

      - name: Build debug APK
        working-directory: source/chiyadm_work/android
        run: |
          chmod +x gradlew
          ./gradlew --no-daemon assembleDebug

      - name: Upload APK artifact
        uses: actions/upload-artifact@v4
        with:
          name: Chiyadm-Android-Debug-APK
          path: source/chiyadm_work/android/app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
          retention-days: 14
