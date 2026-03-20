# Chytrý Rejstřík API # 
[Chytrý rejstřík](https://www.chytryrejstrik.cz/) je česká aplikace pro analýzu a monitoring firem a podnikatelů. Na jednom místě agreguje data z veřejných registrů a převádí je do přehledného profilu subjektu: struktura firmy, finanční data z účetních závěrek, rizikové signály, vazby, provozovny i vozový park. Umožňuje také hlídat změny a rizika v čase (monitoring) a rychle prověřit obchodního partnera bez složité administrativy.


* * Web / dokumentace: [API - data o firmách](https://www.chytryrejstrik.cz/api  )￼
* * Typ: REST API (JSON)  ￼
* * Účel: Aktuální data o českých firmách a podnikatelích přímo do vašeho systému (prověrka partnerů, risk scoring, enrichment, CRM/ERP integrace).  ￼


## Co API vrací ## 

Jedním voláním získáte souhrn profilu subjektu: základní identifikaci (IČO/DIČ, název, právní forma, datum vzniku, CZ-NACE), sídlo, přehledové statistiky (kategorie obratu a zaměstnanců, počty poboček/vozidel/smluv/dotací), vybrané finance (aktiva, tržby, zisk, zadluženost), stav DPH, kritické rizikové signály, vybrané kontakty, statutáry a odkazy na detail profilu a sbírku listin.  ￼

Firmy můžete také hledat, fulltextem nebo pomocí parametrů jako obrat, počet zaměstnanců, lokalita nebo obor.

## Autentizace ## 

Autorizace probíhá přes token v HTTP hlavičce:
* * Authorization: Bearer API_TOKEN


## Endpointy ## 
* * [/v1/profil](https://www.chytryrejstrik.cz/api#endpoint-profil)
* * [/v1/hledani](https://www.chytryrejstrik.cz/api#endpoint-search)
* * [/v1/filtr](https://www.chytryrejstrik.cz/api#endpoint-filtr)


## Ukázka volání (cURL) ## 
``curl --request GET \
  --url "https://api.chytryrejstrik.cz/v1/profil/27082440" \
  --header "Authorization: Bearer API_TOKEN" \
  --header "Accept: application/json"``