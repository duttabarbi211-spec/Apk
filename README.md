# Apk
up Android SDK         uses: android-actions/setup-android@v3        - name: Build APK         run: gradle --no-daemon assembleDebug        - name: Upload APK         uses: actions/upload-artifact@v4         with:           name: NarutoVsSasuke-APK           path: app/build/outputs/apk/debug/app-debug.apk
