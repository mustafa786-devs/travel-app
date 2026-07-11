# Safar — Karza & Bus Trip Tracker

Mobile ke liye simple, installable app: karza (loan) aur uski monthly payments track karta hai, aur bus trips bhi. Data Firebase (cloud) mein save hota hai.

## Kya milta hai
- **Karza tab**: "Karza Liya" aur "Payment Kiya" entries — har entry ke saath date & time save hoti hai (by default abhi ka time, lekin manually change bhi kar sakte hain).
- Upar ek balance card: Kul Liya, Kul Ada Kiya, Baqaya — aur ek "route" progress bar jisme ek chhota bus icon safar dikhata hai (jitna zyada paid, utna aage).
- **Bus Trips tab**: har trip ka From → To (default Dubai → Sharjah, editable), date/time, aur chahen to fare bhi.
- Currency har entry mein **AED by default**, dropdown se kabhi bhi change kar sakte hain. Settings mein default currency bhi set ho sakti hai.
- App **PWA** hai — Android par "Add to Home Screen" karke bilkul app jaisa install ho jata hai (apna icon, full screen, offline shell).

## Step 1 — Firebase setup (ek dafa karna hai)
1. [console.firebase.google.com](https://console.firebase.google.com) par jaayein → **Add project** → naam den (e.g. "safar-app") → create.
2. Left menu → **Build → Firestore Database** → **Create database** → koi bhi region choose karein → **Production mode** mein start karein.
3. Left menu → **Build → Authentication** → **Get started** → **Sign-in method** tab → **Anonymous** ko enable karein.
4. ⚙️ (Project settings, top-left gear icon) → sab neeche scroll karein "Your apps" tak → **`</>`** (Web) icon dabayein → app ka koi bhi naam den → Register.
5. Ab jo `firebaseConfig = {...}` object dikhega, wo **poora copy** karein.
6. Firestore → **Rules** tab mein jaake neeche di gayi rules paste karke **Publish** karein:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{uid}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == uid;
    }
  }
}
```

## Step 2 — App host karein
App sirf static files hain (`index.html`, `manifest.json`, `sw.js`, `icons/`). Installable PWA banne ke liye **HTTPS** par hona zaroori hai. Sabse aasan free options:

**Option A — Firebase Hosting (chunky, wahi project use hoga):**
```
npm install -g firebase-tools
firebase login
cd is-folder-mein
firebase init hosting   # public directory: "." (current folder) choose karein
firebase deploy
```
Deploy hone ke baad ek link milega jaise `https://safar-app.web.app`.

**Option B — GitHub Pages (bilkul free, Firebase account chahiye hi nahi hosting ke liye):**
1. Ek GitHub repo banayein, ye saari files upload karein.
2. Repo Settings → Pages → branch select karke Save karein.
3. Kuch minute mein `https://username.github.io/repo-name/` par app live ho jayegi.

## Step 3 — Phone par install karein
1. Upar wala link Android Chrome mein kholein.
2. Pehli baar app khulegi to **Firebase config paste karne ka setup screen** dikhega — Step 1 mein copy kiya hua `firebaseConfig` wahan paste karke "Save aur Shuru Karein" dabayein. (Ye sirf ek dafa karna hai, phir yaad rahega.)
3. Chrome menu (⋮) → **"Add to Home screen"** / **"Install app"** dabayein.
4. Ab home screen par "Safar" ka icon aa jayega — bilkul normal app ki tarah khulega.

## Notes
- Data uss phone/browser ke Firebase anonymous account se linked hai. Agar dusre phone se bhi wahi data chahiye ho, to same link us doosre phone par bhi kholkar wahi Firebase config paste karni hogi.
- Agar Firebase config galat set ho jaye, Settings (⚙️) mein "Firebase Reset Karein" dabakar dobara setup ho sakta hai.
