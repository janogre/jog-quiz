# 🎯 Quiz App

En interaktiv quiz-applikasjon som henter spørsmål fra Open Trivia Database API.

## ✨ Funksjoner

- **Personalisering**: Skriv inn ditt navn for en personlig opplevelse
- **10 kategorier** å velge mellom:
  - Generell kunnskap
  - Underholdning: Film, Musikk, TV, Videospill
  - Vitenskap: Datamaskiner, Matematikk
  - Sport, Geografi, Historie

- **Fleksibelt antall spørsmål**: Velg mellom 5, 10, 15 eller 20 spørsmål
- **3 vanskelighetsgrader**: Lett, Middels, Vanskelig
- **30 sekunders timer** per spørsmål
- **Sanntids poengberegning** og fremdriftsvisning
- **Detaljert resultater** med statistikk og prosentscore
- **Responsive design** som fungerer på alle enheter

## 🚀 Kom i gang

### Forhåndsvisning

Åpne `index.html` i din favoritt nettleser for å starte quizen.

```bash
# Med en lokal webserver (anbefalt)
npx serve .

# Eller åpne direkte i nettleseren
open index.html  # macOS
xdg-open index.html  # Linux
start index.html  # Windows
```

### Mockup

Åpne `mockup.html` for å se en statisk prototype av designet.

## 📖 Hvordan spille

1. **Skriv inn navnet ditt**
2. **Velg en kategori** fra rullegardinmenyen
3. **Velg antall spørsmål** du vil svare på
4. **Velg vanskelighetsgrad**
5. **Klikk "START QUIZ"**
6. **Svar på spørsmålene** innen 30 sekunder per spørsmål
7. **Se resultatene** når du er ferdig!

## 🎨 Design

- **Moderne gradient-design** med lilla/blå fargepalett
- **Smooth animasjoner** og overganger
- **Visuell feedback** på riktige/gale svar
- **Progressbar** for å vise fremdrift
- **Responsivt design** for mobile og desktop

## 🔧 Teknologi

- **HTML5** - Strukturen
- **CSS3** - Styling med gradients, animasjoner og responsivt design
- **Vanilla JavaScript** - Quiz-logikk, API-kall og interaktivitet
- **Open Trivia Database API** - Kilde for quizspørsmål (https://opentdb.com/)

## 📁 Filstruktur

```
jog-quiz/
├── index.html          # Hovedapplikasjon (fullstendig funksjonell)
├── mockup.html         # Statisk UI mockup
├── UI_MOCKUP.md        # Designdokumentasjon
└── README.md           # Denne filen
```

## 🌐 API

Appen bruker [Open Trivia Database API](https://opentdb.com/api_config.php):

```
GET https://opentdb.com/api.php?amount={numQuestions}&category={category}&difficulty={difficulty}&type=multiple
```

## 🎮 Spillmekanikk

- **Timer**: 30 sekunder per spørsmål
- **Poeng**: 1 poeng per riktig svar
- **Visuelle indikatorer**:
  - 🟢 Grønn = Riktig svar
  - 🔴 Rød = Feil svar
  - ⏱️ Timer blir rød når det er under 10 sekunder igjen

## 📱 Responsivt Design

Appen tilpasser seg automatisk til forskjellige skjermstørrelser:
- Desktop (> 600px)
- Tablet (≤ 600px)
- Mobile

## 🔮 Fremtidige forbedringer

- [ ] Lokalt lagring av high scores
- [ ] Lydeffekter
- [ ] Multiplayer-modus
- [ ] Flere språk
- [ ] Kategori-ikoner
- [ ] Delbare resultater

## 📄 Lisens

Dette prosjektet er åpen kildekode og tilgjengelig for alle å bruke og modifisere.

## 🙏 Anerkjennelser

- Spørsmål levert av [Open Trivia Database](https://opentdb.com/)
- Designinspirert av moderne quiz-apper

---

**Laget med ❤️ og Claude Code**
