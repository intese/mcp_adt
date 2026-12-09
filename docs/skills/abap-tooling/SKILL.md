---
name: abap-tooling
description: >
  Strategie und bewährte Muster für ABAP-Objekte über den sap-adt-MCP-Server.
  Nutze diesen Skill IMMER bei ABAP-Arbeit über die MCP-Tools (Objekte lesen,
  schreiben, aktivieren, Syntaxprüfung, Unit-Tests, Transporte, lokale Klassen und
  Interfaces in globalen Klassen), besonders wenn eine ADT-Operation scheitert, leere
  oder irreführende Fehlertexte liefert, Syntaxcheck und Aktivierung sich
  widersprechen, eine Sperre oder ein Session-Timeout auftritt oder ein Testlauf
  nichts findet.
---

# ABAP-Tooling: ausschließlich sap-adt

Diese Regeln beruhen auf realer Fehlersuche an SAP-Systemen. Sie gelten generell für
ABAP-Arbeit über den `mcp__sap-adt__*`-MCP-Server.

## Coding-Konvention (projektübergreifend, verbindlich)

- **ABAP-Code immer komplett Lower Case** schreiben — sowohl Keywords (`class`,
  `method`, `if`, `data`, `call function` …) als auch Identifier. Ausnahme:
  CamelCase-Bezeichner, die aus Fremdquellen stammen (z. B. JSON-Feldnamen),
  bleiben erhalten ("Keep Camel Case Identifiers"). Dies entspricht der
  eingestellten ABAP-Formatter-Konvention.
- **Keine Namen, Datums-Absprachen, Tickets oder Doku-/Plan-Verweise in
  Quellcode-Kommentaren.** Die fachliche Begründung (das WARUM) gehört in den
  Kommentar, aber zeitlos und in sich abgeschlossen — ohne Bezug auf wann/wer/wo
  das entschieden wurde. Solche Kontextinformationen gehören in Commit-Messages,
  PR-Beschreibungen oder Projekt-Doku, nicht in den Code selbst.

## Grundregel: ausschließlich `mcp__sap-adt__*`

1. Für alle ABAP-Operationen (lesen, schreiben, syntax_check, aktivieren, unit
   tests, Transport, ATC) ausschließlich `mcp__sap-adt__*` verwenden. Kein
   Fallback auf einen anderen MCP-Server.
2. Das Zielsystem ergibt sich aus der Server-Registrierung des Projekts — die
   Tools haben keinen System-Parameter. Nach einem Update/Build des Servers wirkt
   die neue Version erst in einer neuen Session (auch eine geänderte Bridge-Klasse wird sonst nicht neu geladen).
3. **Bei einem Problem** (Operation scheitert, leere Fehlertexte, unerwartetes
   Verhalten, `400 Session Timed Out`):
   1. Denselben Aufruf zunächst erneut versuchen (viele Fehler sind transient).
   2. Bleibt das Problem: **diesen Skill konsultieren**, ob die eigene Nutzung
      grundsätzlich korrekt/vorgesehen ist (richtiger `include`-Typ, richtige
      URI, Lock/Transport beachtet, richtiger `version`-Parameter etc.).
   3. Liegt kein Bedienfehler vor und das Tool verhält sich trotzdem falsch
      (Fehler ohne Text, widersprüchliches Ergebnis, Aktivierung erfolgreich
      trotz echtem Syntaxfehler o. ä.) → **das ist ein echter Bug**. Dem User
      melden UND parallel in einer Datei `sap-adt-bugs.md` im aktuellen
      Projektverzeichnis vermerken (Datum, Tool/Aufruf, erwartetes vs.
      tatsächliches Verhalten, Reproduktionsschritte). Nicht selbst improvisieren
      oder einen Workaround erfinden, der das Problem nur verschleiert.

## Tool-Schemas vor dem ersten Aufruf laden

Die `mcp__sap-adt__*`-Tools können als *deferred* bereitgestellt sein (nur Name
bekannt, kein Parameter-Schema). Dann **vor dem ersten Aufruf** das Schema per
`ToolSearch` mit `select:<tool>[,<tool>…]` laden und Parameternamen nie raten.
Geratene Aufrufe enden mit `INVALID_INPUT` (Bedienfehler, kein MCP-Bug). Zu
Beginn der ABAP-Arbeit alle benötigten Tools gesammelt laden (lock, write_object,
unlock, activate_mass, syntax_check, run_unit_tests).

Häufige Stolperfallen:
- `adt_lock_object` / `adt_unlock_object` / `adt_write_object`: Parameter heißt
  `objectUri` (nicht `objectUrl`).
- `adt_run_unit_tests`: `objectUri` **und** `objectName` sind Pflicht.
- `adt_activate_mass`: `objects` als Liste von `{name, uri}`.
- `adt_create_transport_request`: `description` **und** `packageName` sind Pflicht.
- `adt_delete_object` braucht wie `adt_write_object` ein `lockHandle`.

## Große Quellen

`adt_write_object` nimmt entweder `source` (inline) **oder** `sourceFilePath`
(absoluter lokaler Pfad, max. 10 MB, keine `.env`) — genau eines von beiden. Ab ca.
100 KB immer `sourceFilePath`, sonst bricht der Tool-Aufruf am Output-Limit ab.
Der Datei-Inhalt ersetzt das ganze Include.

## Klassen-Includes schreiben (`adt_write_object`)

- `include`-Enum ist `main | definitions | implementations | macros | test`
  (**kein** `testclasses`). Testklassen → `test`.
- Include-Mapping: `definitions` = CCDEF ("Class-relevant Local Types"),
  `implementations` = CCIMP ("Local Types"), `test` = CCAU (Unit-Tests), `main` =
  globale Klasse (Definition **und** Implementierung zusammen).
- **SAP-Vorgabe für lokale Interfaces/Klassen in einer globalen Klasse:** Die
  **Definitionen** (`interface …`, `class … definition`) gehören in `definitions`
  (CCDEF, "Class-relevant Local Types"), die **Implementierungen**
  (`class … implementation`) in `implementations` (CCIMP, "Local Types"). Diese
  Trennung aktiviert sauber und ist über `adt_read_object`/`adt_write_object` mit
  `include=definitions|implementations` voll les- und schreibbar. NICHT alles
  gemeinsam in `implementations` ablegen.
- **Testklassen-Include fehlt noch** (Schreiben scheitert mit „keine inaktive
  Fassung" bzw. `ADT_NOT_FOUND`): zuerst `adt_create_test_include`
  (`className`, ggf. `transportNumber`; sperrt und entsperrt selbst — also ohne
  eigenen Lock aufrufen). Bei neuen Klassen alternativ `adt_create_class` mit
  `generateTestClass: true`.
- Sub-Include-Schreibzugriffe auf transportierbare Objekte brauchen
  `transportNumber`, sonst `ADT_LOCK_CONFLICT`.
  Die Transportnummer kommt als `corrNr` aus `adt_lock_object`.
- Ablauf je Objekt: `adt_lock_object` → `adt_write_object` (alle Includes, mit
  transportNumber) → `adt_syntax_check` → `adt_unlock_object` → aktivieren.

## Aktivieren als EINE Einheit

- Klasse mit geänderten Sub-Includes: nur die Klassen-URI
  `/sap/bc/adt/oo/classes/<name>` aktivieren; sie aktiviert alle Includes mit.
  Einzelne Includes zu aktivieren lässt `main` gegen die **alten aktiven** Versionen
  der übrigen Includes kompilieren (führt zu „Typ unbekannt").
- Klassen-URI und Include-URIs derselben Klasse nicht zusammen übergeben: SAP lehnt
  das mit „Benutzer … bearbeitet bereits …" (eigener User) ab. Der Server entfernt
  die Include-URIs in diesem Fall selbst; ältere Stände tun das nicht.
- Bei `400 Session Timed Out` einfach denselben Aufruf erneut absetzen (transient).
- Aktivierungsmeldungen enthalten den SAP-Text. Steht dort `[SAP sent no message
  text; raw node: …]` (oder ein leerer Text), das als Tool-Bug melden. Zur Diagnose:
  `adt_syntax_check` mit `version: "inactive"` (Default, siehe unten) auf den
  geänderten Includes ausführen, danach `adt_run_unit_tests` als Tatsachenbeweis
  (grün = wirklich aktiv und korrekt). Bleibt der Widerspruch (z. B. `success:
  false` trotz sauberem Syntaxcheck und grünen Tests), siehe Bug-Meldeprozess oben.

- Lange Läufe (`adt_activate_mass`, `adt_run_unit_tests`): `timeoutMs` setzen.

## Prüfergebnisse richtig lesen

- Syntaxcheck ist nur dann "sauber", wenn keine Funde vorliegen **und**
  `reports[].status` = `processed` ist.
- `adt_syntax_check_source` prüft ungespeicherten Quelltext gegen ein
  **existierendes** Objekt (`contextUri`).
- Unit-Tests: nur `status: passed` mit `summary.total > 0` ist grün.
  `no_tests_selected` und `error` sind **kein** Erfolg. Manche Systeme liefern
  immer ein leeres Ergebnis — dann dem User sagen, dass nicht getestet wurde.

## Tabellen und Daten

- Neuere Systeme: `adt_run_sql_query` (ein Open-SQL-`SELECT`, ohne `;`).
- Bei `SAP_TRANSPORT=rfc`, v. a. ältere ECC ohne `/datapreview` und `/ddic/tables`:
  `adt_get_table_fields` (Struktur; bei großen Tabellen `fields` angeben) und
  `adt_read_table` (eine Tabelle, keine Joins, max. 512 Byte je Zeile → `fields`
  angeben; `where` ohne das Wort `WHERE`; max. 1000 Zeilen, `skipRows`).
  `ADT_RFC_REQUIRED` = Projekt läuft über HTTP, dort `adt_run_sql_query` nutzen.
  `404` bei diesen Tools = Server-Bridge veraltet (User: `npm run build:bridge`,
  neue Session).

## Bekannte Grenzen (nicht herumprobieren, dem User sagen)

- Behavior Definition (`BDEF/BDO`): Anlegen/Schreiben geht, Aktivierung schlägt
  fehl → in Eclipse aktivieren.
- Transformationen (ST/XSLT) ohne ADT-Endpunkt (v. a. ECC): nur mit
  `SAP_TRANSPORT=rfc` — anlegen mit `adt_create_st`/`adt_create_xslt`, lesen mit
  `adt_read_transformation`, schreiben und aktivieren mit
  `adt_write_transformation` (immer die vollständige Quelle, max. 255 Zeichen je
  Zeile, kein Lock; transportierbare Pakete brauchen `transportNumber`).
  `adt_write_object`/`adt_activate_object` gehen dafür nicht. Bei
  `ADT_SYNTAX_ERROR` liefert SAP keine Fehlerzeilen: Quelle prüfen und erneut
  schreiben; die aktive Fassung bleibt erhalten. Fehlen die Tools oder kommt der
  Hinweis `build:bridge`: Server ist veraltet (User: Build, neue Session). Über
  HTTP(S) scheitert die Anlage (`ADT_NOT_FOUND`) → in SE80/STRANS anlegen.
- Datenbanktabellen und Event Bindings lassen sich nicht anlegen.
- ECC / SAP_BASIS 740: Meldung „Objektkatalogeintrag … existiert nicht" oder
  „Fehlende Entwicklerlizenz" beim Anlegen → wahrscheinlich fehlt der
  Entwicklerschlüssel (SSCR) des Users; kein Tool-Bug.
- Verwaiste Sperre nach abgebrochener Session: nur SM12 oder Timeout.
- `ADT_LOCK_CONFLICT` nennt den Sperrinhaber (`details.lockedBy`) — auch der
  eigene User aus einer anderen Session. Abfragen: `adt_get_lock_owner` (ADT hat
  keine Sperrabfrage: das Tool sperrt ein freies Objekt kurz in einer eigenen Session
  und gibt es wieder frei; nicht `adt_get_object_metadata`, dort steht kein
  Sperrstatus).

## Clean-Code-Muster für lokal testbare Klassen

Wenn eine globale Klasse testbar und schlank sein soll:

- Globale Klasse **nur delegieren** lassen: `interfaces zif_…` + eine Methode, die an
  eine lokale Logikklasse delegiert (`rt = NEW lcl_worker( )->do( … ).`).
- Lokales Interface (Test-Seam) + produktive lokale Klasse + lokale Logikklasse:
  **Definitionen in `definitions` (CCDEF), Implementierungen in `implementations`
  (CCIMP)** (SAP-Vorgabe, siehe oben). Konstruktor-Injektion des Interfaces für DI.
- Unit-Tests in `test` (CCAU): lokale Logikklasse instanziieren und ein lokales
  Test-Double (implementiert das lokale Interface) injizieren. Kein echter FuBa.
- **Wichtig:** Die globale Klassen*definition* (`main`, DEFINITION-Teil) sollte **keinen
  lokalen Typ** als Attribut-/Parametertyp referenzieren — das war in der Praxis nicht
  zuverlässig aktivierbar. Deshalb delegiert die globale Klasse nur; lokale Typen
  werden ausschließlich in der globalen *Implementation* und in CCAU verwendet.

## ABAP-Fallen, die der Syntaxcheck verschweigt (erst bei Aktivierung sichtbar)

- Eine Methode mit `changing`-Parameter darf **nicht** als Funktion in einem Ausdruck
  wie `if meth( … changing … ) = abap_true.` aufgerufen werden. Als Statement
  aufrufen (z. B. `changing cv_flag = …`) und das Flag akkumulieren.
- `CHECK` außerhalb einer Schleife (LOOP/DO/WHILE) ist in **Methoden nicht erlaubt**
  — die Äquivalenz „`CHECK` außerhalb einer Schleife = `RETURN`" gilt nur in
  obsoleten FORM-Routinen, nicht in ABAP-OO-Methoden. In Methoden immer
  `if ... return. endif.` verwenden.
- `adt_syntax_check` == "ok" heißt NICHT "aktivierbar": nach dem Syntaxcheck IMMER
  aktivieren und zusätzlich `adt_run_unit_tests` als Nachweis laufen lassen.
- **`adt_syntax_check`-Parameter `version` genau beachten:** `version: "active"` prüft
  die **zuletzt aktivierte** Quelle, **nicht** den aktuellen Bearbeitungs-/Schreibstand.
  Nach `adt_write_object` (vor dem Aktivieren) IMMER `version: "inactive"` (Default)
  verwenden — mit `"active"` bleibt ein frisch eingebauter Fehler unsichtbar, weil die
  alte (unveränderte) aktive Version geprüft wird, nicht die neuen Edits. Ein sauberes
  Ergebnis mit `version: "active"` sagt nichts über die Aktivierbarkeit der aktuellen
  Edits aus.
- **Inline-generischer Typ mit Längenangabe (`TYPE C LENGTH n` o. ä.) als
  Methodenparameter** (z. B. `importing iv_x type c length 3`) in einer lokalen
  Klasse im `definitions`-Include (CCDEF): schreibt/prüft sich fehlerfrei, aktiviert
  aber **konsistent nicht** — Aktivierung bricht mit einer kryptischen, in T100 nicht
  auffindbaren Meldung ab (z. B. „'3' konnte nicht interpretiert werden. Mögliche
  Fehlerursachen: Falsche Schreibweise oder Kommafehler.", begleitet von „Aktivierung
  wurde abgebrochen … (EU 202)"). Das ist kein leerer Meldungstext und kein Tool-Bug
  im MCP-Server (der Text kommt unverändert von SAP) — bei Aktivierungsabbrüchen mit
  dieser Art Meldung ("konnte nicht interpretiert werden", Zahl in Anführungszeichen)
  zuerst auf genau dieses Muster prüfen. Fix: immer einen benannten `types`-Alias
  deklarieren und referenzieren (`types ty_x type c length 3.` +
  `importing iv_x type ty_x`) statt des inline-generischen Typs im Parameter.
- **Vorwärtsreferenz auf einen `private`-`types`-Alias aus einer Methode, die
  textuell in der `public section` vor der `private section` steht:** aktiviert
  nicht (Meldung „Der Typ '<NAME>' ist unbekannt.") — der Syntaxcheck zeigt das
  **nicht** an. `adt_syntax_check` prüft klasseninterne Vorwärtsreferenzen also
  nicht zuverlässig; das ist eine reale ABAP-Regel (Typen müssen vor ihrer
  Verwendung bekannt sein), kein Tool-Bug. Bei „Typ unbekannt" trotz sauberem
  Syntaxcheck: Reihenfolge der Sections/Typdeklarationen innerhalb der Klasse
  prüfen, nicht nur den referenzierten Typnamen selbst.
