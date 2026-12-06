Project Track v3.3 - Android APK Project
========================================

A full-screen Android app (WebView) for Project Track.
- No address bar, no title bar, status bar and navigation bar hidden (swipe to reveal).
- App files are bundled inside the APK (app/src/main/assets).
- PDF / Excel exports are saved to the phone's Downloads folder.

HOW TO BUILD THE APK (free, ~5 minutes)
---------------------------------------
1. Create a free account at https://github.com (Sign up).
2. Click "+" (top right) > "New repository". Name: ProjectTrack. Public. Click "Create repository".
3. Unzip this package on a computer. Click "uploading an existing file", then drag and drop
   EVERYTHING inside the unzipped folder (app, .github, build.gradle, settings.gradle,
   gradle.properties, README.txt). Do not upload the zip itself. Click "Commit changes".
4. Open the "Actions" tab. Select "Build APK" > "Run workflow". Wait 3-5 minutes for the green check mark.
5. Open the finished run > scroll to "Artifacts" > download "ProjectTrack-APK".
6. Unzip it, send app-debug.apk to your phone, tap it and choose Install
   (allow "Install unknown apps" if asked).

If the ".github" folder is missing in your repository: "Add file" > "Create new file",
name it .github/workflows/build.yml and paste the contents of the build.yml file from this package.
