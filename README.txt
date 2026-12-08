MAGESTICK STUDIO - install and APK guide

A) Easiest: install it like an app (no APK needed)
1. Upload this whole folder to any free HTTPS host, for example Netlify Drop (app.netlify.com/drop),
   GitHub Pages or Cloudflare Pages. You get a link like https://your-name.netlify.app
2. Open that link in Chrome on your Android phone, open the menu (three dots) and tap
   "Install app" (or "Add to Home screen").
3. Open it once with internet. After that it also opens offline.

B) Real APK file
1. Do step A1 so the app has an https link.
2. Go to pwabuilder.com, paste the link, press Start, then Package for stores, choose Android.
3. Download the package. It contains an .apk you can install, plus an .aab for Google Play.
   (Choose "Signed APK" or follow PWABuilder's testing notes to install the .apk on your phone.)

Notes
- Invoices, stock and settings are saved inside the app on that phone. Use Business > Save backup file
  now and then, and Load backup file to move data to another phone.
- Photos in the photo sheet editor are not saved. Export the PDF before closing.
- The first launch needs internet to fetch PDF tools and fonts. They are cached after that.
