# Play Store listing — Maqueen Lab (مختبر ماكوين)

Draft copy for Google Play Console "Main store listing" page. Play Console accepts separate translations per language — upload all three.

---

## Metadata (common to all languages)

- **Package name**: `org.workshopdiy.maqueenlab`
- **Category**: `Books & Reference` (primary), `Education` (secondary if allowed)
- **Tags**: Islamic studies, Arabic, trilingual, education, al-Ghazali
- **Contact email**: `abdelhak.bourdim@gmail.com`
- **Website**: `https://workshop-diy.org`
- **Privacy policy URL**: REQUIRED — host a simple page (see template at end of this file).
- **Content rating**: Everyone (no violence, no gambling, no mature content).
- **Ads**: No.
- **In-app purchases**: No.
- **Data safety**: No data collected, no data shared.

---

## Arabic (ar) — primary

### App name (≤30 chars)
```
مختبر ماكوين
```

### Short description (≤80 chars)
```
مختبر بلوتوث لروبوت ماكوين لايت — ٣٤ تجربة للأطفال.
```

### Full description (≤4000 chars)
```
🧪 مختبر ماكوين — ٣٤ تجربة بلوتوث

مختبر بلوتوث متكامل لروبوت Maqueen Lite v4.

✨ المزايا
• قيادة العجلات، التحكم في المحركات
• إضاءة NeoPixel، صفارة، موجات فوق صوتية
• توأم رقمي حي يعكس الروبوت
• لوحة قيادة Cockpit
• ٣٤ مختبرًا متخصصًا
• ثلاث لغات

من workshop-diy.org
```

---

## English (en)

### App name
```
Maqueen Lab — Maqueen Lab
```

### Short description
```
BLE lab for the Maqueen Lite robot — 34 kid-friendly labs.
```

### Full description
```
🧪 Maqueen Lab — 34 BLE Experiments

Full BLE component lab for the Maqueen Lite v4.

✨ Features
• Drive wheels, control servos
• Light NeoPixels, beep buzzer, ultrasonic ping
• Living Twin mirrors the real robot
• Cockpit vehicle dashboards
• 34 single-purpose labs
• Trilingual EN/FR/AR with RTL

From workshop-diy.org
```

---

## French (fr)

### App name
```
Maqueen Lab — Maqueen Lab
```

### Short description
```
Labo BLE pour le robot Maqueen Lite — 34 labs pour enfants.
```

### Full description
```
🧪 Maqueen Lab — 34 expériences BLE

Labo de composants BLE complet pour le Maqueen Lite v4.

✨ Fonctionnalités
• Pilotez roues, servos
• NeoPixels, buzzer, ultrason
• Living Twin reflète le robot réel
• Tableaux de bord Cockpit
• 34 labs spécialisés
• Trilingue FR/EN/AR

De workshop-diy.org
```

---

## Graphics needed (minimum)

| Asset | Size | Source |
|---|---|---|
| App icon | 512×512 PNG | `store-assets/play-store-icon-512.png` (regenerate per book) |
| Feature graphic | 1024×500 PNG | `store-assets/feature-graphic.png` (render from `feature-graphic.html`) |
| Phone screenshots | min 2, 320–3840px, 16:9 portrait | Capture from emulator / real device |
| 7" tablet screenshots (optional) | min 2, 1024×600+ | Run emulator with tablet profile |

Screenshots to capture (book-specific — adjust list to actual app screens):
1. Home / cover / introduction
2. Main content navigation
3. Reading or interaction mode
4. Quiz or self-assessment (if applicable)
5. Theme switch (optional — shows the 3 variants)

---

## Privacy policy template

Copy to a public page (GitHub Pages works). Change email + date.

```
Privacy Policy — Maqueen Lab
Last updated: 2026-05-19

The Maqueen Lab app does not collect, store, transmit, or share any personal
data. All content is bundled with the app and runs entirely on your device.
The app does not use analytics, advertising networks, crash reporters, or
third-party SDKs.

The app requires no special permissions beyond internet access, which is
used only to load the occasional external link (e.g. workshop-diy.org) if
you tap it — never silently in the background.

If you have questions, contact: abdelhak.bourdim@gmail.com
```
