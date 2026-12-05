# St. John's Lutheran Church, Renigunta — Flutter App Starter

## ఇందులో ఉన్న ఫైల్స్ (Included Modules)
- `lib/main.dart`: 3-Portal Routing (PCC Committee, Member, Pastor) & Android `FLAG_SECURE` hook
- `lib/models/church_models.dart`: 3-Year 7-Member PCC Term, 3-Month PS Voter Eligibility, PS Records, Fundraising, Life Events
- `lib/screens/login_screen.dart`: PCC Role+Name Picker, Member Full Profile Login, Pastor Login
- `lib/screens/member_dashboard.dart`: Personal PS Tracker, Weekly Duty Pop-Up, Morning Bible Message, Generator Fundraising
- `lib/screens/pcc_dashboard.dart`: Chairman Admin 3-Year Term Controls, Financial Release Gate, OCR Bill Scanner (`google_mlkit_text_recognition`)
- `lib/screens/pastor_dashboard.dart`: Morning Bible Message Publisher
- `android/.../MainActivity.kt`: Native `FLAG_SECURE` Screenshot Prevention
- `firebase/firestore.rules`: Committee-Only Financial Privacy & Role-Based Security Rules

## రన్ చేసే విధానం (How to Run Locally)
1. మీ కంప్యూటర్‌లో Flutter SDK ఇన్‌స్టాల్ చేయండి.
2. ప్రాజెక్ట్ ఫోల్డర్‌లో టెర్మినల్ ఓపెన్ చేసి:
   ```bash
   flutter create . --org com.stjohns.renigunta
   flutter pub get
   flutterfire configure
   flutter run
   ```
3. Play Store కోసం APK / AAB బిల్డ్ చేయడానికి:
   ```bash
   flutter build appbundle --release
   ```
