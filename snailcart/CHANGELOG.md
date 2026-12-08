# Changelog

## 0.26.3

- **Eigene Rückfrage vor dem Löschen**: Statt des Browser-Dialogs fragt
  SnailCart jetzt in der App selbst nach („Abbrechen“ / „Löschen“). In der
  Home-Assistant-App auf dem iPhone kam bisher oft nur ein Hinweis mit „OK“,
  und das Löschen fand dann gar nicht statt. Gilt für Produkte, Artikel,
  Listen, Speisekammern, Vorräte, Kategorien, Einheiten und den
  HA-Schlüssel. Bei fremden Artikeln heißt der Knopf „Vormerken“.

## 0.26.2

- **Produkte sind wieder führend, auch nach dem Löschen**: Wurde ein gelöschtes
  Produkt erneut hinzugefügt, landete es unsichtbar im Archiv. Beim Anlegen über
  „Produkte“ blieb es archiviert, beim Hinzufügen über eine Einkaufsliste hing
  der Artikel an dem gelöschten Produkt, das in „Produkte“ nicht auftauchte.
  Jetzt holt jedes erneute Hinzufügen das Produkt zurück in den Katalog.
- Beim erneuten Scannen eines gelöschten Produkts werden **Bild, Name und
  Nährwerte frisch von Open Food Facts** geholt und ins Produkt geschrieben,
  statt der alten gespeicherten Daten.
- **Aktuelles Produktfoto**: SnailCart nimmt bei Open Food Facts jetzt
  bevorzugt das deutsche Vorderseitenfoto. Bisher kam oft das englische, das
  noch die alte Verpackung zeigen kann (z. B. „My Veggie Hafer Natur“). Gilt
  auch für „Von Open Food Facts aktualisieren“ und die Online-Suche.
- Gibt es mehrere Produkte mit demselben Barcode, gewinnt das aktive und
  zuletzt verwendete.
- Ein Listenartikel kann nicht mehr auf ein nicht existierendes Produkt
  verweisen.
- Schlägt das Löschen eines Produkts fehl, zeigt die App jetzt eine
  Fehlermeldung.

## 0.26.1

- **Dashboard-Karte direkt einsatzbereit**: Beim Hinzufügen über „Karte
  hinzufügen“ wählt die Karte automatisch die (erste) für Home Assistant
  freigegebene SnailCart-Liste. Bisher kam ohne `entity` ein
  Konfigurationsfehler.
- **Visueller Editor** für die Karte: Liste (nur SnailCart-Listen zur Auswahl),
  Titel und Darstellung (Kacheln oder Liste nach Kategorien) lassen sich ohne
  YAML einstellen. Die Vorschau aktualisiert sich sofort.
- Die Karte erscheint in der Kartenauswahl mit Vorschau.
- Verständliche Hinweise, wenn keine Liste freigegeben ist oder eine fremde
  todo-Liste eingetragen wurde.

## 0.26.0

- **Dashboard-Karte wird mit der Integration ausgeliefert**: Die Karte
  `custom:snail-cart-card` (kompakte Kachel oder Liste nach Kategorien, Fenster
  mit Bildern, Notizen, Löschen und Löschvormerkung) gehört jetzt zur
  Integration und wird automatisch geladen. Ein Lovelace-Ressourceneintrag
  ist nicht nötig; nach einem Update laden auch die Wand-iPads die neue
  Fassung (Versionsparameter gegen den Browser-Cache).
- Die Karte meldet nach dem Löschen genau, ob der Artikel gelöscht oder nur
  zum Löschen vorgemerkt wurde.
- Das Fenster der Karte funktioniert auch auf älteren iPads (vor iOS 14.5).
- Der Demo-Modus der Karte entfällt.

## 0.25.3

- **Versionsnummern in Home Assistant sichtbar**: Die Integration legt ein
  Dienst-Gerät „SnailCart“ an. Unter Einstellungen → Geräte & Dienste →
  SnailCart steht dort die Add-on-Version (Firmware) und die Version der
  Integration (Modell). Nach einem Add-on-Update wird die Version automatisch
  aktualisiert.
- **Marketplace (HACS) zeigt Versionen statt Commit-Kürzeln**: Beim Release
  bekommt das öffentliche Repository jetzt ein eigenes Release mit der
  Versionsnummer.

## 0.25.2

- **Kleine Vorschaubilder für Home Assistant**: Eigene Fotos gehen nicht mehr
  in voller Größe an HA, sondern als verkleinertes JPEG (max. 192 px, etwa
  10 KB statt bis zu 300 KB). Dashboards laden dadurch deutlich schneller.
  Open-Food-Facts-Bilder bleiben Links. Andere eingebettete Formate gehen nur
  noch durch, wenn sie klein sind.
- **Sicherheitsupdates der Server-Abhängigkeiten** (Express, body-parser,
  proxy-addr, morgan).

## 0.25.1

- **Integration über den HA-Marketplace (HACS) installierbar**: Die
  Home-Assistant-Integration wird beim Release ins öffentliche Repository
  `SnailCart-HA-App` übernommen und lässt sich dort als benutzerdefiniertes
  Repository (Typ „Integration“) herunterladen. Updates zeigt der Marketplace
  automatisch an, manuelles Kopieren entfällt.
- **Anleitung in der App**: Unter Einstellungen → Home Assistant-Integration
  steht jetzt eine Schritt-für-Schritt-Anleitung mit dem passenden Host und
  Port.

## 0.25.0

- **Home Assistant-Integration fürs Dashboard**: Neue HA-Integration
  `snailcart` (Ordner `custom_components/snailcart`). Pro freigegebener Liste
  eine `todo`-Entität, Dienst `snailcart.get_list` mit allen Daten für eine
  eigene Dashboard-Karte (Menge, Kategorie mit Icon, Bild, Produktnotizen, wer
  eingetragen hat), Löschen inklusive Löschvormerkung, `snailcart.cancel_delete`
  zum Zurücknehmen. Änderungen kommen per Push in etwa einer Sekunde an.
  Einrichtung: `docs/ha-integration-einrichtung.md`.
- **Liste für Home Assistant freigeben**: neuer Schalter unter „Liste
  verwalten“ (Besitzer oder Admin). Ohne Freigabe sieht HA die Liste nicht.
- **Schlüsselverwaltung** unter Einstellungen → Home Assistant-Integration
  (nur Admin): Schlüssel erzeugen, erneuern, widerrufen. Er wird nur einmal
  angezeigt und nur als Hash gespeichert.
- **Sicherheit**: Die Integrations-API läuft auf einem eigenen, nur intern
  erreichbaren Port (8097, nicht veröffentlicht, nicht über cloudflared), hat
  minimale Rechte (nur freigegebene Listen lesen, löschen bzw. vormerken) und
  übernimmt nie Admin-Rechte aus HA.

## 0.24.0

- **Siri-Gespräch mit Rückfragen (neu: `/api/voice/converse`)**: SnailCart führt
  jetzt das komplette Gespräch, der Kurzbefehl ist nur noch eine einfache
  Schleife („fragen → schicken → antworten"). Rückfragen wie „Welche genau:
  Vollmilch, fettarme Milch oder Hafermilch?" funktionieren beliebig tief, und
  neue Fragen erfordern keine Änderung am Kurzbefehl mehr. Bauanleitung in
  `docs/siri-kurzbefehl.md`.
- Antworten werden frei erkannt (Name, Teil des Namens, „die zweite", „ja",
  „nein", „abbrechen"). Menge und Einheit am Satzanfang werden übernommen
  („2 Liter Milch").
- Varianten werden nach Kaufhäufigkeit sortiert vorgelesen (höchstens fünf).
- Sicherheit: Gespräche sind an den Benutzer des Voice-Keys gebunden, nur
  einmal verwendbar, laufen nach 5 Minuten ab und sind in der Anzahl begrenzt.
- Der bisherige Endpoint `/api/voice/add` funktioniert weiter.

## 0.23.0

- **Löschvormerkung für fremde Artikel**: Wer einen Artikel löschen möchte,
  den jemand anderes eingetragen hat, merkt ihn jetzt zum Löschen vor, statt
  eine Fehlermeldung zu bekommen. Der Artikel bleibt auf der Liste und zeigt
  „… möchte das entfernen". Der Ersteller (oder ein Admin) wählt **Löschen**
  oder **Behalten**, wer vorgemerkt hat, kann den Wunsch **zurücknehmen**.
  Wird derselbe Artikel erneut eingetragen (App oder Siri), verfällt die
  Vormerkung automatisch.
- **Push an den Ersteller** bei einem Löschwunsch (Pushover). Pro Benutzer
  abschaltbar unter Benutzer → Benachrichtigungen („Löschwünsche für meine
  Artikel"), Ton global einstellbar.
- **Sicherheit**: Per Siri hinzugefügte Artikel wurden per Live-Update an alle
  verbundenen Benutzer geschickt, auch an solche ohne Zugriff auf die Liste.
  Jetzt erhalten nur noch Berechtigte diese Updates. Löschen prüft zudem jetzt
  immer, ob man die Liste überhaupt sehen darf.

## 0.22.2

- **Lücke unter der Navigationsleiste in HA-Ingress entfernt**: Wie beim oberen
  Rand wird jetzt auch der untere Safe-Area-Abstand (`safe-bottom` an der
  BottomNav) nur noch standalone/PWA angewendet. In HA-Ingress reserviert HA den
  unteren Bereich bereits — der zusätzliche Abstand ließ die Navi-Leiste mit
  einer Leerfläche darunter „schweben".

## 0.22.1

- **Doppelter Rand oben in der HA-Ingress-Ansicht entfernt**: Der obere
  Safe-Area-Abstand (`safe-top`) wird nur noch angewendet, wenn die App
  eigenständig (PWA/Browser) läuft. In HA-Ingress (iframe) setzt Home Assistant
  seine Kopfzeile bereits unter dem Notch — der zusätzliche Abstand entfiel als
  große Lücke zwischen HA-Kopf und Inhalt. Erkennung über `window.self !==
  window.top` (cross-origin-sicher).

## 0.22.0

- **Ein Screen zum Hinzufügen — kein Tab-Wechsel mehr**: Beim Anlegen von
  Artikeln bzw. Katalog-Produkten sind **Scan** und **Suche & Eingabe** jetzt
  auf einem einzigen Screen vereint (die Tabs „Scan"/„Suche & Eingabe" entfallen).
- **Name = Suchfeld**: Das Namensfeld dient zugleich als Produktsuche. Während
  des Tippens erscheinen lokale Katalog- und (auf Knopfdruck) Online-Treffer
  direkt darunter. Wird nichts gefunden, steht der getippte Name bereits im Feld
  und kann **ohne erneute Eingabe** gespeichert werden.
- **Scan-Button direkt hinter dem Namensfeld**: Ein 📷-Button neben dem Namen
  öffnet den Inline-Scanner; ein Treffer füllt das Formular. Manuelles Tippen des
  Namens löst eine zuvor per Scan/Auswahl verknüpfte Produktreferenz wieder, damit
  gespeichert wird, was im Feld steht.

## 0.21.5

- **Name & Foto folgen jetzt auch dem Produkt (FK-Konsistenz)**: Ändert man an
  einem Listen-Artikel den **Namen** oder das **Foto**, wird das — wie schon
  Marke und Kategorie — ins referenzierte Produkt geschrieben und in allen
  Listen und im Katalog aufgelöst. Da Artikel per `productId` (FK) am Produkt
  hängen, können diese Felder nicht mehr voneinander abweichen
  (`resolveItem` + `CATALOG_WRITE_THROUGH` um `name`/`imageUrl` erweitert).

## 0.21.4

- **Angebots-Filter auch im Sammel-Einkauf**: Der 3-fach-Umschalter (Alle /
  Ohne Angebote / Nur Angebote) steht jetzt auch in der listenübergreifenden
  Einkaufsansicht zur Verfügung; Auswahl wird pro Gerät gespeichert.

## 0.21.3

- **Angebots-Filter (3-fach-Umschalter)** in der Listenansicht: **Alle** →
  **Ohne Angebote** → **Nur Angebote**. Blendet Artikel, die nur im Angebot
  gekauft werden sollen (`isOffer`), aus bzw. zeigt gezielt nur diese. Der
  aktuelle Modus ist durch Icon, Text **und** Farbe sofort erkennbar (neutral /
  blau / grün) und wird pro Liste und Benutzer gespeichert.

## 0.21.2

- **Autocomplete schließt nach Auswahl**: Beim Hinzufügen eines Artikels werden
  die Treffer-Listen (lokaler Katalog + Online) ausgeblendet, sobald ein
  Ergebnis gewählt wurde.
- **Doppelte Produkte verhindert**: Beim Anlegen im Katalog werden bereits
  vorhandene Produkte in der Trefferliste mit dem Badge **„im Katalog"**
  markiert. Stimmt Name oder Barcode mit einem vorhandenen Produkt überein,
  erscheint ein Hinweis und der **Anlegen-Button ist gesperrt**; per
  **„Vorhandenes öffnen"** springt man direkt ins bestehende Produkt.

## 0.21.1

- **Suche und Manuell in einem Tab**: Der Hinzufügen-Dialog hat jetzt nur noch
  zwei Tabs — **Scan** und **„Suche & Eingabe"**. Im kombinierten Tab steht das
  Suchfeld (lokaler Katalog + Online) oben, das Eingabeformular direkt darunter;
  ein Treffer füllt das Formular. Die separate „Manuell"-Lasche entfällt.

## 0.21.0

- **Einheitlicher Hinzufügen-/Bearbeiten-Dialog** für Artikel **und** Produkte.
  `AddItemSheet`, `ProductCreateSheet` und `ProductDetailSheet` sind zu einer
  Komponente `ProductFormSheet` zusammengelegt:
  - Tabs **Scan / Suche / Manuell** überall beim Anlegen.
  - Reine Katalog-Felder (Notizen, Angebots-Suchbegriff/-Modus, Angebots-Test)
    stecken im **„Erweitert"-Aufklapper** — im Listen-Modus zugeklappt, im
    Katalog-Modus offen.
  - Eine einzige Verzweigung beim Speichern (`mode`): **Liste** → Artikel an die
    Liste + Produkt (falls neu); **Katalog** → nur Produkt. Bearbeiten,
    OFF-Aktualisierung, Angebote, Nährwerte, Löschen und „Zur Liste" laufen über
    denselben Dialog.
- **Neue Produkte aus dem Listen-Hinzufügen sind jetzt sichtbar** (`adHoc:false`)
  statt ausgeblendet — manuell eingetippte Artikel landen direkt im Katalog
  (gilt auch für den Voice-Endpoint).

## 0.20.15

- **Manuell hinzugefügte Artikel landen jetzt als Ad-hoc-Produkt im Katalog**.
  Bisher wurde nur beim Barcode-Scan ein Produkt angelegt; ein manuell
  eingetippter Artikel blieb produktlos und tauchte nie im Katalog auf. Jetzt
  erzeugt `POST /api/items` (und der Voice-Endpoint) für produktlose Artikel ein
  Ad-hoc-Produkt (vorhandenes mit gleichem Namen wird wiederverwendet) und
  verknüpft den Artikel damit. Ad-hoc-Produkte sind im Katalog standardmäßig
  ausgeblendet — über den Schalter **„Ad-hoc anzeigen"** bzw. die Suche sichtbar.

## 0.20.14

- **Fix: Einkauf abschließen scheiterte mit „forbidden" bei fremden Artikeln**.
  Der Abschluss löschte jeden Artikel einzeln per `DELETE` — das verlangt aber
  Eigentum am Artikel, sodass ein Nicht-Admin eine geteilte Liste mit fremden
  Artikeln nicht abschließen konnte. Neuer **atomarer Endpoint
  `POST /api/items/finish`**: Abschließen ist jetzt eine *Einkaufs*-Aktion,
  berechtigt über die Listen-Sichtbarkeit statt über Artikel-Eigentum. Es werden
  nur `bought`/`stored`-Artikel entfernt (und nur `unavailable` zurückgelegt),
  sodass die Regel „fremde offene Artikel kann man nicht löschen" erhalten bleibt.
- **Fix: Benachrichtigung wurde voreilig verschickt**. Die Einkaufs-Quittung
  ging bisher *vor* dem Aufräumen raus — schlug der Abschluss fehl, war die
  Nachricht trotzdem schon unterwegs. Jetzt wird **erst nach erfolgreichem
  Abschluss** benachrichtigt.

## 0.20.13

- **Kategorie (und Marke) am Listen-Artikel schreiben jetzt ins Produkt durch**:
  Ändert man die Kategorie eines produkt-verknüpften Artikels in einer
  Einkaufsliste, wird sie im **Produkt** gespeichert (einzige Wahrheit) statt
  redundant nur am Artikel. Die Kategorie wird in Listen jetzt – wie schon die
  Marke – aus dem referenzierten Produkt aufgelöst; die Änderung zieht sofort
  durch **alle** Listen und in den Katalog (per `product:updated` +
  `item:updated` für alle betroffenen Artikel). Manuelle Artikel ohne Produkt
  behalten ihre eigene Kategorie.

## 0.20.12

- **Eigener Benachrichtigungston für erledigte Einkäufe**: Die Einkaufs-Quittung
  übergibt jetzt den konfigurierten Pushover-Sound. Neuer Auswahlpunkt
  **„Erledigte Einkäufe"** unter Einstellungen → Töne (Standard: `cashregister`).

## 0.20.11

- **Notify-`target` als String statt Liste**: Der Pushover-Gerätename wird jetzt
  als einfacher String übergeben (`target: iphoneMarc`), exakt wie beim Aufruf
  aus HA-Automationen — eine Liste kann je nach Integration zeichenweise
  fehl-iteriert werden. Baut auf dem Top-Level-`target`-Fix aus 0.20.10 auf.

## 0.20.10

- **Fix: Per-Benutzer-Benachrichtigungen gingen an alle Geräte**. `target`
  (der Pushover-Gerätename) wurde fälschlich unter `data` verschachtelt statt
  als Top-Level-Feld des Notify-Dienstes übergeben — Pushover ignorierte es
  und sendete an **alle Geräte des Kontos**. Damit bekamen bei der
  Einkaufs-Quittung (und schon vorher bei MHD/Angeboten) alle die Nachricht
  statt nur die jeweils gemeinte Person. `target` liegt jetzt auf Top-Level,
  `sound` bleibt in `data`.

## 0.20.9

- **Einkaufs-Benachrichtigung an Beitragende**: Beim Abschluss eines Einkaufs
  bekommt jede Person eine Push-Nachricht mit *ihren* eingekauften Artikeln
  („Marc hat eingekauft: • Milch (2 Stück) …"). Gruppiert nach `addedBy`; der
  Einkäufer selbst wird nicht über die eigenen Artikel benachrichtigt. Läuft
  über den per-Benutzer Pushover-Device; neuer Opt-out-Schalter
  **„Erledigte Einkäufe"** in der Benutzerverwaltung (Standard: an).

## 0.20.8

- **Foto-Auswahl auf iOS repariert**: Der Produktfoto-Button öffnet jetzt das
  iOS-Standard-Sheet *Foto aufnehmen / Foto auswählen / Datei auswählen* statt
  zwangsweise die Kamera (`capture`-Attribut entfernt) — damit löst der Button
  endlich auch das ein, was sein Label „Foto aufnehmen / wählen" verspricht.

## 0.20.7

- **Produkt-Modell erweitert** (`createdBy`, `adHoc`, `archived`): Produkte
  merken sich jetzt, **wer sie angelegt hat** (HA-Benutzer), und tragen Flags für
  Ad-hoc- und archivierte Produkte. Grundlage für das vollständig referenzierte
  Modell.
- **Soft-Delete**: Löschen eines Produkts archiviert es nur noch, statt es hart
  zu entfernen. So bleiben Listen-Artikel, die darauf verweisen, weiterhin
  auflösbar — kein Datenmüll. Admins können archivierte Produkte über einen
  Schalter wieder einblenden (und per Bearbeiten reaktivieren).
- **Katalog-Filter & Schalter**: Ad-hoc-Produkte sind im Katalog standardmäßig
  ausgeblendet (eine Suche findet sie aber immer); ein Schalter **„Ad-hoc
  anzeigen"** blendet sie für alle ein. Admins haben zusätzlich **„Archivierte
  anzeigen"**. In der Liste zeigen Badges Ad-hoc/Archiviert sowie „angelegt von".

## 0.20.6

- **Marke aus dem Produkt aufgelöst**: Listen-Artikel zeigen die Marke jetzt aus
  dem referenzierten Produkt (`productId`), nicht mehr nur aus dem beim
  Hinzufügen gespeicherten Snapshot. Damit erscheint die Marke auch bei
  Artikeln, die vor 0.20.4 angelegt wurden. Erster Schritt hin zum vollständig
  referenzierten Modell (Produkt = einzige Wahrheit).

## 0.20.5

- **Fix: Admin nicht mehr fest auf „marc"**: Bisher war in der Standard-
  konfiguration `marc` als Admin hinterlegt, der auf jedem frischen System
  Admin-Rechte hatte. Jetzt ist `admins` standardmäßig leer und der **erste
  Benutzer, der die App öffnet** (der Installierende) wird automatisch Admin und
  in `/data` gemerkt. Werden in den Add-on-Optionen Admins konfiguriert, gelten
  ausschließlich diese.

## 0.20.4

- **Marke bei Listen-Artikeln**: Die Marke wird jetzt auch in Einkaufslisten
  angezeigt (Artikelzeile) und im Bearbeiten-Sheet gespeichert. Bisher wurde sie
  nur am Produkt geführt und beim Hinzufügen zur Liste verworfen. Beim
  Hinzufügen eines Produkts zur Liste werden zudem Marke, Kategorie, Bild und
  Nutri-Score korrekt übernommen.

## 0.20.3

- **Fix: Nicht-Admins sahen nur UUIDs statt Namen**: In der Listenfreigabe (und
  überall, wo fremde Benutzer auftauchen) bekamen normale Benutzer nur ihren
  eigenen Eintrag vom Server — alle anderen UUIDs blieben unaufgelöst. Das
  Benutzer-Roster mit Anzeigenamen wird jetzt an alle ausgeliefert; private
  Einstellungen (Voice-Key, Avatar-Daten, Benachrichtigungen) bleiben weiterhin
  nur für den jeweiligen Benutzer bzw. Admins sichtbar.

## 0.20.2

- **Barcode-Scan & Lookup beim Produkt-Anlegen**: Im Produktkatalog (+) kann ein
  Barcode jetzt direkt gescannt oder manuell eingegeben und per Open-Food-Facts-
  Lookup aufgelöst werden. Name, Marke, Bild, Nutri-Score und Kategorie-
  Vorschläge werden automatisch vorbefüllt — wie schon beim Hinzufügen zur Liste.

## 0.20.1

- **Fix Namensanzeige „Benutzername"**: Für HA-Personen, die SnailCart noch nie
  geöffnet haben (kein aus dem Header gelernter Login-Name), wurde im Modus
  „Benutzername" fälschlich der volle Name angezeigt. Jetzt wird hilfsweise der
  `person.<slug>`-Entity-Name als Benutzername verwendet.

## 0.20.0

- **Namensanzeige global konfigurierbar (Admin)**: Einstellungen → Namensanzeige
  legt fest, wie Benutzernamen überall dargestellt werden — Voller Name,
  Vorname, Nachname, Initialen oder Benutzername. Der Name wird aus der
  HA-Identität abgeleitet; ein pro Benutzer manuell gesetzter Anzeigename hat
  weiterhin Vorrang.
- **Listenfreigabe: Suche statt manuellem Hinzufügen**: Da nun alle bekannten
  HA-Benutzer angezeigt werden, entfällt das manuelle Eintippen eines
  Benutzernamens. Stattdessen filtert ein Suchfeld die Benutzerliste (ab >6
  Benutzern), aktiv ausgewählte bleiben immer sichtbar.

## 0.19.0

- **Identität durchgängig auf HA-UUID umgestellt (sauberer Neustart)**: Interne
  Identität ist ab jetzt ausschließlich die Home-Assistant-User-UUID aus dem
  Ingress-Header `X-Remote-User-Id`. Besitzer, Freigaben, „hinzugefügt von",
  Speisekammer-Ersteller, Benutzer-Einstellungen, Präsenz, Voice-Keys und
  Angebots-Benachrichtigungen werden alle über die UUID verschlüsselt — kein
  Username-Abgleich, keine Groß-/Kleinschreibungs-Heuristik mehr. Der
  Login-Username dient nur noch der Admin-Prüfung (`admins:` in der Konfig) und
  der Anzeige.
- **Benutzerliste aus HA-Personen**: Die Roster-Liste kommt aus den
  `person.*`-Entities (jede mit echter `user_id`) plus aus den UUIDs, die schon
  in Daten vorkommen. Der unzuverlässige Supervisor-Aufruf `list_users`
  (lieferte ohnehin keine UUID) wurde entfernt.
- **Kein Migrationspfad**: Diese Version startet mit leerem Datenbestand. Alte
  username-basierte Daten werden nicht übernommen — vor dem Update bitte sauber
  neu installieren.

## 0.18.8

- **Alle HA-Personen in der Benutzerliste**: Jetzt wo die Core-API erreichbar
  ist, werden *alle* `person.*`-Entities aus Home Assistant in die
  Benutzerverwaltung gemischt — auch Personen, die SnailCart noch nie geöffnet
  haben. Schlüssel ist der echte Login-Username, sobald bekannt (UUID-Abgleich
  aus `ha_user_map.json`), sonst der Person-Entity-Slug. Anzeigename und Avatar
  kommen aus HA.

## 0.18.7

- **Temporäres HA-Debug-Panel entfernt**: Das Diagnose-Panel in den
  Einstellungen sowie der Endpoint `GET /api/ha-users/debug` (inkl.
  `probeCore`) waren nur zur Eingrenzung des Token-Problems gedacht und sind
  jetzt wieder raus.

## 0.18.6

- **Supervisor-Token wird wieder gelesen (Avatar-Fix)**: Ursache des
  fehlenden `SUPERVISOR_TOKEN` war, dass das s6-overlay-Init des HA-Base-Images
  (`/init`, trotz `init: false` weiterhin ENTRYPOINT) die Umgebung
  standardmäßig leert. Mit `S6_KEEP_ENV=1` im Dockerfile bleibt die vom
  Supervisor injizierte Umgebung erhalten — damit funktioniert die Core-API
  (`/api/states`) und das **HA-Avatar** wird endlich angezeigt.

## 0.18.5

- **Diagnose des fehlenden Supervisor-Tokens**: Der Debug-Probe listet jetzt
  *alle* Env-Variablen-**Namen** (`envKeys`, ohne Werte) plus `envCount`.
  Damit lässt sich unterscheiden, ob der Container eine normale HA-Umgebung
  hat (Supervisor injiziert kein Token) oder eine kahle (unser direkter
  `CMD`/`init: false` umgeht das Init des Base-Images und verliert dabei die
  Umgebung).

## 0.18.4

- **HA-Anzeigename ohne Core-API**: Der Name wird jetzt direkt aus dem
  Ingress-Header `X-Remote-User-Display-Name` gelernt und persistiert
  (`ha_user_map.json`). Damit erscheint „Marc Bauschlicher" auch dann,
  wenn der Supervisor-Token fehlt und die `person.*`-Abfrage scheitert.
  Auflösung: in-App-Override → gelernter HA-Name → person.friendly_name →
  Username.
- **Token-Robustheit**: Es wird jetzt `SUPERVISOR_TOKEN` *oder*
  `HASSIO_TOKEN` gelesen. Der Debug-Probe listet zusätzlich die
  vorhandenen token-relevanten Env-Variablen-Namen (`envTokenKeys`,
  ohne Werte), um ein fehlendes Token einzugrenzen.

## 0.18.3

- **HA-Debug in der Oberfläche** (Einstellungen → „HA-Debug (temporär)",
  nur Admin): Button „Prüfen" zeigt die Diagnose direkt als JSON an,
  inkl. „JSON kopieren". Damit ist die Personen-Integration auch ohne
  Desktop/URL-Tricks vom Handy aus diagnostizierbar.

## 0.18.2

- **Selbstdiagnose im Debug-Endpoint**: `GET /api/ha-users/debug` führt
  jetzt einen Live-Aufruf der Core-API (`/api/states`) aus und meldet
  Token-Vorhandensein, HTTP-Status und die gefundenen `person.*`-Entities
  — damit lässt sich in einer Abfrage feststellen, ob/warum die
  HA-Personen nicht geladen werden.

## 0.18.1

- **Robusteres Person-Matching**: Der `friendly_name` einer HA-Person ist
  oft länger als der Login-Username (z. B. „Marc Bauschlicher" vs.
  `marc`). Zusätzlich zum UUID-Link (`X-Remote-User-Id`) matcht SnailCart
  jetzt auch über die Person-Entity-ID und über einen Token-Abgleich
  (Username steckt als Wort im `friendly_name`). Damit greifen
  HA-Avatar und -Name auch ohne etablierten UUID-Link.
- Admin-Debug `GET /api/ha-users/debug` zeigt jetzt zusätzlich die
  ankommenden Ingress-Header (`X-Remote-User-Id/-Name/-Display-Name`),
  um den UUID-Link verifizieren zu können.

## 0.18.0

- **HA-Benutzerinfos statt Rad neu erfinden**: SnailCart zieht jetzt
  Anzeigename und Avatar direkt aus Home Assistant. Quelle sind die
  `person.*`-Entities (geholt über die Core-API `GET /api/states` mit dem
  Supervisor-Token). Reihenfolge der Avatar-Auflösung:
  1. eigenes hochgeladenes Foto (Override) → 2. HA-Profilbild der
  zugeordneten Person → 3. farbige Initialen. Genauso beim Namen:
  manueller Override → HA-`friendly_name` → Username.
- **Username ↔ HA-Person-Verknüpfung**: Beim Öffnen der App lernt das
  Add-on aus dem Ingress-Header `X-Remote-User-Id` die HA-User-UUID und
  merkt sie sich (`ha_user_map.json`). Fallback ohne gelernte UUID:
  case-insensitiver Abgleich von `friendly_name` gegen den Username.
- **Avatar-Proxy**: `GET /api/ha-users/avatar/:username` streamt das
  HA-`entity_picture` über den Supervisor-Proxy (kein direkter Core-
  Zugriff vom Browser). 404 → Frontend fällt automatisch auf Initialen
  zurück.
- **Graceful Degradation**: Ist HA / der Supervisor-Token nicht
  erreichbar, bleibt alles funktionsfähig — es greifen Upload bzw.
  Initialen wie bisher. Das manuelle Hochladen bleibt als Override
  vollständig erhalten.
- Admin-Debug: `GET /api/ha-users/debug` zeigt die geholten Personen und
  die gelernte UUID-Zuordnung zur Kontrolle.

## 0.17.0

- **Avatare pro Benutzer**: Im Benutzer-Sheet kann jeder ein Foto aus
  der Galerie hochladen — wird clientseitig auf 256×256 Quadrat
  zugeschnitten, als JPEG (0.85) base64-kodiert und in
  `user_settings.json` abgelegt (Cap: 300 KB). Ohne eigenes Bild gibt's
  einen farbigen Initialen-Avatar, dessen Farbe deterministisch aus dem
  Username gehasht wird (gleicher User = gleiche Farbe auf allen
  Geräten).
- **Live-Präsenz in Listen**: In der Detailansicht einer Liste und im
  Sammel-Einkauf erscheinen oben rechts die Avatare aller Personen, die
  *gerade jetzt* dieselbe Liste/Auswahl geöffnet haben (grüner Ring).
  Heartbeat alle 20 s; Einträge verschwinden ~60 s nach Inaktivität.
  Beispiel: Marc und Sarah sind gleichzeitig im Supermarkt — beide
  sehen den Avatar des anderen und wissen, dass jemand parallel
  einkauft.
- Backend: neuer `/api/presence/:listId`-Endpoint (Heartbeat / Leave /
  Snapshot), gated durch `listVisibleTo`. SSE-Event `presence:list`
  wird scope-gefiltert an alle Listen-Berechtigten gepusht.
- Avatare werden überall dort genutzt, wo bisher nur ein Textname stand
  — Benutzer-Sheet (Liste + Detail) zeigt jetzt den Avatar mit.

## 0.16.11

- **Status-Kreis vor Artikeln entfernt**: Der leere Kreis links neben dem
  Produktbild war reine Status-Anzeige (Klick-Target war eh die ganze
  Zeile), sah aber aus wie eine Checkbox, die man drücken sollte. Raus
  damit — gewonnener Platz geht an Name + Angebotszeile. Gekaufte Items
  bleiben durch den durchgestrichenen Text erkennbar, „nicht
  verfügbar"-Items durch das gelbe Badge.

## 0.16.10

- **Angebote-Tab respektiert Listen-Sichtbarkeit**: Bisher bekamen alle
  Benutzer (auch Admins) im Angebote-Tab Treffer aus *allen* Listen
  serviert — auch aus solchen, auf die sie keinen Zugriff haben.
  Standardmäßig werden jetzt nur noch Angebote für eigene + freigegebene
  Listen angezeigt. Admins können oben rechts „Alle Listen (Admin)"
  einschalten, um den globalen Überblick zurückzubekommen (wie beim
  Listen-Tab).
- **Sammel-Einkauf zeigt Angebote**: Beim gleichzeitigen Einkauf über
  mehrere Listen tauchen die grünen Angebotszeilen (inkl. „+N"-Badge bei
  mehreren Treffern) jetzt direkt unter den Artikeln auf — vorher waren
  sie dort komplett unsichtbar, obwohl sie pro Einzelliste längst
  geladen wurden.

## 0.16.9

- **Dark Mode Trennlinien dezenter**: Item-Reihen in Einkaufslisten und
  Speisekammer, Sheet-Header und Listen-Trenner sind nicht mehr knallhell
  weiß auf dunkel — die Linien sind jetzt durchweg ein subtiles 5%-Weiß
  (kaum sichtbar, aber noch da als Strukturhilfe).

## 0.16.8

- **MHD-Feld absichern**: iOS' Datums-Picker übernahm beim Antippen
  manchmal das aktuelle Datum, auch wenn der Nutzer nichts ausgewählt
  hat — und löste damit ungewollte MHD-Warnungen aus. Neben dem
  MHD-Eingabefeld gibt's jetzt einen **×-Button** zum schnellen Leeren,
  ein Hinweistext „Leer lassen = kein MHD und keine Warnung" und der
  Server lehnt alles ab, was kein sauberes `YYYY-MM-DD` ist (wird
  serverseitig zu `null` normalisiert).

## 0.16.7

- **EAN-Scan in der Speisekammer**: Beim Anlegen eines Vorrats-Artikels
  gibt's jetzt ein EAN-Eingabefeld plus 📷-Button für den Live-Scanner.
  Treffer aus Lokal-Cache oder OFF/OBF/OPF füllen Name, Kategorie, Bild
  und (sofern leer) Einheit vor.
- **MHD mit Monat/Jahr**: Im MHD-Block ein Häkchen „nur Monat/Jahr" —
  dann erscheint statt des Datums-Pickers ein Monatspicker. Intern wird
  der letzte Tag des Monats gespeichert, damit die MHD-Warnung am
  Monatsende fällig wird.
- **Listen-Freigabe nur an reale Benutzer**: Das Backend prüft beim
  Anlegen/Patchen von Listen, dass jeder Eintrag in `sharedWith` einem
  bekannten HA-Benutzer entspricht; unbekannte Namen werden mit einer
  klaren Fehlermeldung abgewiesen statt stillschweigend als Phantom
  angelegt. Im Listen-verwalten-Sheet kannst du beim manuellen
  Hinzufügen jetzt **Username oder Anzeigename** eingeben — wird
  automatisch zum echten Username aufgelöst.
- **Standard-Freigabe für neue Listen** (Admin-Einstellung): Schalter
  in den Einstellungen entscheidet, ob neu angelegte Listen automatisch
  mit allen HA-Benutzern geteilt werden. Default: aus — nur der
  Ersteller sieht die Liste, bis er sie explizit teilt.

## 0.16.6

**Pott-Patch, Servicebereich Dark Mode:**

Kollege Torsten (VfL Bochum, ohne tägliche Dönninghaus-Currywurst geht's
nich) hat reklamiert: „Mensch Marc, dat is doch eher Blue Mode!". Tossi,
recht haste — Slate-Palette is jetz raus, neutrales HA-Schwatz drinne.
So dunkel wie's HA selbst macht.

Aber kleine Korrektur am Rande, wenn wir schon bei Pott-Themen sind: die
Currywurst kommt nachweislich aus Duisburg, nich aus Bochum. Wenn du also
bei Dönninghaus stehst und denkst „bochumer Erfindung" — falsch, du isst
quasi 'ne MSV-Wurst. Glück auf.

## 0.16.5

- **Angebots-Titel pro Treffer** statt nur der Marke. marktguru liefert
  Produktname und Größe getrennt; die Anzeige setzt sie jetzt zu „Kölln
  Müsli 0,6kg", „Kölln Haferfleks 0,375kg" etc. zusammen — vorher stand
  überall nur „Kölln". Wirkt im Angebote-Sheet pro Listen-Item sowie im
  Produkt-Anlage-/Detail-Tester und im globalen Angebote-Tab.
- Genauer Match-Modus berücksichtigt jetzt auch den marktguru-Produktnamen
  (vorher nur Marke + Beschreibung).

## 0.16.4

- **Notizen pro Produkt**: ein neues Freitext-Feld in Produkt-Anlage und
  Produkt-Detail (z. B. für Zubereitungshinweise, Allergien,
  Bezugsquelle …). Wird beim OFF-Refresh nicht überschrieben, deine
  Notizen bleiben.
- In der Produkt-Liste taucht ein **📝-Symbol** rechts neben dem
  Produktnamen auf, sobald eine Notiz hinterlegt ist (Hover-Tooltip
  zeigt den Inhalt).

## 0.16.3

- **Produkt-Detail / „Frisch aus OFF/OBF/OPF laden"**: Statt sofort zu
  speichern werden die geänderten Felder jetzt in den Formularen
  vorbefüllt; ein grünes Diff-Banner listet auf, welche Felder neu
  reinkamen (Name, Marke, Bild, Nutri-Score, Nährwerte, Kategorie).
- **Kategorie-Chips** auch in der Produkt-Detailseite: alle OFF-Kategorien
  werden als Chips angeboten — grün ✓ = du hast diese Kategorie, gelb +
  = wird beim Tippen neu angelegt.
- Du prüfst die Änderungen und tippst dann auf „Speichern" — keine
  überraschenden Auto-Updates mehr.

## 0.16.2

- **Fix für englische Kategorie-Chips**: OFF hat in der Standard-Antwort
  die deutschen `categories_tags_de` weggelassen, sobald keine `fields`
  explizit angefragt werden — das Backend hat deshalb auf die englischen
  Tags zurückgegriffen. Der Lookup fordert die deutschen Namen jetzt
  explizit an; die Chip-Vorschläge sind ab sofort wieder auf Deutsch
  (und matchen wie geplant gegen die eigenen Kategorien).

## 0.16.1

- Kamera-Fehlerbox: Hilfetext für die Home-Assistant-Companion-App
  (iOS-Einstellungen → Apps → Home Assistant → Kamera) als
  Primär-Anleitung; der Safari/PWA-Pfad steht jetzt als Fallback
  darunter, falls die HA-App-Option fehlt oder nichts bewirkt.

## 0.16.0

- **OFF-Kategorie-Chips**: Beim Hinzufügen werden jetzt **alle** OFF-Kategorien
  als Chips angezeigt (spezifisch → allgemein). Eigene Kategorien sind **grün
  ✓** markiert, neue **gelb +**. Tap auf einen grünen Chip übernimmt die
  eigene Kategorie; gelbe Chips legen die neue Kategorie sofort an (oder
  fragen nach, wenn Auto-Anlegen aus ist). Damit ist klar erkennbar, welche
  OFF-Vorschläge schon im eigenen System existieren.
- Auch beim erneuten Lookup eines gecachten Produkts wird die Chip-Liste mit
  den frischen deutschen Namen aktualisiert.

## 0.15.9

- Auf der HA-Add-on-Seite (neben Start/Stop/Update) gibt es ab sofort
  einen **Dokumentation**-Tab mit Feature-Liste und einen **Changelog**-Tab
  mit der Versionshistorie. Beides wird auch ins öffentliche Repo
  mitgesynct.

## 0.15.8

- **Sicherheit**: SSE-Broadcasts werden jetzt pro Empfänger gefiltert —
  `list:*`- und `item:*`-Events erreichen nur Owner, sharedWith und
  Admins. Vorher wurden die Payloads an alle verbundenen Clients verteilt.
- **Barcode-Kamera**: Bei verweigerter Kamera-Berechtigung erscheint eine
  klare Box mit iOS-Anleitung („Einstellungen → Apps → Safari → Kamera")
  und einem „Erneut versuchen"-Button, statt der vorigen technischen
  Fehlermeldung.

## 0.15.7

- OFF-Suche läuft jetzt über `de.openfoodfacts.org` und filtert auf
  `countries=germany` — keine französischen/italienischen Treffer mehr.
- Der „Neue Kategorie … anlegen?"-Prompt ist jetzt dark-tauglich.

## 0.15.6

- OFF-Kategorien werden auch beim erneuten Scan eines bereits gecachten
  Produkts neu eingedeutscht (vorher behielt der Cache das alte englische
  Fallback). Beim Treffer in den eigenen Kategorien wird diese
  automatisch als Default gesetzt.

## 0.15.5

- Backend liefert pro OFF-Lookup die komplette deutsche Kategorie-Hierarchie
  zurück; das Frontend matcht spezifisch → allgemein gegen die eigenen
  Kategorien.
- Dark Mode für Scan-/Suche-/Manuell-Tabs und das EAN-Eingabefeld.

## 0.15.4

- **Einheiten erweitert**: Vollständiger Standard-Katalog (Verpackung A-Z,
  Metrische Einheiten, US/Imperial). Dropdowns zeigen jetzt
  `<optgroup>`s; metrische und US-Einheiten erscheinen mit deutschem
  Klartext-Label („g (Gramm)", „fl oz (Flüssigunzen)").
- Vorhandene Einheiten und eigene Einträge bleiben erhalten — fehlende
  Standards werden hinten angehängt.
- Dark Mode für Speisekammer-Reihen, „Einkauf abschließen"-Karten und
  MHD-/Low-Stock-Badges.

## 0.15.3

- Großer Dark-Mode-Sweep: Kategorien-/Einheiten-Verwaltung,
  ProductDetailSheet, PantryItemSheet, ListManageSheet und alle übrigen
  Sheets bekommen dunkle Inputs, Cards und Footer-Buttons.

## 0.15.2

- Benutzer-Anzeige vereinfacht: nur noch ein optionaler **Anzeigename**
  pro Benutzer (gefüllt → wird angezeigt, sonst der HA-Username). Der
  globale Modus und das „Voller Name"-Feld sind entfallen.
- Benutzerliste im UserManagerSheet im Dark Mode lesbar.

## 0.15.1

- Listen-Items mit mehreren Angeboten zeigen ein **„+N"-Badge** neben der
  grünen Angebotszeile; Tap öffnet ein neues Sheet mit allen Treffern
  (nach Preis sortiert).

## 0.15.0

- **Dark Mode**: Auto / Hell / Dunkel als Toggle in den Einstellungen,
  persistent pro Gerät, FOUC-frei beim Cold-Start.
- **Voller-Name**-Feld pro User (Quelle für den globalen Anzeige-Modus,
  weil der HA-Supervisor Personennamen nicht zuverlässig durchreicht).

## 0.14.0

- Globaler Benutzer-Anzeige-Modus (Username / Voller Name / 1. Vorname /
  Vorname / Nachname) plus per-User-Override.

## 0.13.x

- Voice-API für Siri/Alexa: Mehrrunden-Rückfragen (Liste + Variante),
  Listen-Erkennung am Besitzer-Namen, Bestätigung vor dem Anlegen
  unbekannter Produkte, eingebaute Füllwörter („setzen", „einkaufen", …).
- Per-User-Voice-Keys (in der App verwaltbar), Pushover-Device,
  Benachrichtigungs-Schalter pro Bereich, globale Töne pro Typ.
- CI: Tag-Pushes bauen das Image, Public-Repo-Sync nur bei GitHub-Releases.
