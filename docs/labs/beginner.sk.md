# STU FEI — Beginner Track

Päť labov · spolu ~120 minút · Predchádzajúca skúsenosť s Bobom nie je potrebná

---

## Prehľad tracku

| # | Lab | Čas | Cieľ |
|---|---|---|---|
| B1 | **Preskúmajte režimy a vytvorte uvítaciu aplikáciu STU FEI** | 25 min | Spoznajte tri režimy Boba vytvorením uvítacej stránky s konfetami |
| B2 | **Vytvorte kvíz STU FEI: naučte sa písať dobré prompty** | 25 min | Naučte sa písať jasné prompty a vylepšovať aplikáciu po malých krokoch — bez inštalácie |
| B3 | **Vytvorte graf štúdia s npm: prvý projekt s balíčkami** | 25 min | Nainštalujte hotovú knižnicu pomocou npm a spustite lokálny projekt s Vite |
| B4 | **Pripojte a rozšírte Galaxium Travels: lety s prestupmi** | 25 min | Pridajte skutočnú funkciu do full-stack aplikácie postupom Ask → Plan → Agent |
| B5 | **Výber dátumu, zoradenie podľa ceny a rezervačný agent** | 20 min | Tri rýchle vylepšenia, v ktorých Bob rieši UI, logiku a simulovanú AI |

!!! tip "Ako používať túto príručku"
    Laby B1–B3 sú jednoduchšie, B4–B5 o niečo náročnejšie. Môžete ich prejsť postupne, alebo si vybrať tie, s ktorými sa cítite najlepšie. Ak vám niektorý lab príde príliš jednoduchý, môžete ho preskočiť. Každý blok s promptom si môžete skopírovať — kliknite na ikonu kopírovania v pravom hornom rohu ľubovoľného bloku kódu.

---

## Požiadavky

- [ ] Nainštalovaný a prihlásený **IBM Bob IDE** — stiahnite si ho z [bob.ibm.com/download](https://bob.ibm.com/download) — podrobnosti nájdete v časti [Príprava](../setup.md)

---

## Lab B1 — Preskúmajte režimy a vytvorte uvítaciu aplikáciu STU FEI

**25 minút** · Skúsenosť s programovaním nie je potrebná

### Čo sa naučíte

Tri režimy Boba — **Ask**, **Plan** a **Agent** — majú každý svoju osobitnú úlohu. Tento lab rozdiel zhmotní tým, že všetky tri použijete na vytvorenie jednej malej aplikácie.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#1a56db', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#1a56db', 'lineColor': '#6b7280', 'mainBkg': '#1a56db', 'nodeBorder': '#1a56db', 'clusterBkg': '#1e3a5f', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent'}}}%%
flowchart LR
    A["🔍 Režim Ask\nPoznajte režimy"] --> P["📋 Režim Plan\nNavrhnite aplikáciu"] --> G["⚙️ Režim Agent\nVytvorte ju"]
    classDef node fill:#1a56db,color:#fff,stroke:#1a56db
    class A,P,G node
```

### Prečo používať tri režimy namiesto jedného?

Rozdelenie práce medzi režimy je **osvedčený vývojársky postup**, nie len zvláštnosť Boba. Každý režim má zámerne iné oprávnenia na nástroje:

- **Ask** môže čítať súbory, ale nemôže zapisovať ani spúšťať príkazy — bezpečný na skúmanie a otázky
- **Plan** môže čítať súbory a zapisovať dokumentáciu (napr. súbory plánu `.md`), ale nemôže spúšťať príkazy shellu — ideálny na návrh bez vedľajších účinkov
- **Agent** môže čítať, zapisovať aj spúšťať príkazy — plná sila autonómneho programátorského agenta

Použitie správneho režimu pre každú fázu robí kroky Boba **predvídateľnými, kontrolovateľnými a vratnými**. Keď prototypujete v režime Ask, nič sa nepokazí. Keď finalizujete v režime Agent, každá akcia je zámerná.

### Krok 1 — Režim Ask: pochopte režimy

1. Vytvorte na svojom počítači nový prázdny priečinok (napr. `stu-fei-welcome`)
2. Spustite **IBM Bob** a otvorte tento priečinok ako svoj projekt (**File → Open Folder…**, vyberte priečinok)

    !!! info "Zobrazil sa „Restricted Mode“ alebo otázka, či dôverujete autorom súborov?"
        Bob môže po otvorení priečinka zobraziť hore pruh **Restricted Mode is intended for safe code browsing. Trust this folder to enable all features.** alebo okno s otázkou, či dôverujete autorom súborov. V Restricted Mode sú niektoré funkcie vypnuté, preto priečinok odblokujte:

        - v okne s otázkou vyberte **Yes, I trust the authors**
        - alebo v hornom pruhu kliknite na **Manage**, v okne **Workspace Trust** kliknite na **Trust** (alebo stlačte `⌘` + `Enter`)

        Je to váš vlastný priečinok, ktorý ste práve vytvorili, takže mu môžete dôverovať. Dôverujte len priečinkom, ktorých pôvod poznáte.

3. Chat s Bobom je zvyčajne otvorený hneď po spustení — je to panel na pravej strane okna s poľom na zadávanie správ dole. Ak ho nevidíte, kliknite na ikonu Boba vedľa navigačného panela alebo použite skratku `Option + Command + B` (macOS) / `Ctrl + Alt + B` (Windows, Linux).
4. Vyberte režim **Ask** — výber režimu je na tlačidle **+** pod poľom na zadávanie správ. Režim môžete prepnúť aj skratkou `⌘` + `.` (macOS) alebo `Ctrl` + `.` (Windows, Linux).
5. Odošlite tento prompt:

    ```
    Aké sú tri vstavané režimy Boba, aké nástroje každý z nich povoľuje
    a kedy mám ktorý použiť?
    ```

**Pozorujte:** Bob poskytne jasnú odpoveď, ale nemôže vytvárať súbory ani spúšťať príkazy.
Režim Ask je zámerne len na čítanie — ideálny na otázky a skúmanie.

!!! info "Ask = len na čítanie"
    Režim Ask nemá skupiny nástrojov `edit` ani `command`. Bob vidí váš kód, ale nemôže ho meniť. Je to najbezpečnejší režim, keď chcete odpovede bez rizika neúmyselných zmien.

### Krok 2 — Režim Plan: navrhnite aplikáciu

1. Na tlačidle **+** pod poľom na zadávanie správ prepnite na režim **Plan**
2. Odošlite tento prompt:

    ```
    Naplánuj jednoduchú webovú stránku s názvom "STU FEI Welcome" v jedinom súbore index.html.
    Mala by zobrazovať celoobrazovkovú uvítaciu stránku s:
    - Pozadím v modrej farbe IBM Bob (#0f62fe)
    - Bielym textom: "Welcome to STU FEI"
    - Podnadpisom: "Powered by IBM Bob"
    - Výbuchom konfiet po načítaní stránky

    Konfety musia používať iba CSS keyframe animácie a niekoľko riadkov čistého JavaScriptu —
    žiadne knižnice, žiadna inštalácia. Všetko zostane v tomto jednom súbore. Priprav zoznam častí stránky, prístup k CSS animáciám a spôsob organizácie súboru.
    ```

3. Ak Bob požiada o povolenie (napríklad na zapísanie plánu do súboru), kliknite na **Approve** a schváľte zmenu

**Pozorujte:** Bob vytvorí podrobný plán — časti stránky, stratégiu CSS, štruktúru súboru. Režim Plan vie navrhovať, ale nie implementovať.

!!! info "Plan = návrh bez vedľajších účinkov"
    Režim Plan môže čítať súbory a zapisovať dokumentáciu (napr. poznámky k plánu alebo súbory `.md`), ale nemôže spúšťať príkazy shellu ani meniť zdrojový kód. Použite ho na spoločný návrh s Bobom ešte pred samotnou implementáciou. Dobrý prompt na plánovanie vás ušetrí nákladných zmien smeru uprostred práce.

!!! tip "Prečo plánovať pred vytváraním?"
    Ak Bobovi najprv zadáte plánovanie, získate možnosť posúdiť a upresniť postup. Ak plán nevyzerá dobre, opravíte ho tu — nie potom, čo Bob napíše 15 súborov. Je to rovnaká disciplína ako písanie návrhového dokumentu pred otvorením editora.

### Krok 3 — Režim Agent: implementácia

1. Prepnite na režim **Agent**
2. Odošlite tento prompt:

    ```
    Implementuj plán, ktorý si práve navrhol.
    Vytvor jediný súbor index.html s modrou farebnou schémou IBM Bob,
    uvítacím textom a konfetami: približne 40 náhodne zafarbených
    a umiestnených elementov <span> animovaných pomocou CSS keyframes,
    ktoré vytvorí niekoľko riadkov čistého JavaScriptu. Žiadne knižnice, žiadna inštalácia.
    ```

3. Bob požiada o povolenie na vytvorenie súboru — kliknite na **Approve** a schváľte zmenu

**Pozorujte:**

- Bob vytvorí v priečinku jeden súbor, `index.html`
- Obsahuje uvítacie rozloženie, CSS animáciu konfiet a niekoľko riadkov JavaScriptu, ktoré vygenerujú ~40 elementov `<span>` s náhodnými farbami, pozíciami, rotáciou a postupne oneskorenými animáciami

!!! tip "Ručné schvaľovanie, alebo automatické schvaľovanie úprav?"
    Bob pred vytvorením súborov požiada o povolenie. Môžete si vybrať, ako postupovať:

    **Ručné schvaľovanie** (predvolené) — pred každou akciou kliknete na **Approve**.

    - ✅ Vidíte presne, čo Bob robí, a učíte sa z toho
    - ✅ Navrhovanú akciu môžete pred schválením upraviť alebo zamietnuť
    - ❌ Je to pomalšie — pri každej úprave musíte čakať a klikať

    **Automatické schvaľovanie úprav** — v nastaveniach Boba zapnete auto-approve pre **Edit files**.

    - ✅ Bob súbory vytvára a upravuje plynulo, bez čakania na vaše kliknutie
    - ❌ Máte menšiu kontrolu nad zmenami, čo môže viesť k nečakaným úpravám a strate údajov, ak nemáte backup alebo verziovanie (napr. Git)

### Krok 4 — Spustite ju

V zozname súborov (panel **Explorer** na ľavej strane okna Bob, kde vidíte súbory otvoreného priečinka; otvoríte ho ikonou súborov v hornej časti bočného panela) kliknite pravým tlačidlom na `index.html` a vyberte **Open in Integrated Browser** — stránka sa otvorí priamo v Bob a po načítaní by mali vybuchnúť konfety. Ak ich chcete vidieť znova, obnovte stránku tlačidlom refresh (↻) v hornej časti prehliadača.

!!! tip "Radšej vlastný prehliadač?"
    Kliknite pravým tlačidlom na `index.html`, vyberte **Copy Path** a vložte cestu ako odkaz do panela s adresou vo svojom prehliadači (napr. `file:///cesta/k/index.html`).

!!! tip "Konfety sa neobjavili?"
    Požiadajte Boba v režime Agent: `"Konfety sa nezobrazujú — skontroluj index.html a či sa zhodujú názvy CSS animácií."`

    **Toto je bežný iteratívny vývoj.** Prvé spustenia málokedy fungujú dokonale. Bob prečíta chybu, diagnostikuje ju a opraví — často jednou správou. Postup je: spustiť → pozorovať → vrátiť chybu Bobovi → opakovať.

### Krok 5 — Reflexia: začnite novú úlohu

Prepnite späť na režim **Ask**, kliknutím na tlačidlo **+ New task** v hornej časti chatu začnite novú konverzáciu a odošlite:

```
Čo by sa stalo, keby som vás požiadal o vytvorenie alebo úpravu
súboru v režime Ask namiesto režimu Agent?
```

!!! info "Prečo začať novú úlohu?"
    Bob má **kontextové okno s veľkosťou 270 000 tokenov** — veľký, ale konečný rozpočet. Každé prečítanie súboru, volanie nástroja a odpoveď spotrebúvajú tokeny. Začatie novej úlohy tlačidlom **+ New task** vám dá čistý štart pre novú tému. Stará konverzácia zostane v histórii, ale už nespotrebúva váš rozpočet.

    **Odporúčaný postup:** Začnite novú úlohu, keď meníte tému, dokončíte fázu vytvárania alebo spozorujete, že Bob začína strácať niť či si protirečí. Úlohy držte zamerané a krátke.

---

## Lab B2 — Vytvorte kvíz STU FEI: naučte sa písať dobré prompty

**25 minút** · Skúsenosť s programovaním nie je potrebná

### Čo sa naučíte

V Labe B1 ste sa naučili, **ktorý režim použiť**. V tomto labe sa naučíte, **ako sa s Bobom rozprávať**. Vytvoríte malú webovú stránku s kvízom — jeden súbor, ktorý otvoríte dvojklikom — a zistíte, že kvalita výsledku závisí najmä od kvality vášho promptu.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#1a56db', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#1a56db', 'lineColor': '#6b7280', 'mainBkg': '#1a56db', 'nodeBorder': '#1a56db', 'clusterBkg': '#1e3a5f', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent'}}}%%
flowchart LR
    A["🔍 Režim Ask\nNaučte sa recept na prompt"] --> G["⚙️ Režim Agent\nVytvorte kvíz"] --> I["🔁 Režim Agent\nVylepšujte ho po malých krokoch"] --> E["🔍 Režim Ask\nPochopte, čo Bob napísal"]
    classDef node fill:#1a56db,color:#fff,stroke:#1a56db
    class A,G,I,E node
```

### Prečo na prompte tak záleží?

Bob nevie čítať myšlienky. Ak napíšete *„urob kvíz“*, Bob musí hádať tému, počet otázok, vzhľad aj technológiu — a každý tip môže byť nesprávny. Dobrý prompt odpovedá na štyri jednoduché otázky:

| Časť | Na čo odpovedá | Príklad |
|---|---|---|
| **Cieľ** | Čo chcem? | Webovú stránku s kvízom |
| **Obsah** | Čo má byť vnútri? | 5 otázok o režimoch Boba, 3 odpovede ku každej |
| **Vzhľad** | Ako to má vyzerať? | Modré pozadie `#0f62fe`, biely text, veľké tlačidlá |
| **Obmedzenia** | Čo Bob *nesmie* robiť? | Iba jeden súbor, žiadne knižnice, bez internetu |

### Krok 1 — Režim Ask: naučte sa recept

1. Vytvorte na svojom počítači nový prázdny priečinok (napr. `stu-fei-quiz`)
2. Otvorte ho v **IBM Bob** (**File → Open Folder…**). Ak sa zobrazí Restricted Mode, kliknite na **Trust** (pozrite Lab B1, krok 1)
3. V chate s Bobom (panel na pravej strane okna s poľom na zadávanie správ) vyberte na tlačidle **+** pod týmto poľom režim **Ask** a odošlite:

```
Nikdy som neprogramoval. Vysvetli jednoduchými slovami, čo robí dobrý prompt
pre AI asistenta na programovanie. Daj mi krátky recept, ktorý môžem
opakovane používať, spolu s jedným príkladom pre webovú stránku.
```

**Pozorujte:** Bob vysvetlí myšlienku bežným jazykom a nič nezapíše na disk — režim Ask je len na čítanie.

### Krok 2 — Režim Agent: vytvorte kvíz

1. Prepnite na režim **Agent**
2. Odošlite tento prompt — všimnite si, že obsahuje všetky štyri časti receptu:

```
Vytvor webovú stránku s kvízom v jedinom súbore s názvom index.html.

Obsah: 5 otázok s výberom odpovede o IBM Bob podľa toho, čo som sa práve
naučil (režimy Ask, Plan a Agent a čo každý z nich dokáže).
Každá otázka má 3 odpovede a presne jedna je správna.
Zobrazuj jednu otázku naraz a tlačidlo "Ďalej".
Na konci zobraz skóre, napríklad "Získali ste 4 z 5 bodov".

Vzhľad: na celú obrazovku, farba pozadia #0f62fe, biely text, veľké
zaoblené tlačidlá s odpoveďami, vycentrované rozloženie, ktoré funguje aj na telefóne.

Jazyk: všetky texty v kvíze (otázky, odpovede, tlačidlá, skóre) napíš po slovensky.

Obmedzenia: všetko (HTML, CSS aj JavaScript) v tomto jednom súbore.
Žiadne externé knižnice a žiadne pripojenie na internet.
```

**Pozorujte:**

- Bob vytvorí jeden súbor, `index.html`
- Obsahuje otázky, štýly a malú časť logiky, ktorá počíta vaše skóre
- Bob si môže vyžiadať povolenie na vytvorenie súboru — **prečítajte si žiadosť a potom kliknite na Approve**

!!! tip "Jeden súbor, žiadna inštalácia"
    Keďže prompt hovoril *jeden súbor, žiadne knižnice*, nie je čo inštalovať. Je to dobrý príklad, ako vám **obmedzenie** uľahčí život — bez neho by Bob mohol vytvoriť celý projekt s `npm`.

### Krok 3 — Otvorte ho v prehliadači

V zozname súborov (panel **Explorer** na ľavej strane okna Bob) kliknite pravým tlačidlom na `index.html` a vyberte **Open in Integrated Browser**. Prejdite si kvíz. Ak chcete použiť vlastný prehliadač, vyberte **Copy Path** a vložte cestu ako odkaz do panela s adresou (napr. `file:///cesta/k/index.html`).

!!! tip "Niečo nefunguje?"
    Nepanikárte a nesnažte sa opraviť kód sami. Popíšte Bobovi v režime Agent bežnými slovami, čo vidíte, napríklad:
    `"Keď kliknem na odpoveď, nič sa nestane. Oprav to, prosím."`
    Postup je rovnaký ako v Labe B1: **spustiť → pozorovať → povedať Bobovi → opakovať**.

### Krok 4 — Vylepšujte ho po malých krokoch

Každý z troch promptov nižšie odošlite samostatne, potom obnovte stránku tlačidlom refresh (↻) v hornej časti prehliadača a skontrolujte výsledok ešte pred odoslaním ďalšieho.

**Vylepšenie 1 — okamžitá spätná väzba:**

```
Keď kliknem na odpoveď, zafarbi ju na zeleno, ak je správna, a na červeno,
ak je nesprávna, a správnu odpoveď zároveň zvýrazni zelenou. Ostatné tlačidlá
zablokuj, kým nekliknem na "Ďalej".
```

**Vylepšenie 2 — ukazovateľ postupu:**

```
Pridaj do hornej časti stránky tenký biely ukazovateľ postupu, ktorý sa
napĺňa, ako prechádzam otázkami. Nad otázku pridaj text "Otázka 2 z 5".
```

**Vylepšenie 3 — opakovanie:**

```
Na záverečnú obrazovku pridaj tlačidlo "Skúsiť znova", ktoré kvíz spustí
odznova a zamieša poradie otázok.
```

!!! info "Prečo jedna zmena naraz?"
    Ak v jednom prompte požiadate o desať vecí a niečo sa pokazí, nebudete vedieť, ktorá zmena to spôsobila — a Bob tiež nie. Malé kroky sa ľahko kontrolujú, ľahko opravujú a ľahko vracajú späť. Ak sa vám výsledok nepáči, jednoducho Bobovi napíšte: `"Vráť poslednú zmenu."`

### Krok 5 — Režim Ask: pochopte, čo Bob napísal

Prepnite na režim **Ask**, kliknite na **+ New task** a odošlite:

```
Otvor @index.html. Vysvetli mi, ako keby som nikdy neprogramoval,
čo robia tri časti tohto súboru: HTML, CSS a JavaScript.
Potom mi ukáž, kde je uložený zoznam otázok a ako by som
sám pridal šiestu otázku.
```

**Pozorujte:** Bob vás súborom prevedie bežným jazykom. Teraz viete, kde zmeniť otázku — a môžete to urobiť aj ručne, bez Boba.

!!! tip "Použite `@file`, aby ste Bobovi ukázali konkrétny súbor"
    Zadanie `@` a názvu súboru dá Bobovi presný súbor na prečítanie. Je to rýchlejšie a presnejšie než súbor sami opisovať.

### Krok 6 — Urobte si ho po svojom (bonus, 5 min)

V režime **Agent** začnite ďalšiu **+ New task** a pomocou receptu navrhnite vlastnú zmenu. Napríklad:

```
Pridaj 3 ďalšie otázky o štúdiu na FEI STU, ktoré napíšem sám.
Daj ich na koniec zoznamu otázok so zástupným textom,
ktorý môžem nahradiť.
```

Alebo zmeňte tému celého kvízu, farby či názov. Použite všetky štyri časti receptu: **Cieľ, Obsah, Vzhľad, Obmedzenia**.

---


## Lab B3 — Vytvorte graf štúdia s npm: prvý projekt s balíčkami

**25 minút** · Skúsenosť s programovaním nie je potrebná

### Čo sa naučíte

V Labe B1 a B2 ste vytvorili stránky v jedinom súbore. Skutočné projekty však skoro vždy využívajú **hotové balíčky** od iných vývojárov — a spravuje ich nástroj **npm**. V tomto labe vytvoríte malú aplikáciu „STU FEI Study Hours“: zadáte, koľko hodín ste sa učili v jednotlivé dni týždňa, a stĺpcový graf sa okamžite aktualizuje. Graf nebudete kresliť sami — nainštalujete knižnicu **Chart.js** pomocou npm.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#1a56db', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#1a56db', 'lineColor': '#6b7280', 'mainBkg': '#1a56db', 'nodeBorder': '#1a56db', 'clusterBkg': '#1e3a5f', 'titleColor': '#ffffff', 'edgeLabelBackground': 'transparent'}}}%%
flowchart LR
    A["🔍 Režim Ask\nČo je npm?"] --> P["📋 Režim Plan\nNavrhnite aplikáciu"] --> G["⚙️ Režim Agent\nVytvorte ju a nainštalujte balíček"] --> R["▶️ Terminál\nSpustite ju"] --> E["🔍 Režim Ask\nPozrite sa, čo sa nainštalovalo"]
    classDef node fill:#1a56db,color:#fff,stroke:#1a56db
    class A,P,G,R,E node
```

### Slovník: čo je npm?

| Pojem | Jednoducho povedané |
|---|---|
| **Node.js** | Program, ktorý dokáže spúšťať JavaScript aj mimo prehliadača. Potrebuje ho npm aj Vite. |
| **npm** | „Obchod s aplikáciami“ pre kód: jedným príkazom stiahne hotový balíček (napr. Chart.js) do vášho projektu. |
| **`package.json`** | Zoznam balíčkov, ktoré projekt používa, a príkazov na jeho spustenie. |
| **`node_modules/`** | Priečinok, do ktorého npm balíčky stiahne. Býva veľký a nikdy sa needituje ručne. |
| **Vite** | Nástroj, ktorý projekt pripraví a spustí lokálny testovací server (`npm run dev`). |

### Požiadavky

- [ ] Nainštalovaný Node.js 20 LTS — overíte ho príkazom `node --version` v termináli (pozrite si [Príprava](../setup.md#4-dalsie-poziadavky))

### Krok 1 — Režim Ask: pochopte npm

1. Vytvorte na svojom počítači nový prázdny priečinok (napr. `stu-fei-study-chart`)
2. Otvorte ho v **IBM Bob** (**File → Open Folder…**). Ak sa zobrazí Restricted Mode, kliknite na **Trust** (pozrite Lab B1, krok 1)
3. V chate s Bobom (panel na pravej strane okna s poľom na zadávanie správ) vyberte na tlačidle **+** pod týmto poľom režim **Ask** a odošlite:

```
Nikdy som neprogramoval. Vysvetli jednoduchými slovami, čo je npm,
na čo slúži súbor package.json a priečinok node_modules a čo robí
nástroj Vite. Použi jedno prirovnanie z bežného života.
```

**Pozorujte:** Bob vysvetlí pojmy bežným jazykom a nič nezapíše na disk.

### Krok 2 — Režim Plan: navrhnite aplikáciu

Prepnite na režim **Plan** a odošlite:

```
Naplánuj malú webovú aplikáciu "STU FEI Study Hours" pomocou nástroja Vite
(čistý JavaScript, bez Reactu) a npm balíčka Chart.js.

Používateľ zadá počet hodín štúdia pre každý deň týždňa (Mon–Sun)
v siedmich číselných poliach a stĺpcový graf sa okamžite aktualizuje.
Farba stĺpcov a nadpisu: modrá IBM Bob (#0f62fe).

Priprav štruktúru súborov, zoznam npm balíčkov, ktoré treba nainštalovať,
a príkazy na spustenie aplikácie.
```

**Pozorujte:** Bob v pláne vymenuje balíček `chart.js`, súbory projektu a príkazy `npm install` a `npm run dev` — ešte nič nevytvoril ani nenainštaloval.

### Krok 3 — Režim Agent: vytvorte projekt

1. Kliknite na **+ New task** a prepnite na režim **Agent**
2. Odošlite tento prompt:

```
Implementuj plán "STU FEI Study Hours".
Vytvor projekt Vite s čistým JavaScriptom v aktuálnom priečinku,
nainštaluj balíček chart.js pomocou npm, vytvor sedem číselných polí
(Mon–Sun) a stĺpcový graf, ktorý sa aktualizuje pri písaní.
Použi modrú farbu IBM Bob (#0f62fe).
Server zatiaľ nespúšťaj — po dokončení mi povedz príkaz na spustenie.
```

**Pozorujte:**

- Bob spustí `npm create vite` a vytvorí kostru projektu
- Spustí `npm install chart.js` — v `package.json` sa objaví nová položka a pribudne priečinok `node_modules/`
- Vytvorí súbory so stránkou, štýlmi a kódom, ktorý z polí vykreslí graf
- Pred každým príkazom si vyžiada povolenie — **prečítajte si príkaz** skôr, než kliknete na **Approve**. Príkazy `npm` sťahujú kód z internetu, preto sa oplatí vedieť, čo sa inštaluje.

!!! tip "Prečo pri príkazoch nezapínať automatické schvaľovanie?"
    Automatické schvaľovanie úprav súborov je pri malom projekte prijateľné. Spúšťanie príkazov a inštalácia balíčkov ale môže zmeniť váš počítač, preto si ich v tomto labe radšej schvaľujte ručne.

### Krok 4 — Spustite ju

1. Otvorte vstavaný terminál (**Terminal → New Terminal**) — spustí sa v priečinku projektu
2. Spustite:

```bash
npm run dev
```

3. V termináli sa zobrazí riadok `Local: http://localhost:5173/`. Kliknite naň s klávesom `⌘` (macOS) alebo `Ctrl` (Windows, Linux), alebo ho skopírujte a vložte do panela s adresou vo svojom prehliadači. Ak je port 5173 obsadený, Vite vypíše iné číslo — použite to, ktoré vidíte v termináli.

Zadajte do polí hodiny — graf by sa mal meniť okamžite.

Terminál nechajte otvorený, kým aplikáciu používate. Server zastavíte klávesovou skratkou `Ctrl` + `C`.

!!! tip "Niečo nefunguje?"
    Skopírujte text chyby z terminálu a pošlite ho Bobovi v režime Agent: `"Pri spustení npm run dev sa zobrazila táto chyba: …"`. Ak terminál hlási `npm: command not found`, Node.js nie je nainštalovaný — vráťte sa k časti [Príprava](../setup.md#4-dalsie-poziadavky) a po inštalácii Boba reštartujte.

### Krok 5 — Vylepšite ju jednou zmenou

Server môže bežať ďalej — Vite po uložení súboru stránku sám obnoví. V režime **Agent** odošlite:

```
Pod grafom zobraz text "Spolu tento týždeň: X hodín", kde X je súčet všetkých
siedmich polí. Ak je súčet aspoň 20, pridaj vedľa text "Cieľ splnený!".
```

Skontrolujte, či sa súčet mení pri písaní. Ak nie, popíšte Bobovi, čo vidíte.

### Krok 6 — Režim Ask: pozrite sa, čo sa nainštalovalo

Prepnite na režim **Ask**, kliknite na **+ New task** a odošlite:

```
Otvor @package.json. Vysvetli mi, ako keby som nikdy neprogramoval,
čo znamenajú položky "dependencies" a "scripts". Potom mi povedz,
prečo sa priečinok node_modules nenahráva do Gitu a ako ho niekto
iný na svojom počítači obnoví.
```

**Pozorujte:** Bob vysvetlí, že `package.json` je „recept“ a `node_modules/` sa dá kedykoľvek znova vytvoriť príkazom `npm install`. Preto sa do Gitu nahráva len recept.

!!! info "Prečo sa nepíše všetko od nuly?"
    Knižnicu Chart.js napísali a udržiavajú tisíce hodín práce iných vývojárov. S npm ju získate jedným príkazom. Zároveň platí, že každý balíček je cudzí kód — inštalujte len balíčky, ktoré potrebujete, a preferujte tie, ktoré sú aktívne udržiavané.

---


## Lab B4 — Pripojte a rozšírte Galaxium Travels: lety s prestupmi

**25 minút** · Vyžaduje dokončený Lab B1

### Čo sa naučíte

Galaxium Travels je oficiálna demo aplikácia IBM Bob — full-stack rezervačný systém pre medziplanetárne lety. Spustíte `/init`, aby Bob získal hlboký kontext, a potom naplánujete a implementujete skutočnú funkciu naprieč celým stackom.

### Prečo je `/init` dôležitý

Veľké jazykové modely sú **bezstavové** — každá nová konverzácia začína s nulovou pamäťou o kódovej základni. Bez explicitného kontextu musí Bob pri každej úlohe znova objavovať každý súbor od nuly, čo plytvá tokenmi a vedie k nekonzistentným výsledkom.

`/init` to rieši tak, že prehľadá projekt a zapíše štruktúrovaný súhrn `AGENTS.md`, ktorý Bob automaticky číta na začiatku každej konverzácie. Je to ekvivalent úvodnej dokumentácie pre Boba — napísaná raz, použitá všade.

### Požiadavky

- [ ] Dokončený Lab B1 (režimy sú pochopené)
- [ ] Nainštalovaný Python 3.8+
- [ ] Nainštalovaný Node.js 20 LTS
- [ ] Nainštalovaný a nakonfigurovaný Git — pozrite si [Príprava](../setup.md#4-dalsie-poziadavky)
- [ ] Repozitár Galaxium Travels dostupný v `galaxium-travels/` (je súčasťou repozitára workshopu — samostatné klonovanie nie je potrebné)

### Krok 1 — Otvorte projekt a spustite aplikáciu

1. Naklonujte repozitár workshopu (preskočte, ak ho už máte): [github.com/stu-fei-bob-lecture/bob-workshop-stu-fei](https://github.com/stu-fei-bob-lecture/bob-workshop-stu-fei)

    ```bash
    git clone --recurse-submodules https://github.com/stu-fei-bob-lecture/bob-workshop-stu-fei.git
    ```

    `galaxium-travels/` je git submodul, preto je `--recurse-submodules` povinné — bez neho bude priečinok prázdny. Ak ste už naklonovali bez neho, spustite v repozitári `git submodule update --init`.

2. V **IBM Bob** otvorte priečinok `galaxium-travels/` z naklonovaného repozitára (`bob-workshop-stu-fei/galaxium-travels`) ako svoj projekt (**File → Open Folder…**). Ak sa zobrazí Restricted Mode, kliknite na **Trust** (pozrite Lab B1, krok 1)
3. Otvorte vstavaný terminál (**Terminal → New Terminal**) — spustí sa v priečinku `galaxium-travels/`
4. Spustite:

```bash
./start.sh
```

Tento terminál nechajte otvorený — beží v ňom server. Na ostatné veci použite druhý terminál.

Otvorte `http://localhost:5173` — mali by ste vidieť rozhranie rezervácie letov Galaxium.

!!! note "Start.sh trvá ~2 minúty"
    Nainštaluje závislosti Pythonu a Node a spustí oba servery. Frontend beží na `:5173`, backend na `:8001`.

### Krok 2 — Spustite `/init`

1. Uistite sa, že priečinok `bob-workshop-stu-fei/galaxium-travels` je stále otvorený v **IBM Bob** (z kroku 1)
2. Prepnite na režim **Agent**
3. Napíšte `/init` a odošlite

**Čo sa stane:** Bob prečíta celú kódovú základňu a potom zapíše:

- `AGENTS.md` v koreni repozitára — prehľad projektu, kľúčové obmedzenia, mapu súborov
- `.bob/rules-agent/AGENTS-agent.md` — kontext pre režim Agent (štruktúra súborov, konvencie pomenovania)
- `.bob/rules-plan/AGENTS-plan.md` — kontext pre režim Plan (architektúra, obmedzenia)
- `.bob/rules-ask/AGENTS-ask.md` — kontext pre režim Ask (prehľad projektu, slovník pojmov)

Ak `AGENTS.md` už existuje (napr. z predchádzajúceho spustenia `/init`), Bob ho **prepíše** novým prehľadaním. Všetky ručné doplnky, ktoré chcete zachovať, presuňte pred opätovným spustením do samostatného súboru pravidiel v `.bob/rules/`.

**Prečítajte si `AGENTS.md` spoločne.** Bob zistil:

- Tri služby (frontend / backend / hold service)
- Vlastné tokeny Tailwindu (`space-dark`, `space-blue`, `cosmic-purple`, …)
- Integráciu FastMCP na `/mcp`
- Kľúčové obmedzenie: **každý nový backendový endpoint potrebuje REST handler A zodpovedajúci MCP nástroj**

!!! info "AGENTS.md — pamäť Boba medzi reláciami"
    Bob automaticky vkladá `AGENTS.md` do každej novej konverzácie. To znamená:

    - Noví členovia tímu získajú kontext projektu okamžite po `git clone` a otvorení Boba
    - Nikdy nemusíte opakovať ten istý prompt „takto tento projekt funguje“
    - Pravidlá a obmedzenia objavené v jednej relácii sa prenášajú do ďalšej

    **Spustite `/init` znova vždy, keď pridáte nové moduly, zmeníte štruktúru adresárov alebo zaúčate nových členov tímu.**

!!! tip "AGENTS.md môžete upravovať ručne"
    Automatické prehľadanie je len východisko. Pridajte vlastné riadky: konvencie nasadenia, obchodné pravidlá, veci, ktoré sa z prehľadania nedajú odvodiť. Chápte ho ako živý úvodný dokument vášho tímu.

### Krok 3 — Naplánujte funkciu prestupov

Prepnite na režim **Plan** a odošlite:

```
Naplánuj funkciu "lety s prestupmi" pre Galaxium Travels.

Prestup je zastávka medzi východiskovým a cieľovým miestom,
s názvom planéty a dĺžkou prestupu v minútach.

Funkcia vyžaduje:
1. Typ LayoverStop pridaný do typov TypeScriptu a modelov v Pythone
2. FlightRoute upravený tak, aby obsahoval zoznam prestupových zastávok (môže byť prázdny)
3. Výpočet ceny, ktorý pridá 10 % za každú prestupovú zastávku
4. Upravenú kartu trasy v UI, ktorá zobrazuje prestupové zastávky priamo v karte

Dodržiavaj existujúce konvencie z AGENTS.md.
```

**Pozorujte:** Bob vytvorí plán naprieč všetkými tromi vrstvami bez zapísania jediného súboru.

!!! tip "V promptoch pre Plan vždy odkazujte na konvencie z AGENTS.md"
    Pokyn Bobovi „follow the existing AGENTS.md conventions“ je silná skratka. Keďže AGENTS.md popisuje vzory vášho projektu, Bob ich použije automaticky — konvencie pomenovania, umiestnenie súborov, povinné MCP nástroje popri REST endpointoch — bez toho, aby ste museli všetko opakovať.

### Krok 4 — Implementujte

Začnite **+ New task** a pred odoslaním tohto promptu prepnite na režim **Agent**. Implementačný kontext tak zostane čistý a oddelený od diskusie o plánovaní:

```
Implementuj plán prestupov. Dodržiavaj konvencie z AGENTS.md:
- Pre každú novú backendovú trasu pridaj REST endpoint A zodpovedajúci MCP nástroj
- V Pythone používaj snake_case, pre typy v TypeScripte PascalCase
- Pre všetky nové prvky UI použi existujúce Tailwind tokeny space
```

**Sledujte, ako Bob pracuje naprieč:**

- `booking_system_backend/models.py` — model `LayoverStop`
- `booking_system_backend/server.py` — aktualizovaná schéma trasy
- `booking_system_frontend/src/types/` — TypeScript typ `LayoverStop`
- `booking_system_frontend/src/pages/Flights.tsx` — aktualizovaná karta trasy
- Nový komponent `LayoverBadge`

!!! info "FastMCP a registrácia MCP nástrojov"
    Galaxium Travels používa `FastMCP`, ktorý **automaticky sprístupňuje všetky trasy FastAPI ako MCP nástroje** — nemusíte ich registrovať ručne. Obmedzenie „REST + MCP nástroj“ v AGENTS.md odráža tento vzor: pridanie REST endpointu stačí a MCP nástroj sa objaví automaticky. Bob môže napriek tomu vygenerovať explicitný dekorátor `mcp.tool()`; funguje oboje a explicitná forma neskôr uľahčuje prispôsobenie schémy nástroja.

**Reštartujte backend a obnovte prehliadač** — teraz sa zobrazujú trasy s viacerými zastávkami.

!!! info "Prečo začať novú úlohu pre implementáciu?"
    Začatie novej úlohy pred implementáciou v režime Agent drží diskusiu o plánovaní mimo implementačného kontextu. Model sa tak nesnaží zosúladiť rozpracované plány so skutočnými súbormi, ktoré píše — častá príčina odchýlok. Čistý kontext → sústredené výsledky.

### Krok 5 — Overte

V režime **Ask**:

```
Dodržiava nová implementácia prestupov obmedzenie z AGENTS.md,
že každá backendová trasa má REST handler aj MCP nástroj?
```

Toto je **dôveruj, ale preveruj** — zdravý návyk pri každom agentickom nástroji. Režim Ask dokáže auditovať kódovú základňu bez rizika náhodnej zmeny.

---

## Lab B5 — Výber dátumu, zoradenie podľa ceny a rezervačný agent

**20 minút** · Vyžaduje dokončený Lab B4 · Aplikácia musí bežať

### Čo sa naučíte

Tri rýchle vylepšenia ukazujúce, ako Bob zvláda vstup z UI, logiku zoradenia a vzor simulovaného AI agenta — všetko bez opustenia kódovej základne Galaxium. Každé vylepšenie ukazuje inú techniku promptovania.

### Vylepšenie 1 — Výber dátumu (režim Agent)

```
Pridaj výber dátumu odletu do vyhľadávacieho formulára letov Galaxium.
Použi natívny HTML <input type="date">.
Po výbere dátumu filtruj výsledky vyhľadávania na strane klienta
tak, aby sa zobrazili iba lety dostupné v daný deň.
Žiadna externá knižnica na prácu s dátumami.
```

**Prečo tento prompt funguje:** Je **konkrétny** (natívny `<input type="date">`), uvádza **obmedzenie** (žiadna knižnica) a popisuje **očakávané správanie** (filtrovanie po výbere). Vágne prompty ako „add a date thing“ dávajú nekonzistentné výsledky. Buďte presní ako vstupné pole dobre navrhnutého formulára.

Overte, že sa vstup pre dátum zobrazuje a zoznam výsledkov sa po výbere aktualizuje.

### Vylepšenie 2 — Prepínač zoradenia podľa ceny (režim Agent)

```
Pridaj tlačidlo na prepínanie zoradenia do výsledkov vyhľadávania letov Galaxium.
Kliknutím sa prepína medzi "Price: Low to High" a "Price: High to Low".
Zoradenie implementuj celé v stave komponentu — žiadna externá knižnica na zoradenie.
```

Overte, že kliknutie na tlačidlo zmení poradie výsledkov.

!!! tip "Použite `@path/to/file` na poskytnutie presného kontextu Bobovi"
    Ak Bob potrebuje kontext z konkrétneho súboru, použite vo svojom prompte `@booking_system_frontend/src/pages/Flights.tsx` namiesto popisovania súboru. Bob si ho prečíta priamo. Je to rýchlejšie než vkladanie kódu a vyhnete sa chybám pri kopírovaní.

### Vylepšenie 3 — Medziplanetárny rezervačný agent (Plan → Agent)

Toto vylepšenie zámerne sleduje vzor **Plan → nová úloha → Agent** — je zložitejšie a profituje z predchádzajúceho návrhu.

Najprv prepnite na režim **Plan**:

```
Navrhni komponent simulovaného AI rezervačného agenta s názvom BookingAgent.
Prijíma textový vstup v prirodzenom jazyku (napr. "cheapest route to Europa")
a vráti 3 najlepšie zodpovedajúce trasy z existujúcich dát o letoch
pomocou porovnávania kľúčových slov a rozpoznania zámeru podľa ceny/rýchlosti.
Žiadne skutočné volanie LLM — čistá logika v JavaScripte na strane klienta.
```

Potom kliknite na **+ New task** a prepnite na režim **Agent**:

```
Implementuj komponent BookingAgent, ktorý si práve naplánoval.
- Textové pole + tlačidlo na odoslanie
- Z textu vyparsuj kľúčové slová cieľa a zámer "cheapest"/"fastest"
- Podľa toho filtruj a zoraď pole letov
- Zobraz 3 najlepšie zodpovedajúce trasy ako karty
```

**Vyskúšajte:** napíšte `"cheapest route to Europa"` — mali by sa zobraziť 3 najlacnejšie lety na Europu.

!!! tip "Požiadajte Boba, aby to vysvetlil"
    Prepnite do režimu Ask: `"Ako BookingAgent rozhoduje, ktoré lety zodpovedajú zámeru 'cheapest'? Preveď ma logikou krok za krokom."`

    **Je to výborný návyk.** Použitie režimu Ask na kontrolu výstupu režimu Agent vám pomáha pochopiť kód, ktorý Bob napísal — aby ste ho vlastnili, nielen spúšťali.

---

## Kľúčové vzory z tohto tracku

| Vzor | Prečo na ňom záleží |
|---|---|
| **Ask → Plan → Agent** | Každá fáza má správne oprávnenia. Navrhujte bez vedľajších účinkov, potom implementujte s istotou. |
| **Medzi fázami začnite + New task** | Čistý kontext = sústredené výsledky. Zabráni tomu, aby odchýlky z plánovania kontaminovali implementáciu. |
| **Na novom projekte vždy najprv spustite `/init`** | Dáva Bobovi trvalý kontext bez opätovného čítania súborov v každej relácii. |
| **Po veľkých zmenách spustite `/init` znova** | Udržiava AGENTS.md aktuálny, ako projekt rastie. |
| **Skontrolujte pred schválením** | Prečítajte si každý navrhovaný príkaz pred kliknutím na Approve. Bob vie príkazy aj upraviť. |
| **Buďte v promptoch konkrétni** | Pomenujte súbor, funkciu, obmedzenie. Vágne prompty dávajú vágny kód. |
| **Používajte odkazy `@file/path`** | Dajte Bobovi presný súbor, ktorý potrebuje, namiesto jeho popisovania. |

---

## Čo ďalej?

| Ak chcete ísť hlbšie… | Vyskúšajte |
|---|---|
| Tímové štandardy a automatizácia SDLC | [Intermediate Track](intermediate.md) |
| Vlastné režimy, MCP a pokročilá konfigurácia Boba | [Expert Track](expert.md) |
