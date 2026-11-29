# 🌐 Portfolio – tolgay-oezdemir.de

Persönliche Portfolio-Website von Tolgay Özdemir – gebaut mit Vanilla HTML, CSS und JavaScript, deployed via Vercel.

🔗 **[Live → tolgay-oezdemir.de](https://tolgay-oezdemir.de)**

---

## ✨ Features

- **Zweisprachig (DE / EN)** – Sprachumschalter via JavaScript ohne externe Bibliothek. Die Haupttexte stehen in `assets/js/main.js` (`data-i18n`), neuere Elemente tragen ihre englische Fassung direkt im HTML (`data-en`).
- **Responsive Layout** – CSS Grid-basiertes Design, optimiert für alle Bildschirmgrößen
- **Consulting Cases** – ausführliche Case Studies zu eProcurement-Projekten (van Laack & Partners, Parasus)
- **KI-Demonstrator** – konzeptionelles Beispiel zur KI-gestützten Prozessanalyse im Einkauf (Claude, Agenten-Konzept, Human-in-the-Loop). Klar als Konzept gekennzeichnet, kein Kundenprojekt.
- **Barrierefreiheit** – Skip-Link, semantisches HTML, ARIA-Labels
- **Kein Framework** – bewusst ohne React oder Build-Tool, reines Vanilla Web

---

## 🛠️ Tech Stack

| Bereich | Technologie |
|---|---|
| Markup | HTML5 (semantisch) |
| Styling | CSS3 (Custom Properties, Grid, Flexbox) |
| Interaktion | Vanilla JavaScript (ES6+) |
| Deployment | Vercel |

---

## 📁 Projektstruktur

```
/
├── index.html          # Hauptseite
├── vanlaack.html       # Case Study: van Laack & Partners
├── parasus.html        # Case Study: Parasus
├── dpt-demo.html       # Konzeptioneller Demonstrator: KI-gestützte Prozessanalyse
├── assets/
│   ├── css/
│   │   └── styles.css  # Globales Stylesheet
│   └── js/
│       └── main.js     # i18n, Navigation, Jahr-Update
└── backup/
    └── index.html      # Sicherungskopie der Startseite (nicht produktiv)
```

---

## 🚀 Lokal starten

Kein Build-Schritt nötig – einfach öffnen:

```bash
git clone https://github.com/TOezdemir/portfolio.git
cd portfolio
# index.html direkt im Browser öffnen
# oder mit einem lokalen Server:
npx serve .
```

---

## 👤 Autor

**Tolgay Özdemir**

[![Portfolio](https://img.shields.io/badge/Portfolio-tolgay--oezdemir.de-000000?style=flat&logo=vercel&logoColor=white)](https://tolgay-oezdemir.de)
[![GitHub](https://img.shields.io/badge/GitHub-TOezdemir-181717?style=flat&logo=github&logoColor=white)](https://github.com/TOezdemir)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-tolgay--oezdemir-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tolgay-oezdemir)
