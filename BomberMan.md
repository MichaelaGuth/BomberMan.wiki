## **Obsah:**
1.  **[Úvod](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#%C3%9Avod)**

2.  **[Gameplay](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#gameplay)**

 *  [Speciální efekty](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#speci%C3%A1ln%C3%AD-efekty)

3.  **[Manuál](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#manu%C3%A1l)**

*  [Ovládání pro 1 hráče](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#ovl%C3%A1d%C3%A1n%C3%AD-pro-1-hr%C3%A1%C4%8De)

*  [Ovládání pro 2 hráče](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#ovl%C3%A1d%C3%A1n%C3%AD-pro-2-hr%C3%A1%C4%8De)

4.  **[Použité technologie](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#pou%C5%BEit%C3%A9-technologie)**

  * [Programovací jazyk JAVA](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#programovac%C3%AD-jazyk-java)

  * [JavaFX](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#javafx)

  * [JavaFX Scene Builder](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#javafx-scene-builder)

  * [IntelliJ IDEA](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#intellij-idea)

  * [Visual Paradigm](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#visual-paradigm)

5.  **[Autoři](https://github.com/MichaelaGuth/BomberMan/wiki/Hlavn%C3%AD-strana#auto%C5%99i)**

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
