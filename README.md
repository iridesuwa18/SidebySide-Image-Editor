# Side by Side

Tiny Android photo editor: put two photos next to each other (or stacked) at any size/ratio,
pan, zoom, crop, rotate, flip, adjust brightness/contrast/saturation, then save/share.

## Get the APK
1. Create a new GitHub repo and upload all these files (keep the folder structure,
   including the hidden `.github` folder).
2. Go to the **Actions** tab -> **Build APK** -> wait for the green check
   (runs automatically on push, or press **Run workflow**).
3. Open the finished run, scroll to **Artifacts**, download **SideBySide-apk**, unzip it.
4. Copy `app-debug.apk` to your phone and install it (allow "install unknown apps").

## Edit the app
Everything is in `www/index.html`. Push a change and Actions builds a new APK.
