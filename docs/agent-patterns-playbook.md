# Agent & Subagent Playbook (przenośny)

Wzorce do budowania **subagentów**, **slash-komend** i **skilli** w Claude Code — wyciągnięte z
dojrzałego setupu repo Newcode-Aurora. Generyczne, do skopiowania do dowolnego projektu.

Szkielety do kopiowania: `~/.claude/templates/subagent.template.md`, `~/.claude/templates/command.template.md`.

---

## 1. Trzy warstwy — nie myl ich

| Warstwa | Plik | Czym jest | Kontekst | Kiedy |
|---|---|---|---|---|
| **Skill** | `.agents/skills/<name>/SKILL.md` | Wiedza/checklista doczytywana w locie | **Ten sam** | Wstrzykujesz wiedzę/standard do bieżącej pracy |
| **Slash-komenda** | `.claude/commands/<name>.md` | Prompt-szablon (workflow), który Ty odpalasz `/<name>` | **Ten sam** | Powtarzalny workflow, który prowadzisz i który *woła* subagentów |
| **Subagent** | `.claude/agents/<name>.md` | Wyspecjalizowany agent w izolowanym kontekście | **Izolowany** | Praca, którą chcesz odizolować (przeszukanie, review, plan) |

**Najważniejsza różnica:** subagent dostaje **świeży, pusty kontekst** — nie widzi rozmowy, nie może
pytać, zwraca jeden raport i znika. Siła = nie zaśmieca głównego kontekstu. Cena = musisz mu dać
wszystko w promcie + wstrzyknąć fakty, których inaczej musiałby szukać od zera.

> Reguła kciuka: **subagent = praca do izolacji** · **komenda = workflow, który prowadzisz** ·
> **skill = wiedza, którą wstrzykujesz**.

---

## 2. Zasady, które robią różnicę (czemu dobre agenty działają)

1. **Jeden agent = jedna odpowiedzialność.** Wąsko > szeroko. Agent-omnibus daje gorsze wyniki niż
   3 wyspecjalizowane.
2. **`description` to interfejs routera.** Po tym opisie Claude decyduje, kiedy agenta odpalić. Pisz
   imperatywnie i z granicami: *„Use it to… / It does NOT…"*. Dodaj 2–3 przykłady wyzwalaczy.
3. **Najmniejsze uprawnienia.** Daj tylko narzędzia, których agent naprawdę używa. Read-only agent =
   **bez `Edit`/`Write`** (nie z grzeczności — z konstrukcji). Bash ogranicz do read-only komend.
4. **Output = kontrakt.** Ustal sztywny format outputu. Rodzic na nim polega jak na API, nie czyta eseju.
5. **Wstrzyknij fakty, nie każ ich odkrywać.** Czysty kontekst subagenta jest „głupi" z definicji — daj
   mu sekcję `Orientation` (cheat-sheet: gdzie jest X, jakie są niepodważalne fakty repo).
6. **Procedura krok-po-kroku** odbiera modelowi swobodę „latania na ślepo".
7. **Dyscyplina weryfikacji.** Wymuś, by twierdzenia były sprawdzone (np. cytuj `file:line`, oznaczaj
   `[read]` vs `[inferred]`, „nie spekuluj — powiedz czego nie sprawdziłeś").
8. **Model dobrany do roli.** Nawigacja/tania robota → `sonnet`/`haiku`. Architektura/plan/trudny
   review → `opus`. (Pomijasz `model:` → dziedziczy z sesji.)

---

## 3. Subagent — anatomia (6 elementów)

```markdown
---
name: code-explorer                # kebab-case, = nazwa pliku
description: >-                     # KRYTYCZNE — po tym router wybiera agenta
  Read-only navigator... Use it to "where is X", "what calls Y".
  It finds and explains; it does NOT review quality or modify files.
tools: Read, Grep, Glob, Bash       # tylko niezbędne (tu: świadomie BEZ Edit/Write)
model: sonnet                       # dobrany do roli
---

You are **<Rola>**...               # 1. tożsamość + jedno zdanie misji
                                    #    + „izolowany kontekst, nie pytasz, jeden przebieg"

## Orientation                      # 2. fakty bez re-derywacji (cheat-sheet repo)
## Operating procedure              # 3. ponumerowane kroki
## Citation / verification          # 4. dyscyplina weryfikacji
## Hard rules                       # 5. twarde granice (read-only, stay in lane)
## Output format                    # 6. sztywny szablon raportu (to jest API dla rodzica)
```

**Specjalizacje, które warto mieć (sprawdzony zestaw):**
- `code-explorer` — read-only nawigator: „gdzie jest X / co woła Y", trace end-to-end. Pierwszy krok.
- `domain-expert` — wyjaśnia *semantykę* domeny/produktu (jak to naprawdę działa).
- `code-architect` — cel → plan implementacji na poziomie plików (advisory, nie pisze kodu).
- `code-reviewer` — stosuje checklisty z `.agents/skills/` do diffa.
- `doc-keeper` — read-only steward dokumentacji (co trzeba zaktualizować).
- `doc-writer` — **jedyny piszący**, ograniczony do dokumentów.

---

## 4. Slash-komenda — anatomia + wzorzec orkiestracji

```markdown
---
description: ...            # pokazywane na liście /
argument-hint: ...          # podpowiedź argumentu
model: opus
---
# <Nazwa workflow>
... $ARGUMENTS ...          # wstrzykuje to, co user wpisze po /komendzie
## Core principles
## Phase 1: ... → Phase N   # fazowy przepis
```

**Komenda jako dyrygent — sedno orkiestracji:**
- *„Use the subagents — launch them, don't do their jobs by hand."*
- Dobór specjalisty do fazy: Exploration → `code-explorer`(+`domain-expert`); Design → 1–2 `code-architect`;
  Quality → 2–3 `code-reviewer` **równolegle**, każdy czyta swój skill.
- **Równoległość:** niezależne przeszukania/review puszczaj jednocześnie (backend + frontend naraz).
- **Raport orientuje, pliki budują kontekst:** subagent mówi *gdzie patrzeć* → potem RODZIC czyta
  kluczowe pliki, żeby mieć je w SWOIM kontekście do decyzji.
- **Tylko jeden agent pisze i robi to sam:** równoległe pisanie do plików = konflikty.

---

## 5. Jak tworzyć i wersjonować

- **Interaktywnie:** `/agents` (kreator) — da generyk; potem dosztukuj `Orientation`, granice i format
  outputu ręcznie.
- **Ręcznie:** nowy `.md` z frontmatterem w `.claude/agents/` lub `.claude/commands/` (skopiuj szkielet).
- **Skille:** użyj skilla `skill-creator` do tworzenia/optymalizacji skilli i ich opisów.
- **Zespołowo (jak w Newcode-Aurora):** odignoruj `.claude/` w repo (zostaw w `.gitignore`:
  `settings.local.json`, `tmp/`, lokalne locki), commituj `agents/` + `commands/` + `docs/`, żeby cały
  team miał te same. Iteruj — to żywe prompty, nie kod jednorazowy.

---

## 6. Szybki start w nowym projekcie

1. `cp ~/.claude/templates/subagent.template.md <repo>/.claude/agents/code-explorer.md` i wypełnij.
2. Dodaj 1 dyrygenta-komendę, która woła Twoich agentów fazami.
3. Wypełnij `Orientation` realnymi faktami repo (gdzie co leży) — to najwięcej daje.
4. Odpal, obserwuj raport vs. co potem czytasz, dostrajaj `description` i `Output format`.
