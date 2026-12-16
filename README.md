# COLOUR LAB PRO V2

A browser-based colour studio with:
- Advanced pigment-style and RGB light mixing (approximation, not physical pigment simulation)
- Touch/mouse drawing canvas with brush, eraser, line, rectangle, fill, undo/redo and PNG export
- Colour harmony explorer and short colour theory lessons
- Knowledge challenges with score
- Local smart palette suggestions based on colour-harmony rules (not a remote generative AI service)
- Browser-side image colour extraction
- Starter professional colour library plus locally saved swatches/palettes
- Gradient and texture creator with PNG and CSS export

## Run on the web
Open `index.html` directly for core features. For install/offline support, serve this folder over HTTPS or localhost (service workers require a secure context). Upload the folder to a static host such as GitHub Pages, Netlify, or your own HTTPS host.

## Android
This is a Progressive Web App (PWA). On Android, host it over HTTPS and open it in Chrome; use the browser menu's **Install app** / **Add to Home screen** option.

For a native Android wrapper, install Node.js and Android Studio, then in this folder run:
```bash
npm init -y
npm install @capacitor/core @capacitor/cli
npx cap init "COLOUR LAB PRO" "com.example.colourlabpro" --web-dir .
npm install @capacitor/android
npx cap add android
npx cap sync android
npx cap open android
```
In Android Studio, build a signed release bundle/APK. Replace `com.example.colourlabpro` with an application ID you control before release.

## Important release notes
- Test on multiple Android screen sizes and browsers.
- Add a privacy policy before public release; explain that uploaded images are processed in-browser and saved palettes stay in local browser storage.
- Review accessibility, error handling, performance and Google Play requirements.
- Publishing requires an eligible adult account holder; a parent/guardian should manage Play Console registration and release for a teen developer.
- No cloud AI is used. The palette assistant is transparent, deterministic colour-theory logic.
