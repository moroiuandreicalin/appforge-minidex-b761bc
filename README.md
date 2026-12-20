# MiniDex — proiect Android

Aplicația a fost generată cu AppForge Studio. Tot conținutul aplicației este în
`app/src/main/assets/index.html`, iar Android-ul îl afișează într-un WebView nativ.

## APK automat, fără Android Studio (prin GitHub)

1. Dezarhivează acest folder.
2. Intră pe github.com, creează un cont gratuit și apoi un repository nou (**New repository**).
3. În repository: **Add file → Upload files**, trage tot conținutul folderului dezarhivat
   (inclusiv folderul ascuns `.github`) și apasă **Commit changes**.
4. GitHub pornește singur construirea APK-ului (tabul **Actions**, durează 2-4 minute).
5. Când construirea s-a terminat, intră în tabul **Releases** și descarcă `app-debug.apk`
   direct pe telefon. La instalare acceptă „instalare din surse necunoscute”.
6. Ai modificat aplicația în AppForge? Descarcă din nou proiectul și încarcă peste el
   fișierele modificate (sau tot folderul) — APK-ul se reconstruiește automat.

## Varianta cu Android Studio

1. Instalează **Android Studio** (versiunea Ladybug sau mai nouă) de pe developer.android.com/studio.
2. Dezarhivează acest folder și deschide-l în Android Studio: **File → Open**.
3. Așteaptă sincronizarea Gradle (prima dată durează câteva minute).
4. Conectează un telefon Android cu Depanare USB activă sau pornește un emulator.
5. Apasă **Run (▶)** ca să instalezi aplicația pe telefon.

## Cum generezi un APK / AAB în Android Studio

- **Build → Build App Bundle(s) / APK(s) → Build APK(s)** — pentru instalare directă pe telefon.
- **Build → Generate Signed App Bundle / APK** — pentru publicare în Google Play Store
  (ai nevoie de un keystore nou, creat în același wizard).

## Structura proiectului

- `app/src/main/assets/index.html` — aplicația (HTML + CSS + JavaScript, fără resurse externe)
- `app/src/main/java/ro/minidex/desktop/MainActivity.kt` — activitatea Android care afișează aplicația
- `app/src/main/AndroidManifest.xml` — configurația aplicației (nume, iconiță, activitate)
- `app/build.gradle.kts` — identificatorul aplicației (`ro.minidex.desktop`) și versiunile

## Înainte de publicare

- Schimbă `applicationId` din `app/build.gradle.kts` dacă vrei alt identificator.
- Verifică numele și iconița în `app/src/main/res/`.
- Publicarea în Google Play necesită un cont de dezvoltator și un App Bundle semnat (.aab).
