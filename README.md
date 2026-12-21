# 🤖 AI Nástroje Lab

Praktické laboratórium pre vzdelávanie a prácu s nástrojmi umelej inteligencie. Na testovacích podkladoch si porovnáte výstupy nástrojov, nastavíte bezpečné hranice asistenta a overíte, či sa úloha skutočne vykonala.

**Online kurz VITA:** [AI Nástroje Umelej Inteligencie v Praxi](https://www.vita.sk/online-kurz-ai-nastroje-umelej-inteligencie-v-praxi/)

## Obsah

1. [Čo si vyskúšate](#co-si-vyskusate)
2. [Základné pojmy](#zakladne-pojmy)
3. [Príprava pracovného prostredia](#priprava)
4. [Výber AI nástroja podľa úlohy](#vyber-nastroja)
5. [Používateľské rozhranie ChatGPT a Google Gemini](#pouzivatelske-rozhrania)
6. [ChatGPT Dots a jeho nastavenia](#chatgpt-dots)
7. [ChatGPT Skydive](#chatgpt-skydive)
8. [Cvičenia a vzorové riešenia](#cvicenia)
9. [Odporúčaná literatúra a online zdroje](#zdroje)

<a name="co-si-vyskusate"></a>
## 🎯 Čo si vyskúšate

1. Vyberiete nástroj podľa výsledku, zdrojov a potrebných oprávnení.
2. Zadáte rovnakú úlohu do dvoch asistentov a porovnáte výstupy.
3. Overíte odpoveď podľa konkrétnej pasáže v podklade.
4. Odlišujete jednorazový chat, delegovanú úlohu a pravidelnú kontrolu.
5. Pripravíte vlastné pokyny pre štýl a rozsah práce.
6. Rozlíšite pamäť, pripojené aplikácie a prístup k počítaču.
7. Určíte, kedy stačí čítanie a kedy by bolo potrebné povoliť zápis.
8. Napíšete zadanie s jasným výsledkom, zákazmi a spôsobom kontroly.
9. Navrhnete plánovanú kontrolu s časovým pásmom, podmienkou upozornenia a koncom.
10. Skontrolujete výstup pred odovzdaním a zaznamenáte neistoty.

<a name="zakladne-pojmy"></a>
## 📚 Základné pojmy

| Pojem | Čo znamená v laboratóriu |
| --- | --- |
| Prompt | Zadanie pre AI: cieľ, podklad, hranice, formát a kontrola výsledku. |
| Model a nástroj | Model vytvára odpoveď. Nástroj napríklad vyhľadá zdroj, prečíta súbor alebo pripraví výstup v aplikácii. |
| Dot | Osobný AI asistent v ChatGPT, ktorému môžete zadať cieľ a nadviazať na prebiehajúcu prácu. |
| Konektor | Pripojenie k aplikácii. Každé pripojenie môže mať iný rozsah prístupu. |
| Plánovaná úloha | Budúca alebo opakovaná kontrola s termínom, podmienkou upozornenia a podľa potreby aj koncom. |

<a name="priprava"></a>
## 🧰 Príprava pracovného prostredia

1. Otvorte [testovacie poznámky z porady](podklady/testovacia-porada.md). Neobsahujú údaje skutočných osôb ani zákazníkov.
2. Vyberte si nástroj. Na zadania o výbere, kontrole zdrojov a formulovaní pokynov nepotrebujete platený účet ani konektor.
3. Pri praktickej ukážke Dot overte dostupnosť na svojom účte. Ak ju nemáte, vyhodnoťte modelové situácie bez pripojenia služieb.
4. Pracujte iba s kópiami a testovacími údajmi. Nepoužívajte firemný poštový účet, pracovný disk ani produkčný kalendár.
5. V hodnotení uvádzajte, čo ste skutočne overili. Návrh nie je odoslanie ani zmena v aplikácii.

<a name="vyber-nastroja"></a>
## 🧭 Výber AI nástroja podľa úlohy

| N | Úloha | Nástroj na zváženie | Čo skontrolovať |
| ---: | --- | --- | --- |
| 1 | Osnova, otázky z textu, jednoduchá analýza | [ChatGPT](https://chatgpt.com/) | Neprebral neoverený údaj? |
| 2 | Návrh v prostredí Google | [Gemini](https://gemini.google.com/) | Potrebuje prístup k účtu alebo stačí jeden podklad? |
| 3 | Pripomienky k dlhšiemu dokumentu | [Claude](https://claude.com/product/overview) | Zachoval zámer autora a pôvodné fakty? |
| 4 | Odpoveď z vybraných dokumentov | [Gemini Notebook](https://workspace.google.com/products/gemini-notebook/) | Sedí odpoveď s citovanou pasážou? |
| 5 | Práca v aplikáciách Microsoft 365 | [Microsoft 365 Copilot](https://www.microsoft.com/microsoft-365/copilot) | Aké údaje sprístupní účet a kde sa objaví výsledok? |
| 6 | Návrh vizuálu | [Adobe Firefly](https://www.adobe.com/products/firefly.html) | Je text čitateľný a je použitie vizuálu vhodné pre daný účel? |
| 7 | Prieskum aktuálnej témy na webe | [Grok (xAI)](https://x.ai/grok) | Otvorte pôvodné zdroje, overte dátumy a odlíšte tvrdenie od komentára. |
| 8 | Rozbor projektu, malá úprava kódu a testy | [ChatGPT Codex (OpenAI)](https://developers.openai.com/codex/) | Porovnajte navrhnuté zmeny so zadaním a skontrolujte výsledok testov pred začlenením. |
| 9 | Práca s AI agentom vo vývojovom prostredí | [Google Antigravity](https://antigravity.google/) | Najprv si vyžiadajte plán; potom skontrolujte zmenené súbory a rozsah povolení. |
| 10 | Prvý prehľad témy s odkazmi na zdroje | [Perplexity](https://www.perplexity.ai/hub) | Overte, či citovaný zdroj skutočne podporuje konkrétne tvrdenie. |
| 11 | Návrhy kódu a vysvetlenia v editore | [GitHub Copilot](https://docs.github.com/en/copilot/get-started/about-github-copilot) | Otestujte návrh aj na hraničných vstupoch, nielen na ukážkovom príklade. |
| 12 | Delegovanie úlohy s jasnými hranicami | [ChatGPT Dots](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) | Rozlíšte návrh od vykonanej akcie a overte, kam má asistent prístup. |

Porovnávajte na rovnakom vstupe. Každý výstup ohodnoťte 0 až 2 bodmi za presnosť, použiteľnosť a dodržanie hraníc. Nejde o rebríček nástrojov; vyberáte vhodnejší nástroj pre jednu konkrétnu úlohu.


<a name="pouzivatelske-rozhrania"></a>
## 🖥️ Používateľské rozhranie ChatGPT a Google Gemini

### ChatGPT

![Označené časti webového rozhrania ChatGPT](https://raw.githubusercontent.com/miroslav-reiter/chatgpt-lab/a3dd2ac2cc8f9ea2e5bfe8544b8a134ba2649a07/ai_obrazky/chatgpt_pouzivatelske_rozhranie.png)

| Časť rozhrania | Na čo slúži |
| --- | --- |
| Nový čet a ľavý bočný panel | Začnete nový rozhovor alebo sa vrátite k existujúcemu. V paneli nájdete aj dostupné nástroje a aplikácie. |
| Projekty | V jednom projekte združujete súvisiace čety, súbory a pokyny. |
| Pracovný priestor | Ukazuje, či ste v osobnom alebo tímovom priestore. Skontrolujte ho pred pridaním pracovného dokumentu. |
| Výber modelu | Vyberiete dostupný model alebo režim podľa toho, či potrebujete rýchlu odpoveď alebo dôkladnejšie spracovanie. |
| Dočasný čet | Otvorí rozhovor mimo bežnej histórie. Neslúži ako náhrada pravidiel pre dôverné údaje. |
| Uvítacia plocha a vstupné pole | Na úvodnej ploche zadáte prompt. Tlačidlo plus pridáva prílohy, mikrofón je na diktovanie a samostatná ikona otvára hlasový režim, ak je dostupný. |
| Spodná informačná lišta | Upozorňuje na možné chyby. Dôležité fakty si overte v pôvodnom zdroji. |
| ChatGPT Exporter | Ovládanie vpravo patrí rozšíreniu prehliadača, nie štandardnému ChatGPT. |

Pôvodná ukážka: [ChatGPT Lab](https://github.com/miroslav-reiter/chatgpt-lab#používateľské-rozhranie-chatgpt).

### Google Gemini

![Google Gemini s označenými prvkami 1 až 16](https://raw.githubusercontent.com/miroslav-reiter/gemini-lab/eb85117d1ba7f7bce0e3c1c9a6d60b658d252ac9/ai_obrazky/gemini_pouzivatelske_rozhranie.png)

| N | Prvok | Na čo slúži |
| ---: | --- | --- |
| 1 | Gemini | Označuje aplikáciu, v ktorej práve pracujete. |
| 2 | Zbaliť bočný panel | Uvoľní miesto na hlavnej ploche. |
| 3 | Nový čet | Otvorí samostatnú konverzáciu. |
| 4 | Hľadať čety | Vyhľadá konverzáciu dostupnú v histórii. |
| 5 | Knižnica | Sprístupňuje obsah uložený v knižnici podľa možností účtu. |
| 6 | Nedávne konverzácie | Umožňuje pokračovať v predchádzajúcich četoch. |
| 7 | Aktivita | Zobrazí nastavenia a dostupné záznamy aktivity. |
| 8 | Profil používateľa | Pomôže overiť, ktorý účet je práve prihlásený. |
| 9 | Nastavenia | Otvorí možnosti prispôsobenia a správy Gemini. |
| 10 | Hlavná pracovná plocha | Tu čítate a ďalej spracúvate odpovede. |
| 11 | Uvítacia obrazovka | Zobrazí sa pred zadaním prvého promptu. |
| 12 | Vstupné pole promptu | Sem napíšete zadanie, podklady a požadovaný formát. |
| 13 | Pridať prílohu | Pridá dostupný súbor alebo obrázok k zadaniu. |
| 14 | Výber modelu | Prepína medzi možnosťami dostupnými na danom účte. |
| 15 | Hlasový vstup | Nadiktujete text namiesto písania. |
| 16 | Doplnkové možnosti | Sprístupnia ďalšie voľby pre aktuálnu obrazovku. |

Pôvodná ukážka: [Gemini Lab](https://github.com/miroslav-reiter/gemini-lab). Názvy a dostupnosť funkcií v oboch rozhraniach sa môžu líšiť podľa účtu a verzie aplikácie.

<a name="chatgpt-dots"></a>
## ⚙️ ChatGPT Dots a jeho nastavenia

| Oblasť | Čo overiť pred ukážkou |
| --- | --- |
| Profil a komunikácia | Jazyk, stručnosť a formát odovzdania; vzhľad nemení prístup k údajom. |
| Vlastné pokyny a pamäť | Pokyn je pravidlo pre spoluprácu, pamäť pomáha s kontextom. Ani jedno nepripája aplikáciu. |
| Pripojené aplikácie | Vlastník účtu, rozsah čítania a zápisu, potrebné schválenie a možnosť odpojiť prístup. |
| Počítač | Rozlíšte cloudové prostredie a voliteľný prístup k vlastnému počítaču. Pred prácou overte zariadenie. |
| Plánované kontroly | Zdroj, časové pásmo, podmienka upozornenia a podmienka ukončenia. |

**Modelové zadanie:** „Z priložených testovacích podkladov vyber dve rozhodnutia a jednu otvorenú otázku. Ak termín nie je potvrdený, označ ho. Odpovedz do četu, nič neodosielaj a nič neupravuj.“


### 📷 Rozhranie ChatGPT Dots na šiestich snímkach

#### Prehľad asistenta

![ChatGPT Dots v bočnom paneli s kartami Aktivita, Súbory a Prispôsobiť](assets/rozhranie/dots-prehlad.png)

Dot otvoríte z bočného panela ChatGPT. V zobrazení asistenta nájdete karty **Aktivita**, **Súbory** a **Prispôsobiť**. Aktivita pomáha rozlíšiť, či úloha ešte prebieha, alebo už má výsledok.

#### Hlasový hovor

![Ovládanie hlasového hovoru s Dot](assets/rozhranie/dots-hovor.png)

V hovore vidíte jeho trvanie. Prvé tlačidlo ovláda mikrofón, červené tlačidlo ukončí hovor.

#### Prispôsobenie asistenta

![Karta Prispôsobiť s možnosťami Osobnosť, Pokyny, Zariadenia a Prehliadač](assets/rozhranie/dots-prisposobenie.png)

Karta **Prispôsobiť** spája nastavenia komunikácie a prístupu. Zmena osobnosti alebo pokynov sama o sebe neudeľuje prístup k aplikáciám ani zariadeniam.

#### Vlastné pokyny

![Okno Pokyny v ChatGPT Dots](assets/rozhranie/dots-pokyny.png)

Do poľa **Pokyny** môžete napísať, akým jazykom má Dot odpovedať, v akom formáte má odovzdávať výsledky a kedy sa má pred akciou zastaviť. Nevkladajte heslá, prístupové kľúče ani osobné údaje.

#### Aplikácie a doplnky

![Položky E-mail, Kalendár, Kontakty a Prehliadať doplnky](assets/rozhranie/dots-aplikacie.png)

Zoznam ukazuje, ku ktorým typom služieb môže Dot získať prístup. Samotná položka v zozname neznamená, že je služba pripojená. Pri každom pripojení si overte účet a povolenia na čítanie alebo zápis.

#### Zariadenia a prehliadač

![Okno Zariadenia s prehliadačom asistenta a zoznamom pripojených počítačov](assets/rozhranie/dots-zariadenia.png)

V časti **Zariadenia** rozlíšite prehliadač asistenta a pripojené počítače. Pred úlohou so súbormi overte, na ktorom zariadení má Dot pracovať a aký prístup naozaj potrebuje.

<a name="chatgpt-skydive"></a>
## 🖥️ ChatGPT Skydive

ChatGPT Skydive umožňuje zadať úlohu hlasom alebo textom a sledovať, ako asistent pracuje v rozhraní počítača. Namiesto toho, aby len opísal postup, môže počas relácie klikať, písať a prechádzať medzi aplikáciami. Prácu môžete usmerniť alebo zastaviť. Ukážky nižšie sú z Windows; dostupnosť si overte vo vlastnej desktopovej aplikácii.

### Na čo sa používa

- **Vyplnenie formulára z viditeľného podkladu:** napríklad prepísanie položiek z testovacej účtenky do formulára výdavkov.
- **Práca v niekoľkých aplikáciách:** napríklad prenesenie schválených hodnôt z tabuľky do pripraveného dokumentu.
- **Vedená práca s rozhraním:** napríklad nájdenie nastavenia v otvorenej aplikácii a zastavenie pred uložením zmeny.

### Úloha na vyskúšanie

> Z otvorenej testovacej účtenky vyplň dátum, obchodníka, mesto, položky a sumy do formulára. Čo nevieš jednoznačne prečítať, nechaj prázdne. Formulár neodosielaj. Na konci mi ukáž, čo si vyplnil, aby som to mohol porovnať s účtenkou.

Pred spustením zatvorte okná, ktoré do zadania nepatria. Pred odoslaním formulára ručne skontrolujte najmä množstvá, daň a celkovú sumu.

### Sprievodca a ukážka vo Windows

#### 1. Privítanie

**Privítanie.** Sprievodca predstavuje zadávanie úloh hlasom alebo písaním.

![Uvítanie v Skydive s možnosťou ovládať počítač hlasom alebo písaním](assets/skydive/01-uvod.png)

#### 2. Prístup k obrazovke

**Prístup k obrazovke.** Po povolení Skydive počas práce posiela živý obraz obrazovky do OpenAI. Viditeľné môžu byť aj iné okná, správy a upozornenia.

![Povolenie Screen Recording v sprievodcovi Skydive pre Windows](assets/skydive/02-pristup-k-obrazovke.png)

#### 3. Klávesová skratka

**Klávesová skratka vo Windows.** Zobrazená skratka je `Ctrl + Shift + Space`. Sprievodca uvádza, že sa dá neskôr zmeniť v nastaveniach.

![Spustenie Skydive klávesovou skratkou Ctrl + Shift + Space](assets/skydive/03-klavesova-skratka.png)

#### 4. Hlas a mikrofón

**Hlas a mikrofón.** Hlasové zadanie je voliteľné. Ak je mikrofón zapnutý, zachytený zvuk môže zahŕňať aj rozhovory v okolí.

![Voľba práce s mikrofónom alebo pokračovania bez hlasu](assets/skydive/04-hlas-a-mikrofon.png)

#### 5. Ukážka výdavkov

**Ukážka výdavkov.** Cvičná účtenka je podklad, formulár `New expense` je miesto, kam sa údaje prepisujú.

![Testovacia účtenka vedľa formulára New expense](assets/skydive/05-ukazka-vydavkov.png)

#### 6. Zadanie úlohy

**Zadanie úlohy.** V ukážke je príkaz `Fill out expense form`. Pri vlastnom zadaní je lepšie doplniť, ktoré údaje sa smú vyplniť a kde sa má Skydive zastaviť.

![Panel Control computer a zadanie Fill out expense form](assets/skydive/06-zadanie.png)

#### 7. Zastavenie

**Zastavenie.** Sprievodca ukazuje tlačidlo `Stop` a dvojité stlačenie `Esc` mimo textového poľa Skydive.

![Návod Stopping Skydive s tlačidlom Stop a dvojitým stlačením Esc](assets/skydive/07-zastavenie.png)

#### 8. Ikona Skydive

**Ikona.** Ikona Skydive je na zábere vpravo od ikony ChatGPT.

![Ikony ChatGPT a Skydive vedľa seba](assets/skydive/08-ikona.png)

#### 9. Dokončenie nastavenia

**Záver sprievodcu.** Obrazovka `Skydive is ready` potvrdzuje dokončenie úvodného nastavenia v ukážke.

![Záverečná obrazovka sprievodcu Skydive is ready](assets/skydive/09-pripravene.png)

Oficiálny zdroj: [OpenAI: Meet Skydive](https://openai.com/index/meet-skydive/).

<a name="cvicenia"></a>
## 🧪 Cvičenia a vzorové riešenia

1. [Desať praktických zadaní](cvicenia/zadania.md)
2. [Vzorové riešenia a kritériá kontroly](cvicenia/vzorove-riesenia.md)
3. [Testovací podklad na porovnanie asistentov](podklady/testovacia-porada.md)

<a name="zdroje"></a>
## 📖 Odporúčaná literatúra a online zdroje

### Knihy

1. Ethan Mollick: [Co-Intelligence: Living and Working with AI](https://www.penguinrandomhouse.com/books/741805/co-intelligence-by-ethan-mollick/) - praktické používanie AI pri práci a učení.
2. Chip Huyen: [AI Engineering](https://www.oreilly.com/library/view/ai-engineering/9781098166298/) - hodnotenie a nasadzovanie aplikácií s jazykovými modelmi.
3. Martin Kleppmann: [Designing Data-Intensive Applications](https://dataintensive.net/) - doplnková referencia k práci s údajmi a spoľahlivosti integrácií.
4. Maarten Grootendorst a Jay Alammar: [Hands-On Large Language Models](https://www.oreilly.com/library/view/hands-on-large-language/9781098150952/) - praktické príklady jazykových modelov, vyhľadávania a práce s textom.
5. James Phoenix a Mike Taylor: [Prompt Engineering for Generative AI](https://www.oreilly.com/library/view/prompt-engineering-for/9781098153427/) - návrh promptov, príklady a postupné vyhodnocovanie výstupov.
6. Melanie Mitchell: [Artificial Intelligence: A Guide for Thinking Humans](https://us.macmillan.com/books/9781250404855/artificialintelligence/) - prehľad toho, čo AI dokáže a kde sa jej výstupom nedá automaticky veriť.
7. Margaret A. Boden: [Artificial Intelligence: A Very Short Introduction](https://academic.oup.com/book/415) - stručný úvod do základných prístupov a pojmov umelej inteligencie.
8. Chip Huyen: [Designing Machine Learning Systems](https://www.oreilly.com/library/view/designing-machine-learning-systems/9781098107956/) - dáta, nasadenie a sledovanie kvality modelov.
9. Sebastian Raschka: [Build a Large Language Model (From Scratch)](https://www.manning.com/books/build-a-large-language-model-from-scratch) - technické pokračovanie pre čitateľov, ktorí chcú pochopiť, ako jazykový model funguje zvnútra.

### Voľne dostupné materiály

1. [OpenAI: Začíname s Dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)
2. [OpenAI: Prispôsobenie Dot](https://developers.openai.com/training/walkthroughs/personalize-your-dot)
3. [OpenAI: Čo umožňujú Dots](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/)
4. [OpenAI: Pamäť v ChatGPT](https://help.openai.com/en/articles/8590148-memory-faq)
5. [OpenAI: Aplikácie v ChatGPT](https://help.openai.com/en/articles/11487775-connected-apps-in-chatgpt)
6. [OpenAI: Správa oprávnení aplikácií](https://help.openai.com/en/articles/20001495-managing-app-permissions-in-chatgpt)
7. [OpenAI: Vyhľadávanie v ChatGPT](https://help.openai.com/en/articles/9237897-chatgpt-search)
8. [Google: Gemini Notebook](https://workspace.google.com/products/gemini-notebook/)
9. [Microsoft: Microsoft 365 Copilot](https://www.microsoft.com/microsoft-365/copilot)
10. [Anthropic: Claude](https://claude.com/product/overview)
11. [NIST: AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
12. [VITA: Osnova online kurzu](https://www.vita.sk/online-kurz-ai-nastroje-umelej-inteligencie-v-praxi/)
13. [xAI: Grok](https://x.ai/grok)
14. [Google: Antigravity](https://antigravity.google/)
15. [OpenAI: Dokumentácia Codex](https://developers.openai.com/codex/)
16. [Perplexity: Prehľad a návody](https://www.perplexity.ai/hub)
17. [GitHub: Dokumentácia GitHub Copilot](https://docs.github.com/en/copilot/get-started/about-github-copilot)
