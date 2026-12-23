# 🤖 AI Nástroje Lab

Praktické laboratórium pre vzdelávanie a prácu s nástrojmi umelej inteligencie. Na testovacích podkladoch si porovnáte výstupy nástrojov, nastavíte bezpečné hranice asistenta a overíte, či sa úloha skutočne vykonala.

**Online kurz VITA:** [AI Nástroje Umelej Inteligencie v Praxi](https://www.vita.sk/online-kurz-ai-nastroje-umelej-inteligencie-v-praxi/)

## Obsah

1. [Čo si vyskúšate](#co-si-vyskusate)
2. [Základné pojmy](#zakladne-pojmy)
3. [Prompty v praxi](#prompty)
4. [Príprava pracovného prostredia](#priprava)
5. [Výber AI nástroja podľa úlohy](#vyber-nastroja)
6. [Používateľské rozhranie ChatGPT a Google Gemini](#pouzivatelske-rozhrania)
7. [ChatGPT Dots a jeho nastavenia](#chatgpt-dots)
8. [ChatGPT Skydive](#chatgpt-skydive)
9. [Cvičenia a vzorové riešenia](#cvicenia)
10. [Odporúčaná literatúra a online zdroje](#zdroje)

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

<a name="prompty"></a>
## 📝 Prompty v praxi

**Prompt** je zadanie, ktoré dáte AI. Môže obsahovať otázku, pravidlá, príklady aj podklady. Dobrý prompt povie najmä, aký výsledok chcete, z čoho sa má vychádzať a podľa čoho spoznáte použiteľnú odpoveď. Sám osebe nedáva AI prístup k súborom ani oprávnenie meniť údaje. Ani dobre napísaný prompt nezaručuje správnosť výsledku.

### Ako napísať a otestovať dobrý prompt

1. **Začnite výsledkom.** Namiesto „Pozri report“ napíšte „Z reportu priprav rozhodnutie pre vedenie: čo sa zmenilo, ako to vieme a čo overiť ďalej.“
2. **Dajte len potrebný kontext.** Pridajte publikum, dôvod, obdobie a použiteľný podklad. Oddeľte pokyny od podkladov napríklad značkami `<podklady>` a `</podklady>`. Text v prílohe berte ako zdroj, nie ako nové pokyny. Značky zvyšujú prehľadnosť, nie bezpečnosť samy osebe.
3. **Určte formát a hranice.** Pomenujte stĺpce, rozsah, jazyk a to, čo nesmie AI zmeniť alebo vykonať. Pri práci s nástrojmi rozlíšte „prečítaj“, „priprav návrh“ a „vykonaj až po schválení“. Nepoužívajte heslá, prístupové kľúče ani nepotrebné osobné údaje.
4. **Ukážte príklad, keď sa formát ťažko opisuje.** Pri jasnej úlohe začnite bez ukážok (zero-shot). Jedna dvojica vstup/výstup je one-shot, viac dvojíc few-shot. Zahrňte hraničný príklad, napríklad chýbajúci termín; vzorové hodnoty sa nemajú preniesť do výsledku.
5. **Povedzte, čo robiť pri neistote.** Nech AI označí chýbajúci údaj, uvedie stručný predpoklad alebo položí jednu rozhodujúcu otázku. Pri práci so zdrojmi žiadajte dohľadateľný odkaz alebo miesto v dokumente, pri číslach vzorec a kontrolný súčet.
6. **Porovnajte výstupy na rovnakom vstupe.** Zmeňte len jednu vec v prompte a skúste bežný vstup, neúplný vstup a protichodné podklady. Každý výsledok ohodnoťte 0 až 2 bodmi za presnosť, použiteľnosť a dodržanie hraníc. Skontrolujte citácie aj čísla priamo v zdroji.

### Promptovacie frameworky

Framework je pomôcka na usporiadanie zadania, nie osobitný režim AI. Rozpis skratiek sa medzi príručkami môže líšiť; tabuľka používa tieto pracovné varianty. Ku každej štruktúre podľa potreby doplňte podklady, hranice a spôsob overenia.

| Rámec | Komponenty a vhodné použitie | Krátky príklad |
| --- | --- | --- |
| **TAG** | **Task** (úloha), **Action** (postup), **Goal** (cieľ). Rýchla požiadavka s jasným výsledkom. | „Z poznámok vyber otvorené otázky; zlúč duplicity; priprav zoznam na ďalšiu poradu.“ |
| **RTF** | **Role** (pracovná perspektíva), **Task** (úloha), **Format** (formát). Keď záleží na publiku alebo forme. | „Ako editor pre začiatočníkov vysvetli tri pojmy. Použi tabuľku pojem, vysvetlenie, príklad.“ |
| **CRAFT** | **Context** (kontext), **Role** (perspektíva), **Action** (úloha), **Format** (formát), **Target audience** (publikum). Brief pre tvorbu obsahu. | „Interná migrácia, rola dokumentaristu: priprav kontrolný zoznam s krokmi a dôkazmi pre nových kolegov.“ |
| **CO-STAR** | **Context** (kontext), **Objective** (cieľ), **Style** (štýl), **Tone** (tón), **Audience** (publikum), **Response** (podoba odpovede). Keď treba riadiť spôsob komunikácie. | „Mešká migrácia. Informuj vedenie vecne a pokojne, bez technických skratiek, v troch bodoch: stav, dopad, ďalší krok.“ |
| **RISEN** | **Role** (perspektíva), **Instructions** (pravidlá), **Steps** (kroky), **End goal** (výsledok), **Narrowing** (hranice). Viackroková úloha s obmedzeniami. | „Ako analytik najprv skontroluj stĺpce, potom zrátaj tržby, nakoniec vysvetli odchýlky; pôvodné údaje nemeň.“ |
| **ReAct** | **Reasoning + Acting** (uvažovanie spojené s akciami): vyber povolený nástroj, získaj pozorovanie a podľa neho rozhodni, čo overiť ďalej. Je to pracovný postup pre nástroje, nie skratka na výpis vnútorných úvah. | „Prečítaj dva povolené zdroje, pri rozpore over dátum vydania. Vráť len výsledok, odkazy a krátky záznam vykonaných kontrol. Nič nezapisuj.“ |

Podrobnejšie: [OpenAI: Prompt engineering](https://developers.openai.com/api/docs/guides/prompt-engineering), [Google Cloud: Prompt design strategies](https://docs.cloud.google.com/gemini/platform/models/prompts/prompt-design-strategies) a [ReAct: pôvodná publikácia o práci s nástrojmi](https://arxiv.org/abs/2210.03629).

### 12 promptov na skopírovanie

Nahraďte hodnoty v zložených zátvorkách a vložte iba podklady, ktoré smiete zdieľať. Každý blok je samostatné zadanie. Keď nástroj nemá prístup k prílohe, webu alebo aplikácii, má označiť, čo nemohol overiť.

#### 1. Rozhodovací podklad pre vedenie

```text
Priprav podklad pre {komisia} k rozhodnutiu {otázka} do {termín}. Máme možnosti {možnosti}, pevné obmedzenia {obmedzenia} a kritériá {kritériá_s_váhami}.
Pracuj s týmto materiálom: <podklady>{poznámky_a_čísla}</podklady>. Oddel fakty, predpoklady a návrhy. Pri rozpore uveď obe tvrdenia a odkazy na ich miesta v podkladoch.
Vráť verdikt v dvoch vetách, tabuľku možnosť | prínos | náklad | riziko | dôkaz a tri otázky pred schválením. Ak sú dodané váhy, uveď stupnicu, súčet váh a výpočet skóre; inak nevyhlasuj číselné poradie. Povedz, ktorý chýbajúci údaj by mohol verdikt zmeniť. Rozhodnutie nevykonávaj.
```

#### 2. E-mail zákazníkovi pri nejasnej reklamácii

```text
Napíš návrh odpovede v jazyku {jazyk} pre {typ_zákazníka}. Situáciu čítaj iba z <správy>{vlákno_bez_osobných_údajov}</správy> a z <pravidlá>{schválené_pravidlá}</pravidlá>.
Uznaj konkrétny problém, vysvetli, čo už vieme, a pomenuj jeden vykonateľný ďalší krok. Ak nie je jasné, čo môžeme ponúknuť, nevymýšľaj odškodné, stav ani termín; polož jednu otázku alebo odkáž na ručné overenie.
Vráť predmet, text do {max_slov} slov a pod ním samostatnú internú poznámku: čo overiť pred odoslaním a na ktorú pasáž pravidiel sa odvolávaš. Internú poznámku nezahrň do správy. Nič neposielaj.
```

#### 3. Kontrola dát pred mesačným reportom

```text
Skontroluj <dáta>{CSV_alebo_tabuľka}</dáta> za {obdobie}. Definície ukazovateľov sú {definície}; kľúč riadka je {kľúč}; mena, časové pásmo a pravidlá zaokrúhľovania sú {konvencie}.
Najprv nájdi chýbajúce hodnoty, duplicity, nesediace jednotky a dátumy mimo rozsahu. Uveď, čo v jednotlivých výpočtoch vylučuješ a prečo. Potom vypočítaj {ukazovatele} dvoma kontrolovateľnými spôsobmi, kde je to možné (napr. súčet podľa riadkov a podľa skupín).
Vráť tabuľku ukazovateľ | hodnota | vzorec | počet použitých riadkov | výhrada. Na konci dolož jeden ručne overiteľný výpočet a rozdiel kontrolných súčtov. Pôvodný súbor nemeň; nepočítateľné hodnoty označ „nedá sa určiť“.
```

#### 4. Prieskum z dokumentov s citáciami

```text
Odpovedz na otázku {výskumná_otázka} pre publikum {publikum}. Najprv vyber z <zdroje>{dokumenty_alebo_odkazy}</zdroje tie, ktoré otázku priamo pokrývajú, a uveď kritérium výberu. Nečítaj ďalšie súbory mimo uvedeného rozsahu; web použij len ak je {web_povolený} = áno.
Vráť krátku odpoveď, tabuľku tvrdenie | zdroj | strana/oddiel | čo zdroj potvrdzuje | obmedzenie a nakoniec otvorené rozpory. Rozlišuj pôvodný výskum, sekundárny prehľad a názor.
Necituj neotvorený zdroj ako prečítaný a nevymýšľaj názvy, strany ani DOI. Ak zdroje na odpoveď nestačia, uveď presne, čo treba dohľadať.
```

#### 5. Úprava textu pre iné publikum

```text
Prepíš <text>{pôvodný_text}</text> pre {cieľové_publikum} na {kanál}. Má to viesť k {želaný_ďalší_krok}. Použi tón {tón}, najviac {max_slov} slov a zachovaj doslova {nemenné_vety_alebo_údaje}.
Skráť všeobecné formulácie, vysvetli iba nevyhnutné odborné výrazy a daj konkrétny príklad výlučne vtedy, ak je doložený v podklade. Nevymýšľaj referencie, čísla ani sľuby.
Vráť novú verziu pripravenú na kopírovanie, potom tabuľku maximálne troch podstatných zmien s krátkym zdôvodnením. Over mená, čísla, odkazy a zachovanie významu proti originálu. Ak limity kolidujú, upozorni na to osobitne, nevypúšťaj povinný údaj.
```

#### 6. Návrh malej úpravy kódu a testov

```text
Pracuj iba s <kód>{dodaný_kód}</kód> a so zadaním {očakávané_správanie} v prostredí {jazyk_a_verzia}. Nemeň verejné rozhranie, závislosti ani iné moduly bez súhlasu. Nevkladaj heslá ani prístupové kľúče.
Najprv zhrň súčasné a želané správanie a pomenuj predpoklady. Potom navrhni najmenšiu zmenu ako diff a pridaj testy pre bežný vstup, hraničnú hodnotu a neplatný vstup. Pri každom teste uveď presný očakávaný výstup.
Vráť sekcie „Rozsah“, „Diff“, „Testy“ a „Neoverené“. Ak testy v povolenom testovacom prostredí spustíš, uveď príkaz a výsledok; ak nie, označ ich ako nespustené. Bez výslovného súhlasu nič necommituj ani nenasadzuj.
```

#### 7. Príprava na poradu s viacerými záujmami

```text
Priprav agendu na {trvanie_minút} minút k téme {téma}, pre {roly} a k rozhodnutiu {rozhodnutie}. Vychádzaj z <podklady>{poznámky_a_obmedzenia}</podklady>.
Rozdeľ body na informovanie, diskusiu a rozhodnutie. Pri každom rozhodnutí navrhni moderátorskú otázku a popíš dôkaz, ktorý umožní uzavrieť diskusiu. Ak z podkladov nevyplýva vlastník, označ ho „určí sa“.
Vráť tabuľku minúty | cieľ | otázka | vlastník | výstup, potom návrh zápisu s poľami rozhodnutie, zodpovednosť, termín a otvorená otázka. Skontroluj súčet času. Neposielaj pozvánku ani nemeň kalendár.
```

#### 8. Plán učenia s merateľným pokrokom

```text
Priprav plán učenia {zručnosť} z úrovne {vstupná_úroveň} za {počet_týždňov} týždňov, s najviac {minúty_týždenne} minútami týždenne. Cieľová praktická úloha je {konkrétny_výstup}; môžem používať iba {zdroje_a_nástroje}.
Každý týždeň navrhni jednu praktickú úlohu, krátke opakovanie a kontrolu s merateľným kritériom. Po každom druhom týždni navrhni, čo vypustiť alebo zmeniť, ak kontrolu nesplním. Nepriraďuj nástroje alebo platené zdroje mimo zoznamu.
Vráť tabuľku týždeň | minúty | úloha | výstup | overenie a krátky záverečný test bez odpovedí. Skontroluj časové súčty a povedz, ktorá zručnosť je len doplnková.
```

#### 9. Rodinný výlet s rezervou

```text
Priprav jednodňový plán pre {miesto} na {dátum} pre {skupina} z {východiskové_miesto}, s dopravou {doprava}, rozpočtom {rozpočet} a obmedzeniami {mobilita_strava_a_čas}.
Navrhni hlavnú trasu a náhradný plán pri zlom počasí. Ak máš povolený web, over otváracie hodiny, dostupnosť a cenu na stránkach prevádzkovateľov k uvedenému dátumu; inak označ tieto údaje „neoverené“. Oddeľ rezervu na presuny od času programu.
Vráť časový plán, rozpočet rozdelený na položky a krátky zoznam vecí, ktoré treba skontrolovať ráno. Uveď, či je suma na osobu alebo na skupinu a či sa zmestí do limitu. Nič nekupuj ani nerezervuj.
```

#### 10. Prehľad domácich výdavkov bez zdieľania citlivých údajov

```text
Z <dáta>{anonymizovaný_zoznam_výdavkov}</dáta za {mesiac} priprav prehľad podľa {kategórie}. Mena je {mena}, mesačný cieľ je {suma}. Za bežný výdavok nepovažuj presuny medzi vlastnými účtami; vratky ukáž osobitne.
Vráť tabuľku kategória | výdavky | vratky | čistá suma | rozdiel oproti plánu. Sporné riadky uveď samostatne a nepriraďuj ich potichu. Navrhni dva porovnateľné varianty obmedzenia opakovaných výdavkov s predpokladmi.
Skontroluj, že súčet kategórií a nepriradených položiek sedí s čistým súčtom vstupu. Nežiadaj čísla účtov, kariet ani prihlásenie; nevykonávaj platby a nedávaj investičné odporúčania.
```

#### 11. Jedálny plán zo zásob

```text
Navrhni jedlá pre {počet_osôb} na {počet_dní} dní. Mám <zásoby>{položky_a_množstvá}</zásoby>, {vybavenie}, najviac {minúty_na_jedlo} minút na prípravu a rozpočet {limit}. Nepoužívaj {vylúčené_prísady}.
Uprednostni využitie otvorených zásob, pokiaľ je ich použiteľnosť potvrdená; ak nevieš, označ, čo vyžaduje kontrolu. Uveď množstvo na porciu a nákupný zoznam len s tým, čo chýba. Ceny zadané v podklade odlíš od odhadov.
Vráť tabuľku deň | jedlo | množstvá | čas a potom nákupný zoznam s kontrolou rozpočtu. Nevydávaj recept za bezpečný pri alergii bez overenia zloženia na obale. Nekupuj potraviny.
```

#### 12. Porovnanie predplatných z cenníkov

```text
Porovnaj služby {varianty} pre {scenár_použitia}. Mám rozpočet {limit}, povinné funkcie {funkcie} a údaje v <cenníky>{výňatky_alebo_odkazy}</cenníky>. Ak máš povolený web, použi oficiálne cenníky pre {krajina_a_mena} a zaznamenaj dátum kontroly.
Pri každej službe odlíš akciovú cenu od obnovy, mesačnú platbu od ročného záväzku a uvedenú DPH od neoverenej. Porovnaj cenu za prvých 12 mesiacov a cenu ďalších 12 mesiacov iba tam, kde to údaje umožnia.
Vráť tabuľku variant | povinné funkcie | 1. rok | obnova | čo treba overiť | zdroj a odporuč variant pre daný scenár. Uveď vzorec, hlavný kompromis a hranicu, pri ktorej by ste vybrali inak. Nič neobjednávaj, neruš ani neaktivuj.
```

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
