Meno: Marek Delinčák  
Dátum začiatku: 6.12.2025  
Dátum dokončenia:  
Zadanie: Backend  

## 1. Použité AI Nástroje

Cursor IDE: ___0__ hodín  
Claude Code: _____ hodín  
GitHub Copilot: _____ hodín  
ChatGPT: _____ hodín  
Claude.ai: _____ hodín  
Iné:  
Celkový čas vývoja (priližne): _____ hodín  


## 2. Zbierka Promptov

### 1. Uvodny init na vytvorenie CLAUDE.md 
Nástroj: **Claude Code**  
Kontext: **Dokumentacia**  
Prompt:  
```
/init
```  
Výsledok:  
✅ Fungoval perfektne, vytvoril CLAUDE.MD a popisal tam vsetko co o projekte zistil


### 2. Overenie moznosti dokumentovania
Nástroj: **Claude Code**  
Kontext: **Dokumentacia**  
Prompt:  
```
are you able to write for example every promt I ask you to do to the github repository wiki page?
```  

Výsledok:  
✅ Fungoval perfektne, vypisal co vsetko treba a ze to rad spravi sam potrebuje len repo URL
 

### 3. Naklonovanie repa vytvorenie wiki stranky

Nástroj: **Claude Code**   
Kontext: **Dokumentacia**  
Promt:   
```
ok, let's give it a try.. here is the github repor url: https://github.com/mdelincakcrif/OrderProcessingSystem.git start new page called Promts and from now on log every promt we do including this one, I need to log promt text, time of promt execution and you can add small description what you did executing promt
```

Výsledok:
⭐⭐⭐⭐ Dobré, potreboval malé úpravy - v preview toho co ide robit chcel pridavat timestamp k promtom cize som ho poopravil promtom
```
Almost perfect, just don§t include timestamp when the promt was executed but add duration how lon it took to execute the promt
```
zamerne nechavam aj preklepy ktore som spravil :-) to preslo vsetko super a zalogoval prve tri promty    

Learnings:    
Treba pisat promty viac deskriptivne a limitovat moznost vylozit si ho inak, mnou zadana formulacia time of promt bola velmi nestastna.






### 4. Prvy commit kodu
Nástroj: **Claude Code**  
Kontext: **CI/CD**  
Prompt:  
```
now try to do initial commit of the solution with WebApi project
```  

Výsledok:  
✅ Fungoval perfektne, najskor vypisal chybu ze repo nie je zladene a ze potrebuje pull to som mu povolil a vsetko dalej zbehlo super

Learnings:   
Generovana commit message obsahuje na mna az moc textu, teraz to necham tak za ucelom ucenia ale v praxi by som ho instruoval v CLAUDE.md ze ma pisat jednovetove commit message








✅ Fungoval perfektne
⭐⭐⭐⭐ Dobré, potreboval malé úpravy  
⭐⭐⭐ OK, potreboval viac úprav  
⭐⭐ Slabé, musel som veľa prepísať  
❌ Nefungoval, musel som celé prepísať  


Poznámky / Learnings:  
[Prečo fungoval / nefungoval? Čo by si urobil inak?]  






## 3. Problémy a Riešenia
💡 Tip: Problémy sú cenné! Ukazujú ako riešiš problémy s AI.  
Problém #1: _________________________________  
Čo sa stalo:  
[Detailný popis problému - čo nefungovalo? Aká bola chyba?]  
Prečo to vzniklo:  
[Tvoja analýza - prečo AI toto vygeneroval? Čo bolo v prompte zlé?]  
Ako som to vyriešil:  
priloha-c-sablona.md 2025-11-19  
3 / 6  
[Krok za krokom - čo si urobil? Upravil prompt? Prepísal kód? Použil iný nástroj?]  
Čo som sa naučil:  
[Konkrétny learning pre budúcnosť - čo budeš robiť inak?]  
Screenshot / Kód: Priložený  


4. Kľúčové Poznatky
4.1 Čo fungovalo výborne
1.
[Príklad: Claude Code pre OAuth - fungoval first try, zero problémov]
2.
3.
priloha-c-sablona.md 2025-11-19
4 / 6
[ Pridaj viac ak chceš ]
4.2 Čo bolo náročné
1.
[Príklad: Figma MCP spacing - často o 4-8px vedľa, musel som manuálne opravovať]
2.
3.
4.3 Best Practices ktoré som objavil  
1.  
[Príklad: Vždy špecifikuj verziu knižnice v prompte - "NextAuth.js v5"]  
2.  
3.  
4.  
5.   
priloha-c-sablona.md 2025-11-19  
5 / 6  
4.4 Moje Top 3 Tipy Pre Ostatných  
Tip #1:  
[Konkrétny, actionable tip]  
Tip #2:  
Tip #3:  
6. Reflexia a Závery  
6.1 Efektivita AI nástrojov  
Ktorý nástroj bol najužitočnejší? _________________________________  
Prečo?  
Ktorý nástroj bol najmenej užitočný? _________________________________  
Prečo?  
6.2 Najväčšie prekvapenie  
[Čo ťa najviac prekvapilo pri práci s AI?]  
6.3 Najväčšia frustrácia  
[Čo bolo najfrustrujúcejšie?]  
priloha-c-sablona.md 2025-11-19  
6 / 6  
6.4 Najväčší "AHA!" moment  
[Kedy ti došlo niečo dôležité o AI alebo o developmente?]  
6.5 Čo by som urobil inak  
[Keby si začínal znova, čo by si zmenil?]  
6.6 Hlavný odkaz pre ostatných  
[Keby si mal povedať jednu vec kolegom o AI development, čo by to bylo?]  


