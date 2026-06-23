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
    <div class="viz-kicker">Málo kontextu</div>
    <div class="viz-label">Obecná odpověď</div>
    <div class="viz-sub">„Vysvětli for cyklus.“</div>
  </div>
  <div class="comparison-panel accent" v-click>
    <div class="viz-kicker">Konkrétní kontext</div>
    <div class="viz-label">Použitelná odpověď</div>
    <div class="viz-sub">začátečník · příklad · Python</div>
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
  <div class="term" v-click>Úkol</div>
  <div class="operator">+</div>
  <div class="term" v-click>Kontext</div>
  <div class="operator">+</div>
  <div class="term" v-click>Formát</div>
  <div class="operator">+</div>
  <div class="term accent" v-click>Omezení</div>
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
  - Základ
  - Anatomie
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
Nepoužívej odborné termíny bez vysvětlení.      # omezení
```

---
layout: text-compare
section: Role
current: Perspektiva
breadcrumb:
  - "AI bez magie"
  - Role
  - Perspektiva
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
Vysvětli list na krátkém příkladu.
```

</template>

---
layout: code
section: Role
current: List
breadcrumb:
  - "AI bez magie"
  - Role
  - List
title: "Kontext změní výsledek"
---

<template #title>
Kontext změní výsledek.
</template>

```text
Jsi trpělivý lektor Pythonu.
Student zná proměnné, ale nezná seznamy.
Vysvětli list na příkladu nákupního seznamu.
Použij jeden krátký Python příklad.
```

---
layout: code
section: Učení
current: Vysvětlení kódu
breadcrumb:
  - "AI bez magie"
  - Učení
  - Vysvětlení kódu
title: "Ptej se nad konkrétním kódem"
---

<template #title>
Ptej se nad konkrétním kódem.
</template>

````md magic-move
```python
numbers = [1, 2, 3]
for number in numbers:
    print(number * 2)
```

```text
Vysvětli tento kód úplnému začátečníkovi.
Postupuj po částech:
1. co je `numbers`,
2. co dělá `for`,
3. co vypíše `print(number * 2)`.
```
````

---
layout: text-compare
section: Debugging
current: Zadání chyby
breadcrumb:
  - "AI bez magie"
  - Debugging
  - Zadání chyby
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
  - Debugging
  - Konkrétní chyba
title: "Přilož konkrétní problém"
---

<template #title>
Přilož konkrétní problém.
</template>

```text
Tento kód má vypsat čísla 0 až 4:

for i in range(5)
    print(i)

Vysvětli chybu a ukaž nejmenší opravu.
```

---
layout: code
section: Debugging
current: Šablona
breadcrumb:
  - "AI bez magie"
  - Debugging
  - Šablona
title: "Co přiložit k debuggingu"
---

<template #title>
Co přiložit k debuggingu.
</template>

```text
1. Co má kód dělat
2. Kód
3. Chybu nebo aktuální výstup
4. Očekávaný výstup
```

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
Když si vynutíš postup, lépe chápeš řešení i jeho chyby.
</template>

---
layout: code
section: Řešení úloh
current: Známky
breadcrumb:
  - "AI bez magie"
  - Řešení úloh
  - Známky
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
  - Tvorba
  - Rozsah
leftTitle: ""
rightTitle: ""
leftKicker: ""
rightKicker: ""
leftVariant: bad
rightVariant: good
title: "Omez prostředí i rozsah"
---

<template #title>
Omez prostředí i rozsah.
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
  - Tvorba
  - Projekt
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
layout: statement
section: Techniky
current: Few-shot princip
breadcrumb:
  - "AI bez magie"
  - Techniky
  - Few-shot princip
title: "Když nestačí popis, ukaž vzor"
---

<template #title>
Když nestačí popis,<br>
ukaž vzor.
</template>

<template #subtitle>
Few-shot = krátké příklady vstupu a výstupu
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

```text
Odpovídej jednou krátkou větou pro začátečníka.

Otázka: Co dělá len()?
Odpověď: Vrací počet prvků v objektu.

Otázka: Co je list?
Odpověď: Je to seznam hodnot v určitém pořadí.

Otázka: Co dělá range()?
Odpověď:
```

---
layout: code
section: Praxe
current: Dokumentace
breadcrumb:
  - "AI bez magie"
  - Praxe
  - Dokumentace
title: "Pracuj s přiloženým textem"
---

<template #title>
Pracuj s přiloženým textem.
</template>

```text
Použij jen tento text z dokumentace:

pathlib.Path.read_text()
Return the decoded contents of the pointed-to file as a string.
The encoding is inferred from locale by default.

Z textu vytáhni:
1. co metoda dělá,
2. minimální příklad použití,
3. jednu častou chybu.
Nevymýšlej informace mimo přiložený text.
```

---
layout: code
section: Praxe
current: Code review
breadcrumb:
  - "AI bez magie"
  - Praxe
  - Code review
title: "Review bez přepisování"
---

<template #title>
Review bez přepisování.
</template>

```text
Zkontroluj tento kód začátečníka:

numbers = [1, 2, 3]
for i in range(len(numbers)):
print(numbers[i])

Vrať pouze:
- chybu, která brání spuštění,
- jedno možné zjednodušení,
- jednu věc, která je dobře.
Nepřepisuj celý kód.
```

---
layout: code
section: Praxe
current: ToDo CLI
breadcrumb:
  - "AI bez magie"
  - Praxe
  - ToDo CLI
title: "Projekt potřebuje jasný start"
---

<template #title>
Projekt potřebuje jasný start.
</template>

```text
Pomoz mi rozjet ToDo CLI projekt v Pythonu.
Jsem začátečník.
Chci umět přidat úkol, vypsat úkoly a označit úkol jako hotový.
Použij jeden soubor a seznam slovníků.
Nejdřív napiš nejmenší funkční verzi a pak navrhni další krok.
```

---
layout: live-demo
section: Spolupráce
current: Live demo
breadcrumb:
  - "AI bez magie"
  - Spolupráce
  - Live demo
kicker: "Živá ukázka"
title: "První odpověď je jen start"
---

<template #title>
První odpověď je jen start.
</template>

<template #subtitle>
Navazující prompty:<br>
„Zjednoduš vysvětlení.“<br>
„Přidej test.“<br>
„Rozděl kód do funkcí.“
</template>

---
layout: code
section: Spolupráce
current: Shrnutí kontextu
breadcrumb:
  - "AI bez magie"
  - Spolupráce
  - Shrnutí kontextu
title: "Když je konverzace dlouhá, shrň ji"
---

<template #title>
Když je konverzace dlouhá, shrň ji.
</template>

```text
Shrň dosavadní konverzaci:
- cíl,
- stav,
- omezení,
- další krok.
```

---
layout: code
section: Bezpečnost
current: Chybná odpověď
breadcrumb:
  - "AI bez magie"
  - Bezpečnost
  - Chybná odpověď
title: "AI může sebevědomě vymýšlet"
---

<template #title>
AI může sebevědomě vymýšlet.
</template>

```text
Příklad špatné odpovědi:

Použij `list.average()` pro výpočet průměru známek.

Problém:
v Pythonu žádná metoda `list.average()`
neexistuje.
```

---
layout: code
section: Bezpečnost
current: Ověření
breadcrumb:
  - "AI bez magie"
  - Bezpečnost
  - Ověření
title: "Ověřuj na konkrétním cyklu"
---

<template #title>
Ověřuj na konkrétním cyklu.
</template>

```text
1. AI vygeneruje kód
2. spustíš ho
3. objeví se `IndentationError`
4. pošleš chybu zpět AI
5. AI opraví odsazení
6. znovu spustíš a ověříš výsledek
```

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
    <div class="flow-kicker">Úkol</div>
    <div class="flow-label">Co přesně chci?</div>
  </div>
  <div class="flow-step">
    <div class="flow-kicker">Kontext</div>
    <div class="flow-label">Co už víme?</div>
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
layout: code
section: Shrnutí
current: Copy prompt 1
breadcrumb:
  - "AI bez magie"
  - Shrnutí
  - Copy prompt 1
title: "Prompt ke kopírování: vysvětlení"
---

<template #title>
Prompt ke kopírování: vysvětlení.
</template>

```text
Jsi trpělivý lektor Pythonu.
Úplnému začátečníkovi vysvětli `for` cyklus.
Student zná `print()` a proměnné.
Použij krátký příklad v Pythonu a vysvětlení krok po kroku.
Na konci přidej jedno krátké cvičení bez řešení.
```

---
layout: code
section: Shrnutí
current: Copy prompt 2
breadcrumb:
  - "AI bez magie"
  - Shrnutí
  - Copy prompt 2
title: "Prompt ke kopírování: debugging"
---

<template #title>
Prompt ke kopírování: debugging.
</template>

```text
Tento kód má vypsat čísla 0 až 4, ale padá:

for i in range(5)
    print(i)

Najdi chybu, vysvětli ji jednoduše
a ukaž nejmenší možnou opravu.
```

---
layout: code
section: Shrnutí
current: Copy prompt 3
breadcrumb:
  - "AI bez magie"
  - Shrnutí
  - Copy prompt 3
title: "Prompt ke kopírování: projekt"
---

<template #title>
Prompt ke kopírování: projekt.
</template>

```text
Pomoz mi napsat malý ToDo CLI projekt v Pythonu pro začátečníka.
Chci funkce přidat úkol, vypsat úkoly a dokončit úkol.
Použij jeden soubor, seznam slovníků a krátký čitelný kód.
Nejdřív ukaž plán, potom první verzi a nakonec jeden test.
```

---
layout: statement
section: Shrnutí
current: Hlavní myšlenka
breadcrumb:
  - "AI bez magie"
  - Shrnutí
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
