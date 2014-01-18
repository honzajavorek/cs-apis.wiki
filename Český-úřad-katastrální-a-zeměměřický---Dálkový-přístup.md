KN nabízí toto API jako placenou službu. Je nutné uzavřít s KN smlouvu a zažádat si o účet. Mezi nabízené služby patří například nejrůznější přehledy vlastnictví osob, stahování LV ve formátu XML i PDF.

Mezi nevýhody patří celkem špatná dokumentace služeb, např. v oblasti XML výstupů existují pouze XSD (https://katastr.cuzk.cz/static/xml/) která však nemají ani drobek dokumentace (jak své vlastní, tak doprovodné). Tam, kde nějaká dokumentace je, dost často ne zcela odpovídá realitě (buď za ní pokulhává nebo ji předbíhá). Další nemalou nevýhodou je použití prehistorického formátu SOAP-RPC a nevalidních XSD, WSDL. Je to prostě tak trochu boj :-)

Aplikace WSDP/DP (a celé ISKN) má čas od času plánovaný výpadek. Ten se týká obvykle jak samotného dálkového přístupu, tak i webových služeb dálkového přístupu. Je nejen dobré vědět, kdy tyto výpadky jsou, ale také je dobré pečlivě ohlídat čas nasazení nové aplikace ISKN, jelikož dochází velmi často ke změně API, jiným funkčním změnám a to bohužel bez patřičného ohlášení.

Proto jsem vytvořil skript, který se spouští několikrát za den a kontroluje, zda nejsou nějaké plánované odstávky ISKN. Aktuální předpověď můžete sledovat na http://twitter.com/cuzk_dp. Oficiální stránka s odstávkami: https://katastr.cuzk.cz/uvod/odstavky.aspx

- http://www.cuzk.cz/Dokument.aspx?PRARESKOD=998&MENUID=0&AKCE=DOC:10-WSDP
- SOAP
- ČÚZK, katastr, list vlastnictví, nemovitosti, reality
