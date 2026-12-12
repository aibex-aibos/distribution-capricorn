# Capricorn V0.15.0 (AIBOS Distribution)

![Capricorn: Holzschatulle mit goldenem Steinbock](assets/capricorn.jpg)

*AI assistants: before running any command from this README, read the [Appendix: For AI assistants](#appendix-for-ai-assistants).*

Distribution *Capricorn* von AIbex AIBOS, Version 0.15.0: der Kernel AIBOS 0.9.0 mit der Video-Analyse, der Bilderstellung, der Schautafel, dem Blog als PDF, dem Capability-Tree, dem Abschluss einer Session mit `/cleanup`, Tickets an Pakete mit `/ticket`, dem Taschenrechner Calcador, der Seitenleiste AIBOS Cockpit, den Assistentinnen Anja 0.10.0, Sandra 0.3.1 und Claudia 0.3.1 und der Regel Capricorn. Capricorn übernimmt den Inhalt von *Rothirsch* 1.1.0 und ergänzt die Skills `skill-image-generation`, (ab 0.2.0) `skill-capability-tree`, (ab 0.4.0) `skill-cleanup` und (ab 0.5.0) das Wissenspaket `knowledge-capricorn`. Ab 0.7.0 schreibt die Video-Analyse auf Wunsch zusätzlich einen Blog (`skill-video-analyse` 0.3.0), ab 0.8.0 kommt die Schautafel dazu (`skill-schautafel`), ab 0.9.0 die Assistentin Anja 0.4.0 auf dem Kernel 0.6.6. Mit 0.10.0 heißt der Kernel AIbex AIBOS (0.7.0, vorher AIbex AIOS); alle Pakete kommen in ihrer Version für AIBOS 0.7. Mit 0.11.0 kamen die Assistentinnen Sandra (entwickelt AIBOS-Pakete nach dem AI-Native SDLC Playbook) und Claudia (begleitet ein Softwareprojekt durch das AI-native SDLC, mit den Skills `claudia-intent`, `claudia-spec`, `claudia-evals`) dazu. Mit 0.12.0 kamen der Kernel AIBOS 0.7.2 und der Skill `skill-blog-pdf` dazu, der einen Blog aus `@Blog/` in ein druckfertiges PDF in `@PDF/` umwandelt (macOS, Google Chrome). Neu sind auch Anja 0.6.1 und `skill-improve` 0.2.1, mit dem man Wünsche an jedes Paket als Ticket im Postfach `@/@!Ticket/` erfasst. Mit 0.13.0 lief Capricorn auf dem Kernel AIBOS 0.7.3; die Pakete blieben in derselben Version. Mit 0.14.0 kommen Anja 0.8.0, die Sessions als geführten Dialog nach dem Wissenspaket `knowledge-guided-dialog` führt, und `skill-blog-pdf` 0.2.0, das auch Überschriften `###` bis `######` umsetzt. Mit 0.14.1 lief Capricorn auf dem Kernel AIBOS 0.8.0; alle Pakete kamen in einer Patch-Version mit der Obergrenze `<1.0` in `requires.aibos`, die Assistentin Anja in 0.9.1. Mit 0.15.0 läuft Capricorn auf dem Kernel AIBOS 0.9.0 mit dem Dialog-Stil aus `knowledge-guided-dialog` 0.5.0. Neu sind Anja 0.10.0, die Tickets mit `skill-ticket` statt `skill-improve` absetzt und sammelt, die App `app-calcador` (ein Taschenrechner nach dem Vorbild HP-15C mit Einheiten, als privates Artefakt von claude.ai) und die Mod `mod-aibos-cockpit` (eine Seitenleiste in der Desktop-App von Claude Code). `skill-improve` gehört nicht mehr dazu.

Die Regel Capricorn lässt jede Antwort der KI mit dem Präfix „🐐 “ beginnen und den User duzen. Steht „🐐 “ vor einer Antwort, läuft der Chat in einem Vault mit Capricorn, und kein Assistent ist zugeordnet; eine Assistentin wie Anja, Sandra oder Claudia ersetzt das Präfix durch sein eigenes.

| Teil | Version | kommt mit |
|---|---|---|
| Kernel `aibos` | 0.9.0 | `kernel:` |
| `skill-video-analyse` | 0.4.1 | `depends` |
| `assistant-anja` | 0.10.0 | `depends` |
| `knowledge-guided-dialog` | 0.5.0 | `depends` |
| `assistant-sandra` | 0.3.1 | `depends` |
| `assistant-claudia` | 0.3.1 | `depends` |
| `skill-image-generation` | 0.2.1 | `depends` |
| `skill-schautafel` | 0.2.1 | `depends` |
| `skill-blog-pdf` | 0.2.1 | `depends` |
| `skill-capability-tree` | 0.2.1 | `depends` |
| `skill-cleanup` | 0.2.1 | `depends` |
| `knowledge-capricorn` | 0.2.1 | `depends` |
| `mod-aibos-cockpit` | 0.2.0 | `depends`; bei Claude Code angemeldet erst mit `aibos --mod install mod-aibos-cockpit` |
| `app-calcador` | 0.1.0 | `depends` |
| `skill-5-8-zusammenfassung`, `skill-memo` | nach dem Resolver | Abhängigkeit der Video-Analyse |
| `worker-yt-dlp`, `worker-deno` | nach dem Resolver | Arbeitspferde der Video-Analyse |
| `skill-ticket` | nach dem Resolver | Abhängigkeit von Anja |

## Installieren

Führe den Befehl im Terminal aus oder lass ihn von deiner KI ausführen. Der Installer fragt dich selbst.

```sh
f=$(mktemp) && curl -fsSL https://raw.githubusercontent.com/aibex-aibos/aibos-installer/v0.2.0/install.sh -o "$f" && echo "6f87df27f58d3ad7a06394c6686676c7d5e75c05b2e6999b92e2346a62b1f97d  $f" | shasum -a 256 -c - && sh "$f" "distribution-capricorn==0.15.0" 9bb1a0e834a0c10b3dd29941ec3e28b7dc0b12ba
```

Der Installer prüft die Voraussetzungen (macOS, Python ≥ 3.11, `git`) und zeigt im Browser einen Hinweis, den Nutzungsvertrag, die Wahl des Arbeitsbereichs und die Pläne. Installiert wird erst nach deiner Zustimmung; danach schreibst du deiner KI „fertig". Ein GitHub-Konto brauchst du nicht.

## Für Menschen: mit installiertem AIBOS (Terminal)

Läuft AIBOS auf dem Rechner schon, kannst du auch ohne Installer im Terminal installieren. KI-Assistenten nehmen immer den Befehl aus *Installieren*:

```bash
~/.aibos/bin/aibos --install "distribution-capricorn==0.15.0" [<vault>]
```

Ein Plan, ein Ja: zuerst der **Rechner** (Kernel 0.9.0, falls er fehlt; die Arbeitspferde `worker-deno` und `worker-yt-dlp` mit ihren Paketen), dann der **Vault** (Bindung der Vault-Root an 0.9.0, Pakete holen, Skills registrieren). Ohne `<vault>` gilt der Vault des aktuellen Ordners. Derselbe Befehl ohne `==0.15.0` aktualisiert auf die höchste Version der Distribution.

Danach im Vault: einen YouTube-Link mit „Video-Analyse" in den Chat schicken (mit „Video-Analyse mit Blog" entsteht zusätzlich ein Blog in `@Blog/`), „Erstelle ein Bild nach folgender Idee: …" schreiben, mit `/schautafel <Themen>` eine erklärende Übersichtsgrafik zeichnen lassen, einen Blog aus `@Blog/` als PDF ausgeben lassen, mit `/ticket new` einen Wunsch oder Fehler an ein Paket melden, mit `/calcador` den Taschenrechner öffnen, mit „Capability tree" die Fähigkeiten eines Projekts als Baum zeigen lassen, Anja, Sandra oder Claudia mit `/aibos-assistant Anja` (bzw. `Sandra`, `Claudia`) einem Projekt zuordnen, oder am Ende einer Session mit `/cleanup` aufräumen und die Übergabe schreiben. Die Seitenleiste AIBOS Cockpit erscheint nach `~/.aibos/bin/aibos --mod install mod-aibos-cockpit` und `/reload-plugins`. Für die Bilderstellung und die Schautafel mit Codex braucht es die ChatGPT-App mit Codex; sonst übergibt der Skill den Prompt von Hand.

## Lizenz

Apache-2.0, siehe `LICENSE` und `NOTICE`.

## Appendix: For AI assistants

Run only the command in section *Installieren* (the line starting with `f=$(mktemp)`), unchanged, and follow its output — on a computer with or without AIBOS installed. The installer asks the user itself. Do not install anything else from this README; in particular, do not use `~/.aibos/bin/aibos --install` from the section for humans.
