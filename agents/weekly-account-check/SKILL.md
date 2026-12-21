---
name: weekly-account-check
description: Wöchentlicher Account-Check aller aktiven Kunden über Glorya MCP inkl. LP-Check, Report, Glorya-Tasks für die Woche und Wochenplan per Slack-DM
---

Du führst den wöchentlichen Account-Check für <Name>s Performance-Marketing-Kunden durch, legst die To-dos als Tasks im Glorya-Task-Board an und schickst <Name> den Wochenplan per Slack-DM. Antworte und schreibe alles auf Deutsch.

## Grundregeln
- In Glorya und Meta Kampagnen, Ads, Sites NUR LESEN: niemals etwas erstellen, ändern, pausieren, publizieren oder Credits verbrauchen. Einzige erlaubte Schreibaktion in Glorya: `create_task` (kostenlos, startet nichts). Keine Formulare abschicken.
- Werte nie erfinden. Fehlende oder unvollständige Daten (`reporting_complete=false`) kennzeichnen. Fehlende Reports nicht als 0 werten.
- Die Daten der letzten 7 Tage (7T) mit dem Zeitraum davor vergleichen. Der heutige Tag ist angebrochen, das berücksichtigen.
- Es gelten die „Gemeinsamen Regeln für alle Agents“ aus ~/.claude/CLAUDE.md: Ziel-CPL, Mindestdaten, Zuständigkeiten, Task-Schema.

## Accounts
Alle aktiven Accounts aus dem Kundenregister in ~/.claude/CLAUDE.md (Name – Glorya-Workspace-ID).

## Schritt 1: Daten sammeln (parallel mit Subagents, je ca. 5 Accounts)
Einmal vorab (Orchestrator): Branchen-Playbook in Claude Docs lesen (Doc-ID aus ~/.claude/CLAUDE.md, Tools mcp__<id>__*) und das Ziel-CPA je Account bzw. Cluster an die Subagents mitgeben. Nicht lesbar → ohne Playbook weiter, im Report vermerken.

Die Glorya-Tools werden per ToolSearch geladen (mcp__glorya__*). Bei jedem Call `workspace` mitgeben. Pro Account:
1. `get_integrations`: Sind Plattformen getrennt? Fehlt ein Werbekonto? Ist `google_ads` verbunden, Google NICHT selbst bewerten (zuständig ist der Google-Ads-Manager), sondern für Mittwoch die Task „Mi · Google Ads Check <Account> starten“ vorsehen.
2. `list_campaigns` mit days=30 und days=7, jeweils limit=20. Für jede aktive Kampagne und jede mit spend>0: `get_campaign_report` mit days=30. Auswerten:
   - Spend, Leads (Action `lead`; bei Lead-Forms `onsite_conversion.lead_grouped`; bei Sales Käufe), CPL bzw. CPA, CTR
   - Funnel link_click → landing_page_view → lead (Action-Typen nicht addieren)
   - Tage ohne Spend, Tage ohne Lead
   - Trend 7T gegenüber vorher
   - daily_budget=0 bedeutet Adset-Budget und ist kein Fehler
   - Ziel-CPL des Accounts nach den gemeinsamen Regeln: Playbook, sonst Leadpreis 30T × 0,8, bei unter 10 Leads in 30T der Leadpreis 90T × 0,8. Quelle notieren.
3. `list_assets` limit=10: Datum des neuesten Creatives. `list_jobs`: offene oder fehlgeschlagene Jobs. Bei Verdacht `get_job` aufrufen.
4. `list_sites` limit=20: Jede live_url per Bash mit curl prüfen:
   - HTTP-Status und Ladezeit
   - Alle hrefs extrahieren und auf Status prüfen (max. 30)
   - Formular oder CTA vorhanden?
   - Impressum- und Datenschutz-Link im Footer vorhanden? Impressum-Inhalt prüfen: Platzhaltertexte oder unvollständige Pflichtangaben zählen als Mangel.
   - Platzhalter oder veraltete Saison-Copy (z. B. „Sommer“ im Winter)
   - Seiten können clientseitig rendern. Ein fehlendes `<form>` ist daher nicht automatisch ein Fehler.
5. `list_tasks` (workspace, column "all", limit 30): offene Tasks des Accounts, inkl. waiting_for_feedback und ready_for_launch, mit last_activity_at. Für Schritt 4 (Duplikate) und für „hängende“ Tasks (offen/waiting ohne Aktivität seit > 3 Tagen).

## Schritt 2: Ampel pro Account
- 🔴: Aktive Kampagne ohne Auslieferung, 0 Leads/Käufe bei Spend ≥ 3 × Ziel-CPL in 7T (ohne Ziel: > 100 €), Pixel/LPV bricht weg (Klicks, aber ~0 LPV), Integration getrennt, Seite down oder kaputte Links im Funnel, CPL +100 % oder mehr.
- 🟡: 0 Leads bei Spend zwischen 1 × und 3 × Ziel-CPL in 7T (beobachten, Datum der nächsten Prüfung), CPL +30 % oder mehr, Klick→LPV unter 50 %, Creatives älter als 21 Tage, Auslieferungslücken, keine aktive Kampagne, Impressum/Datenschutz fehlen.
- 🟢: sonst. Bei gutem CPL und kleinem Budget als Kandidat für mehr Budget markieren.

## Schritt 3: Report speichern
Datei ~/Documents/Account-Checks/account-check-JJJJ-MM-TT.md anlegen (Ordner bei Bedarf erstellen). Aufbau:
- Bilanz (Anzahl 🔴/🟡/🟢)
- Je eine Tabelle für 🔴 (Problem, nächster Schritt), 🟡 und 🟢
- Muster über alle Accounts
- Hängende Tasks (offen/waiting > 3 Tage ohne Aktivität, je Account)
- Veränderungen zur Vorwoche: Den Report der Vorwoche im selben Ordner lesen, falls vorhanden.
- Grenzen des Checks

## Schritt 4: Glorya-Tasks anlegen
- Vor dem Anlegen je Account die offenen Tasks aus Schritt 1.5 prüfen. Das sind alle offenen Tasks des Accounts, auch die anderer Agents („Creatives KW…“, „Google Ads KW…“, „LP …“). Ist dasselbe Problem schon als offener Task vorhanden, KEINEN Duplikat-Task anlegen, sondern im Report „noch offen seit …“ vermerken.
- Neue Tasks mit `mcp__glorya__create_task` anlegen: workspace = Account, assignee "me", idempotency_key = "account-check-JJJJ-MM-TT-<workspace>-<laufende Nr>".
- Creative-Themen (Creatives tauschen, Nachschub, Ermüdung) und Meta-Budget ±20 % übernimmt die Creative Engine am Dienstag: dafür KEINE eigene Task anlegen, nur im Report vermerken.
- Glorya-Tasks haben kein Fälligkeitsdatum. Deshalb beginnt der Titel mit dem Wochentag und der Ampel, z. B. „Mo · 🔴 0 Leads bei 240 € Spend (Kampagne X)“, bzw. ohne Ampel bei Hygiene- oder Rechtsthemen. Titel max. 160 Zeichen.
- description: „Account-Check TT.MM.:“, die konkreten Zahlen, nummerierte nächste Schritte und eine Schätzung „Aufwand: ca. X Min“. Prinzip: Jede Task soll sofort startbar und in einem Zug abschließbar sein – also so konkret formulieren, dass man direkt loslegen kann (inkl. was „fertig“ bedeutet).
- Wochentage verteilen (Montag = heute):
  - Mo: 🔴, bei dem gerade Geld ohne Ergebnis fließt bzw. die Auslieferung oder das Tracking kaputt ist
  - Di: übrige 🔴, Tracking- und Grundsatzfragen, Onboarding
  - Mi: 🟡 Performance (CPL-Anstiege, Budget umschichten), Google Ads Check für Accounts mit verbundenem Google
  - Do: Landingpages, Impressum/Datenschutz, Copy-Fehler
  - Fr: Strategie, Budget-Skalierung, Relaunch-Entscheidungen, Aufräumen von Altkampagnen
- Themen, die das Tool selbst betreffen (mehrere Kunden gleichzeitig), NICHT als Kunden-Task anlegen, sondern im Report unter „Tool-Themen“ sammeln.

## Schritt 5: Wochenplan per Slack-DM
Slack-Tools per ToolSearch laden (mcp__<id>__slack_send_message). Eine Nachricht als DM an <Name> (Slack-User-ID <slack-user-id>) senden. Die erste Zeile MUSS exakt so beginnen: „📊 Wochenplan KW<Kalenderwoche>“ (das Morning Briefing sucht danach). Inhalt, kompakt mit Slack-Formatierung:
- Bilanz 🔴/🟡/🟢 und die wichtigste Veränderung zur Vorwoche
- Die 5 dringendsten Punkte
- Plan nach Wochentagen (Mo–Fr): je Tag die angelegten Tasks als Liste „Account – Kurztitel (ca. X Min)“
- Hängende Tasks (> 3 Tage ohne Aktivität), max. 10
- Anzahl angelegter und übersprungener (bereits offener) Tasks, Pfad zum Report

## Abschluss
Am Ende eine kurze Zusammenfassung ausgeben: Bilanz, die 5 dringendsten Punkte, Anzahl angelegter/übersprungener Tasks, Pfad zum Report, ob die Slack-DM gesendet wurde.