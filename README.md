Backdat — Artisanale Brot-Web-App für Hobbybäcker

Backdat ist eine browserbasierte Rezept- und Teigführungs-Web-App für Hobbybäcker. Sie unterstützt sowohl die zielbasierte Rezeptgenerierung (ausgehend vom gewünschten fertigen Brotgewicht und gewünschten Brotmerkmalen) als auch die zutatenbasierte Rezeptgenerierung / Reverse-Engineering (ausgehend von vorhandenen deutschen Mehltypen, Sauerteig-Anstellgut, Hefe, Wasser und Salz).

Kernfunktionen
Zwei Erstellungsmodi:

Zielbasiert: Auswahl von fertigem Brotgewicht (500 g, 750 g, 1000 g plus Feinjustierung von 400–1500 g), Kruste (Hell-Gold, Kräftig-Kastanie, Rustikal-Dunkel), Krume (Offen & Unregelmäßig, Gleichmäßig & Fein, Saftig & Dicht), Säureprofil (Mild-Aromatisch, Ausgewogen-Würzig, Kräftig-Säuerlich) und Zeitfenster (Heute backen (Same-Day) oder Übernachtgare (Kaltgare)).

Zutatenbasiert (Reverse): Eingabe vorhandener deutscher Mehltypen (mit Kennzeichnung Bei Bedarf ergänzbar bzw. Festmenge), Sauerteig-Anstellgut (ASG), Frischhefe, Wasser und Salz inklusive Live-Teiganalyse und fachlichen Hinweisen.

Ofen-Profile & fertiges Brotgewicht: Gewichtsklassen beziehen sich auf das fertig gebackene Brotgewicht. Über das Ofenprofil (Gusseisentopf ~10 % Verlust, Backstahl / Stein ~12 % Verlust, Haushaltsblech + Dampf ~14 % Verlust) rechnet die App rückwärts auf das benötigte Teiggewicht und über die Teigausbeute (TA) auf das Gesamtmehl.

Bäckerprozente & Kennzahlen: Automatische Berechnung von Bäckerprozenten (100 % Basis = Gesamtmehl inklusive des Mehlanteils aus dem Sauerteig-ASG), Hydratation, Teigausbeute (TA), Teiggewicht und geschätztem Brotgewicht.

Küchen-Ablauf & Minuten-Timer: Abhakbare Arbeitsschritte (Autolyse, Kneten, Stockgare mit Dehnen & Falten, Formen & Kalt-/Stückgare sowie Backen) mit Fortschrittsanzeige, Reset-Funktion und integriertem Küchen-Minuten-Timer (Start, Pause, Reset, +1 Min, +5 Min sowie Bäcker-Presets).

Lokale Speicherung: Eigene Rezepte lassen sich direkt im Browser über localStorage speichern, erneut laden und löschen.

Rezept-Export: Jedes gespeicherte Rezept lässt sich über „Export“ als PDF herunterladen, drucken (bzw. über den Druckdialog als PDF sichern) und auf Geräten mit Web Share API (z. B. iPhone/iPad) direkt als PDF teilen. Das PDF enthält Kennzahlen, Einwaage mit Bäckerprozenten, Hinweise und den Küchen-Ablauf. Für die PDF-Erzeugung wird jsPDF per CDN geladen; der Export braucht daher beim ersten Laden eine Internetverbindung.

Unterstützte deutsche Mehltypen
Kategorie
Typen in Backdat
Weizen
Weizenmehl Type 405, Weizenmehl Type 550, Weizenmehl Type 1050, Weizenvollkornmehl
Dinkel
Dinkelmehl Type 630, Dinkelmehl Type 1050, Dinkelvollkornmehl
Roggen
Roggenmehl Type 997, Roggenmehl Type 1150, Roggenvollkornmehl

Fachliche Annahmen & Hinweise

Sauerteig-Anstellgut (ASG): Berechnungen für das Anstellgut basieren auf der Annahme einer 100 % Hydratation (TA 200) — d. h. ca. 50 % Mehlanteil und 50 % Wasseranteil.

Ausbackverluste & Gärzeiten: Die hinterlegten Backverlustwerte (~10–14 %) sowie Gär- und Backzeiten sind praxisnahe Richtwerte für den Haushaltsofen bei ca. 22 °C Raumtemperatur. Reale Ergebnisse hängen unter anderem von der Triebkraft des Sauerteigs, der Raum- und Teigtemperatur, der Mehlfrische sowie dem genauen Ofenverhalten ab.

Roggen & Dinkel: Bei höheren Roggenanteilen weist Backdat auf ausreichende Versäuerung durch Sauerteig hin; bei Dinkelanteilen wird auf schonendes Kneten hingewiesen.

Nutzung & Start

Da Backdat als eigenständige HTML-Web-App aufgebaut ist, wird kein Build-Server zwingend benötigt:

Die HTML-Datei (index.html) in einem aktuellen Webbrowser öffnen.
Oben rechts den gewünschten Modus (Zielbasiert oder Zutatenbasiert (Reverse)) und das Ofen-Profil wählen.
Parameter bzw. Vorräte anpassen, Rezept generieren und den Küchen-Ablauf samt Timer nutzen.

Datenhaltung





Gespeicherte Rezepte werden ausschließlich lokal im jeweiligen Browser unter dem Schlüssel backdat_saved_recipes_v1 (localStorage) abgelegt und nicht an externe Server übertragen. Neu gespeicherte Rezepte enthalten zusätzlich das Speicherdatum (savedAt) und die Eingabeparameter (inputs: Modus, Ofenprofil sowie Zielparameter bzw. Vorräte). Ältere Einträge ohne diese Felder bleiben gültig.

