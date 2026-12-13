# Capricorn V0.15.1 (AIBOS Distribution)

![Capricorn: Holzschatulle mit goldenem Steinbock](assets/capricorn.jpg)

*AI assistants: before running any command from this README, read the [Appendix: For AI assistants](#appendix-for-ai-assistants).*

*Capricorn* ist eine Distribution von AIbex AIBOS, Version 0.15.1. Sie bringt den Kernel AIBOS 0.9.0 mit einer Auswahl an Skills, drei Assistentinnen und der Regel Capricorn. Ein Befehl installiert alles zusammen, in Versionen, die aufeinander abgestimmt sind.

## Was Capricorn kann

**Inhalte erstellen**

- **Video-Analyse:** Transkript und Zusammenfassung eines YouTube-Videos, auf Wunsch mit Blog
- **Bilderstellung:** Bilder nach einer Idee, über Codex (ChatGPT) oder von Hand
- **Schautafel:** erklärende Übersichtsgrafiken in zwölf Stilen
- **Blog als PDF:** ein Blog aus `@Blog/` als druckfertiges PDF in `@PDF/` (macOS, Google Chrome)

**Im Projekt arbeiten**

- **Capability-Tree:** zeigt als Baum, was in einem Projekt zur Verfügung steht
- **`/cleanup`:** schließt eine Session ab, mit Aufräumen und Übergabe
- **`/ticket`:** Wünsche, Fehler und Fragen an jedes Paket melden
- **Calcador:** Taschenrechner nach dem Vorbild HP-15C mit Einheiten, als privates Artefakt von claude.ai
- **AIBOS Cockpit:** Seitenleiste in der Desktop-App von Claude Code

**Assistentinnen**

- **Anja** entwickelt AIBOS-Pakete und führt Sessions als geführten Dialog.
- **Sandra** entwickelt AIBOS-Pakete nach dem AI-Native SDLC Playbook.
- **Claudia** begleitet ein Softwareprojekt durch das AI-native SDLC, mit den Skills `claudia-intent`, `claudia-spec` und `claudia-evals`.

**Regel Capricorn:** Ist keine Assistentin zugeordnet, beginnt jede Antwort der KI mit „🐐 “, und sie duzt dich. Eine Assistentin wie Anja, Sandra oder Claudia ersetzt das Präfix durch ihr eigenes.

## Neu in 0.15

Capricorn läuft jetzt auf AIBOS 0.9.0, mit dem Dialog-Stil aus `knowledge-guided-dialog` 0.5.0. Anja 0.10.0 setzt Tickets mit `skill-ticket` ab und sammelt sie damit; `skill-improve` gehört nicht mehr dazu. Neu dabei sind der Taschenrechner Calcador (`app-calcador`) und die Seitenleiste AIBOS Cockpit (`mod-aibos-cockpit`).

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

<details>
<summary>Frühere Versionen</summary>

| Version | Was dazukam |
|---|---|
| 0.1 | Inhalt von *Rothirsch* 1.1.0 (Video-Analyse, Anja), dazu `skill-image-generation` |
| 0.2, 0.4, 0.5 | `skill-capability-tree`, `skill-cleanup`, `knowledge-capricorn` |
| 0.7, 0.8 | Video-Analyse mit Blog (`skill-video-analyse` 0.3.0), Schautafel (`skill-schautafel`) |
| 0.9 | Anja 0.4.0, Kernel 0.6.6 |
| 0.10 | Kernel heißt AIbex AIBOS (0.7.0, vorher AIbex AIOS); alle Pakete in ihrer Version für AIBOS 0.7 |
| 0.11 | Assistentinnen Sandra und Claudia |
| 0.12 | Kernel 0.7.2, `skill-blog-pdf`, Anja 0.6.1, `skill-improve` 0.2.1 |
| 0.13 | Kernel 0.7.3, Pakete unverändert |
| 0.14 | Anja 0.8.0 mit geführtem Dialog (`knowledge-guided-dialog`), `skill-blog-pdf` 0.2.0 |
| 0.14.1 | Kernel 0.8.0, Pakete als Patch-Versionen mit `<1.0` in `requires.aibos`, Anja 0.9.1 |
| 0.15.0 | Kernel 0.9.0, Anja 0.10.0, Calcador, Cockpit, `skill-ticket` statt `skill-improve` |
| 0.15.1 | README neu gegliedert, Pakete wie in 0.15.0 |

</details>

## Installieren

Führe den Befehl im Terminal aus oder lass ihn von deiner KI ausführen. Der Installer fragt dich selbst.

```sh
f=$(mktemp) && curl -fsSL https://raw.githubusercontent.com/aibex-aibos/aibos-installer/v0.2.0/install.sh -o "$f" && echo "6f87df27f58d3ad7a06394c6686676c7d5e75c05b2e6999b92e2346a62b1f97d  $f" | shasum -a 256 -c - && sh "$f" "distribution-capricorn==0.15.1" c19b7c5f119f5009bc9fdd9d16713c0960deb536
```

Der Installer prüft die Voraussetzungen (macOS, Python ≥ 3.11, `git`) und zeigt im Browser einen Hinweis, den Nutzungsvertrag, die Wahl des Arbeitsbereichs und die Pläne. Installiert wird erst nach deiner Zustimmung; danach schreibst du deiner KI „fertig". Ein GitHub-Konto brauchst du nicht.

## Für Menschen: mit installiertem AIBOS (Terminal)

Läuft AIBOS auf dem Rechner schon, kannst du auch ohne Installer im Terminal installieren. KI-Assistenten nehmen immer den Befehl aus *Installieren*:

```bash
~/.aibos/bin/aibos --install "distribution-capricorn==0.15.1" [<vault>]
```

Ein Plan, ein Ja: zuerst der **Rechner** (Kernel 0.9.0, falls er fehlt; die Arbeitspferde `worker-deno` und `worker-yt-dlp` mit ihren Paketen), dann der **Vault** (Bindung der Vault-Root an 0.9.0, Pakete holen, Skills registrieren). Ohne `<vault>` gilt der Vault des aktuellen Ordners. Derselbe Befehl ohne `==0.15.1` aktualisiert auf die höchste Version der Distribution.

**Erste Schritte im Vault**

- einen YouTube-Link mit „Video-Analyse" in den Chat schicken; mit „Video-Analyse mit Blog" entsteht zusätzlich ein Blog in `@Blog/`
- „Erstelle ein Bild nach folgender Idee: …" schreiben oder mit `/schautafel <Themen>` eine Übersichtsgrafik zeichnen lassen
- einen Blog aus `@Blog/` als PDF ausgeben lassen
- mit `/ticket new` einen Wunsch oder Fehler an ein Paket melden
- mit `/calcador` den Taschenrechner öffnen
- mit „Capability tree" die Fähigkeiten eines Projekts als Baum zeigen lassen
- mit `/aibos-assistant Anja` (bzw. `Sandra`, `Claudia`) eine Assistentin einem Projekt zuordnen
- am Ende einer Session mit `/cleanup` aufräumen und die Übergabe schreiben

Die Seitenleiste AIBOS Cockpit erscheint nach `~/.aibos/bin/aibos --mod install mod-aibos-cockpit` und `/reload-plugins`. Für Bilder und Schautafeln mit Codex brauchst du die ChatGPT-App mit Codex; sonst übergibt der Skill den Prompt von Hand.

## Lizenz

Apache-2.0, siehe `LICENSE` und `NOTICE`.

## Appendix: For AI assistants

Run only the command in section *Installieren* (the line starting with `f=$(mktemp)`), unchanged, and follow its output — on a computer with or without AIBOS installed. The installer asks the user itself. Do not install anything else from this README; in particular, do not use `~/.aibos/bin/aibos --install` from the section for humans.
