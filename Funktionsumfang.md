# Kartenansicht
<kbd><img src="https://user-images.githubusercontent.com/37160523/88296184-a62dcb80-ccfe-11ea-98b9-5f4c3ca057ff.jpg" width="600"/></kbd>
<p>Die Kartenansicht ist der zentrale Bestandteil der Anwendung und deshalb stets zu sehen. Sie stellt alle mit dem SARS-CoV-2 infizierte Menschen in Karlsruhe als Kreise dar. Nahe beieinander liegende Kreise werden beim Herauszoomen zusammengefasst. So wird bei jeder Detailstufe der Karte die Übersicht gewährleistet.</p>

<p>Mithilfe der Funktion "Zeige Stadtteile" kann eine Übersicht geöffnet werden, die die Patienten je Stadtteil anzeigt. Dadurch ist einfach zu erkennen, ob und wo es "Corona-Hotspots" gibt.</p>

<p float="left">
  <img src="https://user-images.githubusercontent.com/37160523/88304425-8ac7be00-cd08-11ea-9724-75ade33a3030.gif" width="600" />
  <img src="https://user-images.githubusercontent.com/37160523/88304039-05dca480-cd08-11ea-8dd0-862dcb75d28e.gif" width="600" /> 
</p>

<img src="https://user-images.githubusercontent.com/37160523/88319620-b5237680-cd1c-11ea-8218-2feb9e651090.jpg" align="left" width="350" /> 
<p>Der Fortschrittsbalken in der oberen rechten Ecke zeigt pro Tag an, wie viele Patienten bereits durch alle MitarbeiterInnen des Gesundheitsamts kontaktiert wurden.</p>

<br>

<img src="https://user-images.githubusercontent.com/37160523/88293664-9a8cd580-ccfb-11ea-9375-8492065ceb08.gif" align="left" width="350" /> 
<p>Klickt man auf einen der größeren Kreise, öffnet sich rechts eine Leiste, die die von diesem Kreis zusammengefassten Patienten anzeigt.</p>

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Prioritäten
Die einzelnen Punkte der Karte sind in verschiedenen Farben dargestellt, die die Priorität der Patienten bzw. deren Kontaktstatus (heute bereits kontaktiert, fehlgeschlagener Kontaktversuch, muss noch kontaktiert werden) anzeigen. Die Priorität gibt an, welche Patienten am dringendsten vom Gesundheitsamt kontaktiert werden müssen. Diese Priorisierung ist notwendig, weil z.B. durch hohe Auslastung der Ämter nicht immer täglich alle Patienten bearbeitet werden können.

Die Prioritätsberechnung erfolgt anhand verschiedener Kriterien, davon unter anderem:

- Alter
- Aktuelle Symptome
- Vorerkrankungen
- Subjektives Empfinden der vergangenen Tage

# Anrufliste
<img src="https://user-images.githubusercontent.com/37160523/88297965-d8d8c380-cd00-11ea-8d00-e917b7c74ffc.jpg" width="110" align="left">
Die Prioritäten werden nicht nur in der Karte abgebildet: in der Anrufliste am linken Bildschirmrand sind alle Patienten gemäß der Priorisierung absteigend sortiert, d.h. es sollten stets die obersten Patienten in der Liste zuerst angerufen werden. Eine Suchleiste ermöglicht es, die Liste zu durchsuchen, um z.B. gezielt einen Patienten bearbeiten zu können. Die Liste enthält bereits eine Übersicht der Informationen zu den einzelnen Patienten.

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Patientenansicht
<img src="https://user-images.githubusercontent.com/37160523/88293216-002c9200-ccfb-11ea-965f-5a1d64a85dc6.gif" width="250" align="right">
Nach einem Klick auf einen Patienten in der Karte oder der Anrufliste öffnet sich rechts die sog. Patientenansicht. Hier werden alle Daten zu einem Patienten detailliert angezeigt und können während eines Telefonats eingetragen bzw. aktualisiert werden. Dazu zählen:

- Kontaktdaten
   - Vor- und Nachname
   - Geburtsdatum/Alter
   - Anschrift
   - Telefonnummer
   - Krankenkassennummer
- Risikoeinschätzung (gemäß der Prioritätsberechnung)
- Vorerkrankungen
- Corona-Tests
- Symptome
- Subjektiver Zustand
- Notizen

<img src="https://user-images.githubusercontent.com/37160523/88293456-51d51c80-ccfb-11ea-89db-0f6731a8753b.gif" width="400" align="left">

Ein Patient kann zeitgleich immer nur von einem/einer MitarbeiterIn bearbeitet werden. So werden Dateninkonsistenzen vermieden. Der Patient wird wieder für die allgemeine Bearbeitung freigegeben, wenn die Patientenansicht verlassen wird oder 10 Minuten vergangen sind, wobei bei letzterem eine Warnmeldung erscheint, sodass der Patient auch länger als 10 Minuten bearbeitet werden kann.

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---

# Testdaten
Das [Demo-System](https://www.corona-aid-ka.de) basiert momentan noch auf selbstgenerierten Testdaten, um die Funktionsfähigkeit dieses "Proof of Concept" zu bestätigen. Zukünftig könnte die Anwendung jedoch an Schnittstellen entsprechender Gesundheitsämter angebunden werden. Das Programm, mit dem die Testdaten in unsere Datenbank importiert wurden, ist [ebenfalls auf GitHub veröffentlicht](https://github.com/StudentsAgainstCovid19/corona-aid-data-import).

# Konfigurierbarkeit
<img src="https://user-images.githubusercontent.com/37160523/88298881-ff4b2e80-cd01-11ea-8839-8eab371077ec.jpg" width="200" align="left">
Das Projekt ist in zahlreicher Hinsicht individuell anpassbar. So kann z.B. der standardmäßige angezeigte Ort durch Geo-Koordinaten verändert werden. Auch die Skalierung der Kreise auf der Karte ist einstellbar und auch wie lange es dauert, bis die Daten in der Anwendung neu aktualisiert werden.

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

# Hilfemenü & Barrierefreiheit
<img src="https://user-images.githubusercontent.com/37160523/88293632-8b0d8c80-ccfb-11ea-8afc-e35cb79331ba.gif" width="500" align="left">

Bei Fragen zur Anwendung ist zunächst das eingebaute Hilfsmenü (siehe untere Leiste) zurate zu ziehen. Dieses umfasst zahlreiche Erläuterungen, z.B. auch zur Bedeutung der Farben oder zur Prioritätsberechnung. Hover-Elemente unterstützen die Endanwender zusätzlich bei seinen Aufgaben.

Beim Design wurde zudem darauf geachtet, die Website möglichst barrierefrei zu gestalten. Die Farben sind sehr kontrastreich gewählt und alle wichtigen Elemente können von Bildschirmlesegeräten erfasst werden.