---
date: 2026-12-04
generated_at_utc: 2026-12-04T22:31:01Z
model_used: deterministic-fallback/openrouter-unavailable
trackers_ok: 3/3
---

# 🇹🇭 Thai Market Pulse — 2026-12-04

Official SET investor-type: Foreign ฿-1,961M, Individual +฿2,473M, Institution ฿-750M, Proprietary +฿238M.

## 1. SET Investor-Type Flow
Official SET investor type: Foreign ฿-1,961M, Individual +฿2,473M, Institution ฿-750M, Proprietary +฿238M

```json
{
  "date": "2026-12-04T00:00:00+07:00",
  "source": "https://www.set.or.th/api/set/market/SET/investor-type",
  "total_value_thb": 44078824413.2,
  "investors": {
    "institution": {
      "buy_value_thb": 2560277539.11,
      "sell_value_thb": 3310407930.16,
      "net_value_thb": -750130391.0499997,
      "percent_buy_value": 5.808407037151587,
      "percent_sell_value": 7.5102001340322815
    },
    "proprietary": {
      "buy_value_thb": 9614846831.38,
      "sell_value_thb": 9376938006.71,
      "net_value_thb": 237908824.67000008,
      "percent_buy_value": 21.812847686792445,
      "percent_sell_value": 21.273112728255857
    },
    "foreign": {
      "buy_value_thb": 17572363628.19,
      "sell_value_thb": 19533431806.92,
      "net_value_thb": -1961068178.7299995,
      "percent_buy_value": 39.86577197128632,
      "percent_sell_value": 44.31477487650612
    },
    "individual": {
      "buy_value_thb": 14331336414.52,
      "sell_value_thb": 11858046669.41,
      "net_value_thb": 2473289745.1100006,
      "percent_buy_value": 32.512973304769645,
      "percent_sell_value": 26.90191226120574
    }
  },
  "rolling_5d_net_mb": {
    "foreign": 1116.3116889500009,
    "individual": -21100.367663380002,
    "institution": 14248.961575589998,
    "proprietary": 5735.09439884
  },
  "history_size": 30
}
```

## 2. SET Short-Sale Ranking
Top short value: DELTA ฿872M, TTB ฿195M, AOT ฿131M, SCB ฿113M, CPF ฿94M

```json
{
  "date": "2026-12-04T00:00:00+07:00",
  "top20": [
    {
      "symbol": "DELTA",
      "short_value": 872350650.0,
      "short_volume": null
    },
    {
      "symbol": "TTB",
      "short_value": 195289790.0,
      "short_volume": null
    },
    {
      "symbol": "AOT",
      "short_value": 131424450.0,
      "short_volume": null
    },
    {
      "symbol": "SCB",
      "short_value": 112800500.0,
      "short_volume": null
    },
    {
      "symbol": "CPF",
      "short_value": 94469595.0,
      "short_volume": null
    },
    {
      "symbol": "PTT",
      "short_value": 87437540.0,
      "short_volume": null
    },
    {
      "symbol": "PTTEP",
      "short_value": 72215000.0,
      "short_volume": null
    },
    {
      "symbol": "KBANK",
      "short_value": 67030000.0,
      "short_volume": null
    },
    {
      "symbol": "KCE",
      "short_value": 66115725.0,
      "short_volume": null
    },
    {
      "symbol": "TRUE",
      "short_value": 60984990.0,
      "short_volume": null
    },
    {
      "symbol": "MTC",
      "short_value": 54474560.0,
      "short_volume": null
    },
    {
      "symbol": "KTB",
      "short_value": 51897930.0,
      "short_volume": null
    },
    {
      "symbol": "BH",
      "short_value": 49626250.0,
      "short_volume": null
    },
    {
      "symbol": "TOP",
      "short_value": 48864175.0,
      "short_volume": null
    },
    {
      "symbol": "CPALL",
      "short_value": 44685525.0,
      "short_volume": null
    },
    {
      "symbol": "SCC",
      "short_value": 44400100.0,
      "short_volume": null
    },
    {
      "symbol": "CCET",
      "short_value": 44137802.0,
      "short_volume": null
    },
    {
      "symbol": "HANA",
      "short_value": 40060400.0,
      "short_volume": null
    },
    {
      "symbol": "KKP",
      "short_value": 38074800.0,
      "short_volume": null
    },
    {
      "symbol": "AMATA",
      "short_value": 35751150.0,
      "short_volume": null
    }
  ],
  "biggest_movers_dod": []
}
```

## 3. NVDR Daily Flow
NVDR net BUY top: CPALL +฿322M, SCB +฿263M, AOT +฿205M, GULF +฿108M, MINT +฿101M. NVDR net SELL top: DELTA ฿-1128M, PTTEP ฿-273M, KCE ฿-149M, PTT ฿-127M, CCET ฿-100M

```json
{
  "date": "2026-12-04",
  "top_buy": [
    {
      "symbol": "CPALL",
      "buy_value": 865817750.0,
      "sell_value": 544314307.5,
      "net_value": 321503442.5,
      "total_value": 1410132057.5,
      "percent_of_underlying": 43.785467434812055
    },
    {
      "symbol": "SCB",
      "buy_value": 488242740.0,
      "sell_value": 224919050.0,
      "net_value": 263323690.0,
      "total_value": 713161790.0,
      "percent_of_underlying": 28.128596251488766
    },
    {
      "symbol": "AOT",
      "buy_value": 550632900.0,
      "sell_value": 345243262.5,
      "net_value": 205389637.5,
      "total_value": 895876162.5,
      "percent_of_underlying": 41.19504877747825
    },
    {
      "symbol": "GULF",
      "buy_value": 284420950.0,
      "sell_value": 176115370.0,
      "net_value": 108305580.0,
      "total_value": 460536320.0,
      "percent_of_underlying": 33.79980993498844
    },
    {
      "symbol": "MINT",
      "buy_value": 207763085.0,
      "sell_value": 106747467.5,
      "net_value": 101015617.5,
      "total_value": 314510552.5,
      "percent_of_underlying": 20.24055415843427
    },
    {
      "symbol": "AP",
      "buy_value": 96856208.0,
      "sell_value": 2998050.0,
      "net_value": 93858158.0,
      "total_value": 99854258.0,
      "percent_of_underlying": 25.92439747259068
    },
    {
      "symbol": "BCP",
      "buy_value": 226501300.0,
      "sell_value": 137684780.0,
      "net_value": 88816520.0,
      "total_value": 364186080.0,
      "percent_of_underlying": 34.61229000442073
    },
    {
      "symbol": "KTB",
      "buy_value": 515673720.0,
      "sell_value": 449942480.0,
      "net_value": 65731240.0,
      "total_value": 965616200.0,
      "percent_of_underlying": 29.802342134996266
    },
    {
      "symbol": "ICHI",
      "buy_value": 80209085.0,
      "sell_value": 18438715.0,
      "net_value": 61770370.0,
      "total_value": 98647800.0,
      "percent_of_underlying": 24.375297470663075
    },
    {
      "symbol": "TU",
      "buy_value": 151116820.0,
      "sell_value": 90977280.0,
      "net_value": 60139540.0,
      "total_value": 242094100.0,
      "percent_of_underlying": 26.853480775948306
    }
  ],
  "top_sell": [
    {
      "symbol": "DELTA",
      "buy_value": 1230519708.0,
      "sell_value": 2358703212.5,
      "net_value": -1128183504.5,
      "total_value": 3589222920.5,
      "percent_of_underlying": 32.733909486863105
    },
    {
      "symbol": "PTTEP",
      "buy_value": 159504960
```
