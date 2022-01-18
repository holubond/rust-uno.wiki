# Architektura

## Komunikace

Mezi backendem a frontendem jsou dva typy komunikace:

**REST**
- akce iniciované hráčem 
- klient -> server -> klient
- odpověď serveru nese jen informaci o úspěchu/neúspěchu (*e.g. jo, tuto kartu můžeš zahrát, přes WebSocket ti přijde informace o dalším vývoji hry*)
- *vytvoření hry, zahrání karty...* 


**WebSocket**
 - notifikace o akcích iniciovaných jiným hráčem
 - server -> klient
 - *hráč X si líznul nějakou kartu, ty sis líznul červenou osmičku, hráč X je na tahu...* 

Pro každou akci je předem definován formát (budou se časem objevovat zde na wiki). Obecně půjde vždy o JSON, ať se s tím dobře pracuje.

## Load balancer (milestone 2)

Zodpovědný za
 - správu herních serverů (přidání, odebrání?)
 - tvorbu hry (vybírá server a na ten ji deleguje)
 - propojování klienta s příslušným serverem (herní komunikace běží přímo mezi klientem a herním serverem)

## Herní server

Drží informace o hrách, které hostuje.

---

# Klasický průběh hry

**Tvorba hry**

1. Hráč (autor) odešle Load balanceru požadavek na vytvoření hry a své jméno.
2. Load balancer vybere vhodný herní server a deleguje na něj vytvoření hry
3. Herní server vytvoří hru (hra obsahuje autora, balíček karet), vrátí Load balanceru ID hry (unikární napříč servery, podle něj lze určit i samotný server) a token, díky kterému bude moci autentizovat uživatele
4. Load balancer
   - v případě neúspěchu opakuje bod 2. s jiným serverem
   - v případě úspěchu vrátí výsledek + adresu serveru tvůrci
5. Autor si uloží ID a token do Local storage (aby se i po zavření prohlížeče mohl znovu připojit)
6. Autor se pomocí WS připojí k hernímu serveru

**Připojení nového hráče do hry**

1. Hráč zašle Load balanceru ID hry a své jméno
2. Load balancer vybere na základě ID server
3. Herní server 
   - *pokud je ve hře hráč se stejným jménem:* odpoví neúspěchem
   - *jinak:* přidá hráče do hry, vrátí token, kterým se bude hráč autentizovat
4. Vrátí odpověď herního serveru + adresu serveru uživateli
5. V případě úspěchu se uživatel pomocí WS připojí k danému serveru

**Spuštění hry**

1. Autor zašle serveru žádost o spuštění
2. Server spustí hru (pokud jsou splněny podmínky, e.g. je zde > 1 hráč), vrátí odpověď serveru
3. Server notifikuje hráče o stavu hry (karty v ruce hráče, počty karet v rukou ostatních hráčů, vrcholek odhazovacího balíčku, hráč na tahu)

**Tah**

1. Hráč zvolí příslušnou kartu
2. Server vyhodnotí, zda kartu může zahrát
3. Server notifikuje ostatní o zahrání tahu a změně hráče na tahu

**Lízání karty**

Se děje automaticky? Musí hráč zvolit explicitně?

**Tah předposlední karty**

Hráč má k dispozici malý checkbox (který se vždy resetuje), který musí zaškrtnout před odehráním poslední karty (čímž říká UNO). Pokud tak neučiní, mají ostatní hráči čas ho na chybu upozornit (čímž automaticky dostane kartu)

**Hráč se zbavil karet**

Hráč je automaticky odstraněn ze hry, je uloženo jeho pořadí (skončil 1., 2., ...). Pokud zůstane ve hře jen 1 hráč, hra končí a je zobrazeno pořadí hráčů.