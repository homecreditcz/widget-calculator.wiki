# Kalkulačka splátek – varianta javascriptový widget

## Instalace software Kalkulačky

Vlastní kód kalkulačky je třeba nahrát na webový server. Jedná se o soubory JS, styly a ikony v adresáři hc-calc. Webový server je třeba nakonfigurovat tak, aby požadavky na soubory v dané cestě (pod `/hc-calc/*`) korektně obsluhoval, a to včetně korektních hlaviček Content-type.

Příklad: <https://eshop.example.com/hc-calc/js/app.js>

## Úprava webových stránek e-shopu

Na stránku s produkty, u kterých si zákazník může zvolit nákup na splátky, je třeba postupovat v následujících krocích.

### 1. Přidat tlačítko

Přidat tlačítko (či obdobný prvek) "Nákup na splátky", které vyvolá pro dané zboží kalkulačku. HTML element bude mít nastaveno zpracování události onClick - spuštění pomocné funkce showCalc.

```html
<button onclick="showCalc()">Nákup na splátky</button>
```

### 2. Naimplementovat pomocnou funkci `showCalc()`

Naimplementovat pomocnou funkci `showCalc()`, která zjistí potřebné údaje a zavolá dodanou funkci `showHcCalc(productSetCode, price, downPayment, fixDownPayment, dataCalculatorBaseUrl, apiKey, processCalcResult);`



```javascript
// helper function example
function showCalc() {
      var productSetCode = 'CO123'; // example
      var price = document.getElementById('my-product-price').value;
      var downPayment = 0;
	  var fixDownPayment = true;
      var dataCalculatorBaseUrl = 'http://eshop.example.com/';
      var apiKey = 'sample-key'; // example
      showHcCalc(productSetCode, price, downPayment, fixDownPayment, dataCalculatorBaseUrl, apiKey, processCalcResult);
}
```

