# AI bez magie: Jak správně používat AI

- [[#Co je to prompt?|Co je to prompt?]]
- [[#Jak AI „vidí“ váš prompt|Jak AI „vidí“ váš prompt]]
- [[#Kontextové okno (_Context Window_)|Kontextové okno (_Context Window_)]]
- [[#Proč jsou dobré prompty konkrétní|Proč jsou dobré prompty konkrétní]]
	- [[#Proč jsou dobré prompty konkrétní#Příklad 1 — příliš vágní zadání|Příklad 1 — příliš vágní zadání]]
	- [[#Proč jsou dobré prompty konkrétní#Příklad 2 — generování programu|Příklad 2 — generování programu]]
	- [[#Proč jsou dobré prompty konkrétní#Příklad 3 — oprava chyby|Příklad 3 — oprava chyby]]
- [[#Role prompting|Role prompting]]
- [[#Úvod|Úvod]]


V minulém díle jsme si vysvětlili, jak fungují moderní jazykové modely (LLM) a co se vlastně děje uvnitř nástrojů jako [ChatGPT](https://chatgpt.com/?utm_source=chatgpt.com), [Claude](https://claude.ai/?utm_source=chatgpt.com) nebo [Gemini](https://gemini.google.com/?utm_source=chatgpt.com). Ukázali jsme si, že AI není „magická inteligence“, ale velmi komplexní systém pracující s tokeny, pravděpodobností, kontextem a vzory v datech.

Právě z toho vyplývá jedna velmi důležitá věc:

Kvalita odpovědi AI často nezávisí jen na kvalitě samotného modelu, ale také na kvalitě vašeho zadání.

Mnoho lidí používá AI jako klasický vyhledávač — položí krátkou otázku a čeká perfektní výsledek. Jenže LLM fungují jinak. Model se snaží odhadnout, jaký text by měl statisticky nejlépe následovat na základě kontextu, který dostal. A právě proto může stejný model při různých formulacích zadání vytvořit buď skvělou odpověď, nebo naprostý nesmysl.

V tomto článku se proto podíváme na základy _prompt engineeringu_ — tedy způsobu, jak s AI komunikovat efektivněji. Ukážeme si, proč záleží na formulaci promptu, jak AI pracuje s kontextem, proč některé prompty selhávají a jak výrazně zvýšit kvalitu výstupů nejen při programování, ale i při běžné práci.

## Co je to prompt?

Prompt je vstup, který zadáváte AI modelu. Nejčastěji jde o textovou instrukci, otázku nebo zadání, na jehož základě model generuje odpověď.

Mnoho lidí si představuje prompt jednoduše jako „dotaz pro AI“. Ve skutečnosti ale může být prompt mnohem komplexnější. Nejde pouze o samotnou otázku, ale o celý kontext, který modelu poskytujete.

Prompt může obsahovat například:

- instrukce,    
- doplňující informace,    
- ukázky požadovaného výstupu,    
- omezení,    
- formát odpovědi,    
- styl psaní,    
- cílové publikum,    
- nebo například data, se kterými má AI pracovat.
    

Například tento prompt je velmi vágní:

```text
Napiš článek o Pythonu.
```

Model sice pravděpodobně vytvoří nějaký text, ale nebude přesně vědět:

- pro koho článek píše,    
- jak hluboký má být,    
- jaký styl použít,    
- ani co je vlastně cílem článku.    

Mnohem lepší může být například:

```text
Napiš krátký popularizační článek pro úplné začátečníky o tom,
proč je Python vhodný pro automatizaci.
Použij jednoduchý jazyk, praktické příklady a délku maximálně 500 slov.
```

V tomto případě už model dostává mnohem více informací:

- cílovou skupinu,    
- téma,    
- styl,    
- délku,    
- i očekávaný typ výstupu.    

A právě proto bývá výsledná odpověď výrazně kvalitnější.

Prompt engineering tedy není o hledání „tajného kouzelného příkazu“, který odemkne perfektní AI. Ve skutečnosti jde především o schopnost jasně formulovat problém, dodat správný kontext a přesně popsat očekávaný výsledek.

## Jak AI „vidí“ váš prompt

Když člověk čte text, obvykle v něm automaticky hledá význam, záměr a souvislosti. Jazykový model ale nepracuje se „smyslem“ textu stejným způsobem jako člověk.

LLM ve skutečnosti nevidí:

- myšlenky,    
- skutečné porozumění,    
- ani lidský záměr.    

Místo toho pracuje především s:

- tokeny,    
- strukturou textu,    
- kontextem,    
- a statistickými vztahy mezi slovy.    

Model tedy analyzuje, jaké tokeny se v podobných situacích vyskytovaly v trénovacích datech, jak spolu souvisejí a jaký text by měl s největší pravděpodobností následovat.

Právě proto záleží na formulaci promptu mnohem více, než si většina lidí myslí.

I malá změna zadání může výrazně změnit:

- styl odpovědi,    
- hloubku vysvětlení,    
- přesnost,    
- strukturu výstupu,    
- nebo dokonce celý směr odpovědi.    

Podívejme se na jednoduchý příklad.

Vágní zadání:

```text
Vysvětli Python.
```

Takový prompt je velmi nejasný. Model neví:

- komu má Python vysvětlovat,    
- jak hluboko má jít,    
- zda má být odpověď technická,    
- krátká,    
- nebo například zaměřená na programování, datovou analýzu či automatizaci.    

Výsledkem proto často bývá obecná a nepříliš užitečná odpověď.

Mnohem lepší může být například:

```text
Vysvětli středoškolskému studentovi, co je Python.
Použij jednoduchý jazyk, praktické příklady a délku maximálně 300 slov.
Zaměř se hlavně na automatizaci a práci s daty.
```

V tomto případě už model dostává výrazně více informací:

- cílové publikum,    
- požadovanou délku,    
- styl vysvětlení,    
- oblast použití,    
- i očekávanou úroveň složitosti.    

A právě proto bývá výsledná odpověď mnohem kvalitnější.

Dobrý prompt tedy často není o „složitosti“, ale o přesnosti a kvalitě kontextu, který modelu poskytujete.

## Kontextové okno (_Context Window_)

Jednou z nejdůležitějších vlastností moderních LLM je takzvané _context window_ — česky bychom mohli říct „kontextové okno“.

Právě ono určuje, kolik textu je model schopný v jeden okamžik zpracovat.

Mnoho lidí si představuje AI jako systém, který si pamatuje konverzaci podobně jako člověk. Ve skutečnosti to ale funguje jinak.

LLM nemá dlouhodobou paměť v lidském smyslu.  
Model při generování odpovědi vidí pouze aktuální kontext — tedy text, který se vejde do jeho kontextového okna.

Tento kontext zahrnuje například:

- váš prompt,    
- předchozí zprávy v konverzaci,    
- systémové instrukce,    
- nebo další přiložená data.    

Všechno ale musí vejít do určitého limitu tokenů.

A právě zde vzniká důležitý praktický problém.

Jakmile je konverzace příliš dlouhá, model už nedokáže efektivně pracovat se všemi předchozími informacemi najednou. Starší části kontextu se postupně ztrácejí nebo dostávají menší „pozornost“.

Proto AI někdy:

- zapomene původní instrukce,    
- začne si protiřečit,    
- zhorší kvalitu odpovědí,    
- nebo začne být zmatená v dlouhých konverzacích.    

Typickým příkladem může být situace, kdy modelu na začátku řeknete:

```text
Odpovídej stručně.
```

Po několika desítkách dalších zpráv ale AI začne psát dlouhé odpovědi, protože původní instrukce už je příliš daleko v kontextu a model jí nevěnuje dostatečnou pozornost.

Moderní modely mají dnes context window často velmi velké — někdy desítky až stovky tisíc tokenů. Přesto ale nejde o nekonečnou paměť.

Právě proto je při práci s AI často užitečné:

- průběžně shrnovat důležité informace,    
- začít novou konverzaci při změně tématu,    
- rozdělovat složité problémy na menší části,    
- nebo znovu připomínat klíčové instrukce.    

A to je také jeden z hlavních důvodů, proč kvalitní prompt engineering není jen o „jedné otázce“, ale často o správném řízení kontextu celé konverzace.

## Proč jsou dobré prompty konkrétní

Jedna z nejdůležitějších věcí při práci s AI je jednoduché pravidlo:

> Vágní zadání často vede k vágní odpovědi.

Jazykový model totiž neumí „domyslet“, co přesně chcete stejným způsobem jako člověk, který vás dlouhodobě zná. Pokud prompt obsahuje málo informací, model musí mnoho věcí pouze odhadovat.

A právě zde vzniká velká část nekvalitních nebo nepřesných odpovědí.

Podívejme se na jednoduchý příklad.

Špatný prompt:

```text
Napiš něco o Pythonu.
```

Takové zadání je extrémně neurčité. Model neví:

- pro koho text píše,
    
- jak hluboký má být,
    
- jaký styl použít,
    
- jak dlouhý má být,
    
- ani co je vlastně cílem textu.
    

Výsledkem proto často bývá obecná odpověď bez větší hodnoty.

Lepší prompt:

```text
Napiš krátký článek pro začátečníky o tom,
proč je Python vhodný pro automatizaci.
```

To už je výrazně lepší. Model dostává:

- téma,
    
- cílovou skupinu,
    
- i základní směr odpovědi.
    

Ještě lepší může být například:

```text
Jsi zkušený lektor programování.

Napiš popularizační článek pro středoškolské studenty o tom,
proč je Python vhodný pro automatizaci.

Použij jednoduchý jazyk,
praktické příklady z běžného života
a délku maximálně 500 slov.

Na konci přidej krátkou motivaci,
proč má smysl se Python učit.
```

V tomto případě už model dostává velmi kvalitní kontext:

- roli,
    
- cíl,
    
- publikum,
    
- styl,
    
- omezení,
    
- délku,
    
- i požadovanou strukturu výstupu.
    

A právě proto bývá výsledná odpověď často dramaticky lepší.

Mezi nejdůležitější prvky kvalitního promptu patří zejména:

- role  
    → „Jsi senior Python developer...“
    
- cíl  
    → co má být výsledkem
    
- publikum  
    → pro koho je výstup určený
    
- omezení  
    → délka, technologie, pravidla, styl
    
- formát  
    → seznam, tabulka, článek, JSON, Markdown...
    
- délka  
    → stručně vs detailně
    
- styl  
    → odborný, popularizační, formální, neformální...
    

Dobré promptování tedy není o psaní „magických formulí“.  
Ve skutečnosti jde hlavně o schopnost přesně formulovat problém a dodat modelu kvalitní kontext.

Podívejme se na několik praktických příkladů z oblasti základů Pythonu.

### Příklad 1 — příliš vágní zadání

Špatný prompt:

```
Vysvětli for cyklus.
```

Takový prompt je velmi neurčitý. Model neví:

- komu má téma vysvětlovat,
- jak hluboko má jít,
- zda chce uživatel teorii nebo praktické příklady,
- ani jaký styl vysvětlení použít.

Výsledkem proto často bývá obecná definice, která nemusí být pro začátečníka příliš užitečná.

Mnohem lepší může být například:

```
Vysvětli úplnému začátečníkovi v Pythonu, co je for cyklus. Použij jednoduchý jazyk, krátké praktické ukázky kódu a vysvětli vše krok po kroku.
```

Model už nyní ví:

- kdo je cílové publikum,
- jaký styl použít,
- i že má pracovat s praktickými příklady.
### Příklad 2 — generování programu

Špatný prompt:

```
Napiš kalkulačku v Pythonu.
```

Tohle zadání může znamenat téměř cokoliv:

- jednoduchý skript,
- GUI aplikaci,
- webovou kalkulačku,
- vědeckou kalkulačku,
- nebo třeba objektový návrh.

Výsledek proto často nebude odpovídat očekávání.

Lepší prompt:

```
Napiš jednoduchou kalkulačku v Pythonu pro začátečníky.Program má:- fungovat v terminálu,- používat podmínky if,- umět sčítání, odčítání, násobení a dělení,- a kód má být krátký a dobře okomentovaný.
```

Teď už model dostává:

- úroveň znalostí,
- prostředí,
- použité koncepty,
- požadované funkce,
- i styl výsledného kódu.

---

### Příklad 3 — oprava chyby

Špatný prompt:

```
Můj kód nefunguje.
```

Takový prompt AI prakticky nic neříká.

Mnohem lepší:

```
Jsem začátečník v Pythonu. Tento kód mi vypisuje chybu:
```
```python
for i in range(5)    print(i)
```

```
Vysvětli mi:

- proč chyba vzniká,
- jak ji opravit,
- a co přesně znamená dvojtečka ve for cyklu.
  
```


Takový prompt je výrazně kvalitnější, protože obsahuje:   
- kontext,  
- konkrétní problém,  
- ukázku kódu,  
- i očekávaný způsob vysvětlení.

**Co z toho plyne?**
  
Čím konkrétnější a strukturovanější prompt je, tím menší prostor musí AI „domýšlet“. A čím méně model odhaduje, tím větší je šance, že dostanete kvalitní výsledek.   
 
Dobré promptování tedy není o „tajné magii“.  
Ve skutečnosti jde hlavně o schopnost přesně formulovat problém a dodat modelu kvalitní kontext.

## Role prompting

Jednou z nejzajímavějších technik prompt engineeringu je takzvaný _role prompting_.

Princip je velmi jednoduchý:

Místo samotné otázky nejprve modelu řeknete, v jaké „roli“ má odpovídat.

Například:

```text
Chovej se jako senior Python developer.
```

nebo:

```text
Jsi učitel fyziky pro středoškoláky.
```

Na první pohled to může působit zvláštně. AI přece žádnou skutečnou osobnost nemá. Proč tedy podobné instrukce fungují?

Důvod souvisí s tím, jak jsou LLM natrénované.

Model během trénování viděl obrovské množství textů:

- technické články,    
- diskuse programátorů,    
- výukové materiály,    
- vědecké texty,    
- dokumentaci,    
- rozhovory,    
- i různé styly komunikace.    

Když modelu zadáte určitou roli, pomůžete mu aktivovat jiné vzory z trénovacích dat.

Jinými slovy:

- „senior Python developer“  
    → aktivuje techničtější a odbornější styl,
    
- „učitel pro začátečníky“  
    → aktivuje jednodušší a více vysvětlující odpovědi.
    

Role prompting tedy nefunguje proto, že by AI „hrálo postavu“. Funguje proto, že pomáhá modelu lépe odhadnout, jaký typ odpovědi očekáváte.

Podívejme se na praktický příklad.

Stejná otázka:

```text
Vysvětli, co je seznam v Pythonu.
```

Bez role může být odpověď poměrně obecná.

Pokud ale použijeme:

```text
Jsi vysokoškolský učitel informatiky.

Vysvětli, co je seznam v Pythonu.
```

odpověď bude pravděpodobně:

- formálnější,    
- techničtější,    
- detailnější,    
- a může obsahovat odbornou terminologii.
    

Naopak:

```text
Jsi lektor programování pro děti.

Vysvětli, co je seznam v Pythonu.
```

může vést k odpovědi:

- jednodušší,    
- více intuitivní,    
- s praktickými příklady,    
- a s menším množstvím odborných pojmů.    

Stejný model tedy může podle zadané role odpovídat velmi odlišně.

Role prompting je užitečný například při:
- programování,    
- vysvětlování,    
- generování textů,    
- simulaci různých perspektiv,    
- tvorbě výukových materiálů,    
- nebo odborných analýzách.    

Důležité ale je nepřehánět to.  
Extrémně dlouhé a komplikované role často nepomáhají a mohou model spíše zmást.

Ve většině případů fungují nejlépe krátké, jasné a konkrétní role.

## Few-shot prompting

Další velmi důležitou technikou je takzvaný _few-shot prompting_.

Princip je jednoduchý:

Místo toho, abyste modelu pouze popsali, co chcete, ukážete mu několik konkrétních příkladů vstupu a očekávaného výstupu.

Model se pak snaží rozpoznat vzor a pokračovat stejným způsobem.

Jinými slovy:

> AI se umí učit z příkladů přímo uvnitř promptu.

To je mimořádně užitečné, protože jazykové modely často reagují mnohem lépe na ukázky než na dlouhé abstraktní instrukce.

Few-shot prompting je extrémně důležitý například pro:

- formátování textu,
    
- klasifikaci,
    
- převod dat,
    
- generování strukturovaných výstupů,
    
- stylizaci textu,
    
- nebo sjednocení odpovědí do jednoho formátu.
    

Podívejme se na jednoduchý příklad.

Řekněme, že chceme vytvořit AI asistenta, který převádí otázky studentů Pythonu na stručné odpovědi.

Místo dlouhého vysvětlování můžeme modelu ukázat několik příkladů:

```text
Otázka: Co dělá funkce len()?
Odpověď: Vrací počet prvků v objektu.

Otázka: Co je seznam v Pythonu?
Odpověď: Datová struktura pro ukládání více hodnot.

Otázka: Co dělá funkce range()?
Odpověď:
```

Model velmi často správně pochopí vzor a doplní:

```text
Vrací posloupnost čísel.
```

Few-shot prompting tedy funguje trochu podobně jako ukázkové příklady při výuce člověka.

Místo složité definice:

> „Odpovídej stručně a konzistentně.“

model přímo vidí:

- jak má vstup vypadat,
    
- jak má odpověď vypadat,
    
- jaký styl použít,
    
- i jak stručný má být.
    

A právě proto bývají výsledky výrazně lepší.

Tato technika je velmi silná například při generování strukturovaných dat.

Bez příkladů:

```text
Převeď informace do JSONu.
```

S příkladem:

```text
Vstup:
Jméno: Jan
Věk: 25

Výstup:
{
  "jmeno": "Jan",
  "vek": 25
}

Vstup:
Jméno: Petra
Věk: 31

Výstup:
```

Model pak mnohem lépe pochopí požadovaný formát.

Few-shot prompting je tedy často jeden z nejjednodušších způsobů, jak dramaticky zvýšit konzistenci a kvalitu AI výstupů.

## Chain of Thought

Další známou technikou je takzvaný _Chain of Thought_, tedy „řetězec myšlenek“.

V praxi se často používá velmi jednoduchá instrukce:

```text
Přemýšlej krok po kroku.
```

Smyslem této techniky je přimět model, aby se nepokusil odpovědět okamžitě, ale aby si problém rozložil na menší části.

To může být užitečné hlavně u úloh, kde nestačí pouze vygenerovat běžnou odpověď, ale je potřeba postupné odvozování.

Například u:

- matematiky,    
- logických úloh,    
- programování,    
- analýzy textu,    
- rozhodování mezi variantami,    
- nebo hledání chyby v kódu.    

Špatný prompt:
```text
Vyřeš tuto úlohu v Pythonu.
```

Lepší prompt:
```text
Vyřeš tuto úlohu v Pythonu.
Nejprve stručně vysvětli postup krok po kroku,
potom napiš kód
a nakonec ukaž jeden testovací příklad.
```

Model tak dostane jasnou strukturu odpovědi. Místo toho, aby rovnou vygeneroval kód, nejprve popíše logiku řešení, pak ji převede do programu a nakonec ověří výsledek.

Je ale důležité dodat jedno upozornění.

Chain of Thought není kouzelná záruka správnosti. Model může vytvořit mezikroky, které vypadají logicky, ale ve skutečnosti obsahují chybu. Někdy si také může „vymyslet“ vysvětlení, které pouze zpětně obhajuje špatný výsledek.

Proto je lepší používat tuto techniku hlavně jako způsob, jak model přinutit k větší strukturovanosti, ne jako důkaz, že odpověď je správná.

Ještě praktičtější varianta promptu může znít například takto:
```text
Vyřeš problém krok po kroku.
U každého kroku stručně vysvětli, proč ho děláš.
Na konci zkontroluj, zda výsledek dává smysl.
```

U programování může být užitečné zadání:
```text
Najdi chybu v tomto kódu.
Postupuj krok po kroku:
1. vysvětli, co má kód dělat,
2. najdi místo, kde pravděpodobně vzniká chyba,
3. navrhni opravu,
4. ukaž opravený kód.
```

Chain of Thought tedy pomáhá hlavně tam, kde nechceme pouze výsledek, ale i cestu k němu. A právě tato cesta často odhalí, jestli model problému opravdu „rozumí“, nebo jen vytvořil odpověď, která na první pohled vypadá správně.

Podívejme se na několik praktických příkladů z oblasti základů Pythonu.

### Příklad 1 — vysvětlení konkrétního konceptu

Špatný prompt:

```text
Vysvětli seznamy v Pythonu.
```

Takový prompt je poměrně neurčitý. Model neví:

- zda má vysvětlit pouze základní princip,    
- jestli má ukázat práci s indexy,    
- zda má přidat metody jako `append()` nebo `pop()`,    
- ani jestli má použít příklady pro úplné začátečníky.    

Výsledkem proto může být buď příliš stručná, nebo naopak zbytečně složitá odpověď.

Mnohem lepší může být například:
```text
Vysvětli úplnému začátečníkovi v Pythonu, co je seznam.

Použij jednoduchý jazyk, ukaž příklad vytvoření seznamu, přístupu k prvku pomocí indexu a přidání nové hodnoty pomocí append().
Vysvětli vše krok po kroku.
```

Model už nyní ví:
- že má mluvit k začátečníkovi,    
- které konkrétní části seznamů má vysvětlit,    
- a že má postupovat krok po kroku.    

---

### Příklad 2 — hledání chyby v kódu

Špatný prompt:

```text
Proč to nefunguje?
```

Takový prompt AI prakticky nic neříká. Model neví, jaký kód řešíte, jakou chybu dostáváte ani co má být správný výsledek.

Mnohem lepší:
```text
Jsem začátečník v Pythonu. Tento kód má vypsat čísla od 0 do 4, ale nefunguje
```
```python
for i in range(5)
    print(i)
````

```text
Vysvětli mi:
- proč chyba vzniká,    
- jak ji opravit,    
- a proč je ve for cyklu potřeba dvojtečka.
```

Takový prompt je výrazně lepší, protože obsahuje:

- úroveň uživatele,
- konkrétní kód,
- očekávané chování,
- i otázky, které má model zodpovědět.

---

### Příklad 3 — generování jednoduchého programu

Špatný prompt:

```text
Napiš program na známky.
````

Tohle zadání může znamenat téměř cokoliv. Model neví:

- zda má program známky ukládat,    
- počítat průměr,    
- vyhodnocovat prospěch,    
- pracovat se seznamem,    
- nebo načítat hodnoty od uživatele.
    

Výsledek proto často nebude odpovídat očekávání.

Lepší prompt:
```text
Napiš jednoduchý Python program pro začátečníky.

Program má:
- načíst od uživatele 5 známek,
- uložit je do seznamu,
- vypočítat průměr,
- vypsat výsledek,
- a použít pouze input(), list, for cyklus a základní aritmetiku.

Kód krátce okomentuj.
```

Teď už model dostává:
- konkrétní zadání programu,    
- použité Python koncepty,    
- omezení úrovně,    
- požadované chování,    
- i styl výsledného kódu.

## Iterativní práce s AI

Jedna z největších chyb při používání AI je očekávání, že model vytvoří perfektní výsledek hned na první prompt.

Takto ale moderní LLM obvykle nefungují nejlépe.

Ve skutečnosti je práce s AI často mnohem podobnější spolupráci s člověkem než používání klasického vyhledávače.

Dobrý výsledek většinou vzniká postupně:

```text
zadání
↓
výstup
↓
upřesnění
↓
oprava
↓
další iterace
```

První odpověď modelu je často spíše návrh nebo výchozí bod než finální řešení.

Mnoho začátečníků udělá chybu, že když AI neodpoví perfektně napoprvé, okamžitě řeknou:

> „AI je špatná.“

Ve skutečnosti ale model často pouze nedostal dostatek kontextu nebo přesné zadání.

Podívejme se na jednoduchý příklad.

První prompt:

```text
Napiš Python program na správu úkolů.
```

Model pravděpodobně vytvoří nějaký jednoduchý program, ale nemusí odpovídat vašim představám.

Místo úplného restartu je často lepší pokračovat iterativně:

```text
Přidej ukládání úkolů do souboru.
```

Další iterace:

```text
Rozděl program do funkcí
a přidej komentáře pro začátečníka.
```

Další:
```text
Uprav program tak,
aby používal seznam slovníků místo jednoho seznamu textů.
```
A právě tímto způsobem často vznikají nejlepší výsledky.

AI tedy není ideální používat jako:

> „Vševědoucí systém, který vždy okamžitě vrátí perfektní řešení.“

Mnohem lepší je představit si ji spíše jako:

> juniorního kolegu, který umí velmi rychle generovat návrhy, ale potřebuje vedení, zpětnou vazbu a upřesnění.

To je také důvod, proč jsou při práci s AI tak důležité:

- postupné upřesňování,    
- rozdělení problému na části,    
- průběžná kontrola výsledků,    
- a schopnost formulovat další otázky.    

Právě iterativní práce často odděluje běžné používání AI od skutečně efektivního využití.

## Nejčastější chyby při promptování

Přestože dnešní AI působí velmi schopně, kvalita odpovědí často výrazně závisí na kvalitě zadání. A právě při promptování se opakuje několik typických chyb, které vedou ke zmateným, nepřesným nebo málo užitečným výsledkům.

### Příliš vágní zadání

Jedna z nejčastějších chyb je příliš neurčitý prompt.

Například:

```text
Napiš program v Pythonu.
```

Takové zadání modelu téměř nic neříká. Neví:

- co má program dělat,    
- pro koho je určený,    
- jak složitý má být,    
- ani jaké technologie použít.    

Čím méně informací model dostane, tím více musí odpověď pouze odhadovat.

---

### Příliš mnoho věcí najednou

Další častý problém je snaha vyřešit obrovský problém jedním promptem.

Například:

```text
Vytvoř kompletní sociální síť v Pythonu,
navrhni databázi,
frontend,
backend,
API,
autentizaci,
Docker,
testy
a deployment.
```

Takový prompt je příliš široký a často vede k chaotické nebo povrchní odpovědi.

Ve většině případů funguje mnohem lépe:
- rozdělit problém na části,    
- řešit jednotlivé kroky samostatně,    
- a iterativně výsledek zpřesňovat.    

---

### Chybějící kontext

Model často nezná důležité informace, které člověk automaticky považuje za samozřejmé.

Například:

```text
Oprav tento Python kód.
```

Bez dalších informací model neví:

- co má program dělat,    
- jaký je očekávaný výstup,    
- kdo je cílový uživatel,    
- ani jaká omezení existují.    

Mnohem lepší bývá dodat:

- ukázku vstupu,    
- očekávaný výstup,    
- popis problému,    
- a úroveň znalostí uživatele.    

---

### Nejasný cíl

Často není jasné, co vlastně od AI očekáváte.

Například:

```text
Vysvětli mi Python.
```

Chcete:

- krátký úvod?    
- detailní kurz?    
- praktické příklady?    
- historii jazyka?    
- nebo vysvětlení konkrétní oblasti?
    
Čím přesněji definujete cíl, tím lepší bývá odpověď.

---

### Slepá důvěra AI

Velká chyba je automaticky předpokládat, že AI má vždy pravdu.

LLM dokážou generovat velmi přesvědčivě znějící odpovědi, i když obsahují chyby.

To je obzvlášť nebezpečné například při:
- programování,    
- právních otázkách,    
- medicíně,    
- bezpečnosti,    
- nebo práci s daty.    

AI by měla být pomocník, ne nekritická autorita.

---

### Ignorování halucinací

Jak jsme si ukázali v předchozím článku, LLM někdy vytvářejí takzvané halucinace — tedy informace, které vypadají správně, ale nejsou pravdivé.

Například AI může:
- vymyslet neexistující Python funkci,    
- doporučit špatnou knihovnu,    
- vytvořit nefunkční kód,    
- nebo sebevědomě vysvětlit chybný koncept.    

Proto je důležité:

- ověřovat důležité informace,    
- testovat vygenerovaný kód,    
- a kriticky přemýšlet nad výsledkem.    

Čím silnější AI modely budou, tím důležitější bude schopnost nepřestávat přemýšlet a nespoléhat se slepě na první odpověď.

## Praktické tipy pro lepší promptování

Na závěr si shrňme několik jednoduchých pravidel, která můžete začít používat okamžitě.

### Definujte cíl

Než napíšete prompt, ujasněte si, co má být výsledkem.

Místo:

```text
Vysvětli Python.
```

zkuste:

```text
Vysvětli začátečníkovi, k čemu slouží proměnné v Pythonu.
```

---

### Specifikujte publikum

Jinak má vypadat odpověď pro začátečníka, jinak pro zkušeného programátora.

Například:

```text
Vysvětli for cyklus studentovi, který s Pythonem teprve začíná.
```

---

### Určete formát výstupu

Modelu velmi pomáhá, když ví, jak má odpověď vypadat.

Například:

```text
Odpověz ve třech částech:
1. krátké vysvětlení,
2. ukázka kódu,
3. jednoduché cvičení.
```

---

### Dávejte příklady

Pokud chcete konkrétní styl nebo formát, ukažte modelu vzor.

Například:

```text
Vstup: seznam čísel
Výstup: součet všech čísel

Teď stejným stylem vysvětli funkci len().
```

---

### Rozdělte komplexní úlohy

Velký problém je lepší rozdělit na menší části.

Místo:

```text
Nauč mě celý Python.
```

zkuste postupovat po menších krocích:

```text
Nejprve mi vysvětli proměnné v Pythonu.
Potom mi dej 3 jednoduchá cvičení.
```

---

### Iterujte

Nečekejte perfektní odpověď hned napoprvé.  
AI často funguje nejlépe jako nástroj pro postupné zpřesňování.

Můžete navázat například:

```text
Zjednoduš vysvětlení.
```

```text
Přidej praktický příklad.
```

```text
Uprav kód tak, aby byl vhodný pro začátečníka.
```

---

### Ověřujte fakta

AI může generovat chyby, neexistující funkce nebo nepřesné informace.

U programování proto vždy:

- spusťte vygenerovaný kód,    
- zkontrolujte chybové hlášky,    
- ověřte použité knihovny,    
- a u důležitých věcí se podívejte do dokumentace.    

Dobrý prompt tedy není dlouhý prompt.  
Dobrý prompt je takový, který modelu jasně říká, co má udělat, pro koho to má udělat a jak má výsledek vypadat.

---

Možná nejdůležitější věc na prompt engineeringu ale není samotná AI.

Je to způsob, jakým přemýšlíte o problému.

Lidé často hledají „tajné prompty“, které magicky odemknou perfektní odpovědi. Ve skutečnosti ale kvalitní práce s AI mnohem více připomíná schopnost:

- jasně formulovat myšlenky,    
- strukturovat informace,    
- definovat cíl,    
- rozdělit komplexní problém na menší části,    
- a průběžně zpřesňovat řešení.    

Právě proto jsou lidé, kteří umí dobře komunikovat, analyzovat problémy a přemýšlet systematicky, často výrazně efektivnější i při práci s AI.

Prompt engineering tedy není jen technická dovednost.

Je to do určité míry nový způsob práce s informacemi a nový způsob spolupráce mezi člověkem a strojem.

A čím schopnější budou budoucí AI systémy, tím důležitější pravděpodobně nebude schopnost „znát všechno zpaměti“, ale schopnost:

- správně se ptát,    
- kriticky přemýšlet,    
- ověřovat informace,    
- a efektivně vést dialog s inteligentními nástroji.
---
Teorie je ale jen začátek.

V tomto článku jsme si ukázali principy, proč některé prompty fungují výrazně lépe než jiné. V praxi ale většinu lidí zajímá hlavně jedna otázka:

> „Jaké prompty mám vlastně používat?“

V dalším díle proto půjdeme čistě praktickou cestou.

Ukážeme si konkrétní užitečné prompty pro Python programátory:

- jak vysvětlovat kód,
- jak hledat chyby,
- jak generovat funkce,
- jak dělat code review,
- jak pracovat s dokumentací,
- jak si nechat vysvětlit knihovny,
- jak generovat testy,
- nebo jak používat AI jako pomocníka při učení programování.

A hlavně si ukážeme nejen dobré prompty, ale i typické chyby, kvůli kterým AI často vrací nekvalitní nebo zavádějící odpovědi.





