# Flood of Naught Trainer

A small practice tool for the **Black Wound / White Wound** check during **Flood of Naught** in DMU (Final Fantasy XIV).

Each round gives you a random set of debuffs and a real or fake callout. You pick the orb to stand at: left or right.

**▶ Play it here:** https://cryo-kuraio.github.io/flood-of-naught-trainer/

## How it works

Each round you get:

- **A wound:** White Wound or Black Wound
- **A second debuff:** Beyond Death or Allagan Field
- **A callout:** real (no question mark) or fake (a question mark appears)

Then click the correct orb, or use the keyboard.

### Solution

| Debuffs | Real (no ?) | Fake (?) |
|---|---|---|
| White Wound + Beyond Death | White Wound orb | Black Wound orb |
| White Wound + Allagan Field | Black Wound orb | White Wound orb |
| Black Wound + Beyond Death | Black Wound orb | White Wound orb |
| Black Wound + Allagan Field | White Wound orb | Black Wound orb |

**Shortcut:** start at your own wound's orb. **Allagan Field** flips it. A **fake (?)** callout flips it again.

## Controls

| Key | Action |
|---|---|
| `←` / `A` | Go left |
| `→` / `D` | Go right |
| `Space` | Next round (or click) |

Click the **i** button for options:

- a cast timer (off, 6 s, 4 s or 2.5 s)
- randomizing which side each orb is on
- hiding the debuff names
- resetting your stats

Your score, accuracy and streaks are saved in your browser.

## Running it locally

There's nothing to install. Download `index.html` and open it in any browser. All images are built into the file.

## Disclaimer

This is a fan-made tool and isn't affiliated with Square Enix.
FINAL FANTASY XIV © SQUARE ENIX CO., LTD. All rights reserved. Game icons and imagery belong to Square Enix.
