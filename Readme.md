# ⛵ Noah's Ark Pre-School & Day Care — Website

![Status](https://img.shields.io/badge/status-live%20ready-4ECDC4?style=for-the-badge)
![HTML](https://img.shields.io/badge/HTML5-single%20file-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-no%20framework-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JS](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![No DB](https://img.shields.io/badge/database-none-6BCB77?style=for-the-badge)
![WhatsApp](https://img.shields.io/badge/CTA-WhatsApp%20links-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)
![Google Maps](https://img.shields.io/badge/maps-embedded-4285F4?style=for-the-badge&logo=googlemaps&logoColor=white)

> *"Caring for children is our mission."*

---

## 📁 Project structure

```
Noah website/
├── index.html          ← The entire website (one file)
├── README.md           ← This file
└── Photos/
    ├── logo.png        ← School logo
    ├── kids.jpg        ← Hero / main feature photo
    ├── School.jpg      ← School building / exterior
    ├── indoor.jpg      ← Indoor classroom view
    ├── Outdoor.jpg     ← Outdoor / playground
    ├── Arts.jpg        ← Art & craft activity
    ├── Grad.jpg        ← Graduation / event
    ├── Staff.jpg       ← Staff photo
    ├── stock.jpg       ← General use / gallery
    └── stocks.pdf      ← (Reference document — not used on site)
```

---


## 🌐 Design overview

| Feature | Detail |
|---------|--------|
| **Architecture** | Single HTML file — no build step, no server required |
| **Fonts** | Baloo 2 (headings) + Nunito (body) — loaded from Google Fonts |
| **3-zone backgrounds** | Hero (sky blue → sand) → Middle (grass green → cream) → Bottom (sunset → midnight) |
| **3D ark transition** | Pure CSS — sits between Hero and Middle zones |
| **3D rainbow** | CSS perspective transform — top-right of hero section |
| **Animations** | CSS only — clouds drift, animals bounce, gallery scrolls, stars spin |
| **Contact CTAs** | WhatsApp deep links with pre-filled messages |
| **Maps** | Google Maps iframe embed + direct link |
| **Scroll reveals** | Vanilla JS IntersectionObserver — no library needed |
| **Performance** | No images hardcoded → fast initial load even on slow connections |

---

## 📞 Contact details (already wired)

WhatsApp CTA links send users to WhatsApp with these pre-filled messages:

- **Apply:** *"Hi school! I'd like to apply for my child."*
- **Book a Tour:** *"Hi school! I'd like to book a school tour."*
- **Quick contact:** *"Hi School! I'd like to find out more."*

---

## 🚀 Going live

### Option A — Upload to your existing domain
Upload `index.html` and the `Photos/` folder to your web host's `public_html` folder via FTP or their file manager.

---

## 🔧 Browser support

Works in all modern browsers: Chrome, Firefox, Edge, Safari, and mobile browsers. No polyfills needed.

---

*Built with pure HTML, CSS & JavaScript — no frameworks, no database, no build tools.*