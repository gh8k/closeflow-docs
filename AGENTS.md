# Anleitung für alle, die an diesen Docs schreiben

Diese Seite ist die Dokumentation von CloseFlow für die Menschen, die damit arbeiten: Maklerbüros, Käuferinnen und
Käufer, Verkäuferinnen und Verkäufer, Finanzierungsberatung und Notariat. Niemand davon ist Entwickler.

- Gebaut mit [Mintlify](https://mintlify.com), Seiten als MDX, Einstellungen in `docs.json`.
- Vor jeder Mintlify-Aufgabe `mint instructions` lesen.
- Vorschau: `mint dev`. Prüfen: `mint validate` und `mint broken-links --check-anchors`.

## Stand der Veröffentlichung

- `main` ist die öffentliche Seite <https://docs.getcloseflow.de>. Bis CloseFlow live geht, steht dort nur der Hinweis
  auf den Start.
- `vorschau` enthält die vollständigen Docs. Zum Start wird `vorschau` nach `main` übernommen.
- Dafür gibt es einen Pull Request im Entwurf. Er wird erst zum Start zusammengeführt, denn damit gehen die Docs live.
- Das Repository ist öffentlich. Alles auf `vorschau` ist damit auf GitHub lesbar.

## Quelle der Wahrheit

Es zählt der laufende Code in `../closeflow`, nicht die Specs. Eine Aussage über das Produkt steht nur hier, wenn sie im
Code oder in der App nachgesehen wurde. Fehlt eine Angabe, wird sie weggelassen und im Bericht genannt, nie geraten.

## Regeln aus der Recherche

1. Eine Seite, eine Aufgabe. Der Titel sagt sie so, wie die Leserin sie sagen würde.
2. Der erste Satz beantwortet: Betrifft mich das, und was habe ich danach?
3. Was gebraucht wird, steht vor Schritt 1.
4. Ein Schritt, eine Handlung. Zuerst der Ort, dann die Handlung.
5. Nach den Schritten steht, woran man den Erfolg erkennt und was die andere Seite davon merkt.
6. Fallen stehen vor dem Schritt, den sie betreffen, nicht danach.
7. Jede Anleitung endet mit „Wenn etwas nicht klappt“, sobald es typische Fehler gibt. Meldungen im Wortlaut.
8. Fachwörter beim ersten Vorkommen im selben Satz erklären. Das Glossar kommt zusätzlich.
9. Knöpfe, Menüpunkte und Felder heißen genau wie in der App und stehen fett. Fett ist nur dafür da.
10. Die Anleitung muss ohne Bild vollständig sein. Bilder nur, wenn etwas schwer zu finden ist.
11. Sätze kurz halten, ein Gedanke je Satz, Verben statt Hauptwörter auf „-ung“.
12. Bei jedem Wartezustand sagen: auf wen, was dort geschieht, ob man selbst etwas tun muss.

## Anrede

- Seiten für Mitglieder eines Büros (`buero/`, `finanzierungsbuero/`): du, kleingeschrieben.
- Alle anderen Seiten: Sie. Das gilt auch für `buero/als-gast` und `finanzierung/`.

## Begriffe

- Kaufvorgang (nicht Deal, Akte, Transaktion)
- Büro; Maklerbüro oder Finanzierungsbüro nur, wo es auf die Art ankommt
- Käuferin oder Käufer, Verkäuferin oder Verkäufer, Maklerin oder Makler, Beraterin oder Berater, Inhaberin oder
  Inhaber; als kurzes Etikett Käufer, Verkäufer, Makler. „Kunden“ nur für Käufer- und Verkäuferseite zusammen
- Finanzierungsberatung, Notariat (Organisation), Notartermin
- Unterlagen im Text; „Dokumente“ nur als Name des Menüpunkts
- Notar-Paket, Abruf-Link, Kundenportal
- Kein Stern, Doppelpunkt oder Unterstrich im Wort

## Ton

- Ruhig und genau. Kein Lob, kein Trost, keine Ausrufezeichen, keine Werbung.
- Kein Gedankenstrich und kein Punkt auf Mitte zwischen Satzteilen.
- Nicht versprechen, was nicht belegt ist: keine Zeitersparnis, kein „rechtssicher“, kein „anonymisiert“ (richtig ist
  „pseudonymisiert“). Die Auswertung schlägt vor, ein Mensch entscheidet.
- Keine Rechts- oder Steuerberatung. Zahlen, die sich ändern (Steuersätze, Förderbeträge), nicht nennen.

## Videos

- Je Anleitung höchstens ein Video, im Abschnitt „So …“ vor den Schritten. Die Anleitung bleibt ohne Video vollständig.
- Einbau mit `<Frame caption="Titel, Dauer, ohne Ton">` und `<video controls className="aspect-video">`, Datei in `videos/`,
  benannt nach Bereich und Seite. Mintlify nimmt Dateien unter 20 MB.
- Gedreht wird in `../closeflow-social-media/recordings/screen`, siehe die README dort. Nach einem neuen Dreh rechnet
  `./docs.sh <video>` die Fassung für die Docs neu. Im Bild stehen nur erfundene Daten.
- Ändert sich die Oberfläche einer Anleitung, das Video neu drehen oder herausnehmen.

## Was nicht in die Docs gehört

- Die Verwaltung der Plattform, technische Begriffe, Fehler des Produkts als Fehlerliste.
- Aufbewahrungsfristen und Aussagen zur Löschung, solange sie nicht festgelegt sind.

Marke, Farben und Logo: `../closeflow/docs/marke/regeln.md`.

## Vor dem Start prüfen

- Hilfe-Adresse `hilfe@getcloseflow.de`: Das Postfach muss eingerichtet sein. Sie steht einmal als `supportEmail` in
  `docs.json` und muss dieselbe sein wie in den E-Mails der App (`MAIL_SUPPORT_ADDRESS`).
- Listen der Unterlagen, Aufgaben und Angaben: Sie geben den ausgelieferten Katalog wieder. Weicht der Katalog im
  Betrieb ab, die Seiten `buero/objektunterlagen`, `buero/phasen`, `buero/aufgaben`, `kaeufer/welche-unterlagen` und
  `verkaeufer/welche-unterlagen` anpassen.
- `buero/auswertung`: Die Auswertung läuft laut Inhaber zum Start. Vor dem Zusammenführen im Betrieb nachsehen.
- Videos auf `buero/unterlagen-pruefen`: Sie zeigen „Die automatische Auswertung ist nicht eingerichtet“. Mit
  eingeschalteter Auswertung neu drehen (`review-document`, `reject-document`).
- Lesertest: drei bis fünf Personen je Rolle lösen eine echte Aufgabe nur mit diesen Seiten. Zuerst Einladung,
  Sichtbarkeit der Unterlagen und die Zeit zwischen Notartermin und Zahlung.
- Fachliche Durchsicht der Seiten zu Notariat, Kaufpreis, Förderung und der Begriffe.
- `main` und `vorschau` zusammenführen: `index.mdx` und `style.css` kommen aus `vorschau`.
