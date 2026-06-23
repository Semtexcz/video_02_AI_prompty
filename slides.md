---
layout: hero
section: "AI bez magie"
current: Úvod
breadcrumb:
  - "AI bez magie"
  - Úvod
title: "AI bez magie"
---

<template #title>
AI bez magie
</template>

<template #subtitle>
Praktické prompty pro Python akademii<br>
uč se · debuguj · tvoř
</template>

---
layout: one-idea
section: Základ
current: Problém
breadcrumb:
  - "AI bez magie"
  - Co je to prompt?
  - AI doplňuje to, co neřekneš
visualVariant: comparison
title: "AI doplňuje to, co neřekneš"
---

<template #title>
AI doplňuje to, co neřekneš.
</template>

<template #visual>
<div class="comparison">
  <div class="comparison-panel" v-click>
    <div class="viz-kicker">Málo kontextu</div>
    <div class="viz-label">AI hádá</div>
    <div class="viz-sub">„Vysvětli for cyklus.“</div>
  </div>
  <div class="comparison-panel accent" v-click>
    <div class="viz-kicker">Konkrétní kontext</div>
    <div class="viz-label">AI pomáhá</div>
    <div class="viz-sub">úroveň · vstup · formát</div>
  </div>
</div>
</template>

---
layout: pipeline
section: Základ
current: Verdikt
breadcrumb:
  - "AI bez magie"
  - Jak AI "vidí" váš prompt
  - První odpověď není verdikt
mode: vertical
steps:
  - "Nedostal jsem, co jsem chtěl"
  - "AI je hloupá?"
  - "Nebo chyběl kontext?"
active: 2
title: "První odpověď není verdikt"
---

<template #title>
První odpověď není verdikt.
</template>

---
layout: one-idea
section: Základ
current: Historie chatu
breadcrumb:
  - "AI bez magie"
  - Jak AI "vidí" váš prompt
  - Stejný prompt, jiný kontext
visualVariant: comparison
title: "Stejný prompt, jiný kontext"
---

<template #title>
Stejný prompt, jiný kontext.
</template>

<template #visual>
<div class="comparison">
  <div class="comparison-panel">
    <div class="viz-kicker">Studentův chat</div>
    <div class="viz-label">Málo Python kontextu</div>
    <div class="viz-sub">stejný prompt · obecnější odpověď</div>
  </div>
  <div class="comparison-panel accent">
    <div class="viz-kicker">Lektorův chat</div>
    <div class="viz-label">Dlouhodobě programování</div>
    <div class="viz-sub">stejný prompt · jiný výsledek</div>
  </div>
</div>
</template>

<template #note>
Chatovací AI může být ovlivněna aktuální konverzací, pamětí, nastavením a předchozím kontextem.
</template>

---
layout: one-idea
section: Základ
current: Kontextové okno
breadcrumb:
  - "AI bez magie"
  - Kontextové okno
  - AI vidí jen omezený kontext
visualVariant: diagram
title: "AI vidí jen omezený kontext"
---

<template #title>
AI vidí jen omezený kontext.
</template>

<template #visual>
<div class="flow">
  <div class="flow-step">
    <div class="flow-kicker">Instrukce</div>
    <div class="flow-label">Co má dělat</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Historie</div>
    <div class="flow-label">Co už zaznělo</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Přílohy</div>
    <div class="flow-label">S čím pracuje</div>
  </div>
  <div class="flow-step" style="border-color: #F11E1E; background: #FFF7F7;">
    <div class="flow-kicker">Limit</div>
    <div class="flow-label" style="color: #F11E1E;">Vše se musí vejít</div>
  </div>
</div>
</template>

<template #note>
Kontextové okno je omezený prostor pro instrukce, historii, přílohy i novou odpověď. Počítá se v tokenech, ne ve zprávách; konkrétní limit závisí na použitém modelu.
</template>

---
layout: one-idea
section: Základ
current: Praktické limity
breadcrumb:
  - "AI bez magie"
  - Kontextové okno
  - Dlouhý chat ztrácí přesnost
visualVariant: comparison
title: "Dlouhý chat postupně ztrácí přesnost"
---

<template #title>
Dlouhý chat postupně ztrácí přesnost.
</template>

<template #visual>
<div class="comparison">
  <div class="comparison-panel">
    <div class="viz-kicker">Varovné signály</div>
    <div class="viz-label">AI zapomíná zadání</div>
    <div class="viz-sub">opakuje se · odporuje si · ignoruje omezení</div>
  </div>
  <div class="comparison-panel accent">
    <div class="viz-kicker">Praktická reakce</div>
    <div class="viz-label">Obnov kontext</div>
    <div class="viz-sub">shrň stav · zopakuj pravidla · změň chat</div>
  </div>
</div>
</template>

<template #note>
Neexistuje univerzální počet zpráv, po kterém se chat zhorší. Záleží na délce zpráv, přílohách a modelu. Při změně tématu začni nový chat; u dlouhého projektu průběžně shrnuj cíl, stav a omezení.
</template>

---
layout: one-idea
section: Základ
current: Čistota zadání
breadcrumb:
  - "AI bez magie"
  - Proč jsou dobré prompty konkrétní
  - Čisté zadání snižuje hádání
visualVariant: diagram
title: "Čisté zadání snižuje hádání"
---

<template #title>
Čisté zadání snižuje hádání.
</template>

<template #visual>
<div class="flow">
  <div class="flow-step">
    <div class="flow-kicker">Překlepy</div>
    <div class="flow-label">Často zvládne</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Nejasnosti</div>
    <div class="flow-label">Domyslí si je</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Kód</div>
    <div class="flow-label">Buď přesný</div>
  </div>
</div>
</template>

<template #note>
Čím čistší zadání, tím méně musí AI hádat.
</template>

---
layout: code
section: Základ
current: Zdroj
breadcrumb:
  - "AI bez magie"
  - Proč jsou dobré prompty konkrétní
  - Když AI neví, přidej zdroj
title: "Když AI neví, přidej zdroj"
---

<template #title>
Když AI neví, přidej zdroj.
</template>

```text
Nezná kontext?
Přilož dokument.
Vlož text webu.
Přidej zadání.

Použij pouze přiložený text.
Nevymýšlej informace mimo zdroj.
```

---
layout: text-compare
section: Základ
current: Interní kontext
breadcrumb:
  - "AI bez magie"
  - Proč jsou dobré prompty konkrétní
  - Soukromý projekt bez kontextu
title: "Soukromý projekt bez kontextu nefunguje"
leftTitle: ""
rightTitle: ""
leftKicker: "Slabý prompt"
rightKicker: "Silný prompt"
leftVariant: bad
rightVariant: good
---

<template #title>
Soukromý projekt bez kontextu nefunguje.
</template>

<template #left>

<div style="font-size: 18px; line-height: 1.4; font-weight: 500;">
Napiš mi příkaz pro převod PDF na audioknihu pomocí aplikace Bookvoice.
</div>

</template>

<template #right>

<div style="font-size: 18px; line-height: 1.4; font-weight: 500;">
Zde máš dokumentaci projektu BookVoice.<br><br>
Z přiloženého PDF vytvoř audioknihu v češtině.<br>
Výstup: MP3 soubory po kapitolách.<br>
Použij postup a omezení z dokumentace.
</div>

</template>

---
layout: one-idea
section: Základ
current: Vzorec
breadcrumb:
  - "AI bez magie"
  - Proč jsou dobré prompty konkrétní
  - Pět částí dobrého promptu
visualVariant: equation
title: "Pět částí dobrého promptu"
---

<template #title>
Pět částí dobrého promptu.
</template>

<template #visual>
<div class="equation">
  <div class="term" v-click>Role</div>
  <div class="operator">+</div>
  <div class="term" v-click>Úkol</div>
  <div class="operator">+</div>
  <div class="term accent" style="transform: scale(1.08);" v-click>Kontext</div>
  <div class="operator">+</div>
  <div class="term" v-click>Formát</div>
  <div class="operator">+</div>
  <div class="term" v-click>Omezení</div>
</div>
</template>

---
layout: text-compare
section: Základ
current: Komu a jak
breadcrumb:
  - "AI bez magie"
  - Praktické tipy pro lepší promptování
  - Specifikujte publikum
  - Řekni, komu a jak
leftTitle: ""
rightTitle: ""
leftKicker: ""
rightKicker: ""
leftVariant: bad
rightVariant: good
title: "Řekni, komu a jak"
---

<template #title>
Řekni, komu a jak.
</template>

<template #left>

```text
Vysvětli for cyklus.
```

</template>

<template #right>

```text
Vysvětli úplnému začátečníkovi
for cyklus krok po kroku.
Použij krátký příklad v Pythonu.
```

</template>

---
layout: code
section: Základ
current: Anatomie
breadcrumb:
  - "AI bez magie"
  - Praktické tipy pro lepší promptování
  - Určete formát výstupu
  - Anatomie praktického promptu
title: "Anatomie praktického promptu"
---

<template #title>
Anatomie praktického promptu.
</template>

```text
Jsi trpělivý lektor Pythonu.                    # role
Vysvětli úplnému začátečníkovi for cyklus.      # úkol
Student umí print() a proměnné.                 # kontext
Použij krátký kód a vysvětlení krok po kroku.   # formát
Nepoužívej termíny bez vysvětlení.              # omezení
```

---
layout: text-compare
section: Role
current: Nestačí
breadcrumb:
  - "AI bez magie"
  - Role prompting
  - Role bez kontextu nestačí
leftTitle: ""
rightTitle: ""
leftKicker: ""
rightKicker: ""
leftVariant: bad
rightVariant: good
title: "Role bez kontextu nestačí"
---

<template #title>
Role bez kontextu nestačí.
</template>

<template #left>

```text
Jsi senior developer.
Co je list?
```

</template>

<template #right>

```text
Jsi trpělivý lektor Pythonu.
Student zná proměnné, ale nezná seznamy.
Vysvětli list na příkladu nákupního seznamu.
Použij jeden krátký Python příklad.
```

</template>

---
layout: text-compare
section: Role
current: Výsledek
breadcrumb:
  - "AI bez magie"
  - Role prompting
  - Kontext změní výsledek
title: "Kontext změní výsledek"
leftTitle: ""
rightTitle: ""
leftKicker: "Bez kontextu"
rightKicker: "S kontextem"
leftVariant: bad
rightVariant: good
---

<template #title>
Kontext změní výsledek.
</template>

<template #left>

```text
List je datová struktura,
která uchovává prvky v pořadí.
Může obsahovat různé typy hodnot.
```

</template>

<template #right>

```text
Představ si nákupní seznam:
["mléko", "chleba", "jablka"]

Tohle je list v Pythonu.
Má položky v určitém pořadí.
```

</template>

---
layout: code
section: Učení
current: Konkrétní kód
breadcrumb:
  - "AI bez magie"
  - Chain of Thought
  - Příklad 1 - vysvětlení konkrétního konceptu
  - Nejprve ukaž kód
title: "Nejprve ukaž kód"
---

<template #title>
Nejprve ukaž kód.
</template>

```python
numbers = [1, 2, 3]

for number in numbers:
    print(number * 2)
```

<template #note>
Bez kódu musí AI hádat, co má vysvětlovat.
</template>

---
layout: code
section: Učení
current: Zadání vysvětlení
breadcrumb:
  - "AI bez magie"
  - Chain of Thought
  - Příklad 1 - vysvětlení konkrétního konceptu
  - Potom řekni, co chceš vysvětlit
title: "Potom řekni, co chceš vysvětlit"
---

<template #title>
Potom řekni, co chceš vysvětlit.
</template>

```text
Vysvětli tento kód úplnému začátečníkovi.

Postupuj po částech:
1. co je `numbers`,
2. co dělá `for`,
3. co vypíše `print(number * 2)`.
```

---
layout: text-compare
section: Debugging
current: Zadání chyby
breadcrumb:
  - "AI bez magie"
  - Chain of Thought
  - Příklad 2 - hledání chyby v kódu
  - Debugging začíná kontextem
leftTitle: ""
rightTitle: ""
leftKicker: ""
rightKicker: ""
leftVariant: bad
rightVariant: good
title: "Debugging začíná kontextem"
---

<template #title>
Debugging začíná kontextem.
</template>

<template #left>

```text
Můj kód nefunguje.
```

</template>

<template #right>

```text
Kód má vypsat čísla 0 až 4.
Najdi chybu, vysvětli proč vzniká
a ukaž nejmenší opravu.
```

</template>

---
layout: code
section: Debugging
current: Konkrétní chyba
breadcrumb:
  - "AI bez magie"
  - Chain of Thought
  - Příklad 2 - hledání chyby v kódu
  - Přilož konkrétní problém
title: "Přilož konkrétní problém"
---

<template #title>
Přilož konkrétní problém.
</template>

```python
for i in range(5)
    print(i)
```

```text
Tento kód má vypsat čísla 0 až 4.
Vysvětli chybu a ukaž nejmenší opravu.
```

---
layout: pipeline
section: Debugging
current: Šablona
breadcrumb:
  - "AI bez magie"
  - Chain of Thought
  - Příklad 2 - hledání chyby v kódu
  - Co přiložit k debuggingu
mode: vertical
steps:
  - "Co má kód dělat"
  - "Kód"
  - "Chyba nebo aktuální výstup"
  - "Očekávaný výstup"
active: 0
title: "Co přiložit k debuggingu"
---

<template #title>
Co přiložit k debuggingu.
</template>

<template #note>
Čím méně musí AI hádat, tím rychleji se dostaneš k opravě.
</template>

---
layout: statement
section: Řešení úloh
current: Postup
breadcrumb:
  - "AI bez magie"
  - Chain of Thought
  - Příklad 3 - generování jednoduchého programu
  - Nejdřív si nech navrhnout postup
title: "Než chceš kód, chtěj postup"
---

<template #title>
Nejdřív si nech<br>
navrhnout postup.
</template>

<template #subtitle>
Plán · kód · test · kontrola
</template>

---
layout: code
section: Řešení úloh
current: Známky
breadcrumb:
  - "AI bez magie"
  - Chain of Thought
  - Příklad 3 - generování jednoduchého programu
  - Zadej konkrétní úlohu
title: "Zadej konkrétní úlohu"
---

<template #title>
Zadej konkrétní úlohu.
</template>

```text
Vyřeš úlohu v Pythonu pro začátečníka:
načti 5 známek, ulož je do seznamu
a spočítej průměr.

1. Navrhni stručný postup.
2. Napiš krátký kód.
3. Ukaž jeden test.
4. Přidej jednu častou chybu.
```

---
layout: text-compare
section: Tvorba
current: Rozsah
breadcrumb:
  - "AI bez magie"
  - Nejčastější chyby při promptování
  - Příliš mnoho věcí najednou
  - Velký projekt zmenši na MVP
leftTitle: ""
rightTitle: ""
leftKicker: ""
rightKicker: ""
leftVariant: bad
rightVariant: good
title: "Velký projekt zmenši na MVP"
---

<template #title>
Velký projekt zmenši na MVP.
</template>

<template #left>

```text
Napiš ToDo aplikaci v Pythonu.
```

</template>

<template #right>

```text
Napiš ToDo CLI pro začátečníka.
Použij jen seznam slovníků.
Funkce: přidat, vypsat, dokončit.
```

</template>

---
layout: code
section: Tvorba
current: Projekt
breadcrumb:
  - "AI bez magie"
  - Iterativní práce s AI
  - Začni projektem v malém
title: "Začni projektem v malém"
---

<template #title>
Začni projektem v malém.
</template>

```text
Pomoz mi navrhnout malý ToDo CLI projekt v Pythonu.
Je pro začátečníka.
Použij funkce `add_task`, `list_tasks`, `complete_task`.
Data ukládej jen do seznamu slovníků.
Nejdřív ukaž plán souboru a funkcí, pak první verzi kódu.
```

---
layout: code
section: Učení
current: Cvičení
breadcrumb:
  - "AI bez magie"
  - Praktické tipy pro lepší promptování
  - Rozdělte komplexní úlohy
  - Nech AI dávkovat obtížnost
title: "Nech AI dávkovat obtížnost"
---

<template #title>
Nech AI dávkovat obtížnost.
</template>

```text
Studenti znají `print()`, proměnné a jednoduché seznamy.
Teprve začínají s `for` cyklem.

Vytvoř 5 krátkých úloh na `for` cyklus.
Seřaď je od nejlehčí po nejtěžší.
Ke každé přidej očekávaný výstup.
Řešení zatím neukazuj.
```

---
layout: statement
section: Techniky
current: Few-shot princip
breadcrumb:
  - "AI bez magie"
  - Few-shot prompting
  - Když nestačí popis, ukaž vzor
title: "Když nestačí popis, ukaž vzor"
---

<template #title>
Když nestačí popis,<br>
ukaž vzor.
</template>

<template #subtitle>
Když nestačí kontext slovy, dodej ukázku vstupu a výstupu.
</template>

---
layout: code
section: Techniky
current: Few-shot příklad
breadcrumb:
  - "AI bez magie"
  - Few-shot prompting
  - Ukaž požadovaný styl
title: "Ukaž požadovaný styl"
---

<template #title>
Ukaž požadovaný styl.
</template>

<pre style="font-size: 20px; line-height: 1.32"><code>Odpovídej jednou krátkou větou pro začátečníka.

Otázka: Co dělá len()?
Odpověď: Vrací počet prvků v objektu.

Otázka: Co je list?
Odpověď: Je to seznam hodnot v určitém pořadí.

Otázka: Co dělá range()?
Odpověď:</code></pre>

---
layout: code
section: Techniky
current: Few-shot JSON
breadcrumb:
  - "AI bez magie"
  - Few-shot prompting
  - Příkladem vynutíš strukturu
title: "Příkladem vynutíš strukturu"
---

<template #title>
Příkladem vynutíš strukturu.
</template>

```text
Převeď údaje do stejného JSON formátu.

Vstup: Jan, 25 let, Python
Výstup: { "jmeno": "Jan", "vek": 25, "kurz": "Python" }

Vstup: Petra, 31 let, Datová analýza
Výstup: { "jmeno": "Petra", "vek": 31, "kurz": "Datová analýza" }

Vstup: Tomáš, 19 let, JavaScript
Výstup:
```

---
layout: code
section: Praxe
current: Dokumentace
breadcrumb:
  - "AI bez magie"
  - Nejčastější chyby při promptování
  - Chybějící kontext
  - Pracuj s přiloženým textem
title: "Pracuj s přiloženým textem"
---

<template #title>
Pracuj s přiloženým textem.
</template>

<pre style="font-size: 19px; line-height: 1.3"><code>Použij jen tento text z dokumentace:

pathlib.Path.read_text()
Return the decoded contents of the pointed-to file as a string.
The encoding is inferred from locale by default.

Z textu vytáhni:
1. co metoda dělá,
2. minimální příklad použití,
3. jednu častou chybu.
Nevymýšlej informace mimo přiložený text.</code></pre>

---
layout: code
section: Praxe
current: Code review
breadcrumb:
  - "AI bez magie"
  - Nejčastější chyby při promptování
  - Ignorování halucinací
  - Review bez přepisování
title: "Review bez přepisování"
---

<template #title>
Review bez přepisování.
</template>

```python
numbers = [1, 2, 3]

for i in range(len(numbers)):
print(numbers[i])
```

```text
Zkontroluj tento kód začátečníka.
Vrať pouze:
* chybu, která brání spuštění,
* jedno možné zjednodušení,
* jednu věc, která je dobře.
Nepřepisuj celý kód.
```

---
layout: live-demo
section: Spolupráce
current: Async demo
breadcrumb:
  - "AI bez magie"
  - Iterativní práce s AI
  - Asynchronní programování
kicker: "Živá ukázka"
title: "Asynchronní programování"
---

<template #title>
asynchronní programování
</template>

<template #subtitle>
Neučíme async. Ukazujeme iteraci promptu.<br><br>
1. Vágní prompt<br>
2. Přidání úrovně studenta<br>
3. Přidání příkladu a formátu
</template>

---
layout: code
section: Spolupráce
current: Async prompty 1
breadcrumb:
  - "AI bez magie"
  - Iterativní práce s AI
  - Iterace zlepšuje složitá témata
title: "Iterace zlepšuje složitá témata"
---

<template #title>
Iterace zlepšuje složitá témata.
</template>

Prompt 1:
```text
Vysvětli mi async v Pythonu.
```

Prompt 2:
```text

Jsem začátečník v Pythonu.
Znám funkce, for cyklus a práci se seznamem,
ale nerozumím asynchronnímu programování.

Vysvětli mi rozdíl mezi běžným a asynchronním kódem
na jednoduché analogii z běžného života.
Zatím nepoužívej žádné externí knihovny.
```

---
layout: code
section: Spolupráce
current: Async prompty 2
breadcrumb:
  - "AI bez magie"
  - Iterativní práce s AI
  - Přidej příklad a formát
title: "Přidej příklad a formát"
---

<template #title>
Přidej příklad a formát.
</template>

```text
Teď mi ukaž minimální příklad v Pythonu
pomocí `asyncio.sleep()`.

Nejdřív ukaž synchronní verzi,
potom asynchronní verzi
a nakonec vysvětli rozdíl krok po kroku.
```

```text
Zjednoduš vysvětlení pro studenta,
který se v tom ztratil.

Použij tabulku:
* co se děje v synchronní verzi,
* co se děje v asynchronní verzi,
* proč je async užitečný.
```

---
layout: code
section: Spolupráce
current: Shrnutí kontextu
breadcrumb:
  - "AI bez magie"
  - Iterativní práce s AI
  - Po 20 zprávách si nech shrnout stav
title: "Po 20 zprávách si nech shrnout stav"
---

<template #title>
Po 20 zprávách si nech shrnout stav.
</template>

```text
Po 20 zprávách o projektu
shrň cíl, stav, omezení a další krok.

Shrň dosavadní konverzaci:
* cíl,
* stav,
* omezení,
* další krok.
```

---
layout: pipeline
section: Bezpečnost
current: Ověření
breadcrumb:
  - "AI bez magie"
  - Praktické tipy pro lepší promptování
  - Ověřujte fakta
  - Ověřuj na konkrétním cyklu
mode: snake
columns: 3
steps:
  - "AI vygeneruje kód"
  - "Spustíš ho"
  - "Objeví se chyba"
  - "Pošleš chybu zpět AI"
  - "AI opraví"
  - "Znovu spustíš"
active: 3
title: "Ověřuj na konkrétním cyklu"
---

<template #title>
Ověřuj na konkrétním cyklu.
</template>

<template #note>
AI navrhuje. Ty ověřuješ skutečný výsledek.
</template>

---
layout: one-idea
section: Shrnutí
current: Tahák
breadcrumb:
  - "AI bez magie"
  - Praktické tipy pro lepší promptování
  - Pět otázek před odesláním
visualVariant: diagram
title: "Pět otázek před odesláním"
---

<template #title>
Pět otázek před odesláním.
</template>

<template #visual>
<div class="flow">
  <div class="flow-step">
    <div class="flow-kicker">Role</div>
    <div class="flow-label">Kdo odpovídá?</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Úkol</div>
    <div class="flow-label">Co přesně chci?</div>
  </div>
  <div class="flow-step" style="border-color: #F11E1E; background: #FFF7F7;">
    <div class="flow-kicker">Kontext</div>
    <div class="flow-label" style="color: #F11E1E;">Co už víme?</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Formát</div>
    <div class="flow-label">Jak má výstup vypadat?</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Omezení</div>
    <div class="flow-label">Jaké mantinely platí?</div>
  </div>
</div>
</template>

---
layout: statement
section: Shrnutí
current: Hlavní myšlenka
breadcrumb:
  - "AI bez magie"
  - Praktické tipy pro lepší promptování
  - Hlavní myšlenka
title: "Čím konkrétnější kontext, tím použitelnější výstup"
---

<template #title>
Čím konkrétnější kontext,<br>
tím použitelnější výstup.
</template>

<template #subtitle>
AI odpovídá podle zadání. Ty řídíš kvalitu vstupu.
</template>
