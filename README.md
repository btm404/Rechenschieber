# Rechenschieber

Prozentrechnung, Mehrwertsteuer, Dreisatz, Durchschnitt und Runden – dazu ein Taschenrechner mit Brüchen, alles mit Rechenweg. Ein einzelnes HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Rechenschieber/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Taschenrechner** | Eigenes Tastenfeld mit Grundrechenarten, Klammern, Bruchstrich, x², xʸ, √; zweite Ebene mit sin, cos, tan und Umkehrfunktionen (Grad oder Bogenmaß), ln, log₁₀, log zur Basis, n-te Wurzel, 1/x, n!, π, e, EE; Ans, Verlauf der letzten 10 Rechnungen; Ergebnis als Dezimalzahl oder Bruch (auch gemischt) |
| **Prozent** | Prozentwert, Prozentsatz, Grundwert, Aufschlag und Rabatt (auch rückwärts), Mehrwertsteuer Netto ↔ Brutto mit 19 %, 7 % oder freiem Satz |
| **Vergleich** | Differenz, prozentuale Veränderung, prozentualer Unterschied, Faktor; Prozentpunkte bei Prozentsätzen |
| **Mittelwert** | Liste mit Summe, Mittelwert, Median, Modus, Minimum, Maximum, Spannweite und Standardabweichung (Stichprobe und Grundgesamtheit); gewichteter Durchschnitt, z. B. für Noten |
| **Runden** | Kaufmännisch, auf- und abrunden – auf Nachkommastellen, Zehner, Hunderter oder Vielfache wie 0,05 |
| **Verhältnis** | Verhältnis kürzen, Betrag im Verhältnis aufteilen (auch auf Cent genau), Dreisatz proportional und antiproportional |

Zu jedem Ergebnis gibt es einen Rechenweg mit Formel, eingesetzten Werten und einer kurzen Erklärung. Ergebnisse und Rechenweg lassen sich kopieren.

---

## Bedienung

Kategorie wählen, Werte eintragen – das Ergebnis erscheint sofort. Der Taschenrechner lässt sich auch über die Tastatur bedienen (Ziffern, + - * / ^ ( ), Enter, Rücktaste, Esc).
„Drucken / als PDF“ öffnet den Druckdialog; „Teilen“ erzeugt einen Link mit den Eingaben hinter „#“ – dieser Teil wird nicht an einen Server übertragen.
Sämtliche Berechnungen laufen ausschließlich im Browser; Eingaben werden weder gespeichert noch übertragen. Der Verlauf gilt nur, solange die Seite offen ist.

---

## Annahmen & Grenzen

Unverbindliche Berechnung ohne Gewähr. Keine Steuer- oder Finanzberatung.

- Exakt gerechnet: Grundrechenarten, ganzzahlige Potenzen, Prozent, Runden, Verhältnis, Mittelwert und Median laufen mit ganzzahligen Brüchen ohne Rundungsfehler (0,1 + 0,2 = 0,3; 1/3 + 1/6 = 1/2).
- Wurzeln, Winkel- und Logarithmusfunktionen, π und e sind Gleitkommazahlen (rund 15 Stellen); angezeigt werden höchstens 12 gültige Stellen mit dem Hinweis „gerundet“. Exakt bleiben Wurzeln aus Quadratzahlen, Zehnerlogarithmen von Zehnerpotenzen und Winkelwerte wie sin(30°) = 0,5.
- Rangfolge: Klammern, Potenzen (von rechts), Punkt- vor Strichrechnung, bei gleichem Rang von links. Das unsichtbare Mal (2π, 3(4 + 1)) zählt wie × und ÷: 6 ÷ 2(1 + 2) = 9. Manche Schulrechner binden es stärker und zeigen 1.
- Mehrwertsteuer: 19 % und 7 % nach § 12 UStG, Stand Dezember 2026. Steuer kaufmännisch auf Cent gerundet; Netto = Brutto − Steuer.
- Runden: kaufmännisch nach dem Betrag (ab 5 vom Nullpunkt weg); Auf- und Abrunden mathematisch (Richtung +∞ bzw. −∞).
- Eingaben bis 10¹⁵ mit höchstens 12 Nachkommastellen; exakte Zwischenergebnisse bis etwa 3000 Stellen, Gleitkomma bis 1,8 · 10³⁰⁸.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Eigener Formel-Leser mit Bruchrechnung über BigInt; kein eval. Kernfunktion vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- `index.html` ist minifiziert.

---

## Schriften

Saira Stencil One – © 2019 The Saira Stencil Project Authors, SIL Open Font License 1.1.
Barlow Condensed – © 2017 The Barlow Project Authors, SIL Open Font License 1.1.
Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
