# **Uživatelská příručka**

## **Obsah:**
1.  **[Úvod](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#%C3%BAvod)**

2.  **[Gameplay](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#gameplay)**

*  [Speciální efekty]( https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#speci%C3%A1ln%C3%AD-efekty)

3.  **[Manuál](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#manu%C3%A1l)**

*  [Ovládání pro 1 hráče]( https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#ovl%C3%A1d%C3%A1n%C3%AD-pro-1-hr%C3%A1%C4%8De)

*  [Ovládání pro 2 hráče](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#ovl%C3%A1d%C3%A1n%C3%AD-pro-2-hr%C3%A1%C4%8De)

4.  **[Použité technologie](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#pou%C5%BEit%C3%A9-technologie)**

  * [Programovací jazyk JAVA](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#pou%C5%BEit%C3%A9-technologie)

  * [JavaFX](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#javafx)

  * [JavaFX Scene Builder](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#javafx-scene-builder)

  * [IntelliJ IDEA](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#intellij-idea)

  * [Visual Paradigm](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#visual-paradigm)

5.  **[Autoři](https://gitlab.fel.cvut.cz/B192_B0B36PJV/guthomic/-/wikis/Hlavní-strana#auto%C5%99i)**

## **Úvod**

Bomberman je v originální verzi strategická labyrintová hra, která byla poprvé vydaná v roce 1985 v Japonsku. V dalších letech vývojáři postupně představili novější verze hry a její obměny, prozatím nejnovější vydali v roce 2017.

Programování vlastní verze této hry jsme si jako semestrální práci předmětu Programování v JAVA zvolily z toho důvodu, že jsme obě před lety hru Bomberman rády hrály. Rozhodly jsme se, že je tedy příhodné si vyzkoušet hru samy naprogramovat - a to s přidáním vlastních prvků.

## **Gameplay**

Hra je určená pro jednoho, nebo lokálně pro dva hráče. Každý hráč začíná s 5 životy a s délkou plamene výbuchu 1. Herní pole je labyrintem vytvořeným z nezničitelných zdí a *zničitelných kostek*, jež je možné rozbít za pomoci správně umístěných bomb. *Bomb* má každý hráč k dispozici neomezeně a může je položit na kterékoli průchozí místo mapy. Položená bomba bude po 2 vteřinách odpálena do čtyř směrů (nahoru, dolů, vpravo a vlevo), pokud výbuch dosáhne až ke zničitelné kostce, kostka je spálena a mapa je v tomto místě tak průchozí. V případě, že výbuch zasáhne hráče, hráč ztratí jeden ze svých životů. Jestliže byl zasažen výbuchem vlastní bomby, ztrácí navíc 1000 bodů. Zásah výbuchem cizí bomby odečítá pouze bodů 200. Za každou vteřinu hry, rozbitou kostku, položenou bombu a zabitého hráče se body naopak přičítají. Pro hráče, který přijde o všechny životy, hra končí. Vyhrává hráč, který zůstane naživu jako poslední. Po skončení hry je skóre možno uložit do tabulky s nejvyššími dosaženými výsledky.

### **Speciální efekty**

Speciální efekty, které může hráč sebrat, se na mapě příležitostně objevují po rozbití zničitelných kostek. Všechny tyto efekty mají vlastní symbol vysvětlený v *Tutoriálu*.

**Seznam efektů:**

*  *Bomb Upgrade:* Délka plamenu výbuchu je o jedna delší.

*  *Bomb Degrade:* Délka plamenu výbuchu je o jedna kratší.

*  *Immortality:* Hráč je po dobu 5 vteřin nesmrtelný.

*  *Life Up:* Hráč dostane jeden život navíc.

*  *Life Down:* Hráči je ubrán jeden život.

## **Manuál**

Spuštěním programu se uživateli na obrazovce objeví úvodní okno s *Menu*, které nabízí možnosti zahájení nové hry kliknutím na ikonu `New Game`, otevření tabulky s nejvyššími skóre z předchozích her rozkliknutím ikony `High Score`, zobrazení návodu pro hraní hry je pod ikonou `Tutorial` a ukončení programu pak pod `Exit`.

V případě započetí nové hry bude uživateli umožněno nastavit počet hráčů, vybrat si jednu ze čtyř postav, nebo se vrátit zpět do *Menu* kliknutím na ikonu `Back`. Pro potvrzení výběru postavy a k započetí hry zvolí `Play`.

Herní dialogové okno je rozložené na 3 části. Vlevo je k dispozici přehled hráčů, jejich životů a dosaženého počtu bodů. Vlevo dole pak uživatel může vypnout/zapnout hudbu kliknutím na ikonu `Sound` a odejít ze hry zpět do *Menu* zvolením ikony `Back`. V hlavní části dialogového okna je zobrazeno herní pole.

### **Ovládání pro 1 hráče**

| Klávesa | Funkce |
| ------ | ------ |
| `↑` `↓` `→` `←` | pohyb hráče |
| `mezerník` | položení bomby |  

### **Ovládání pro 2 hráče**

***Hráč 1***

| Klávesa | Funkce |      
| ------ | ------ |
| `W` `A` `S` `D` | pohyb hráče |
| `mezerník` | položení bomby | 

***Hráč 2***

| Klávesa | Funkce |
| ------ | ------ |
| `↑` `↓` `→` `←` | pohyb hráče |
| `Enter` | položení bomby | 

## **Použité technologie**

### **Programovací jazyk JAVA**

Java je jeden z nejvíce používaných programovacích jazyků v současnosti a to zejména kvůli snadné přenositelnosti aplikace mezi různými operačními systémy. Avšak pro spuštění Java aplikace potřebujeme mít nainstalováno JRE (Java Runtime Environment), což je běhové prostředí, které obsahuje virtuální stroj. Jedná se o objektově orientovaný jazyk původně vytvořený společností Sun Microsystems roku 1995. Nyní je vyvíjena společností Oracle. Do určité míry tento jazyk vychází ze syntaxe C++.

### **JavaFX**
 
Původně JavaFX vznikla k vývoji RIA aplikací jako konkurence k technologiím Adobe Flash a především Microsoft Silverlight. V dnešní době slouží především k vývoji desktopových aplikací v jazyce Java namísto starší knihovny Swing. S dalším vývojem se však nejspíš nepočítá, protože společnost Oracle se spíše zaměřuje na využití Javy na serveru.

### **JavaFX Scene Builder**

JavaFX Scene Builder je nástroj pro vytváření grafického uživatelského rozhraní. Vývojář má stálý náhled na to, jak bude jeho aplikace vypadat a proto pouze vkládá různé komponenty podle libosti. Výsledný FXML kód se vytváří v pozadí automaticky.

### **IntelliJ IDEA**

IntelliJ IDEA je integrované vývojové prostředí tj. software usnadňující práci programátorů pro jazyky běžící nad Java Virtual Machine. Toto prostředí automaticky kontroluje syntaxi, umožňuje pokročilé možnosti refaktoringu a automatické doplňování a generování kódu. Je možné používat komunitní verzi, která je zcela zdarma.

### **Visual Paradigm**

Visual Paradigm je webová aplikace k vytvoření UML diagramu. Poskytuje grafický editor, s jehož pomocí jsme sestavily třídový diagram (k dispozici [zde](UML Class diagram)).

## **Autoři**

*  Michaela Guthová

*  Magdaléna Felčárková

Dělba práce na projektu k dispozici [zde](Dělba práce).