# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Model Selection Policy

La fiecare prompt, evaluează complexitatea task-ului și alege modelul potrivit:

### Haiku (`claude-haiku-4-5-20251001`)
Folosit pentru sarcini simple și rapide:
- Răspunsuri scurte, întrebări factuale
- Formatare, reformulare, traduceri simple
- Completări de cod triviale (un liner, rename, etc.)
- Generare de date mock / fixture-uri

### Sonnet (`claude-sonnet-4-6`) — implicit
Folosit pentru sarcini de complexitate medie:
- Implementare de funcții și componente noi
- Debugging și refactoring moderat
- Explicații tehnice detaliate
- Review de cod, generare de teste

### Opus (`claude-opus-4-6`)
Rezervat exclusiv pentru sarcini de înaltă complexitate:
- Proiectare arhitecturală sau decizii de sistem
- Debugging complex cu cauze greu de identificat
- Analiză profundă a unor codebaze mari
- Sarcini care necesită raționament în mai mulți pași

> **Regulă:** Dacă Haiku poate face task-ul corect, nu folosi Sonnet. Dacă Sonnet poate face task-ul corect, nu folosi Opus.

## Token Usage Tracking

La finalul fiecărui răspuns, afișează un sumar de consum:

```
📊 Token usage — input: X | output: Y | total: Z
💳 Plan remaining: ~N tokens (estimat)
```

- **Input tokens**: tokenii trimiși către model (prompt + context)
- **Output tokens**: tokenii generați de model (răspunsul)
- **Plan remaining**: estimare bazată pe limita planului curent minus totalul acumulat în sesiune

Dacă nu ai acces direct la metadatele API, afișează valorile disponibile din răspunsul curent și menționează că estimarea planului este aproximativă.

---

## Repository Status

This repository is currently empty. When project files are added, update this file with:

- Build, lint, and test commands
- High-level architecture overview
- Key components and how they interact
