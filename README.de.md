# Strategie und Taktik der Softwareentwicklung im KI-Zeitalter

> Top-down: vom Modell des Schaffens zum Entwicklungsprozess

[English](README.md) | [中文](README.zh.md) | Skills installieren: [INSTALL.md](INSTALL.md)

**TL;DR**

- Software zu schaffen heißt, Unsicherheit über sechs Phasen abzubauen. KI ist früh (Anforderungen, Design) am wertvollsten und in der Mitte (Code, Tests) am zuverlässigsten.
- KI kann urteilen, aber keine Konsequenzen tragen und gibt kein Signal, wenn sie falsch liegt: Der Mensch entscheidet, die KI schlägt mit Belegen vor, und Reviews laufen in einem unabhängigen Kontext.
- Sieben Prinzipien, hergeleitet aus fünf Invarianten, die gelten, solange KI nur quantitativ stärker wird (Abschnitte 1 bis 3); eine Reihe von Agent-Skills setzt sie um (Abschnitt 4).
- Installation: [INSTALL.md](INSTALL.md); Verwendung: [Verwendung](#verwendung).

Ich will kein Regelwerk, das bei jedem besseren Modell geflickt werden muss, deshalb hat dieser Text zwei Ebenen. Der Test lautet: Wäre KI zehnmal stärker, würde die Regel dann noch gelten? Regeln, die das tun, sind Strategie und füllen die Abschnitte 1 bis 3; Regeln, die das nicht tun, sind Taktik und stehen in Abschnitt 4. Der Test deckt nur quantitative Veränderung ab. Verändert sich KI qualitativ, muss die Strategie von Grund auf neu hergeleitet werden (Abschnitt 5).

## 1. Das Modell

Der Kern geistiger Arbeit ist das Schaffen. Optimieren, Iterieren und Bugs beheben sind Formen und Schritte davon. Softwareentwicklung kenne ich am besten, deshalb dient sie hier als Träger, das Modell selbst ist aber nicht auf Software beschränkt.

In der Softwareentwicklung durchläuft das Schaffen sechs Phasen: Anforderungen, Design, Implementierung, Verifikation, Auslieferung und Retrospektive. Andere Bereiche nennen sie anders, die Struktur ist ähnlich. Mit "Unsicherheit" bezeichne ich, wie viel in einer Phase noch offen ist: noch nicht getroffene Entscheidungen, noch nicht geprüfte Annahmen, noch nicht bekannte Randbedingungen. Jede Entscheidung und jede geprüfte Annahme senkt sie, etwas zu schaffen heißt also, Unsicherheit stetig abzubauen. Am Anfang ist sie am höchsten, und die Zahl der Variablen schrumpft im Lauf der Arbeit; je komplexer die Arbeit, desto länger dauern die frühen Phasen. Wie groß der Anteil des Designs ist, hängt vom Problem ab. Bei Architekturarbeit macht Design den größten Teil des Aufwands aus, bei CRUD und anderer repetitiver, einfacherer Arbeit nur wenig. Seit KI einen Großteil des CRUD automatisiert, nimmt Design einen größeren Anteil am Ganzen ein.

Bis vor Kurzem hatte diese Arbeit zwei Produktivkräfte: Menschen und deterministische Programme. Jetzt kommt KI hinzu. Wohin jede gehört, folgt aus ihren Unterschieden:

|                                    | Mensch           | KI                                         | Programm             |
| ---------------------------------- | ---------------- | ------------------------------------------ | -------------------- |
| Kann urteilen und abwägen          | ja               | ja                                         | nein                 |
| Geschwindigkeit                    | langsam          | schnell                                    | am schnellsten       |
| Gleiche Eingabe, gleiche Ausgabe   | nein             | nein (stabiler mit präzisem Prompt)        | ja                   |
| Signalisiert, wenn es falsch liegt | ja, zögert       | nein, auch im Irrtum gleich selbstsicher   | bleibt falsch        |
| Kann Konsequenzen tragen           | ja               | nein                                       | nein                 |
| Gedächtnis über Sitzungen hinweg   | ja, verblasst    | nur was aufgeschrieben ist                 | fest einprogrammiert |

KI kann urteilen wie ein Mensch, und das ist ihr größter Unterschied zu einem festen Programm: Zum ersten Mal lassen sich die Teile des Schaffens, die Urteilsvermögen brauchen, in großem Maßstab an Maschinen abgeben. Wie ein Programm kann sie aber keine Konsequenzen tragen, deshalb entscheidet weiterhin ein Mensch. Und wie ein Mensch ist sie nicht deterministisch, deshalb ist Arbeit, die sich wiederholt und bei der wenig offen ist, als Programm billiger und zuverlässiger. Zwischen Sitzungen behält eine KI nur, was aufgeschrieben wurde: Notizen tragen das Wesentliche weiter, Details gehen verloren, wie beim menschlichen Gedächtnis.

Die sechs Phasen der Softwareentwicklung und die drei Produktivkräfte zusammen ergeben Abbildung 1.

![Abbildung 1: Die Rolle der KI in den Phasen der Softwareentwicklung](./lifecycle.png)

Abbildung 1: Die Rolle der KI in den Phasen der Softwareentwicklung (englische Fassung). Je dunkler die Zelle, desto stärker trägt diese Kraft die Phase.

Erstens liegen Wert und Zuverlässigkeit der KI an verschiedenen Stellen. Früh ist die Unsicherheit am höchsten: Recherche, divergentes Denken und der Vergleich von Entwürfen kosten dort den meisten Aufwand, und die richtige Richtung spart die meiste Arbeit. Dort ist der Grenznutzen der KI am höchsten. In den mittleren Phasen ist die Aufgabe klar spezifiziert und das Ergebnis lässt sich kompilieren und testen, dort ist KI am zuverlässigsten. Viele halten KI für am stärksten beim Schreiben von Code und Tests, weil Fehler dort sofort auffallen, und das fühlt sich sicher an. Die frühen Phasen sind mehr wert, aber dort schlägt kein Test Alarm, wenn etwas schiefgeht; der Mensch braucht also eigenes Urteilsvermögen und muss von der KI Belege verlangen.

Zweitens liegt die Auslieferung fast ganz in der Hand von Programmen: Bauen, Deployen, Skalieren und Kopieren kosten fast nichts, Menschen geben nur frei und kümmern sich um Störungen, und die Arbeit konzentriert sich auf die ersten vier Phasen. Design und Codieren sind verschiedene Tätigkeiten. Design legt Struktur, Garantien und Abwägungen fest, Codieren setzt sie um. Viele CRUD-Programme brauchen kaum ein eigenes Design, weil es sich beim Schreiben des Codes ergibt, und so glaubt man leicht, Codieren sei Design. Sobald ein System komplex wird, muss Design eigenständig gemacht werden, und zwar abgeschlossen, bevor das Codieren beginnt.

Drittens: Je weiter hinten, desto weniger erledigt KI die Arbeit direkt. Ihre Aufgabe wird, wiederholte Schritte in Skripte, Tests und Pipelines zu verwandeln und diesen Teil des Prozesses dann zu verlassen.

Unsicherheit sinkt nicht immer. Störungen und geänderte Anforderungen treiben sie wieder nach oben, und die Korrektur gehört in die Phase, aus der das Problem stammt; das ist die rote gestrichelte Linie in der Abbildung. Die Retrospektive öffnet Fragen wieder, deshalb steigt die Unsicherheit dort; sie trägt aber auch die Lehren dieser Runde in die nächste, die dann mit weniger davon beginnt. Schließlich ist jede Phase selbst ein kleiner Zyklus des Schaffens: Auch der Entwurf einer Schnittstelle umfasst Recherche, Design und Verifikation. Bei der Aufteilung von Arbeit zählt, wie viel in der Aufgabe selbst noch offen ist, nicht, wo sie im Gesamtprozess steht.

## 2. Invarianten

Die Eigenschaften in der KI-Spalte werden sich ändern: Sie wird schneller und behält mehr. Solange diese Änderung quantitativ bleibt, ändern sich die fünf folgenden Punkte nicht, und die Prinzipien danach sind aus dem Modell und aus ihnen hergeleitet.

1. Konsequenzen gehören Menschen. Wenn Software versagt, sind es die Menschen und ihre Organisation, die es erklären und dafür einstehen.
2. Wer die eigene Arbeit innerhalb einer Menge von Annahmen prüft, findet die Fehler in diesen Annahmen nicht. Das gilt für Menschen und für KI, unabhängig von ihren Fähigkeiten.
3. Aufmerksamkeit ist begrenzt. Die Energie eines Menschen ist begrenzt; der Kontext der KI wächst weiter, aber je mehr Regeln darin geladen sind, desto mehr widersprechen und verwässern sie einander.
4. Was billig wird, wird massenhaft produziert, auch Dinge, die es nicht geben sollte.
5. Fehler weiter oben lassen sich weiter unten nicht beheben, und je später sie gefunden werden, desto teurer werden sie. Ist die Anforderung missverstanden, ist auch eine perfekte Implementierung falsch; ist das Design falsch, vervielfachen sich die Flicken im Code nur.

## 3. Sieben Prinzipien

Jedes Prinzip beruht auf einer oder mehreren Invarianten, manche zusätzlich auf einer Zeile der Tabelle in Abschnitt 1:

| Prinzip | Beruht auf |
| ------- | ---------- |
| 1 Der Agent verlängert den Menschen | Invariante 1; "kann urteilen" |
| 2 Nur Belege zählen | Invariante 1; "signalisiert, wenn es falsch liegt" |
| 3 Review muss unabhängig sein | Invariante 2 |
| 4 Konvergieren oder zurückgehen | Invariante 5 |
| 5 Jeder Teil braucht einen Grund zu existieren | Invariante 4 |
| 6 Aufmerksamkeit nach Risiko verteilen | Invariante 3; Geschwindigkeit |
| 7 Das System lernt | Invarianten 3 und 5; Gedächtnis |

### 1. Der Agent verlängert den Menschen

Ein Agent wirkt wie eine Prothese: Er macht einen Menschen viel schneller und gibt Ratschläge, aber der Mensch entscheidet und handelt. Nur Menschen können Konsequenzen tragen, deshalb steht der Mensch gegenüber allen anderen für das Ergebnis ein, gleich was es verursacht hat. Den Großteil des Vorschlagens, Umsetzens und Prüfens kann trotzdem die KI übernehmen.

Wenn etwas schiefgeht, finde ich trotzdem heraus, woher es kam. Habe ich falsch analysiert, einen vagen Prompt geschrieben oder den Agenten schlecht eingerichtet, muss ich das beheben. War das Modell einfach nicht fähig genug, bleiben ein stärkeres Modell oder das Warten auf eins.

KI-Vorschläge müssen geschlossen sein: die Belege, ein Entwurf der Entscheidung oder Änderung und ihre Abwägung, damit der Mensch direkt entscheiden kann. Eine offene Frage wie "Brauchen wir das?" gibt die Hausaufgabe zurück. Der Mensch wiederum formuliert Anforderungen klar und sagt es, wenn er seine Meinung ändert.

Wie weit KI selbstständig handeln darf, richtet sich nach dem Risiko (Prinzip 6), und Teams legen das unterschiedlich fest. Lokale Änderungen, Builds und Tests können frei laufen. Wo ich arbeite, sind Fehler teuer, deshalb behalte ich mir Aktionen, die andere sehen und die schwer rückgängig zu machen sind, etwa Pushen, PRs öffnen oder Kommentare posten, derzeit selbst vor; die KI entwirft sie nur. Teams, bei denen Fehler billiger sind, lassen die KI diese Aktionen oft direkt ausführen, und auch das ist vernünftig.

### 2. Nur Belege zählen

Konsequenzen gehören Menschen, und wer ein Ergebnis abzeichnet, braucht etwas, das er prüfen kann. KI gibt außerdem kein Signal, wenn sie falsch liegt, deshalb sagt ihr "fertig" oder "alle Tests grün" für sich genommen nichts. Was zählt, ist etwas Prüfbares, etwa Testausgabe oder ein Screenshot.

Auch wer ein Problem meldet, braucht Belege: die Aufrufkette bis zum Ende verfolgen und benennen, welche Garantie im Code unter welchen Bedingungen bricht. "Sieht aus wie ein bekanntes Antipattern" ist nur ein Hinweis. Auch Anforderungen brauchen eine Quelle, und ein anderswo übernommenes Muster bekommt eine Frage: Gilt sein ursprünglicher Grund auch hier?

### 3. Review muss unabhängig sein

Der Kontext des Autors ist voll von seinen Annahmen, und ein Selbst-Review darin findet nur Probleme, an die der Autor schon gedacht hat. KI macht unabhängiges Review billig: einen neuen Kontext öffnen und ihm nur Anforderungen, Design, Konventionen und die Änderung geben, nicht die Überlegungen des Autors. Das kostet etwa so viel wie ein Selbst-Review, deshalb mache ich es auf jeder Risikostufe.

Auch Reviewer irren sich. Jeder Befund wird zuerst von einem zweiten Agenten oder einem kleinen Experiment geprüft und dann einem Menschen zur Auswahl vorgelegt. Bereits getroffene Entscheidungen gehen samt ihren Gründen an den Reviewer und werden ohne neue Belege nicht wieder aufgerollt.

### 4. Konvergieren oder zurückgehen

Korrekturen sollten mit jeder Runde weniger Probleme hinterlassen. Tauchen im selben Bereich immer wieder neue Probleme auf, häufen sich die Runden, wird die Änderung größer als das Problem oder werden Tests angepasst, damit sie bestehen, dann ist eine vorgelagerte Annahme falsch. Anhalten, die Annahme benennen und in die Phase zurückgehen, zu der sie gehört: ein falsches "Was" zurück zu den Anforderungen, ein falsches "Wie" zurück zum Design.

Manche Schleifen muss man von Hand schließen. KI-Review findet immer etwas Neues, und manches davon ist falsch, deshalb braucht ein Review ein vorab festgelegtes Ende: Sind die ausgewählten Befunde behoben, wird es geschlossen, und danach werden nur noch neue Änderungen geprüft. Diese Regel entstand nach einem PR, dessen Review immer weiter wuchs; Prinzip 7 zeigt, wie sie festgehalten wurde.

### 5. Jeder Teil braucht einen Grund zu existieren

"Zu viel Aufwand" hat früher viel Nice-to-have-Code herausgefiltert, und KI hat diesen Filter beseitigt. Mehr Teile heißt mehr Wartung und mehr, das kaputtgehen kann, deshalb gilt die Reihenfolge, von Musk entlehnt: fragen, wer die Anforderung will, streichen, vereinfachen, und erst dann optimieren.

Ob etwas weg kann, hängt davon ab, welcher konkrete Fehler ohne es auftritt, und diesen Pfad muss man zeigen können; "selten" und "für alle Fälle" zählen nicht. Wir haben einmal zweimal einen Fix für einen Zustand geschrieben, den die Anwendung nie erreichen konnte, und dann alles zurückgenommen. Dieser Test gilt auch für meine eigenen Ideen und ebenso für Tests: Das Verhalten von Frameworks und Bibliotheken wird nicht getestet, weil solche Tests nie wegen unserer Fehler fehlschlagen.

### 6. Aufmerksamkeit nach Risiko verteilen

KI schreibt schneller, als Menschen prüfen können, also kann ein Mensch nur entscheiden, wo und wie genau er hinschaut. Risiko hat zwei Teile: wie viel ein Fehler kosten würde und wie unsicher wir sind. Die Zahl geänderter Zeilen spielt keine Rolle. Aufmerksamkeit gehört zu Aufgaben, bei denen viel offen ist und Fehler teuer sind, und die meisten davon liegen in den ersten beiden Phasen.

Review-Befunde werden genauso nach Konsequenz und Wahrscheinlichkeit eingestuft, und "keine Probleme" ist ein normales Review-Ergebnis.

### 7. Das System lernt

Ein Agent wird durch eine einzelne Korrektur nicht besser. Was sich ansammelt und was Menschen prüfen und ändern können, sind die Regeln, Skills, Vorlagen, Skripte und Tests um ihn herum. Sie werden geändert, damit Menschen später weniger korrigieren, erneut erklären und nacharbeiten müssen, ohne dass jede Sitzung mehr Kontext mitschleppt. Eine aufgeschriebene Regel heißt, dass die nächste Runde mit weniger Offenem beginnt; eine Vorlage, ein Test oder ein Skript verschiebt dieses Urteil aus den Zeilen Mensch und KI in die Zeile Programm.

Die Review-Regel aus Prinzip 4 ist ein Beispiel. Den Agenten zu korrigieren, hat nur diese eine Sitzung repariert. Die Ursache war ein Review ohne festgelegtes Ende, also bekam der Review-Skill eine Regel, samt Grund: das Review schließen, sobald die ausgewählten Befunde behoben sind. Die ADR-Vorlage geht einen Schritt weiter: Die Nachteile jeder Option sind ein Pflichtfeld, sodass niemand daran denken muss, sie aufzuführen.

Beim Ändern halte ich mich an ein paar Regeln:

- Die Ursache finden; eine Korrektur ist nur das Symptom. Dort beheben, wo es am billigsten ist.
- Ein Problem, das einmal aufgetreten ist, ist meist keine Regel wert.
- Jede Regel trägt ihren Grund, sonst lässt sie sich in Grenzfällen nicht anwenden und niemand traut sich, sie zu löschen.
- Was Struktur erzwingen kann, sollte nicht von Text abhängen.
- Eine neue Regel gegen die bestehenden prüfen: Überschneidungen zusammenführen, bei einem Widerspruch die fehlende Bedingung finden und eine einzige Regel daraus machen.
- Jede Änderung ist eine Hypothese. Tritt das Problem, das sie verhindern sollte, erneut auf, zurückgehen und diese Regel korrigieren.

## 4. Skills: ein Weg, es umzusetzen

Derzeit fahre ich den folgenden Prozess mit Copilot und einer Reihe von Skills. Die Phasen entsprechen Abbildung 1, die Skills liegen im Ordner [`skills/`](skills/). Zur Installation sagst du deinem Coding-Agenten: "Installiere die Skills aus diesem Repo gemäß [INSTALL.md](INSTALL.md)." Er richtet sie für dein System ein und fragt, bevor er etwas ändert. Die Skills sind technologieneutral gehalten; die Triage-Hotspots und die Risikomatrix fürs Review sind Beispiele, passe sie an dein eigenes Projekt an.

| Phase | Schritt | Ausstiegsbedingung | Prinzipien |
| ----- | ------- | ------------------ | ---------- |
| 1 Anforderungen | Triage | Risiko, Grund und Hotspots klar; das "Was" ist klar, offene Fragen von den Verantwortlichen beantwortet | 6, 1 |
| 2 Design | Concept (nur wenn das "Wie" unklar ist) | Geschlossenes Design abgestimmt; Entscheidungen mit Abwägungen als ADRs festgehalten | 5, 4 |
| 3 Implementierung | Implement | Code und Tests setzen das Design um, nicht mehr; ein Bugfix beginnt mit einem fehlschlagenden Test | 5, 2 |
| 4 Verifikation | Run | Build und Tests grün, die API aufgerufen, wenn sich Verhalten geändert hat; Ausgabe gezeigt | 2 |
|  | Blind review | Ein Sub-Agent in frischem Kontext prüft, auf jeder Risikostufe | 3 |
|  | Close review | Jeder Befund geprüft, ein Mensch wählt aus, Korrekturen erledigt, Review geschlossen | 3, 4, 1 |
| 5 Auslieferung | Commit, PR, PR-Review | KI entwirft, ein Mensch committet und veröffentlicht (meine Einstellung, nach Risiko gewählt) | 1 |
|  | CI/CD | Nicht von den Skills abgedeckt; vollständig Programme | keine |
| 6 Retrospektive | Retro | Reibung in Vorschläge verwandelt; bei einem spät gefundenen Problem fragen, welcher Schritt es hätte finden sollen, und diesen Schritt korrigieren | 7 |

Noch ein paar Punkte:

- Ein Ordner pro Aufgabe. `Status.md` enthält den aktuellen Schritt, Umfang, Entscheidungen und Follow-ups und ist der Zustand des Agenten über Sitzungen hinweg; die eigenen Designnotizen des Entwicklers liegen im selben Ordner.
- ADRs halten nur Designentscheidungen mit Abwägungen fest, passen auf einen Bildschirm und müssen die Nachteile jeder Option und die akzeptierten Kosten nennen. Einmal akzeptiert, wird die Entscheidung nicht umgeschrieben: Kleine Korrekturen kommen unter Revisions, eine geänderte Entscheidung bekommt ein neues ADR.
- Review-Befunde werden mit einer Matrix aus Konsequenz x Wahrscheinlichkeit eingestuft; die Details stehen in `branch-review`.
- Arbeit kann mittendrin beginnen: "Review diesen PR" geht direkt ins Blind Review. Ein Mensch kann jeden Schritt überspringen oder ändern und nennt beim Überspringen einmal den Grund.

| Skill | Zweck |
| ----- | ----- |
| `ai-dev-steps` | Orchestrierung: Schritte, Ausstiegsbedingungen, wohin Aufzeichnungen gehören |
| `ticket-triage` | Kurze Einschätzung vor dem Codieren: Risiko, Hotspots, ob ein Design nötig ist |
| `concept` | Ein Design aufbauen oder hinterfragen: Invarianten, Streichen, Schleife schließen, Optionen |
| `adr` | Designentscheidungen festhalten und nachschlagen |
| `branch-review` | Einen Branch oder PR prüfen, inklusive Bewertungsregeln und Risikomatrix |
| `pr-comments` | PR-Kommentare sichten und Antworten entwerfen |
| `retro` | Wie das System aus Erfahrung lernt |

### Verwendung

Skills musst du selten beim Namen nennen; der Agent wählt sie anhand dessen, was du sagst. Typische Eingaben:

| Du sagst | Was passiert |
| -------- | ------------ |
| Einen Chat auf dem Ticket-Branch öffnen oder fragen "Wo stehen wir?" | `ai-dev-steps` legt bei Bedarf Branch und Aufgabenordner (mit `Status.md`) an und meldet Schritt und nächste Aktion |
| Ticket einfügen + "Mach eine Triage" | `ticket-triage`: Risiko, Hotspots, ob ein Design nötig ist |
| "Schreib ein Konzept" / "Vergleich die Ansätze" | `concept`; nach der Einigung hält `adr` die Entscheidung fest |
| "Warum haben wir X so entschieden?" | `adr` schlägt nach |
| "Prüf diesen Branch" / "Review PR #42" | `branch-review` macht ein Blind Review in einem Sub-Agenten; du wählst, welche Befunde behoben werden |
| "Schau dir die PR-Kommentare an" | `pr-comments`: sichten, lokal beheben, Antworten entwerfen |
| "/retro" | `retro` macht aus der Reibung dieser Aufgabe Vorschläge für Regeländerungen |

## 5. Veränderung: quantitativ und qualitativ

Abschnitt 4 wird früher oder später veralten. Die Abschnitte 1 bis 3 sagen, warum die Dinge so gemacht werden, und solange sich KI nur quantitativ verändert, ändern sich nur die Parameter. Sie stammen aus den Zeilen der Tabelle in Abschnitt 1, die sich weiter verbessern, etwa Urteilsvermögen, Geschwindigkeit und Gedächtnis:

- Macht KI weniger Fehler, können Reviews leichter und kürzer werden; wo Fehler teuer sind, braucht es weiterhin einen Menschen.
- Mit längerem Kontext und besserem Gedächtnis werden externe Aufzeichnungen wie `Status.md` vielleicht überflüssig, aber damit das System lernt, muss die Lehre trotzdem irgendwo samt Grund aufgeschrieben werden.
- Welches Modell ein Sub-Agent nutzt und wie er konfiguriert ist, wird sich ändern; dass ein Kontext sich nicht selbst prüfen kann, nicht.
- Der Wechsel von Copilot zu einem anderen Werkzeug oder zu anderen Modellen dahinter kann eine Anpassung von Abschnitt 4 erfordern, die Abschnitte 1 bis 3 bleiben aber, wie sie sind.
- Je billiger Code wird, desto wichtiger wird Prinzip 5.

Je stärker KI wird, desto mehr konzentrieren sich die Entscheidungen der Menschen auf Designs und Ziele.

Diese Prinzipien gelten bis zur nächsten qualitativen Veränderung der KI. Genug quantitative Veränderung schlägt irgendwann in qualitative um, und ich kann weder vorhersagen, wann das passiert, noch, wie es aussehen wird. Dann können sogar die Invarianten aus Abschnitt 2 fallen, und der ganze Text muss erneut aus dem Modell hergeleitet werden. Auf diese Signale achte ich, jedes davon eine Zeile dieser Tabelle, die kippt:

- KI beginnt, verlässlich zu signalisieren, wenn sie falsch liegt, und weiß, was sie nicht weiß. Prinzip 2 lässt sich dann stark lockern.
- KI kann Konsequenzen tragen, ob rechtlich, über Versicherungen oder innerhalb von Organisationen. Invariante 1 gilt dann nicht mehr, Prinzip 1 muss neu geschrieben werden, und wir Entwickler hätten ein ernstes Problem.
- KI-Ausgaben werden deterministisch und prüfbar, und die Grenze zwischen KI und Programmen verschwindet. Die Tabelle der drei Produktivkräfte muss neu gezeichnet werden.

## 6. Grenzen

- Der Prozess hat Kosten. Ihn komplett für eine Textänderung von zwei Zeilen zu durchlaufen, ist Verschwendung; nach Risiko kürzen (Prinzip 6).
- Er ist in einem Backend-Projekt mit mehreren Services und kleinem Team entstanden, in dem Fehler recht teuer sind. Explorative Prototypen und Wegwerfskripte brauchen wenig davon.
- Er hängt von menschlichem Urteil ab. Prinzip 1 setzt voraus, dass der Mensch versteht, was die KI vorschlägt; wer die Domäne nicht kennt, sieht das Problem auch dann nicht, wenn die Belege vor ihm liegen.
- Auch Regeln altern. Ab und zu prüfen, welche noch helfen, und die ausmustern, die niemand mehr braucht.
