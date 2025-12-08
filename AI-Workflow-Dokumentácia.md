Meno: Marek Delinčák  
Dátum začiatku: 6.12.2025  
Dátum dokončenia: 7.12.2025 
Zadanie: Backend  

## 1. Použité AI Nástroje

Cursor IDE: ___0__ hodín  
Claude Code: __8___ hodín  
GitHub Copilot: __0,25___ hodín  
ChatGPT: __0,5___ hodín  
Claude.ai: ___0__ hodín  
Iné:  
Celkový čas vývoja (priližne): ___14__ hodín  


## 2. Zbierka Promptov

Tu su prompty opisane mnou a na stranke Prompts su logy proptov ako ich robil claude aj s casom trvania.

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
are you able to write for example every prompt I ask you to do to the github repository wiki page?
```  

Výsledok:  
✅ Fungoval perfektne, vypisal co vsetko treba a ze to rad spravi sam potrebuje len repo URL
 

### 3. Naklonovanie repa vytvorenie wiki stranky

Nástroj: **Claude Code**   
Kontext: **Dokumentacia**  
Prompt:   
```
ok, let's give it a try.. here is the github repor url: https://github.com/mdelincakcrif/OrderProcessingSystem.git start new page called Promts and from now on log every prompt we do including this one, I need to log prompt text, time of prompt execution and you can add small description what you did executing prompt 
```

Výsledok:  
⭐⭐⭐⭐ Dobré, potreboval malé úpravy - v preview toho co ide robit chcel pridavat timestamp k promptom cize som ho poopravil promptom
```
Almost perfect, just don§t include timestamp when the prompt was executed but add duration how lon it took to execute the prompt
```
zamerne nechavam aj preklepy ktore som spravil :-) to preslo vsetko super a zalogoval prve tri prompty    

Learnings:    
Treba pisat prompty viac deskriptivne a limitovat moznost vylozit si ho inak, mnou zadana formulacia time of prompt bola velmi nestastna.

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


### 5. Generate-prp
Nástroj: **Claude Code**  
Kontext: **Features generation**  
Prompt:  
```
/generate-prp INITIAL.MD
```  

Výsledok:  
✅ Fungoval perfektne, ale az na druhy pokus, prvy som popisal v sekcii 3 problemy

Learnings:   
Bol som velmi prekvapny aky detailny bol vygenerovany md file a to hlavne sekcia Gotcha & pitfalls kde sa zamyslal nad vecami co su fakt uz pokrocilejsie a casto sa na ne naraza.. 


### 6. Execute-prp
Nástroj: **Claude Code**  
Kontext: **Features generation**  
Prompt:  
```
/execute-prp PRPs/order-processing-system.md
```  

Výsledok:  
⭐⭐⭐⭐ Dobré, sice pocas spracovavania narazal na problemy no nakoniec vsetky sam vyriesil:
* pouzite int na Id, zistil a zmenil na Guid ako bolo pozadovane
* problem s DB portom, na specifikovanom porte uz bezal kontajenr ale zvladol to a pouzil iny port
* problem s verziou EntityFramework balicku, balicek updatoval, 
* problem so seedovanymi heslami - hesla hardcodil, 
* problem s EF migraciou  

Jedina vec co nedotiahol boli nefunkcne testy.

Learnings:   
Opat som bol ohromeny ake vsetky problemy zvladol poriesit a este viac som pochopil aky velky rozdiel spravi dobra priprava INITIAL.md 


### 7. Finding swagger URL
Nástroj: **GitHub Copilot Chat**  
Kontext: **understanding the settings**  
Prompt:  
```
What URL is the swagger of this project running on
```  

Výsledok:  
❌ Nefungoval, Po spusteni projektu z  VisualStudia v console vypisalo ze bezi na adrese localhost:5000.. Skusil som teda v prehliadaci browsnut localhost:5000/swagger ale neslo to, Preto som skusil pouzit GitHub Copilot Chat ci dokaze najst odpoved. Ten mi napisal ze mam skusit http://localhost:5153/swagger tak ako nasiel v launch settings ale ani toto nefungovalo, skusil som teda claude code


### 8. Swagger endpoint
Nástroj: **Claude Code**  
Kontext: **understanding the settings**  
Prompt:  
```
I tried to run it from visual studio with WebApi project set as startup and browse the swagger. I tried localhost:5000/swagger as well as localhost:5153/swagger but none of them worked for me.. can you figure out why?
```  

Výsledok:  
❌ Nefungoval, sice dopisal nejake dalsie profily do launch settings a upravil ich aby swagger browsli pri starte no ani toto nefungovalo. Kratkym debugom som zistil ze Environment bol nastaveny na Production a teda swagger sa vobec nespustal. Bolo to preto ze som mal vo VS otvoreny priecinok a nie solution a tak ignoroval launch settingy. V Druhej instancii som otvoril solution a vsetko slo.

Learnings:   
Nie vzdy AI zazracne poriesi problem a niekedy je rychlejsie sa na to pozriet starymi postupmi ako dookola promptovat.


### 9. Seeding new user
Nástroj: **Claude Code**  
Kontext: **data seeding**  
Prompt:  
```
We have seeded the database with some users however the passwords are hashed so I have no idea how to login.. Please add the admin user with password 'demo123$!' corectly hashed and execute the migration
```  
Výsledok:  
✅ Fungoval perfektne, pridal do seedu a vykonal migraciu


### 10. Fixing unit tests
Nástroj: **Claude Code**  
Kontext: **unit testing**  
Prompt:  
```
The unit tests are not working and anyway I don't like them. Rewrite the tests. Don't test the endpoints as there is no logic test handlers and assert results of handle method.
```  

Výsledok:  
✅ Fungoval perfektne, stare testy zmazal vytvoril nove lepsie a viac, vsetky prechadzaju


### 11. Commit the changes
Nástroj: **Claude Code**  
Kontext: **CI/CD**  
Prompt:  
```
 Code seems fine so let's commit it to the repo
```  
Výsledok:  
✅ Fungoval perfektne


### 12. Push changes
Nástroj: **Claude Code**  
Kontext: **CI/CD**  
Prompt:  
```
push it as well
```  
Výsledok:  
✅ Fungoval perfektne


### 13. Enhance initial
Nástroj: **Claude Code**  
Kontext: **Prompt preparation**  
Prompt:  
```
/enhance-initial
```  

Výsledok:  
⭐⭐⭐⭐ Dobré, myslel som ze to bolo perfektne, z 62 riadkoveho INITIAL.md spravil 339 riadkov, vybral technologie a nachystal dokumentaciu s vyberom som bol spokojny, no az po implementacii som prisiel na to ze aj ked v povodnom initial bola poziadavka oddelit worker do samostatnej library, to sa akosi stratilo a dal ho len do priecinka v WebAPI

Learnings:   
Chce to troska viac sa s tym pohrat a zistit ako instrukcie pisat aby sa nestratili v flowe generovania

### 14. Generate-prp 2. cast
Nástroj: **Claude Code**  
Kontext: **Features generation**  
Prompt:  
```
/generate-prp INITIAL.MD
```  

Výsledok:  
✅ Fungoval perfektne, to co bolo zle bolo vynechane uz v enhanced initial cize generovanie z upravenehoi INITIAL bolo v podstate super



### 15. Execute-prp 2. cast
Nástroj: **Claude Code**  
Kontext: **Features generation**  
Prompt:  
```
/execute-prp PRPs/event-driven-order-processing.md
```  

Výsledok:  
✅ Fungoval perfektne, opat sem tam narazil na maly problem ale vsetko pekne poriesil

Learnings:   



### 16. Opravy generovaneho kodu
Nástroj: **Claude Code**  
Kontext: **refactoring**  
Prompt:  
```
The background service was ment to be in separated project Worker.csproj.. please move the related logic, update namespaces and also create a test project Worker.Tests.csproj in tests folder and move all worker related tests there..
```  

Výsledok:  
✅ Fungoval perfektne, kod opravil tak ako som chcel a po spusteni cela aplikacia fungovala tak ako som chcel

Learnings:   
Praxou treba najst ten spravny balance ako velke prompty robit aby sa v tom on sam nestratil, pripadne vsetko fakt detailne popisat


## 3. Problémy a Riešenia

### Problém #1: 
Čo sa stalo:  
Pri prvom vykonani generate-prp zacal po vygenerovani filu rovno implementovat riesenie a file mi vobec nevygeneroval
    
Prečo to vzniklo:    
Uprimne som si neni isty a zrejme som mu aj naslepo odklepol ano ked sa ma pytal co dalej   

Ako som to vyriešil:    
Dalsim promptom kde som mu povedal ze som nechcel implementaciu ale len vygenerovat prp file a nech mi ho teda vygeneruje, na kodove zmeny som spravil rollback nakolko som to chcel skusit znova ci to spravi opat. Pri druhom vykonani commandu uz islo vsetko ako malo pricom som command nejako neupravoval  

Čo som sa naučil:    
Pozornejsie citat co sa ma pyta a pocitat s tym ze nie vzdy spravi to co by sa od neho cakalo aj ked to je napisane relativne jasne :-)

V konzole uz toho bolo privela tak nemam screenshoty od zaciatku ale asi niekde tu sa to stalo:
<img width="1499" height="602" alt="001" src="https://github.com/user-attachments/assets/afec5c57-5e8e-4050-977e-3010b4bb1f8a" />


## 4. Kľúčové Poznatky
### 4.1 Čo fungovalo výborne
1. Drvivu vacsinu toho co som mu specifikoval skutocne zapracoval
2. Aj ked som mu nespecifikoval coding guidelines, generoval kod v peknom modernom style
3. Niektore veci vymyslel lepsie ako by som asi spravil sam, prilezitost ucit sa :-)
4. Nachystanie environmentu ako napr. rozbehanie DB a RabbitMq cez docker compose bolo uplne dokonale

### 4.2 Čo bolo náročné
1. Ked som riesil problem so swaggrom, nevedel s tym pohnut a stale sa pokusal cosi vymyslat az robil vacsie a vacsie blbosti, vtedy som ho musel zastavit a skusit to debugnut po starom
2. Aj ked som mu zadal nech vsetko loguje do wiki a navyse si to ulozil v claude.md aj tak na to zabudal a musel som mu dodatocnym promptom napisat nech to zaloguje. 

### 4.3 Best Practices ktoré som objavil  
1. Zaklad je detailne a jasne specifikovat co od neho chcem, mozno sa zamysliet ci sa to co som napisal da vylozit aj inak a ak ano upravit to 
2. Lepsie je promptovat po castiach ako pisat velmi velke featury 
3. Priebezne si spisovat intrukcie do CLAUDE.MD ked sa mi daco nepaci ako spravil aby som sa tomu v buducnosti vyhol
4. Idelane je zacinat vzdy s rewind napr. pre pripad ked namiesto generovania prp zacal rovno vykonavat

### 4.4 Moje Top 3 Tipy Pre Ostatných  
Tip #1: Promptovat po mensich testovatelnych featurach a priebezne commitovat, v nasom pripade napr. spravit modul userov, otestovat, commit a potom objednavky atd..     
Tip #2: Investovat cas do pisania proptu a jednu vec kludne vysvetlit aj troma sposobmi nech to pochopi cim najlepsie    
Tip #3: vyuzivat featurky clauda ako plan mode, rewind a pod..    

## 6. Reflexia a Závery  
### 6.1 Efektivita AI nástrojov  

Ktorý nástroj bol najužitočnejší?   
Jednoznacne Claude code

Prečo?  
Pri spravnych promptoch a kontexte funguje takmar dokonale, teda aspon to co som zatial skusal    

Ktorý nástroj bol najmenej užitočný?   
Github Ciplot CHat  

Prečo?  
Claude code ho zastupi vo vsetkom pokial su tokeny a na male veci ako syntax prikazu a pod mam radsej ChartGpt (tiez mam plateny)

### 6.2 Najväčšie prekvapenie    
Bol som uprimne ohromeny ako z mala informacii (INITIAL.MD) postupnym processovanim vygeneruje production ready funkcionalitu    

### 6.3 Najväčšia frustrácia    
Ked dosli tokeny :) 

### 6.4 Najväčší "AHA!" moment    
Asi prve spustenie implementovaneho API ked vsetko vratane authentifikacie a databazy krasne fungovalo 

### 6.5 Čo by som urobil inak  
Kedze tento projekt mal sluzit aj na ucenie a skusanie tak aj ked som INITIAL.MD napisal dajme tomu nedostatocne nezacinal som odznova ale pokusil som sa to poopravovat promptami. Pri inom projekte by som asi radsej vsetko zahodil, vylepsil INITIAL.MD a zacal odznova. Tiez by som si dal viac zalezat na pociatocnych nastaveniach v CLAUDE.MD
  
### 6.6 Hlavný odkaz pre ostatných  
Je najvyssi cas nasadnut na kona a zacat AI pouzivat na denno-dennej baze nech to dostaneme pod kozu.  
 


