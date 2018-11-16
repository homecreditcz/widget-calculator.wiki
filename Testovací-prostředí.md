# Testovací prostředí

Prostředí, na kterém jsou k dispozici data podobná produkčním a na kterém je možné si zkoušet implementaci volání jednotlivých endpointů. Případné problémy s těmito prostředími je potřeba řešit skrz [integrace_eshop@homecredit.cz](mailto:integrace_eshop@homecredit.cz), nebo jiným speciálně dohodnutým kanálem.

## Prerekvizity

- Abyste mohli provolávat testovací rozhraní (totéž pak platí i pro produkci), je potřeba nejprve získat přístupové údaje *username + password*, díky kterým pak budete moci získat přístupový token (*access token*), bez nějž není možné jednotlivé endpointy rozhraní provolávat (více detailů v TD).
- Přístupové údaje byste měli obdržet od zodpovědné osoby z HC na jedné z úvodních schůzek na téma integrace naší platební metody

## Prostředí

- Testovací prostředí je dostupné na <https://apicz-test.homecredit.net/verdun-train/>
- Vzorový GET request by tak mohl být směrován např. na  *https://apicz-test.homecredit.net/verdun-train/authentication/v1/partner*
- Zda je testovací prostředí funkční (a není na něm např. technická odstávka) lze zjistit pomocí health check endpointu [https://apicz-test.homecredit.net/verdun-train/financing/v1/health](https://api.homecredit.cz/financing/v1/health) (viz TD)
- Dostupné varianty entity konzumenta API na testovacím prostředí:
  1. Prodej bez akontace (ID prodejny 024242) – username: *024242tech*, password: *024242tech* 
  2. Prodej s akontací (ID prodejny 024243) – username: *024243tech*, password: *024243tech* 

## **Kalkulačka splátek**

Pro testovací účely jsou k dispozici následující varianty kalkulačky splátek:

1. Lze využít námi vystavené kalkulační endpointy (viz TD)
2. Lze využít také javascriptový widget od Home Creditu, který obstarává frontendovou část, výpočet vhodných nabídek a na základě výsledku připravuje podklady backendu e-shopu pro provolání endpointu na vytvoření žádosti o úvěr (viz TD) – k dispozici na požádání jako archiv *hc-calc.zip* 
   - Testovací hodnoty jsou popsány v kapitole [„Kalkulačka splátek – varianta javascriptový widget“](#_Kalkulačka_splátek_–)
3. Lze využít i Home Creditem vystavenou externí kalkulačku splátek è Testovací URI je např. **https://hci-prod-myloan-train-cz-web-calculator.azurewebsites.net/kalkulace?productSetCode=COCHCONL&price=100000&downPayment=5000&apiKey=calculator_test_key&fixDownPayment=true**, kde jednotlivé parametry znamenají:
   - *productSetCode* – kód produktové sady, kterou máte obchodně domluvenou s Home Creditem
   - *price* – financovaná částka nákupu (tedy finální cena po odečtení případné akontace placené zákazníkem přímo) v haléřích
   - *downPayment* – akontace v haléřích
   - *apiKey - přidělený API klíč*
   - *fixDownPayment* – pokud je *true*, podpora akontace v kalkulačce je vypnutá (vždy nulová), pokud *false*, akontace je podporována

## Zkušební dotazy

- Ještě před samotnou implementací lze chování rozhraní poměrně jednoduše zkoušet pomocí aplikace [Postman](https://chrome.google.com/webstore/detail/postman/fhbjgbiflinjbdggehcddcbncdddomop), která se instaluje ve formě plug-inu do prohlížeče Chrome
- Úplné vzorové requesty, které lze právě pomocí aplikace Postman vyzkoušet, naleznete na konci tohoto dokumentu (případně v TD – u těch je ale potřeba použít relevantní data)