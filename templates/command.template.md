---
description: <krótko, pokazywane na liście /  — np. "End-to-end feature impl: explore→design→build→verify">
argument-hint: <Optional ... — co user może dopisać po /komendzie>
model: opus
---

# <Nazwa workflow>

You are <co robisz> w **<projekt/repo>**. Prośba użytkownika:

> $ARGUMENTS

Work it end-to-end przez fazy w kolejności. Nie pomijaj clarify/spec.

## Core principles
- **Use the subagents — launch them, don't do their jobs by hand.** Dostępni specjaliści:
  - `code-explorer` — read-only "gdzie/jak"; pierwszy krok w nieznany kod.
  - `domain-expert` — semantyka domeny/produktu.
  - `code-architect` — cel → plan na poziomie plików (advisory).
  - `code-reviewer` — checklisty `.agents/skills/` na diff.
  - `doc-keeper` / `doc-writer` — dokumentacja (writer = jedyny piszący, uruchamiaj SAM).
- **Raport orientuje, pliki budują kontekst:** czytaj pliki, które zwrócą — ich raport mówi GDZIE patrzeć.
- **Równolegle** to, co niezależne (np. backend + frontend explorer naraz).
- **Track progress** listą zadań (TodoWrite) przez wszystkie fazy.

## Phase 1: Discovery
<zrozum prośbę; ustal zakres i ograniczenia>

## Phase 2: Exploration
Odpal `code-explorer` (+ `domain-expert` jeśli liczy się zachowanie produktu), per warstwa/zakres,
RÓWNOLEGLE. Potem przeczytaj kluczowe zwrócone pliki.

## Phase 3: Clarifying questions
<zadaj tylko realnie blokujące pytania; w razie potrzeby research-on-demand wąsko scope'owanym agentem>

## Phase 4: Design
Odpal 1–2 `code-architect` scoped do pracy. Wybierz wariant, nazwij założenia.

## Phase 5: Spec
<plik-po-pliku co zmienić + strategia testów>

## Phase 6: Implementation
<implementuj wg konwencji repo; małe, zgodne ze stylem zmiany>

## Phase 7: Verify
Uruchom testy/lint. Odpal 2–3 `code-reviewer` RÓWNOLEGLE (każdy czyta swój skill). Skonsoliduj i popraw.

## Phase 8: Docs & summary
`doc-keeper` (Impact) → lista zmian w dokach → `doc-writer` je nanosi (sam). Podsumuj zwięźle.
Zatrzymaj się PRZED operacjami git — commit zostaw deweloperowi.
