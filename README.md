# Union Gampern – Vereinszeitmanagement mit Firebase-Backend

Diese Version ist keine reine localStorage-Demo mehr. Sobald du deine Firebase-Konfiguration in `firebase-config.js` einfügst, speichern Helfer- und Adminseite ihre Daten gemeinsam in Firebase Firestore. Dadurch sieht der Admin Eintragungen von anderen Handys.

## Dateien

- `index.html` – Startseite
- `helfer.html` – öffentliche Helfer-Eintragung
- `admin.html` – Admin-Bereich mit Firebase-Login
- `shared.css` – Design im Union-Gampern-Stil
- `shared.js` – gemeinsame Hilfsfunktionen und lokale Demo-Daten
- `firebase-config.js` – hier kommt deine Firebase-Web-App-Konfiguration hinein
- `firebase-service.js` – Verbindung zu Firestore und Firebase Auth
- `firestore.rules` – Sicherheitsregeln zum Kopieren in Firebase
- `union-gampern-logo.png` – Vereinslogo

## Warum Firebase?

Firebase ist für diese Art Projekt die simpelste Backend-Variante, weil GitHub Pages statisch bleiben kann und die HTML-Dateien direkt mit Firestore sprechen. Du brauchst keinen eigenen Server, kein Node.js-Hosting und keine Datenbankinstallation.

## Setup in Firebase

### 1. Firebase-Projekt erstellen

1. Auf die Firebase Console gehen.
2. Neues Projekt erstellen, z. B. `union-gampern-zeitmanagement`.
3. Google Analytics kannst du für dieses Projekt deaktivieren.

### 2. Firestore aktivieren

1. Im Firebase-Projekt links auf **Build → Firestore Database**.
2. **Create database** klicken.
3. Standort wählen, am besten Europa.
4. Im Produktionsmodus starten.

### 3. Web-App erstellen

1. In der Projektübersicht auf das Web-Symbol `</>` klicken.
2. App-Namen eingeben, z. B. `Union Gampern Website`.
3. Firebase zeigt dir einen Codeblock mit `firebaseConfig`.
4. Werte daraus in `firebase-config.js` einfügen.

Beispiel:

```js
window.UNION_FIREBASE_CONFIG = {
  apiKey: "...",
  authDomain: "...firebaseapp.com",
  projectId: "...",
  storageBucket: "...firebasestorage.app",
  messagingSenderId: "...",
  appId: "..."
};
```

### 4. Admin-Login anlegen

1. Links auf **Build → Authentication**.
2. **Get started** klicken.
3. Anbieter **Email/Password** aktivieren.
4. Unter **Users** einen Admin-Benutzer anlegen.
5. `admin.html` öffnen und mit diesem Benutzer einloggen.
6. Die angezeigte **Firebase UID** kopieren.

### 5. Firestore-Regeln einfügen

1. Links auf **Build → Firestore Database → Rules**.
2. Inhalt aus `firestore.rules` hineinkopieren.
3. `DEINE_ADMIN_UID_HIER_EINFUEGEN` durch deine Firebase UID ersetzen.
4. **Publish** klicken.

## GitHub Pages

1. Alle Dateien aus diesem Ordner in dein GitHub-Repository laden.
2. In GitHub unter **Settings → Pages** den Branch `main` und den Ordner `/ (root)` auswählen.
3. Nach kurzer Zeit ist die Website online.

## Wichtig

Die Firebase-Konfiguration ist im Frontend sichtbar. Das ist bei Firebase normal; die Sicherheit kommt über die Firestore-Regeln, nicht über versteckte API-Keys. Private Events sind in dieser einfachen Version nur über die Website-Logik versteckt. Für wirklich vertrauliche Daten bräuchte man später strengere Regeln oder eine kleine Cloud Function.

Wenn `firebase-config.js` noch Platzhalter enthält, läuft alles automatisch weiter lokal mit `localStorage`. Das ist praktisch zum Testen, aber nicht für echten Mehrgerätebetrieb.
