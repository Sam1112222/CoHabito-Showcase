<div align="center">

  <h1>🏠 Cohabito</h1>
  <h3><em>Find flatmates, not soulmates.</em> ✌️</h3>
  <p>
    <strong>Couch surfers, night owls & plant parents looking for shared spaces without the awkward group chats.</strong>
  </p>

  <p>
    <a href="https://cohabitoapp.netlify.app">
      <img src="https://img.shields.io/badge/Live_Web_App-cohabitoapp.netlify.app-A3E635?style=for-the-badge&logo=netlify&logoColor=black" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Active_Users-100%2B-8B5CF6?style=for-the-badge&logo=googleanalytics&logoColor=white" alt="100+ Active Users" />
    <img src="https://img.shields.io/badge/Platform-Web_%7C_PWA_%7C_Android-111827?style=for-the-badge&logo=android&logoColor=A3E635" alt="Platforms" />
  </p>

  <p>
    <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
    <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/Firebase-039BE5?style=flat-square&logo=Firebase&logoColor=white" alt="Firebase" />
    <img src="https://img.shields.io/badge/Capacitor-119EFF?style=flat-square&logo=Capacitor&logoColor=white" alt="Capacitor" />
    <img src="https://img.shields.io/badge/MapLibre-396CB2?style=flat-square&logo=mapbox&logoColor=white" alt="MapLibre" />
  </p>

</div>

> **Product Showcase Repository:** Cohabito is a live consumer application serving **100+ active users** across Web and Android. As an actively scaling product, the production source code is kept closed-source; this repository serves as the official product overview, system architecture reference, and live release hub.

---

## 💡 Why Cohabito?

Finding a flatmate usually means scrolling through chaotic social groups, spammy broker posts, and endless *"Bro rent kitna hai?"* DMs—only to move in with someone whose 3 AM gaming sessions clash with your 6 AM routine.

**Cohabito** replaces guesswork with **habit-first matching**, **live map discovery**, and **verified profiles** across both Web and Android.

| ❌ Traditional Flatmate Hunting | ✅ The Cohabito Way |
| :--- | :--- |
| Endless scrolling in noisy social groups | **Lifestyle Compatibility Quiz** that scores daily habits upfront |
| Vague *"near metro"* text listings | **Interactive MapLibre GPS Pin** with live neighborhood search |
| Fake accounts & ghosting | **Face-Scan Identity Verification** & One-Tap Google Login |
| Sharing personal phone numbers too early | **Real-Time In-App Chat** powered by Cloud Firestore |

---

## ✨ Core Product Features

* **🧠 Lifestyle Compatibility Matching:** Onboarding habits assessment covering sleep schedules, cleanliness, guests, dietary/lifestyle preferences, and monthly budget to surface compatible flatmates.
* **📍 Live Geolocation & MapLibre Discovery:** Interactive draggable GPS pin and real-time neighborhood filtering across student hubs and residential areas.
* **🛡️ Trust & Verification Layer:** Guided camera face-scan identity check paired with the community *"Clean Sink"* etiquette pledge.
* **💬 Real-Time Firestore Messaging:** Instant 1-on-1 chat synced via Cloud Firestore so matched flatmates can coordinate flat visits safely inside the app.
* **📱 True Cross-Platform Delivery:** Responsive Web/PWA hosted on Netlify (`cohabitoapp.netlify.app`) alongside a native Android build packaged with **Capacitor** and native Google Sign-In.

---

## 🛠️ System Architecture & Tech Stack

```text
┌─────────────────────────────────────────────────────────────────┐
│                     COHABITO CLIENT LAYER                       │
│   React + Vite + Tailwind CSS  ──►  Web / PWA (Netlify)         │
│                                ──►  Capacitor Bridge (Android)  │
└───────────────────────────────┬─────────────────────────────────┘
                                │
        ┌───────────────────────┼───────────────────────┐
        ▼                       ▼                       ▼
┌───────────────┐     ┌───────────────────┐     ┌───────────────┐
│ Firebase Auth │     │  Cloud Firestore  │     │  MapLibre GL  │
│ Google & Mail │     │ Listings & Chats  │     │ GPS & Search  │
└───────────────┘     └───────────────────┘     └───────────────┘
