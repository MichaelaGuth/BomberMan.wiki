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
