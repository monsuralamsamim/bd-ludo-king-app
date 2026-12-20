# BD Ludo King — Android পাবলিশ গাইড

Monsur, মসজিদ অ্যাপ আর UAE Tourist Guide-এর মতোই ধাপে ধাপে করো।

## 1. GitHub repository
নাম:
```
bd-ludo-king-app
```
Description:
```
BD Ludo King - offline Bengali Ludo game. Single, Double and Team 2v2 modes with funny voice dialogues.
```
Public রেখে Create করো। খালি repository হলে প্রথমে README.md তৈরি করে Commit করো (আগের মতো)।

## 2. ZIP ডাউনলোড ও unzip
`bd-ludo-king-android.zip` ডাউনলোড করে unzip করো।

## 3. ফাইল upload (প্রতিটা ফোল্ডার আলাদা লিংকে)
- মূল ফাইল (package.json, package-lock.json, capacitor.config.json, privacy.html): https://github.com/monsuralamsamim/bd-ludo-king-app/upload/main
- www/index.html: https://github.com/monsuralamsamim/bd-ludo-king-app/upload/main/www
- www/assets-এর সব ফাইল (লোগো, ছবি, 9টা ভয়েস): https://github.com/monsuralamsamim/bd-ludo-king-app/upload/main/www/assets
- resources/icon.png: https://github.com/monsuralamsamim/bd-ludo-king-app/upload/main/resources

প্রতিবার Commit changes চাপ দাও।

## 4. Secret বসাও (নতুন আলাদা পাসওয়ার্ড, খাতায় লিখে রাখো, কাউকে পাঠিও না)
https://github.com/monsuralamsamim/bd-ludo-king-app/settings/secrets/actions
```
KEYSTORE_PASSWORD
```
মান: তোমার নতুন পাসওয়ার্ড
```
KEY_ALIAS
```
মান:
```
bd-ludo-king
```
```
KEY_PASSWORD
```
মান: একই পাসওয়ার্ড আবার

## 5. build ফাইল সবার শেষে
Downloads থেকে পুরোনো build-apk.yml মুছে নতুনটা ডাউনলোড করে upload করো:
https://github.com/monsuralamsamim/bd-ludo-king-app/upload/main/.github/workflows

## 6. APK ডাউনলোড
Actions-এ সবুজ টিক এলে দুটো ডাউনলোড করো:
- **bd-ludo-king-release-apk** — APKPure-এ জমা দেবে (ZIP Extract করে ভেতরের .apk)
- **keystore-backup-encrypted** — চাবির ব্যাকআপ, যত্নে রাখো, কাউকে পাঠিও না
আগে নিজের ফোনে install করে খেলে পরীক্ষা করো।

## 7. Privacy Policy চালু
https://github.com/monsuralamsamim/bd-ludo-king-app/settings/pages
Branch: main, ফোল্ডার: / (root), Save। লিংক হবে:
```
https://monsuralamsamim.github.io/bd-ludo-king-app/privacy.html
```

## 8. APKPure
Developer Console → ADD APPLICATION
Package Name:
```
com.monsuralamshamim.bdludoking
```
App name:
```
BD Ludo King
```
Type: App, Category: Board (বা Casual), Content Rating: Everyone
আইকন: icon-512-alpha.png, Feature Graphic: feature-graphic-1024x500.png

Short Description:
```
Offline Bengali Ludo - Single, Double and Team 2v2 with funny voices
```
Description:
```
BD Ludo King is a free offline Ludo game for playing with friends on one phone - no internet needed!

• Single mode vs computer, Double mode for 2 players, Team 2v2 mode
• 3 and 4 friends modes on the same phone
• Funny Bengali voice dialogues for every dice roll, capture and win
• Sound ON/OFF in settings
• Fits any mobile or tablet screen automatically
• Free, no ads, no account

App Creator: Monsur Alam Samim
```
What's new:
```
First release - Single, Double and Team 2v2 modes with funny Bengali voice dialogues. Fully offline.
```
স্ক্রিনশট upload করে, APK (Extract করা .apk) দিয়ে Publish করো। অনুমোদনে কয়েক দিন লাগতে পারে।
