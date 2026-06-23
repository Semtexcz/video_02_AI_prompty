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
  - Základ
  - Problém
visualVariant: comparison
title: "AI doplňuje to, co neřekneš"
---

<template #title>
AI doplňuje to, co neřekneš.
</template>

<template #visual>
<div class="comparison">
  <div class="comparison-panel" v-click>
    <div class="viz-kicker">Krátký dotaz</div>
    <div class="viz-label">Málo kontextu</div>
    <div class="viz-sub">→ obecná odpověď</div>
  </div>
  <div class="comparison-panel accent" v-click>
    <div class="viz-kicker">Konkrétní prompt</div>
    <div class="viz-label">Jasné mantinely</div>
    <div class="viz-sub">→ použitelná odpověď</div>
  </div>
</div>
</template>

---
layout: one-idea
section: Základ
current: Prompt
breadcrumb:
  - "AI bez magie"
  - Základ
  - Prompt
visualVariant: equation
title: "Prompt není jen otázka"
---

<template #title>
Prompt není jen otázka.
</template>

<template #visual>
<div class="equation">
  <div class="term" v-click>Úkol</div>
  <div class="operator">+</div>
  <div class="term" v-click>Kontext</div>
  <div class="operator">+</div>
  <div class="term accent" v-click>Výstup</div>
</div>
</template>

---
layout: one-idea
section: Základ
current: Vzorec
breadcrumb:
  - "AI bez magie"
  - Základ
  - Vzorec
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
  <div class="term" v-click>Cíl</div>
  <div class="operator">+</div>
  <div class="term" v-click>Kontext</div>
  <div class="operator">+</div>
  <div class="term accent" v-click>Formát</div>
  <div class="operator">+</div>
  <div class="term" v-click>Omezení</div>
</div>
</template>

---
layout: text-compare
section: Základ
current: Konkrétnost
breadcrumb:
  - "AI bez magie"
  - Základ
  - Konkrétnost
leftTitle: "Vágní"
rightTitle: "Konkrétní"
leftKicker: "Málo kontextu"
rightKicker: "Jasné očekávání"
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
  - Základ
  - Anatomie
title: "Anatomie výukového promptu"
---

<template #title>
Anatomie výukového promptu.
</template>

```text
Jsi trpělivý lektor Pythonu.          # role
Vysvětli úplnému začátečníkovi list. # cíl + publikum
Použij analogii a krátký kód.         # formát
Na závěr přidej 3minutové cvičení.    # omezení
```

---
layout: one-idea
section: Role
current: Perspektiva
breadcrumb:
  - "AI bez magie"
  - Role
  - Perspektiva
visualVariant: diagram
title: "Role nastaví perspektivu"
---

<template #title>
Stejná otázka. Jiná odpověď.
</template>

<template #visual>
<div class="flow">
  <div class="flow-step" v-click>
    <div class="flow-kicker">Otázka</div>
    <div class="flow-label">Co je list?</div>
    <div class="flow-sub">Stejný vstup</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">Senior developer</div>
    <div class="flow-label">Přesnost</div>
    <div class="flow-sub">typy · složitost · idiomy</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">Lektor začátečníků</div>
    <div class="flow-label">Srozumitelnost</div>
    <div class="flow-sub">analogie · příklad · cvičení</div>
  </div>
</div>
</template>

---
layout: code
section: Role
current: Role prompt
breadcrumb:
  - "AI bez magie"
  - Role
  - Role prompt
title: "Krátká role stačí"
---

<template #title>
Krátká role stačí.
</template>

```text
Jsi trpělivý lektor Pythonu.
Vysvětluj jednoduše, prakticky
a bez zbytečné teorie.
```

<template #note>
Role zpřesňuje styl odpovědi. Nenahrazuje cíl ani kontext.
</template>

---
layout: one-idea
section: Učení
current: Koncept
breadcrumb:
  - "AI bez magie"
  - Učení
  - Koncept
visualVariant: diagram
title: "Nech si koncept ukázat i procvičit"
---

<template #title>
Od vysvětlení rovnou k procvičení.
</template>

<template #visual>
<div class="flow">
  <div class="flow-step" v-click>
    <div class="flow-kicker">1</div>
    <div class="flow-label">Koncept</div>
    <div class="flow-sub">Co je seznam?</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">2</div>
    <div class="flow-label">Ukázka</div>
    <div class="flow-sub">vytvoření · index · append()</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">3</div>
    <div class="flow-label">Cvičení</div>
    <div class="flow-sub">jedna malá úloha bez řešení</div>
  </div>
</div>
</template>

---
layout: code
section: Učení
current: Vysvětlení kódu
breadcrumb:
  - "AI bez magie"
  - Učení
  - Vysvětlení kódu
title: "Ptej se na části kódu"
---

<template #title>
Ptej se na části kódu.
</template>

```text
Vysvětli tento kód úplnému začátečníkovi.

Postupuj po částech:
1. účel programu,
2. proměnné,
3. cyklus,
4. výsledný výstup.
```

---
layout: text-compare
section: Debugging
current: Zadání chyby
breadcrumb:
  - "AI bez magie"
  - Debugging
  - Zadání chyby
leftTitle: "AI musí hádat"
rightTitle: "AI může hledat"
leftKicker: "Chybí vše důležité"
rightKicker: "Kód + očekávání + úkol"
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

Jaký kód? Jaká chyba? Co čekáš?

</template>

<template #right>

```text
Kód má vypsat čísla 0–4.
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
  - Debugging
  - Konkrétní chyba
title: "Přilož konkrétní problém"
---

<template #title>
Přilož konkrétní problém.
</template>

Tento kód má vypsat čísla 0–4:

```python
for i in range(5)
    print(i)
```

Vysvětli chybu a ukaž nejmenší opravu.

---
layout: pipeline
section: Debugging
current: Šablona
breadcrumb:
  - "AI bez magie"
  - Debugging
  - Šablona
mode: snake
columns: 2
steps:
  - "1 · Co má kód dělat"
  - "2 · Kód"
  - "3 · Chyba nebo výstup"
  - "4 · Očekávaný výstup"
active: 0
title: "Čtyři vstupy pro debugging"
---

<template #title>
Čtyři vstupy pro debugging.
</template>

---
layout: pipeline
section: Řešení úloh
current: Postup
breadcrumb:
  - "AI bez magie"
  - Řešení úloh
  - Postup
mode: snake
columns: 2
steps:
  - "1 · Navrhni plán"
  - "2 · Napiš kód"
  - "3 · Ukaž test"
  - "4 · Zkontroluj výsledek"
active: 0
title: "Nechtěj jen hotový kód"
---

<template #title>
Nechtěj jen hotový kód.
</template>

<template #note>
Strukturovaný postup se lépe chápe, testuje i opravuje.
</template>

---
layout: code
section: Řešení úloh
current: Prompt
breadcrumb:
  - "AI bez magie"
  - Řešení úloh
  - Prompt
title: "Zadej pořadí výstupu"
---

<template #title>
Řekni pořadí práce.
</template>

```text
Vyřeš úlohu v Pythonu pro začátečníka.
1. Navrhni stručný postup.
2. Napiš krátký kód.
3. Ukaž jeden test.
4. Přidej jednu častou chybu.
```

---
layout: text-compare
section: Tvorba
current: Kalkulačka
breadcrumb:
  - "AI bez magie"
  - Tvorba
  - Kalkulačka
mode: vertical
leftVariant: bad
rightVariant: good
title: "Omez prostředí i funkce"
---

<template #title>
Omez prostředí i funkce.
</template>

<template #left>

```text
Napiš kalkulačku v Pythonu.
```

</template>

<template #right>

```text
Chybí:
- terminál nebo GUI?
- jaké operace?
- pro koho je kód?
```

</template>

---
layout: code
section: Tvorba
current: Lepší prompt
breadcrumb:
  - "AI bez magie"
  - Tvorba
  - Lepší prompt
title: "Upřesni prostředí i rozsah"
---

<template #title>
Upřesni prostředí i rozsah.
</template>

```text
Napiš krátkou kalkulačku pro terminál.
Použij if a operace +, -, *, /.
Vstup načítej přes input().
Kód okomentuj pro začátečníka.
```

---
layout: code
section: Učení
current: Cvičení
breadcrumb:
  - "AI bez magie"
  - Učení
  - Cvičení
title: "Nech AI dávkovat obtížnost"
---

<template #title>
Nech AI dávkovat obtížnost.
</template>

```text
Vytvoř 5 krátkých úloh na for cyklus.
Seřaď je od nejlehčí po nejtěžší.
Ke každé přidej očekávaný výstup.
Řešení zatím neukazuj.
```

---
layout: one-idea
section: Techniky
current: Few-shot
breadcrumb:
  - "AI bez magie"
  - Techniky
  - Few-shot
visualVariant: diagram
title: "Příklad je přesnější než popis"
---

<template #title>
Příklad je přesnější než popis.
</template>

<template #visual>
<div class="flow">
  <div class="flow-step" v-click>
    <div class="flow-kicker">Ukázka 1</div>
    <div class="flow-label">Vstup → výstup</div>
    <div class="flow-sub">AI vidí formát</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">Ukázka 2</div>
    <div class="flow-label">Vstup → výstup</div>
    <div class="flow-sub">AI vidí styl</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">Nový vstup</div>
    <div class="flow-label">Vstup → ?</div>
    <div class="flow-sub">AI pokračuje ve vzoru</div>
  </div>
</div>
</template>

---
layout: code
section: Techniky
current: Few-shot příklad
breadcrumb:
  - "AI bez magie"
  - Techniky
  - Few-shot příklad
title: "Ukaž požadovaný styl"
---

<template #title>
Ukaž požadovaný styl.
</template>

<pre><code>Otázka: Co dělá len()?
Odpověď: Vrací počet prvků v objektu.

Otázka: Co je list?
Odpověď: Ukládá více hodnot v pořadí.

Otázka: Co dělá range()?
Odpověď: <span v-click>Vrací posloupnost čísel.</span></code></pre>

---
layout: code
section: Praxe
current: Dokumentace
breadcrumb:
  - "AI bez magie"
  - Praxe
  - Dokumentace
title: "Proměň dokumentaci v akci"
---

<template #title>
Z dokumentace vytáhni akci.
</template>

```text
Z dokumentace vytáhni jen:
1. co funkce dělá,
2. minimální příklad,
3. jednu častou chybu.
Používej jen informace z přiloženého textu.
```

---
layout: code
section: Praxe
current: Code review
breadcrumb:
  - "AI bez magie"
  - Praxe
  - Code review
title: "Code review má být učitelné"
---

<template #title>
Review bez přepisování.
</template>

```text
Zkontroluj tento kód začátečníka.
Vrať pouze:
- chybu, která brání spuštění,
- jedno možné zjednodušení,
- jednu věc, která je dobře.
Nepřepisuj celý kód.
```

---
layout: one-idea
section: Praxe
current: Projekt
breadcrumb:
  - "AI bez magie"
  - Praxe
  - Projekt
visualVariant: diagram
title: "Začni projektem v malém"
---

<template #title>
Začni projektem v malém.
</template>

<template #visual>
<div class="flow">
  <div class="flow-step" v-click>
    <div class="flow-kicker">ToDo CLI</div>
    <div class="flow-label">MVP</div>
    <div class="flow-sub">nejmenší použitelná verze</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">Rozsah</div>
    <div class="flow-label">Funkce</div>
    <div class="flow-sub">přidat · vypsat · dokončit</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">Data</div>
    <div class="flow-label">Struktura</div>
    <div class="flow-sub">seznam slovníků</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">Start</div>
    <div class="flow-label">První krok</div>
    <div class="flow-sub">jedna funkce + jeden test</div>
  </div>
</div>
</template>

---
layout: pipeline
section: Spolupráce
current: Iterace
breadcrumb:
  - "AI bez magie"
  - Spolupráce
  - Iterace
mode: snake
columns: 2
steps:
  - "1 · Prompt"
  - "2 · Výstup"
  - "3 · Kontrola"
  - "4 · Upřesnění"
active: 2
title: "První odpověď je návrh"
---

<template #title>
První odpověď je návrh.
</template>

<template #note>
„Zjednoduš.“ · „Přidej test.“ · „Rozděl kód do funkcí.“
</template>

---
layout: one-idea
section: Spolupráce
current: Kontextové okno
breadcrumb:
  - "AI bez magie"
  - Spolupráce
  - Kontextové okno
visualVariant: warning
title: "AI nevidí nekonečnou historii"
---

<template #title>
AI nevidí nekonečnou historii.
</template>

<template #visual>
<div class="warning-grid">
  <div class="warning-panel" v-click>
    <div class="viz-kicker">Dlouhá konverzace</div>
    <div class="viz-label">Starý kontext slábne</div>
    <div class="viz-sub">instrukce se mohou ztratit</div>
  </div>
  <div class="not-equal">→</div>
  <div class="warning-panel" v-click>
    <div class="viz-kicker">Nový začátek</div>
    <div class="viz-label">Shrň zadání</div>
    <div class="viz-sub">cíl · stav · omezení · další krok</div>
  </div>
</div>
</template>

---
layout: one-idea
section: Bezpečnost
current: Chyby
breadcrumb:
  - "AI bez magie"
  - Bezpečnost
  - Chyby
visualVariant: warning
title: "Tři chyby kazí výsledek"
---

<template #title>
Tři chyby kazí výsledek.
</template>

<template #visual>
<div class="flow">
  <div class="flow-step" v-click>
    <div class="flow-kicker">01</div>
    <div class="flow-label">Vágní zadání</div>
    <div class="flow-sub">AI musí domýšlet cíl</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">02</div>
    <div class="flow-label">Obří úkol</div>
    <div class="flow-sub">výsledek zůstane povrchní</div>
  </div>
  <div class="flow-step" v-click>
    <div class="flow-kicker">03</div>
    <div class="flow-label">Slepá důvěra</div>
    <div class="flow-sub">přesvědčivé neznamená správné</div>
  </div>
</div>
</template>

---
layout: pipeline
section: Bezpečnost
current: Ověření
breadcrumb:
  - "AI bez magie"
  - Bezpečnost
  - Ověření
mode: snake
columns: 2
steps:
  - "1 · Spusť kód"
  - "2 · Čti chyby"
  - "3 · Ověř dokumentaci"
  - "4 · Zkontroluj výsledek"
active: 3
title: "AI není autorita"
---

<template #title>
AI není autorita.
</template>

<template #note>
Sebevědomá odpověď může obsahovat nefunkční kód i neexistující funkce.
</template>

---
layout: one-idea
section: Shrnutí
current: Tahák
breadcrumb:
  - "AI bez magie"
  - Shrnutí
  - Tahák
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
    <div class="flow-kicker">Cíl</div>
    <div class="flow-label">Co přesně chci?</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Publikum</div>
    <div class="flow-label">Pro koho?</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Výstup</div>
    <div class="flow-label">V jakém formátu?</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Mantinely</div>
    <div class="flow-label">Jaká omezení?</div>
  </div>
</div>
</template>

---
layout: statement
section: Shrnutí
current: Hlavní myšlenka
breadcrumb:
  - "AI bez magie"
  - Shrnutí
  - Hlavní myšlenka
title: "Dobré promptování je dobré zadávání problému"
---

<template #title>
Dobré promptování<br>
= dobré zadávání problému.
</template>

<template #subtitle>
Člověk → prompt → AI → kontrola
</template>
