# 🎓 Skille dla Claude Code — paczka kursowa

Gotowe umiejętności (*skille*) dla **Claude Code** dla osób od **marketingu, reklamy i
automatyzacji** — bez znajomości kodu. Część kursu Claude Code.

Po zainstalowaniu Claude potrafi m.in. zbudować strategię reklamową, zrobić audyt SEO strony,
napisać sekwencję e-maili, zaplanować kampanię na Facebooku czy pomóc zbudować automatyzację w n8n.

---

## ✨ Najprościej: pozwól, żeby Claude Cię poprowadził

Ta paczka ma **wbudowanego asystenta instalacji**. Wystarczy, że otworzysz ją w Claude Code, a on
sam przywita Cię i przeprowadzi krok po kroku — zapyta czym się zajmujesz i zainstaluje tylko to,
czego potrzebujesz.

```
git clone https://github.com/Sztukamarketingu/claude-skills-kurs.git
cd claude-skills-kurs
claude
```

Po otwarciu po prostu napisz **„zaczynamy"** — resztą zajmie się asystent. 🪄

Jeśli pracujesz w **aplikacji Claude Code** (zwykłe okno programu, nie terminal): pobierz
paczkę powyższymi komendami, a potem otwórz folder `claude-skills-kurs` jako projekt
w aplikacji i napisz **„zaczynamy"**. Asystent sam rozpozna, że jesteś w aplikacji,
i poprowadzi Cię właściwą drogą. Szczegóły niżej: [Instalacja w aplikacji](#-instalacja-w-aplikacji-claude-code).

> 📘 **Pierwszy raz?** Pełna instrukcja krok po kroku (ze sprawdzeniem wymagań: git i Python)
> jest w pliku [`INSTRUKCJA.md`](INSTRUKCJA.md).

---

## 📦 Co jest w środku — paczki tematyczne

Instalujesz tylko to, co Ci potrzebne:

| Paczka | Dla kogo | Ile skilli |
|---|---|---|
| **reklamy-pack** | Reklamy Google, Meta, TikTok, LinkedIn | 23 |
| **marketing-pack** | Strona, SEO, treści, e-maile, social media | 15 |
| **n8n-pack** | Automatyzacje w n8n | 7 |
| **projektowanie-pack** | Grafiki, plakaty, UI/UX | 2 |
| **research-pack** | Badania i ulepszanie skilli | 2 |
| **wszystko** | Cały zestaw naraz | 49 |

Dodatkowo mniejsze paczki: **reklamy-google**, **reklamy-meta** (dla skupionych na jednej platformie).

Pełna lista z opisami i przykładami: [`references/katalog-skilli.md`](references/katalog-skilli.md).

---

## 🛠️ Instalacja ręczna (dwa sposoby)

### Sposób 1 — przez `/plugin` (w Claude Code uruchomionym **w terminalu**)

W Claude Code wpisz:

```
/plugin marketplace add Sztukamarketingu/claude-skills-kurs
/plugin install reklamy-pack@claude-skills-kurs
```

(Zamień `reklamy-pack` na dowolną paczkę z tabeli powyżej.) Po instalacji **zrestartuj Claude
Code** (`/exit` i otwórz ponownie).

> ⚠️ Komenda `/plugin` działa **tylko w Claude Code uruchomionym w terminalu**. W oknie czatu
> aplikacji Claude Code jej nie ma — tam użyj sposobu opisanego w sekcji
> [Instalacja w aplikacji](#-instalacja-w-aplikacji-claude-code).

### Sposób 2 — kopiowanie plików

```
git clone https://github.com/Sztukamarketingu/claude-skills-kurs.git
cp -r claude-skills-kurs/skills/* ~/.claude/skills/
```

To skopiuje **wszystkie** skille do Twojego Claude Code. Zrestartuj Claude Code, żeby się załadowały.

---

## 💻 Instalacja w aplikacji Claude Code

Jeśli używasz **aplikacji Claude Code** na komputerze (zwykłe okno programu, nie czarne okno
terminala), komenda `/plugin` jest niedostępna. Masz dwie drogi — obie równie dobre.

### Droga 1 — niech zrobi to za Ciebie asystent (najprościej)

Otwórz folder `claude-skills-kurs` jako projekt w aplikacji i napisz **„zaczynamy"**.
Asystent zapyta, czym się zajmujesz, i **zainstaluje wybraną paczkę sam** — nic nie wpisujesz.

### Droga 2 — dwie komendy we wbudowanym terminalu

Otwórz wbudowany terminal aplikacji (menu *Views → Terminal*, albo skrót Ctrl + `` ` ``)
i wpisz:

```
claude plugin marketplace add Sztukamarketingu/claude-skills-kurs
claude plugin install reklamy-pack@claude-skills-kurs
```

To **komendy powłoki**, nie slash-komendy — dlatego działają wszędzie, również w aplikacji.
Zamień `reklamy-pack` na wybraną paczkę.

Po instalacji zacznij nową rozmowę w tym samym folderze (albo wpisz `/reload-plugins`
w polu wiadomości), żeby nowe skille się pojawiły.

---

## ▶️ Jak używać skilli

Nie musisz pamiętać nazw. **Opisz, co chcesz zrobić**, np.:

- „przeanalizuj reklamy konkurencji dla mojastrona.pl"
- „napisz mi 5 e-maili powitalnych do nowych klientów"
- „zrób kalendarz postów na Instagrama na miesiąc"

Claude sam wybierze właściwy skill. Możesz też wpisać nazwę wprost, np. `ads-google`.

---

## 📄 Licencja i źródła

Kod tego repozytorium: licencja **MIT** (patrz [`LICENSE`](LICENSE)).
Niektóre skille pochodzą z zewnętrznych źródeł i mają własne licencje —
szczegóły w [`ATTRIBUTIONS.md`](ATTRIBUTIONS.md).

---

Autor: **Tomasz Szwecki — Sztuka Marketingu** · kontakt@sztukamarketingu.pl
