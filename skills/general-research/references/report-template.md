# Report Templates

Szablony raportów dla różnych scope researchu.

---

## Minimal Template

Dla prostych tematów (quick overview, single focused question).

```markdown
# Research: [Nazwa tematu]

**Data:** [YYYY-MM-DD]
**Autor:** Claude Code (General Research Skill)

## Executive Summary
[2-3 zdania: o co pytał użytkownik i główne wnioski]

## Key Findings

[Najważniejsze informacje które znalazłeś, pogrupowane logicznie]

## Recommendations

**Dla [kontekst użytkownika]:**
1. [Konkretna rekomendacja]
2. [Konkretna rekomendacja]

## Sources

1. [Tytuł](URL) - [typ źródła]
2. [Tytuł](URL) - [typ źródła]
```

---

## Standard Template

Dla większości researchy (balanced scope, clear topic).

```markdown
# Research: [Nazwa tematu]

**Data:** [YYYY-MM-DD]
**Autor:** Claude Code (General Research Skill)

## Executive Summary
[2-3 zdania: o co pytał użytkownik i co znalazłem]

## Cel researchu
[Czego użytkownik szukał i dlaczego]

## Kluczowe pytania
1. [Pytanie 1]
2. [Pytanie 2]
3. [Pytanie 3]

---

## Findings

### [Temat/Aspekt 1]
**Główne wnioski:**
- [Wniosek z analizy wielu źródeł]
- [Wniosek]

**Szczegóły:**
[Pogłębione informacje]

**Źródła:** [1], [3], [5]

### [Temat/Aspekt 2]
[...]

---

## Wzorce i konsensus

**Co jest zgodne między źródłami:**
- [Wzorzec 1] - potwierdzone przez [źródła X, Y, Z]
- [Wzorzec 2]

**Gdzie są rozbieżności:**
- [Rozbieżność] - źródła [A] mówią X, źródła [B] mówią Y
- Context: [wyjaśnienie różnicy]

---

## Best Practices

1. **[Praktyka 1]**
   - Dlaczego: [uzasadnienie]
   - Źródła: [1], [2], [4]

2. **[Praktyka 2]**
   [...]

---

## Rekomendacje

**Dla [kontekst użytkownika]:**

1. **[Rekomendacja 1]** (Priorytet: High)
   - Dlaczego: [uzasadnienie]
   - Co zrobić: [konkretne kroki]

2. **[Rekomendacja 2]** (Priorytet: Medium)
   [...]

---

## Źródła

### Główne źródła
1. [Tytuł](URL) - [typ: dokumentacja/blog/case study] (Tier 1)
2. [Tytuł](URL) - [typ] (Tier 2)

### Dodatkowe źródła
[...]
```

---

## Extended Template

Dla złożonych researchy (comprehensive analysis, multiple aspects, critical decisions).

```markdown
# Research: [Nazwa tematu]

**Data:** [YYYY-MM-DD]
**Autor:** Claude Code (General Research Skill)

## Executive Summary
[2-3 zdania: o co pytał użytkownik i co znalazłem]

## Cel researchu
[Czego użytkownik szukał i dlaczego]

## Kluczowe pytania
1. [Pytanie 1]
2. [Pytanie 2]
3. [Pytanie 3]

---

## Findings

### [Temat/Aspekt 1]
**Główne wnioski:**
- [Wniosek z analizy wielu źródeł]

**Szczegóły:**
[Pogłębione informacje]

**Źródła:** [1], [3], [5]

### [Temat/Aspekt 2]
[...]

---

## Wzorce i konsensus

**Co jest zgodne między źródłami:**
- [Wzorzec 1] - potwierdzone przez [źródła]
- [Wzorzec 2]

**Gdzie są rozbieżności:**
- [Rozbieżność] - wyjaśnienie context i różnic

---

## Best Practices

1. **[Praktyka 1]**
   - Dlaczego: [uzasadnienie]
   - Kiedy używać: [context]
   - Źródła: [linki]

2. **[Praktyka 2]**
   [...]

---

## Common Pitfalls / Red Flags

⚠️ **[Pitfall 1]**
- Opis problemu
- Jak go uniknąć
- Źródła: [linki]

⚠️ **[Pitfall 2]**
[...]

---

## Rekomendacje

**Dla [kontekst użytkownika]:**

1. **[Rekomendacja 1]** (Priorytet: High)
   - Dlaczego: [uzasadnienie]
   - Co zrobić: [konkretne kroki]
   - Trade-offs: [co trzeba wziąć pod uwagę]

2. **[Rekomendacja 2]** (Priorytet: Medium)
   [...]

---

## Dodatkowe zasoby

**Do dalszej lektury:**
- [Zasób 1](URL) - dlaczego warto
- [Zasób 2](URL) - dlaczego warto

**Narzędzia/Libraries:**
- [Narzędzie 1](URL) - opis i use case
- [Narzędzie 2](URL) - opis i use case

---

## Źródła

### Główne źródła (Tier 1-2)
1. [Tytuł](URL) - [typ: dokumentacja/blog/case study] (Tier 1)
2. [Tytuł](URL) - [typ] (Tier 2)

### Supporting sources (Tier 3)
[...]

### Dodatkowe źródła
[...]

---

## Notatki metodologiczne

**Zakres researchu:**
- Included: [co było included]
- Excluded: [co było excluded i dlaczego]

**Ograniczenia:**
- [Ograniczenie 1 - np. brak dostępu do paid sources]
- [Ograniczenie 2]

**Data ważności:**
Informacje aktualne na [data]. Dla tematów tech, rekomendowane ponowne sprawdzenie za [timeframe np. 6 miesięcy].
```

---

---

## Strategic Template

Dla analizy strategicznej firmy przez frameworki biznesowe (`--mode=strategy`).

```markdown
# Analiza Strategiczna: [Nazwa firmy]

**Data:** [YYYY-MM-DD]
**Dane źródłowe:** [linki do plików .research/ użytych jako input]

---

## Executive Summary

[3-5 zdań: gdzie firma jest teraz, jaka jest jej największa szansa, co powinna zrobić jako priorytet]

---

## WARSTWA 1: DIAGNOZA

### SWOT

| | Pozytywne | Negatywne |
|---|---|---|
| **Wewnętrzne** | **Strengths** (mocne strony) | **Weaknesses** (słabe strony) |
| | S1: ... | W1: ... |
| | S2: ... | W2: ... |
| **Zewnętrzne** | **Opportunities** (szanse) | **Threats** (zagrożenia) |
| | O1: ... | T1: ... |
| | O2: ... | T2: ... |

**Kluczowy insight ze SWOT:**
> [1 zdanie: najważniejszy wniosek który wynika z kombinacji S+O lub W+T]

---

### Porter's Five Forces

| Siła | Natężenie | Uzasadnienie |
|---|---|---|
| Rywalizacja w branży | 🔴 Wysokie / 🟡 Średnie / 🟢 Niskie | [dane] |
| Zagrożenie nowych graczy | 🔴/🟡/🟢 | [dane] |
| Siła nabywców (klientów) | 🔴/🟡/🟢 | [dane] |
| Siła dostawców | 🔴/🟡/🟢 | [dane] |
| Zagrożenie substytutów | 🔴/🟡/🟢 | [dane] |

**Kluczowy insight z Porter's:**
> [co z tego wynika dla strategii — na które siły firma może wpłynąć?]

---

## WARSTWA 2: POZYCJONOWANIE

### Blue Ocean — Siatka Eliminuj-Redukuj-Podnieś-Stwórz

| Działanie | Co? | Dlaczego? |
|---|---|---|
| **ELIMINUJ** | [element branży] | [uzasadnienie] |
| **REDUKUJ** | [element branży] | [uzasadnienie] |
| **PODNIEŚ** | [element branży] | [uzasadnienie] |
| **STWÓRZ** | [nowy element] | [uzasadnienie] |

**Kluczowy insight z Blue Ocean:**
> [gdzie jest "błękitny ocean" — przestrzeń bez bezpośredniej konkurencji?]

---

### Ansoff Matrix — Kierunki Wzrostu

| | Obecne produkty | Nowe produkty |
|---|---|---|
| **Obecny rynek** | 🟢 **Penetracja rynku** [opis możliwości] | 🟡 **Rozwój produktu** [opis możliwości] |
| **Nowy rynek** | 🟡 **Rozwój rynku** [opis możliwości] | 🔴 **Dywersyfikacja** [opis możliwości] |

**Rekomendowany kierunek:** [który quadrant i dlaczego]

---

## WARSTWA 3: KLIENT I EGZEKUCJA

### Jobs-to-be-Done

**Kto jest głównym klientem?**
[Opis segmentu]

| Typ Job | Job | Priorytet |
|---|---|---|
| **Functional** | [co klient chce osiągnąć] | Wysoki/Średni/Niski |
| **Functional** | ... | |
| **Emotional** | [jak klient chce się czuć] | |
| **Emotional** | ... | |
| **Social** | [jak chce być postrzegany] | |

**Pains (czego klient chce uniknąć):**
- P1: ...
- P2: ...

**Gains (co klient chce zyskać):**
- G1: ...
- G2: ...

---

### Value Proposition Canvas

**Propozycja wartości firmy:**

| Elementy oferty | Czy adresuje Pain? | Czy tworzy Gain? |
|---|---|---|
| [Produkt/usługa 1] | ✅/❌ [Pain #] | ✅/❌ [Gain #] |
| [Produkt/usługa 2] | ... | ... |

**Fit Score:** [ile Painów jest zaadresowanych / ile Gainów tworzonych]

**Gap:** [czego firma NIE robi, a klient potrzebuje]

---

### Customer Journey Map

| Etap | Touchpoint | Emocje klienta | Pain Point | Szansa dla firmy |
|---|---|---|---|---|
| Świadomość | ... | ... | ... | ... |
| Rozważanie | ... | ... | ... | ... |
| Decyzja | ... | ... | ... | ... |
| Zakup/Wizyta | ... | ... | ... | ... |
| Po zakupie | ... | ... | ... | ... |
| Lojalność | ... | ... | ... | ... |
| Ambasador | ... | ... | ... | ... |

**Największy pain point na ścieżce:** [gdzie klient odpada lub jest niezadowolony?]

---

### Design Thinking — Kluczowe "How Might We"

Na podstawie analizy powyżej, najważniejsze pytania projektowe:

**HMW #1:** Jak możemy [problem]... żeby [outcome]?
**HMW #2:** Jak możemy...
**HMW #3:** Jak możemy...

**Top idee do prototypowania:**
1. [Idea z uzasadnieniem — dlaczego ta, nie inna]
2. [Idea]
3. [Idea]

---

## SYNTEZA STRATEGICZNA

### Diagnoza w 3 zdaniach

> [Zdanie 1: gdzie firma jest teraz i dlaczego]
> [Zdanie 2: jaka jest największa szansa / największe ryzyko]
> [Zdanie 3: co jest kluczową decyzją do podjęcia]

---

### Kierunki Wzrostu (z Ansoff + Blue Ocean)

**Kierunek 1 — [Nazwa]** *(priorytet: WYSOKI)*
- Co: [opis]
- Dlaczego: [uzasadnienie z danych]
- Jak: [pierwsze kroki]
- Ryzyko: [co może pójść nie tak]

**Kierunek 2 — [Nazwa]** *(priorytet: ŚREDNI)*
[analogicznie]

**Kierunek 3 — [Nazwa]** *(priorytet: NISKI / przyszłość)*
[analogicznie]

---

### Plan Działań

#### ⚡ Quick Wins (0–30 dni)

| Działanie | Cel | Miernik sukcesu | Właściciel |
|---|---|---|---|
| [Działanie] | [Co osiągnie] | [KPI] | [kto] |
| ... | | | |

#### 🎯 Strategic Bets (1–6 miesięcy)

| Inicjatywa | Cel strategiczny | Inwestycja | Oczekiwany zwrot |
|---|---|---|---|
| [Inicjatywa] | [Framework: kierunek wzrostu] | [czas/pieniądze] | [outcome] |
| ... | | | |

#### 🔭 Long Game (6–18 miesięcy)

| Kierunek | Warunek powodzenia | Milestone |
|---|---|---|
| [Kierunek] | [co musi być prawdą] | [jak poznamy że idziemy dobrze] |

---

### 🚨 Red Flags — Na Co Uważać

1. **[Ryzyko 1]** — [opis + co zrobić jeśli się zmaterializuje]
2. **[Ryzyko 2]** — [opis]
3. **[Ryzyko 3]** — [opis]

---

### 📊 KPI do Monitorowania

| Metryka | Obecny stan | Cel (3M) | Cel (12M) | Jak mierzyć |
|---|---|---|---|---|
| [Metryka 1] | [dane] | [cel] | [cel] | [narzędzie/metoda] |
| ... | | | | |

---

## Źródła danych

[Lista plików .research/ i innych danych użytych w analizie]
```

---

## Template selection guide

**Use Minimal when:**
- Simple, focused question
- Quick overview needed
- Limited scope (1-2 aspects)
- 3-5 sources sufficient

**Use Standard when:**
- Balanced research (most cases)
- Multiple aspects to cover
- Best practices needed
- 5-8 sources
- Decision-making context

**Use Extended when:**
- Complex, multi-faceted topic
- Critical business/technical decisions
- Need comprehensive analysis
- Multiple alternatives to compare
- 8+ sources
- Long-term implications

---

## Report writing tips

**Executive Summary:**
- Answer: What did user ask? What did you find? What should they do?
- Keep it actionable
- 2-3 sentences max

**Findings:**
- Group by logical themes/aspects
- Lead with conclusions, then details
- Always cite sources

**Patterns & Consensus:**
- This is your analysis, not just data collection
- Point out what's agreed vs. debated
- Explain WHY disagreements exist (context)

**Best Practices:**
- Explain the "why", not just "what"
- Include context: when to use, when not to use
- Cite authoritative sources

**Recommendations:**
- Make them actionable
- Prioritize (High/Medium/Low)
- Include concrete next steps
- Acknowledge trade-offs

**Sources:**
- Always include tier level
- Note the type (docs/blog/case study)
- Order by importance/tier
