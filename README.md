# Pokerrådgiver

Lille PWA til Texas Hold'em efter vores hjemmeregler (10 kr i chips pr. spiller, faste blinds på 0,10/0,20 kr, opgør når nogen går fallit).

- Indtast dine kort og bordets kort, pulje, beløb at kalde, antal modstandere og din plads.
- Appen simulerer ca. 40.000 hænder og giver råd: Fold / Check / Kald / Byd / Hæv.
- Fanen "Opgør" regner ud hvem der betaler og får, når nogen går fallit.

Ren statisk side (ingen build). Alt ligger i `index.html`; data gemmes kun lokalt i browseren.
