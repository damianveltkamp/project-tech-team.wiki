# Inhoudsopgave
- [Topic: API implementatie om bedrijf informatie te laten zien](#topic-api-implementatie-om-bedrijf-informatie-te-laten-zien)
- [Onderzoek naar verschillende API's](#onderzoek-naar-verschillende-apis)
    - [Finnhub API](#finnhub-api)
    - [Alpha Vantage API](#alpha-vantage-api)
    - [Marketstack API](#marketstack-api)
    - [Conclusie](#conclusie)
- [Implementatie](#implementatie)
- [Bronnen](#bronnen)

***

# Topic: API implementatie om bedrijf informatie te laten zien
De use-case is het laten zien van bedrijf informatie, zodat de gebruiker kan matchen op een aansluitend bedrijf bij zijn/haar wensen om daar aandelen in te kopen. Deze matches worden opgeslagen in het account, zodat er betere matches gemaakt kunnen worden en zodat de gebruiker zijn/haar matches makkelijk terug kunnen vinden. 

# Onderzoek naar verschillende API's
Ik heb verschillende API's onderzocht die het best binnen de use-case passen.

### Finnhub API   
De [Finnhub API](https://finnhub.io/) is real-time stock API die eigenlijk heel simpel en snel is te gebruiken. Ik kon een account aan maken en ik kreeg al meteen een production API key en een Test API key die meerdere API calls per minuut kan maken voor het testen. Ik moest verder niet een hele vragenlijst invullen of een API key aan te vragen en dagen te wachten, zoals je bij sommige API providers wel moet doen. De API heeft veel gratis te gebruiken onderdelen die voor dit project van pas komen. De API kan een zogeheten 'Company Profile' ophalen waarbij er één bedrijf wordt gedefinieert en hierbij worden alle bedrijfs gegevens getoond. Bij de get request van company data kan je een symbol mee geven. Bijvoorbeeld: `symbol=AAPL` dit is het symbool (de ticker) van Apple. Bij deze GET request `https://finnhub.io/api/v1/stock/profile2?symbol=AAPL&token=c1dmh0f48v6peb0l4jq0` krijg je de volgende data terug.

```json
{
  "country": "US",
  "currency": "USD",
  "exchange": "NASDAQ/NMS (GLOBAL MARKET)",
  "ipo": "1980-12-12",
  "marketCapitalization": 1415993,
  "name": "Apple Inc",
  "phone": "14089961010",
  "shareOutstanding": 4375.47998046875,
  "ticker": "AAPL",
  "weburl": "https://www.apple.com/",
  "logo": "https://static.finnhub.io/logo/87cb30d8-80df-11ea-8951-00000000092a.png",
  "finnhubIndustry":"Technology"
}
```
  
Deze data komt goed van pas voor onze use-case, omdat wij steeds één bedrijf tonen, waarbij de gebruiker deze kan liken of disliken. Helaas kon er geen real-time aandeel prijs getoond worden met de gratis te gebruiken requests.

De FinnHub API heeft een limiet van 30 API calls/seconde. En voor de rest geen andere limieten.

### Alpha Vantage API  
De [Alpha Vantage API](https://www.alphavantage.co/) is een stock API die niet real-time is, maar eens per dag (als het bedrijf zijn rapport van de dag openbaart). De API heeft een limiet van 5 API calls/minuut en 500 API calls/dag. Deze API laat veel meer data van een bedrijf zien, maar is dus niet real-time en heeft een limiet die snel wordt bereikt. Het verkrijgen van een API key is redelijk snel. Je moet een account aanmaken en aangeven waarvoor je de API wilt gebruiken en dan heb je toegang tot een API key. De data die terug wordt gestuurd vanuit een GET request van de Company Overview is als volgt:

```json
{
"Symbol": "IBM",
"AssetType": "Common Stock",
"Name": "International Business Machines Corporation",
"Description": "International Business Machines Corporation provides integrated solutions and services worldwide. Its Cloud & Cognitive Software segment offers software for vertical and domain-specific solutions in health, financial services, supply chain, and asset management, weather, and security software and services application areas; and customer information control system and storage, and analytics and integration software solutions to support client mission critical on-premise workloads in banking, airline, and retail industries. It also offers middleware and data platform software, including Red Hat that enables the operation of clients' hybrid multi-cloud environments; and Cloud Paks, WebSphere distributed, and analytics platform software, such as DB2 distributed, information integration, and enterprise content management, as well as IoT, Blockchain and AI/Watson platforms. The company's Global Business Services segment offers business consulting services; system integration, application management, maintenance, and support services for packaged software; and finance, procurement, talent and engagement, and industry-specific business process outsourcing services. Its Global Technology Services segment provides IT infrastructure and platform services; and project, managed, outsourcing, and cloud-delivered services for enterprise IT infrastructure environments; and IT infrastructure support services. The company's Systems segment offers servers for businesses, cloud service providers, and scientific computing organizations; data storage products and solutions; and z/OS, an enterprise operating system, as well as Linux. Its Global Financing segment provides lease, installment payment, loan financing, short-term working capital financing, and remanufacturing and remarketing services. The company was formerly known as Computing-Tabulating-Recording Co. The company was incorporated in 1911 and is headquartered in Armonk, New York.",
"CIK": "0000051143",
"Exchange": "NYSE",
"Currency": "USD",
"Country": "USA",
"Sector": "Technology",
"Industry": "Information Technology Services",
"Address": "One New Orchard Road, Armonk, NY, United States, 10504",
"FullTimeEmployees": "345900",
"FiscalYearEnd": "December",
"LatestQuarter": "2020-12-31",
"MarketCapitalization": "121868353536",
"EBITDA": "15278999552",
"PERatio": "21.8803",
"PEGRatio": "1.3735",
"BookValue": "23.074",
"DividendPerShare": "6.51",
"DividendYield": "0.0489",
"EPS": "6.233",
"RevenuePerShareTTM": "82.688",
"ProfitMargin": "0.0759",
"OperatingMarginTTM": "0.1166",
"ReturnOnAssetsTTM": "0.0348",
"ReturnOnEquityTTM": "0.2638",
"RevenueTTM": "73620996096",
"GrossProfitTTM": "35575000000",
"DilutedEPSTTM": "6.233",
"QuarterlyEarningsGrowthYOY": "-0.631",
"QuarterlyRevenueGrowthYOY": "-0.065",
"AnalystTargetPrice": "137.84",
"TrailingPE": "21.8803",
"ForwardPE": "12.0627",
"PriceToSalesRatioTTM": "1.6205",
"PriceToBookRatio": "5.7732",
"EVToRevenue": "2.3304",
"EVToEBITDA": "13.5949",
"Beta": "1.2454",
"52WeekHigh": "136.48",
"52WeekLow": "99.0264",
"50DayMovingAverage": "124.6903",
"200DayMovingAverage": "122.5458",
"SharesOutstanding": "893593984",
"SharesFloat": "891967749",
"SharesShort": "29098388",
"SharesShortPriorMonth": "29057711",
"ShortRatio": "4.89",
"ShortPercentOutstanding": "0.03",
"ShortPercentFloat": "0.0326",
"PercentInsiders": "0.128",
"PercentInstitutions": "58.584",
"ForwardAnnualDividendRate": "6.52",
"ForwardAnnualDividendYield": "0.0478",
"PayoutRatio": "0.752",
"DividendDate": "2021-03-10",
"ExDividendDate": "2021-02-09",
"LastSplitFactor": "2:1",
"LastSplitDate": "1999-05-27"
}
```

Voor onze use-case is dit eigenlijk teveel data die we niet gebruiken. De request is wel groot en maakt onze app trager. De data is beter en vollediger dan FinnHub, maar dit is toch niet een goede keuze vanwege deze reden.

### Marketstack API
De [Marketstack API](https://marketstack.com/) is free to use API die real-time stock data laat zien. Om een API key te verkrijgen moet er account aangemaakt worden een veel data ingevuld worden. Als dit gebeurd is heb je beschikking tot een API key. Deze API kan ook bedrijf informatie laten zien, dus deze past goed binnen onze use-case. Een voorbeeld response hiervan is:

```json
{
"name": "MICROSOFT CORP",
"symbol": "MSFT",
"stock_exchange": {
  "name": "NASDAQ Stock Exchange",
          "acronym": "NASDAQ",
          "mic": "XNAS",
          "country": "USA",
          "country_code": "US",
          "city": "New York",
          "website": "www.nasdaq.com",
          "timezone": {
              "timezone": "America/New_York",
              "abbr": "EST",
              "abbr_dst": "EDT"
}
```

De API heeft een limiet van 5 API calls/seconde, dus je bent snel over de limiet heen. De real-time data is alleen beschikbaar als betaalde optie. De refresh time van de data is om de 15 minuten op een gratis plan.

### Conclusie
Uiteindelijk hebben we ervoor gekozen om de FinnHub API te gebruiken binnen onze applicatie. Het bemachtigen van een API key was super snel en de limiet van de API is hoog genoeg voor het school project. De data die we terug krijgen is eigenlijk genoeg voor wat binnen de use-case past. Geen onzin data. In vergelijking tot de andere twee apps is de data wel minder volledig, maar de andere voordelen wegen dit af. 

# Implementatie
Voor het aanroepen van een API is de JavaScript `fetch` method het meest handig om te gebruiken. Om de fetch method aan te roepen in de server-side moet de package `node-fetch` geïnstalleerd worden (`npm i node-fetch`). De fetch methode is op de volgende manier toegepast binnen onze applicatie:

```js
const companyData = symbols.map((symbol) => {
    return fetch(
        `${process.env.API_URL}/stock/profile2?symbol=${symbol}&token=${process.env.API_KEY}`,
      )
      .then((res) => res.json())
      .then((companyData) => {
        return {
          symbol,
          exchange: companyData.exchange,
          currency: companyData.currency,
          name: companyData.name,
          industry: companyData.finnhubIndustry,
          country: companyData.country,
          weburl: companyData.weburl,
        };
      });
  });
```

De process.env variabelen worden in het .env bestand aangeroepen en in de fetch parameter gezet. De response wordt vervolgens omgezet in json data met de volgende code: `.then((res) => res.json())`. Fetch returned een promise en daarom kunnen we de .then method op het object aanroepen. Vervolgens wordt deze JSON data toegewezen aan companyData en deze wordt gebruikt om alle benodigde data te laten zien. We halen nu de exchange, currency, name, industry, country en weburl op vanuit de API. Symbol wordt uit een zelf gedefinieerde array gehaald, zodat we meerdere bedrijven terug krijgen vanuit de API in één keer. Deze wordt vervolgens in onze fetch request gezet onder `symbol=${symbol}`.

De bedrijfs informatie wordt laten zien in een overview-card.  
<a href="https://ibb.co/59tHhyN"><img src="https://i.ibb.co/Jd0Jj4f/Overview.png" alt="Overview" border="0"></a>

Vervolgens worden alle matches (die de gebruiker heeft geliked) geplaatst op een matches-overview pagina. Alle gelikde bedrijven worden hier geplaats. De gebruiker kan deze ook weer verwijderen uit zijn/haar matches.

```js
export async function matchesOverview(req, res) {
  const profile = await userSettingsController.getUserProfile(
    req.session.userID,
  );

  const companies = profile.likedCompanies.map((company) => {
    return {
      symbol: company
    };
  });

  const data = {
    layout: 'layout.html',
    title: 'Matches',
    matches: companies,
  };

  res.render('pages/matches-overview.html', data);
}
```

<a href="https://ibb.co/cvWMWsK"><img src="https://i.ibb.co/yRzGzxm/Matches.png" alt="Matches" border="0"></a>

# Bronnen
[Node-fetch](https://www.npmjs.com/package/node-fetch)  
[Finnhub API](https://finnhub.io/)  
[Alpha Vantage API](https://www.alphavantage.co/)  
[Marketstack API](https://marketstack.com/)  