# Namaz Streak – Android app aur web app

Is folder mein aap ki app ke dono version hain:

- **Web app**: `www/index.html` (yahi file browser mein bhi chalti hai)
- **Android app (Play Store ke liye)**: `android/` folder, Capacitor se bana hua

Android app mein Azan aur reminders **app band hone par bhi** aate hain.

---

## 1. Zaroori cheezen

1. Computer (Windows ya Mac)
2. **Node.js** (version 22 ya naya): https://nodejs.org
3. **Android Studio** (naya version): https://developer.android.com/studio
4. **Google Play Console** account (ek dafa ki fees 25 dollar): https://play.google.com/console

## 2. Azan ki awaz daalna (zaroori)

Apni pasand ki Azan ki MP3 file lein aur:

1. Us ka naam bilkul yeh rakhein: `azan.mp3` (chhote huroof, koi space nahi)
2. Isay is folder mein rakh dein: `android/app/src/main/res/raw/`

Agar yeh file nahi daalenge to Azan ki jagah phone ki aam notification awaz bajegi.

## 3. Project chalana

Is folder mein terminal (ya VS Code ka terminal) kholen aur yeh commands chalayen:

```
npm install
npx cap sync android
npx cap open android
```

Android Studio khul jayega. Neeche "Gradle sync" khatam hone ka intezar karein (pehli dafa kuch minute lagte hain).

**Phone par test karna:** Phone mein Settings > About phone > Build number par 7 dafa tap karke Developer options on karein, phir USB debugging on karein. Phone USB se lagayen aur Android Studio mein hara ▶ (Run) button dabayen.

## 4. Play Store ke liye file banana (.aab)

1. Android Studio mein: **Build > Generate Signed App Bundle / APK**
2. **Android App Bundle** chunein > Next
3. **Create new...** dabakar nayi "key store" banayen. Password yaad rakhein aur yeh `.jks` file kahin mehfooz jagah save karein. **Agar yeh gum ho gayi to aap app ko kabhi update nahi kar sakenge.**
4. **release** chunein > Create
5. File yahan banegi: `android/app/release/app-release.aab`

## 5. Play Console par upload

1. Play Console mein **Create app** > naam "Namaz Streak", App, Free
2. **Store listing** mein yeh daalen:
   - App icon: `store-assets/play-icon-512.png`
   - Feature graphic: `store-assets/feature-graphic-1024x500.png`
   - Kam az kam 2 phone screenshots (app chala kar phone se screenshot lein)
   - Short aur full description
3. **Privacy policy**: `privacy-policy.html` mein apni email likhein, phir isay kahin online daalen (jaise Netlify Drop) aur us ka link Play Console mein daalen.
4. **Data safety**: Location sirf phone par istemal hoti hai, kahin bheji nahi jati. Koi data collect ya share nahi hota.
5. **Exact alarms**: Play Console poochega ke app `SCHEDULE_EXACT_ALARM` kyun istemal karti hai. Jawab: namaz ke waqt par Azan aur reminder bilkul sahi waqt par bajane ke liye.
6. Content rating, target audience aur ads (No) wale sawal poore karein.
7. **Testing** mein `app-release.aab` upload karein. Naye personal accounts ke liye Google aam taur par pehle closed testing maangta hai (kuch testers, kuch din). Play Console mein jo shart likhi ho, us ke mutabiq karein, phir **Production** par bhejein.

## 6. Baad mein update karna

1. `www/index.html` mein tabdeeli karein
2. `android/app/build.gradle` mein `versionCode` ek barha dein (1 se 2) aur `versionName` bhi (jaise "1.1")
3. `npx cap sync android` chalayen, phir step 4 dobara (wohi purani key store file istemal karein)

## 7. Web version online karna

1. https://app.netlify.com/drop kholen
2. `www` folder ko wahan drag karke chhod dein
3. Aap ko ek link mil jayega jo kisi bhi browser mein chalega

## Zaroori baatein

- App ID `com.huzaifa.namazstreak` hai. Play Store par upload ke baad yeh kabhi nahi badli ja sakti. Badalni ho to `capacitor.config.json` aur `android/app/build.gradle` mein pehle hi badal lein.
- App agle 14 din ki Azan aur reminders set kar deti hai. Har do hafte mein ek dafa app khol lein taake aage ke waqt bhi set ho jayen.
- Namaz ke waqt Karachi University ke hisaab se hain aur Asr Hanafi hai.
