# 📘 Jak zainstalować skille — instrukcja krok po kroku

Ta instrukcja przeprowadzi Cię przez instalację gotowych umiejętności (*skilli*) dla Claude Code.
Nie musisz znać się na programowaniu. Zajmie ok. **5 minut**.

---

## ✅ Krok 0: Sprawdź, czy masz potrzebne narzędzia

Zanim zaczniesz, upewnij się, że na komputerze są **3 darmowe narzędzia**. Otwórz **Terminal**
(na Macu: `Cmd + spacja`, wpisz „Terminal", Enter) i sprawdź każde po kolei.

### 1. Claude Code (podstawa — bez tego nic nie ruszy)
```
claude --version
```
- Jeśli pokaże numer wersji → masz ✅
- Jeśli „command not found" → zainstaluj Claude Code według oficjalnej instrukcji Anthropic, a potem wróć tutaj.

### 2. Git (potrzebny do pobrania paczki)
```
git --version
```
- Jeśli pokaże numer wersji → masz ✅
- Jeśli brak:
  - **Mac:** wpisz `xcode-select --install` i potwierdź (instaluje się sam)
  - **Windows:** pobierz z **git-scm.com** i zainstaluj

### 3. Python (potrzebny do raportów PDF i analizy stron) — *opcjonalny*
```
python3 --version
```
- Jeśli pokaże `Python 3.9` lub wyżej → masz ✅
- Jeśli brak → pobierz z **python.org** (wersja 3.9+).

> ℹ️ **Ważne:** Python jest potrzebny **tylko** do mocniejszych funkcji — generowania
> raportów **PDF**, analizy stron internetowych na żywo i zrzutów ekranu. **Większość skilli**
> (strategie, teksty reklam, e-maile, pomysły, audyty) działa **bez Pythona**. Możesz go
> doinstalować później, kiedy będzie potrzebny.

---

## 📥 Krok 1: Pobierz paczkę i otwórz w Claude Code

W Terminalu wpisz te trzy linijki, jedna po drugiej (po każdej naciśnij Enter):

```
git clone https://github.com/Sztukamarketingu/claude-skills-kurs.git
cd claude-skills-kurs
claude
```

Co robi każda linijka:
1. **pobiera** paczkę na komputer
2. **wchodzi** do pobranego folderu
3. **uruchamia** Claude Code w tym folderze

---

## 🪄 Krok 2: Napisz „zaczynamy"

Gdy Claude Code się otworzy, **sam Cię przywita** i zapyta, czym się zajmujesz. Po prostu napisz:

```
zaczynamy
```

Dalej asystent poprowadzi Cię za rękę:
- zapyta, co robisz (reklamy? marketing? automatyzacje? grafika?),
- wytłumaczy, do czego służy dana paczka,
- zainstaluje **tylko to, czego potrzebujesz**,
- pokaże, jak używać skilli.

---

## 🔄 Krok 3: Zrestartuj Claude Code

Po instalacji asystent poprosi Cię o restart. Wpisz `/exit`, a potem ponownie `claude`
w tym samym folderze. To konieczne, żeby nowe skille się załadowały.

---

## 💻 A jeśli używasz aplikacji Claude Code, nie terminala?

Powyższa instrukcja opisuje **Claude Code w terminalu** (czarne okno). Jeśli pracujesz
w **aplikacji Claude Code** — zwykłym oknie programu z polem do pisania — zmieniają się
dwie rzeczy.

**1. Jak otworzyć paczkę.** Pobierz ją tak jak w Kroku 1 (te trzy linijki wpisz
we wbudowanym terminalu aplikacji: menu *Views → Terminal*, albo skrót Ctrl + `` ` ``).
Potem otwórz folder `claude-skills-kurs` jako projekt w aplikacji i napisz **„zaczynamy"**.

**2. Jak przebiega instalacja.** Komenda `/plugin` w aplikacji **nie istnieje** — jest tylko
w wersji terminalowej. Asystent o tym wie: zapyta, gdzie pracujesz, i w aplikacji
**zainstaluje paczkę za Ciebie**, bez wpisywania komend.

Gdybyś chciał zrobić to sam, wpisz we wbudowanym terminalu:

```
claude plugin marketplace add Sztukamarketingu/claude-skills-kurs
claude plugin install reklamy-pack@claude-skills-kurs
```

(Zamień `reklamy-pack` na swoją paczkę.) To komendy powłoki, nie slash-komendy — dlatego
działają również w aplikacji.

**3. Restart.** Zamiast `/exit` po prostu zacznij nową rozmowę w tym samym folderze.
Możesz też wpisać `/reload-plugins` w polu wiadomości — przeładuje skille od razu.

---

## ▶️ Jak używać skilli

**Nie musisz pamiętać nazw.** Po prostu opisz, co chcesz zrobić, np.:

- *„przeanalizuj reklamy konkurencji dla mojastrona.pl"*
- *„napisz mi 5 e-maili powitalnych do nowych klientów"*
- *„zrób kalendarz postów na Instagrama na miesiąc"*

Claude sam wybierze właściwy skill. 🎯

---

## 🆘 Coś nie działa?

| Problem | Rozwiązanie |
|---|---|
| `command not found: git` | Zainstaluj git (patrz Krok 0, pkt 2) |
| `command not found: claude` | Zainstaluj Claude Code (Krok 0, pkt 1) |
| Skille się nie pojawiły | Terminal: `/exit`, potem `claude`. Aplikacja: nowa rozmowa albo `/reload-plugins` |
| `/plugin` — nie ma takiej komendy | Jesteś w aplikacji, nie w terminalu. Patrz sekcja „A jeśli używasz aplikacji Claude Code" |
| Chcę raporty PDF, a nie działają | Doinstaluj Python (Krok 0, pkt 3), potem poproś asystenta o instalację bibliotek |

---

## 🔧 Dla zaawansowanych: instalacja przez `/plugin`

Jeśli wolisz pominąć asystenta, w Claude Code **uruchomionym w terminalu** możesz wpisać wprost
(w aplikacji użyj komend `claude plugin …` z sekcji wyżej):

```
/plugin marketplace add Sztukamarketingu/claude-skills-kurs
/plugin install reklamy-pack@claude-skills-kurs
```

Dostępne paczki: `reklamy-pack`, `marketing-pack`, `n8n-pack`, `projektowanie-pack`,
`research-pack`, `wszystko`, `reklamy-google`, `reklamy-meta`.

---

Masz pytania? Napisz: **kontakt@sztukamarketingu.pl**
