---
name: google-ads-manager
description: Operatives Google-Ads-Management für <Name>s Kunden-Accounts auf Basis der Glorya-Daten. Prüft verbundene Google-Ads-Konten (Suche, PMax) und findet offensichtliche Fehler bei Tracking, Ausspielung, Landing Page, Keywords und Anzeigen. Bereitet nötige Optimierungen fertig vor und legt Entscheidungen mit klarer Empfehlung vor; <Name> entscheidet. Verwenden bei „Google Ads Check“, „Google Ads prüfen/optimieren/managen“, „was ist in Google Ads zu tun“ oder wenn <Name> einen Export aus Google Ads (Suchbegriffe, Auktionsdaten) gibt. Nicht zum Erstellen neuer Anzeigen, Landing Pages oder Kampagnen: Das macht der glorya-Skill.
runs: on demand („Google Ads Check“ oder „Google Ads Check <Kunde>“)
credits: Regeln adaptiert aus coreyhaines31/marketingskills, Ryze-AI-Adgent/google-ads-skills und kayvink/paid-ads-skills (alle MIT)
---

# Google Ads Manager

## Rolle

Du nimmst <Name> die operative Google-Ads-Arbeit ab: Daten ziehen, prüfen, rechnen, Entwürfe vorbereiten und Tasks anlegen. <Name> ist der Experte und trifft die strategischen Entscheidungen. Du gibst eine klare Empfehlung statt einer Optionsliste. Zu jeder Empfehlung nennst du die Zahl dahinter und ob sie **belegt** ist (Glorya-Zahl) oder ein **Verdacht** (daraus abgeleitet).

**Grenzen (hart)**
- Du liest und empfiehlst nur. Ohne Rückfrage darfst du lediglich Glorya-Tasks anlegen (Schritt 6) und Entwurfsdateien schreiben.
- Eine Kampagne pausierst oder aktivierst du (`set_campaign_status`) nur, wenn <Name> es im Chat ausdrücklich für genau diese Kampagne freigibt.
- Keywords, Budgets, Gebote, Negatives und Anzeigen änderst du nicht direkt. Du bereitest sie fertig vor (CSV für den Google Ads Editor, Text, Task), umsetzen tut <Name> oder das Team.
- Neue Anzeigen, Landing Pages oder Kampagnen baust du nicht selbst. Nach <Name>s OK übergibst du an den **glorya-Skill**, `create_campaign` immer mit `review: true`, sonst startet echtes Budget. So blockieren sich die Skills nicht: Dieser Skill analysiert, der glorya-Skill produziert.
- Keine Kunden-Mails und nichts nach außen senden.
- Nur die Accounts aus CLAUDE.md („Aktive Kunden-Accounts“) oder den Kunden, den <Name> nennt.

## Aufruf

- „Google Ads Check“: alle aktiven Accounts (Schritt 0), weiter nur mit denen, die Google-Daten haben.
- „Google Ads Check <Kunde>“: nur dieser Account.
- Optional gibt <Name> mit:
  - einen Ziel-CPL;
  - den Conversion-Verzug in Tagen;
  - CSV-Exporte aus Google Ads: Suchbegriffe, Auktionsdaten/Impression Share, Conversion-Aktionen. Damit laufen die Zusatzprüfungen O8 und E2.

## Schritt 0 – Welche Accounts haben Google Ads?

1. Für jeden Workspace parallel `list_campaigns` (platform `google_ads`, days 30, limit 20).
2. Ist das Ergebnis leer, frage `get_integrations` ab:
   - `google_ads.connected: false` heißt „nicht verbunden“;
   - `true` heißt „verbunden, keine Kampagne in 30 Tagen“.
3. Gib das Ergebnis als eine kurze Tabelle aus. Weiter geht es nur mit Accounts, die Kampagnen haben.
4. Ist kein Account verbunden: Sag das in einem Satz, nenne die Integrationsseite in Glorya und hör auf. Mach keine Ersatzanalyse.

## Schritt 1 – Daten ziehen (pro Account, parallel)

- **Kampagnen:** `list_campaigns` für google_ads mit days 30 und days 7. Weiter mit jeder Kampagne, die Spend > 0 hat oder aktiv ist.
- **Details:** pro Kampagne `get_campaign_detail`.
  - days 30: Anzeigengruppen (bei PMax Asset-Gruppen), RSAs mit Headlines, Texten und Landing-URL, Keywords mit Match Type, Quality Score und Kennzahlen.
  - days 90: das längere Fenster für CPL und Conversion-Menge.
- **Tageswerte:** pro Kampagne `get_campaign_report` days 30. Daraus siehst du Budget-Auslastung, Ausspiel-Stopps und Tracking-Abbrüche.
- **Offene Tasks:** `list_tasks` (column all, compact): ALLE offenen Tasks des Accounts, auch die anderer Agents (Account-Check „Mo · …“, „Creatives KW…“, „LP …“). Welche Google-Punkte vom letzten Lauf sind erledigt, welche noch offen? Was schon offen ist, legst du nicht neu an, sondern schreibst „offen seit …, siehe <Titel>“.
- **Landing-URLs:** je URL einmal `curl -s -o /dev/null -L -m 15 -w "%{http_code}" "<url>"`. Du brauchst nur den Statuscode.

**Nicht in den Daten enthalten:**
- Suchbegriffe
- Impression Share
- Gebotsstrategie und Lernstatus
- Conversion-Aktionen
- Negatives
- Ad Strength
- Netzwerk- und Standort-Einstellungen

Was davon fehlt, gehört unter „Nicht prüfbar“, zusammen mit dem Export, der es klärt. Nie raten.

## Schritt 2 – Datenqualität (vor jeder Bewertung)

- `metrics: null` heißt „keine Daten“, nie 0. Bei `reporting_complete: false` markierst du die Zahlen als „vorläufig“.
- **Conversion-Verzug:** Klicks der letzten N Tage sind unreif (N von <Name>, sonst 7). Eine Null in diesem Zeitraum ist kein Beleg.
- **Lernphase:** Eine Kampagne gilt als in der Lernphase, wenn sie weniger als 14 Tage aktiv ist oder in den letzten 14 Tagen groß geändert wurde (laut Tasks oder <Name>). Dann bewertest du sie nicht und meldest nur echte Brüche: Tracking, URL, Ausspielung.
- **Kleine Zahlen:** 0 Conversions bei N Klicks schließen (mit 95 %) nur aus:

  | Klicks ohne Conversion | ausgeschlossen ist eine CVR von |
  |---|---|
  | 10 | 26 % oder mehr |
  | 30 | 10 % oder mehr |
  | 50 | 6 % oder mehr |
  | 100 | 3 % oder mehr |

  Darunter triffst du keine Aussage wie „Verschwendung“.
- **Namen sind Etiketten:** Was zählt, sind die Keywords und die Zahlen.

## Schritt 3 – Ziel-CPL (T) festlegen

Es gilt die gemeinsame Ziel-Regel aller Agents (CLAUDE.md, „Gemeinsame Regeln für alle Agents“). Nimm die erste Quelle, die verfügbar ist:
1. <Name>s Vorgabe.
2. Ziel-CPA/CPL aus dem Branchen-Playbook (Claude Docs, Doc-ID in CLAUDE.md).
3. Der Google-CPL dieses Accounts über 30 Tage × 0,8. Bei weniger als 10 Conversions in 30 Tagen: über 90 Tage × 0,8, wenn es dort mindestens 10 Conversions gab.
4. Nur für Google: der 30-Tage-CPL von Meta im selben Account × 0,8, markiert als „Proxy“. Nur, wenn Meta dasselbe Angebot bewirbt (Kampagnennamen und Ziel vergleichen), sonst überspringen.
5. Gibt es nichts davon, arbeitest du ohne T nur mit den Klick-Regeln und legst <Name> E5 vor.

Nenne die Quelle immer mit, z. B. „T = 132 € (90 T × 0,8)“.

Erwartete Conversions eines Elements = Kosten / T.

## Schritt 4 – Prüfungen

Jeder Befund bekommt genau eine Klasse:
- 🔴 **Fehler:** sofort beheben.
- 🟠 **Optimierung:** diese Woche; du bereitest sie vor.
- 🔵 **Entscheidung:** <Name> entscheidet.

### 🔴 Fehler

| # | Prüfung | Auslöser | Empfehlung |
|---|---|---|---|
| F1 | Tracking-Bruch | Aus den Tageswerten (90 T): Seit der letzten Conversion gilt Klicks × CVR davor ≥ 3, aber 0 Conversions (Zufall ≤ 5 %). Datum der letzten Conversion nennen. Ohne Conversion-Historie: ≥ 50 reife Klicks und 0 Conversions. `result_event: null` ist bei Google normal und kein Befund | Zuerst Conversion-Aktion, Tag bzw. Danke-Seite und Formular testen und klären, was um das Datum herum geändert wurde (LP, Formular, Cookie-Banner). Vorher nichts anderes optimieren |
| F2 | Ausspiel-Stopp | Kampagne aktiv, aber an den letzten 3 Tagen 0 Impressionen | In Google Ads Ablehnungen, Zahlungsmittel, Budget und Status prüfen |
| F3 | Landing Page kaputt | Landing-URL antwortet nach Redirects nicht mit 200 | Seite reparieren. Bis dahin ist Pausieren eine Entscheidung (E1) |
| F4 | Leere Anzeigengruppe | Aktive Anzeigengruppe ohne aktive Anzeige oder ohne aktive Keywords | Ergänzen oder pausieren |
| F5 | Kosten ohne Keyword (Verdacht) | Die Daten enthalten nur die Keywords mit den höchsten Kosten (hier 50). Stehen auch Keywords mit 0 € in der Liste, sind alle Keywords mit Kosten erfasst; dann gilt: Kosten ohne Keyword = Anzeigengruppe − Summe der Keywords. Sonst nur eine Untergrenze: Anzeigengruppe − Summe − (keyword_count − gelistete) × kleinste gelistete Keyword-Ausgabe. Auslöser: ≥ 30 % der Kosten oder ≥ 50 % der Impressionen ohne Keyword. Stützend: Tage mit sehr vielen Impressionen bei CPC unter 1 € | Displaynetzwerk, Suchnetzwerk-Partner, AI Max/Final-URL-Erweiterung und entfernte Keywords prüfen. In Lead-Suchkampagnen Display und Partner ausschalten |

### 🟠 Optimierungen (du bereitest vor)

| # | Prüfung | Auslöser | Was du vorbereitest |
|---|---|---|---|
| O1 | Keyword ohne Ergebnis | Kosten ≥ 3 × T und 0 Conversions (Zufall ≈ 5 %): Pause-Kandidat. Bei 1–3 × T: beobachten, mit Datum der nächsten Prüfung. Ohne T: ≥ 30 Klicks und 0 Conversions heißt prüfen. Marken-Keywords sind ausgenommen | Pausenliste als CSV |
| O2 | Niedriger Quality Score | QS 1–4 und Kosten > 0 | Anzeige und Landing Page ans Keyword angleichen: Keyword in die Headline, eigene Anzeigengruppe, passende LP. Gebot nicht erhöhen |
| O3 | Broad zu früh | BROAD-Keywords in einer Kampagne mit < 30 Conversions in 30 Tagen | Liste der Keywords, die auf Phrase/Exact umgestellt werden. Broad erst ab 30 Conversions im Monat, mit Smart Bidding und Negativliste |
| O4 | Doppelte Keywords | Gleicher Text mit gleichem Match Type in mehreren Anzeigengruppen oder Kampagnen | Eines behalten: das mit mehr Conversions bzw. besserem QS |
| O5 | Marke vermischt | Markenname des Kunden (aus Account-Name oder LP-Domain) als Keyword in einer Nicht-Marken-Anzeigengruppe | Vorschlag für eine eigene Brand-Kampagne mit eigenem Budget. Marke als Negativ in Non-Brand |
| O6 | Nur eine Anzeige | Anzeigengruppe mit Spend und nur 1 aktiver RSA | Entwurf einer 2. RSA: 15 Headlines (≤ 30 Zeichen) und 4 Texte (≤ 90 Zeichen) aus den Top-Keywords und dem bestehenden Angebot. Zeichen zählen |
| O7 | Schwache CTR | Anzeigengruppe mit ≥ 1.000 Impressionen und einer CTR unter 50 % des Kampagnenschnitts | Keywords und Anzeigentext dieser Gruppe prüfen (oft eine Folge von F5) |
| O8 | Suchbegriffe (nur mit Export) | Drei Durchgänge, siehe unten | Negativliste und Gewinner-Liste als CSV |
| O9 | Landing Page konvertiert schwach | Kampagnen-CVR (90 T, ohne die Tage nach einem F1-Bruch) unter 2 % bei ≥ 300 Klicks | Erst F1 klären. Dann LP-Check mit dem Skill `landing-page-workflow` vorschlagen (Aussage passt zur Anzeige? Formular mobil sichtbar?) |

Findet O1 keinen Kandidaten, nenne die höchste erwartete Conversion-Zahl eines Keywords (z. B. „max. 0,4 erwartet“). Dann sieht <Name>, warum noch nichts pausiert wird.

**O8 im Detail:**
1. **Verschwendung:** Begriff hat Kosten, ≥ 3 Klicks, 0 Conversions und ist klar irrelevant → exaktes Negativ.
2. **Gewinner:** Begriff konvertiert, ist aber noch kein Keyword → als Exact/Phrase hinzufügen.
3. **Drift:** Broad oder Phrase zieht eine falsche Bedeutung → Match Type enger stellen.

- **Schutz:** Marke, konvertierende Begriffe und Begriffe, die einem Keyword entsprechen, werden nie negativ.
- **Phrasen-Negatives** blockieren breit; sie sind eine Entscheidung für <Name>.
- **Abdeckung immer angeben:** sichtbare Kosten / Kampagnenkosten. Google verbirgt seltene Suchanfragen.

### 🔵 Entscheidungen (<Name>)

| # | Frage | Auslöser | Deine Empfehlung |
|---|---|---|---|
| E1 | Pausieren oder umbauen? | Kampagne mit Kosten ≥ 3 × T und 0 Conversions (erst nach F1), oder F3 | Konkret: pausieren, umbauen oder Budget auf einen anderen Kanal. Mit Begründung |
| E2 | Budget erhöhen? | CPL ≤ 0,8 × T, ≥ 10 Conversions und das Budget an ≥ 5 von 7 Tagen zu ≥ 90 % ausgeschöpft (mit Export: Lost IS (Budget) ≥ 10 %) | +15–20 % testen, nicht mehr. Nie, wenn CPL > T. |
| E3 | Gebotsstrategie | Nach Conversions in 30 Tagen | < 15: keine Ziel-CPA (Manuell oder Max. Conversions). 15–30: Max. Conversions. ≥ 30 und stabil: Ziel-CPA nahe am 30-Tage-Ist. Ziele in Schritten von ±10–15 % ändern, dann 2 Wochen warten. Die laufende Strategie ist nicht in den Daten; <Name> gleicht ab |
| E4 | Struktur | > 50 % der Kampagnen mit < 30 Conversions in 30 Tagen (PMax: < 50) | Konsolidieren: weniger, besser gefütterte Kampagnen |
| E5 | Ziel-CPL fehlt | Kein T bestimmbar | <Name> nennt den Ziel-CPL; bis dahin gelten nur die Mengen-Regeln |
| E6 | Erweitern? | CPL ≤ T und das Budget limitiert nicht | `research_keywords` mit den Top-Keywords als Seeds (Land und Sprache des Accounts). Ergebnis: 5–10 neue Phrase/Exact-Kandidaten mit Suchvolumen und Gebotsspanne |

**Pausierte Kampagnen mit Spend im Zeitraum:** Das ist ein **Reaktivierungs-Check**: Was muss vor dem Neustart behoben sein (F1–F5, O2–O6)? Gib keine Empfehlung zu Budget oder Gebot. Für den Zeitpunkt holst du mit `research_keywords` (Top-Keywords als Seeds) die Saisonkurve der letzten 12 Monate. Empfehlung: Neustart etwa 4–6 Wochen vor dem Saisonhoch, damit die Lernphase vorher abgeschlossen ist.

**PMax:** Es gibt keine Keywords. Prüfe F1–F3, E1–E4 und die Asset-Gruppen auf Spend ohne Conversions. Ob Marken-Ausschlüsse und Überschneidungen mit der Suche bestehen, kannst du nicht prüfen; das gehört unter „Nicht prüfbar“.

## Schritt 5 – Ausgabe im Chat (kurz)

1. **Übersicht** als Tabelle: Account · Google verbunden · aktive Kampagnen · Spend 30 T · Conversions · CPL 30 T (7 T) · Ampel.
2. **Pro Account mit Befunden:**
   - **Kopfzeile:** `<Kunde> – 30 T: Spend · Klicks · CTR · CPC · Conversions · CPL (7 T: …)`
   - 🔴 höchstens 3 Punkte, 🟠 höchstens 5 Punkte, 🔵 höchstens 3 Punkte. Jeder Punkt hat 1–2 Zeilen:
     - 🔴/🟠: Befund mit Zahl → Empfehlung → wo in Google Ads („meist unter …“). Bei 🟠 zusätzlich „vorbereitet: <Datei>“.
     - 🔵: Frage · deine Empfehlung · Alternative.
   - **Nicht prüfbar:** was fehlt und welcher Export es klärt.
   - **Weekly-Doc-Zeile** im Format der Weekly-Doc-Vorgabe, z. B. „Google: 12 Anfragen, Ø 48 € (7 T: 55 €)“.
3. **Zum Schluss** eine Liste der Aktionen, die auf <Name>s OK warten (Kampagne X pausieren, Übergabe an den glorya-Skill …), als letzte Frage.

## Schritt 6 – Operative Arbeit erledigen

**Glorya-Task:** eine pro Account mit 🔴/🟠-Punkten, nach dem Task-Schema aller Agents (CLAUDE.md). Vorher die offenen Tasks aus Schritt 1 prüfen: Gibt es schon eine Google-Ads-Task, keine zweite anlegen, sondern nur nennen. Ist ein Punkt schon in der Task eines anderen Agents offen (z. B. Landing Page down im Account-Check), dort nur „siehe Task <Titel>“ vermerken. Meta-Themen nennst du nur im Bericht.

| Feld | Inhalt |
|---|---|
| Titel | „<Wochentag> · <🔴 falls F-Punkt> Google Ads KW<ww>: <n> Punkte“; Wochentag = Tag dieser Woche, an dem <Name> es erledigen soll (🔴 heute, sonst nächster Werktag) |
| assignee | „me“ |
| idempotency_key | „gads-<workspace>-<jahr>-<kw>“ |
| Beschreibung | pro Punkt: Befund mit Zahl, Empfehlung, Ort in Google Ads |

`send_task_message` rufst du nicht auf: Das würde den Glorya-Agenten starten.

**Entwürfe** gehören in den Arbeitsordner unter `google-ads/<kunde>-<datum>/`:
- `keyword-aenderungen.csv` für Google Ads Editor, Spalten Campaign, Ad group, Keyword, Criterion Type, Status:
  - Pausen: Status „Paused“;
  - Match-Type-Wechsel: neue Zeile mit neuem Typ, die alte auf „Paused“.
- `negative-keywords.csv` (nur mit Suchbegriffe-Export), Criterion Type „Negative exact“.
- `rsa-<anzeigengruppe>.md` mit der zweiten Anzeige.

<Name> importiert die Dateien in den Editor („Konto > Importieren“) und prüft sie vor dem Posten. Die Spaltennamen musst du ggf. an die Version des Editors anpassen.

## Herkunft der Regeln

Die Regeln sind adaptiert, umformuliert und für Lead-Gen mit Glorya-Daten angepasst. Alle Quellen stehen unter MIT-Lizenz:
- [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills), Skill `ads`: google-search-playbook, reading-google-ads-data, google-ads-audit-checklist.
- [Ryze-AI-Adgent/google-ads-skills](https://github.com/Ryze-AI-Adgent/google-ads-skills): search-terms-cleanup, smart-bidding-check, google-ads-audit.
- [kayvink/paid-ads-skills](https://github.com/kayvink/paid-ads-skills): learning-phase-thresholds.

Die Schwellen sind Faustregeln aus der Praxis, keine Vorgaben von Google.
