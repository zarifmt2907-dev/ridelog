# RideLog – Run & Deploy
GPS needs HTTPS (localhost is also allowed). Opening index.html by double-click will NOT give GPS on a phone.

## Test on your computer
cd ridelog && python3 -m http.server 8000   → open http://localhost:8000

## Deploy free (HTTPS included)
- GitHub Pages: push these 4 files to a repo → Settings → Pages → deploy from main.
- Netlify / Cloudflare Pages: drag and drop the folder.

## Use on the phone
Open the HTTPS link in Chrome (Android) or Safari (iOS) → Allow location → Add to Home Screen.
Keep the screen on and the app open while riding. Browsers pause GPS when the screen is off.

## Riding with the screen off (iPhone)
Websites cannot track GPS in the background. Record the ride with a background GPS app
(for example Open GPX Tracker, free), save the .gpx file to the Files app,
then in RideLog tap the 📥 button and pick the file.
