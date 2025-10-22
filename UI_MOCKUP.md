# Quiz App - UI Mockup

## Skjermvisning 1: Velkomstskjerm / Oppsett

```
┌────────────────────────────────────────────────────────┐
│                                                        │
│               🎯 QUIZ APP                              │
│                                                        │
│  ┌──────────────────────────────────────────────┐     │
│  │  Ditt navn:                                  │     │
│  │  [________________________]                  │     │
│  └──────────────────────────────────────────────┘     │
│                                                        │
│  ┌──────────────────────────────────────────────┐     │
│  │  Velg kategori:                              │     │
│  │  [▼ Velg en kategori _______________]        │     │
│  │                                              │     │
│  │  Alternativer:                               │     │
│  │  • Generell kunnskap                         │     │
│  │  • Underholdning: Film                       │     │
│  │  • Underholdning: Musikk                     │     │
│  │  • Underholdning: TV                         │     │
│  │  • Underholdning: Videospill                 │     │
│  │  • Vitenskap: Datamaskiner                   │     │
│  │  • Vitenskap: Matematikk                     │     │
│  │  • Sport                                     │     │
│  │  • Geografi                                  │     │
│  │  • Historie                                  │     │
│  └──────────────────────────────────────────────┘     │
│                                                        │
│  ┌──────────────────────────────────────────────┐     │
│  │  Antall spørsmål:                            │     │
│  │  [▼ 10 ____________________________]         │     │
│  │                                              │     │
│  │  Alternativer: 5, 10, 15, 20                 │     │
│  └──────────────────────────────────────────────┘     │
│                                                        │
│  ┌──────────────────────────────────────────────┐     │
│  │  Vanskelighetsgrad:                          │     │
│  │                                              │     │
│  │  ○ Lett    ○ Middels    ○ Vanskelig         │     │
│  └──────────────────────────────────────────────┘     │
│                                                        │
│            [ START QUIZ ]                              │
│                                                        │
└────────────────────────────────────────────────────────┘
```

## Skjermvisning 2: Quiz-skjerm

```
┌────────────────────────────────────────────────────────┐
│                                                        │
│  Spiller: John Doe                    Spørsmål 3/10   │
│  Kategori: Generell kunnskap          Poeng: 2/2      │
│  ───────────────────────────────────────────────────   │
│                                                        │
│  Spørsmål:                                             │
│                                                        │
│  Hva er hovedstaden i Norge?                           │
│                                                        │
│                                                        │
│  ┌──────────────────────────────────────────────┐     │
│  │  A) Stockholm                                │     │
│  └──────────────────────────────────────────────┘     │
│                                                        │
│  ┌──────────────────────────────────────────────┐     │
│  │  B) Oslo                                     │     │
│  └──────────────────────────────────────────────┘     │
│                                                        │
│  ┌──────────────────────────────────────────────┐     │
│  │  C) København                                │     │
│  └──────────────────────────────────────────────┘     │
│                                                        │
│  ┌──────────────────────────────────────────────┐     │
│  │  D) Helsinki                                 │     │
│  └──────────────────────────────────────────────┘     │
│                                                        │
│                                                        │
│  Tid: ⏱️ 15s                                           │
│                                                        │
└────────────────────────────────────────────────────────┘
```

## Skjermvisning 3: Resultat-skjerm

```
┌────────────────────────────────────────────────────────┐
│                                                        │
│                  🎉 QUIZ FULLFØRT!                     │
│                                                        │
│                                                        │
│              Gratulerer, John Doe!                     │
│                                                        │
│  ┌──────────────────────────────────────────────┐     │
│  │                                              │     │
│  │         Din poengsum: 8 / 10                 │     │
│  │                                              │     │
│  │            Prosent: 80%                      │     │
│  │                                              │     │
│  └──────────────────────────────────────────────┘     │
│                                                        │
│  Kategori: Generell kunnskap                           │
│  Vanskelighetsgrad: Middels                            │
│                                                        │
│                                                        │
│  ┌──────────────────────────────────────────────┐     │
│  │  Oppsummering:                               │     │
│  │                                              │     │
│  │  ✓ Riktig:  8                                │     │
│  │  ✗ Feil:    2                                │     │
│  │                                              │     │
│  └──────────────────────────────────────────────┘     │
│                                                        │
│                                                        │
│        [ SPILL IGJEN ]    [ NYTT OPPSETT ]             │
│                                                        │
└────────────────────────────────────────────────────────┘
```

## Fargepalett (forslag)

- **Primærfarge:** #4A90E2 (Blå)
- **Sekundærfarge:** #50E3C2 (Turkis)
- **Suksess:** #7ED321 (Grønn)
- **Feil:** #D0021B (Rød)
- **Bakgrunn:** #F5F7FA (Lys grå)
- **Tekst:** #333333 (Mørk grå)
- **Kort bakgrunn:** #FFFFFF (Hvit)

## Interaksjonsdetaljer

1. **Velkomstskjerm:**
   - Alle felt må fylles ut før "START QUIZ" aktiveres
   - Dropdown-menyer for kategori og antall spørsmål
   - Radio buttons for vanskelighetsgrad

2. **Quiz-skjerm:**
   - Svaralternativer highlightes ved hover
   - Etter valgt svar: grønn = riktig, rød = feil
   - Auto-går til neste spørsmål etter 2 sekunder
   - Progress bar viser fremdrift

3. **Resultat-skjerm:**
   - Viser samlet statistikk
   - "Spill igjen" = samme innstillinger
   - "Nytt oppsett" = tilbake til velkomstskjerm
