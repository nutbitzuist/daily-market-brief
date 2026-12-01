---
date: 2026-12-01
generated_at_utc: 2026-12-01T22:30:25Z
model_used: deterministic-fallback/openrouter-unavailable
trackers_ok: 3/3
---

# 🇹🇭 Thai Market Pulse — 2026-12-01

Official SET investor-type: Foreign ฿-192M, Individual ฿-5M, Institution +฿1,403M, Proprietary ฿-1,206M.

## 1. SET Investor-Type Flow
Official SET investor type: Foreign ฿-192M, Individual ฿-5M, Institution +฿1,403M, Proprietary ฿-1,206M

```json
{
  "date": "2026-12-01T00:00:00+07:00",
  "source": "https://www.set.or.th/api/set/market/SET/investor-type",
  "total_value_thb": 53552481315.05,
  "investors": {
    "institution": {
      "buy_value_thb": 4250406977.79,
      "sell_value_thb": 2847583979.46,
      "net_value_thb": 1402822998.33,
      "percent_buy_value": 7.936900164877134,
      "percent_sell_value": 5.317370753948119
    },
    "proprietary": {
      "buy_value_thb": 10498408505.33,
      "sell_value_thb": 11704322845.78,
      "net_value_thb": -1205914340.4500008,
      "percent_buy_value": 19.603962781047837,
      "percent_sell_value": 21.855799317539187
    },
    "foreign": {
      "buy_value_thb": 25068275035.03,
      "sell_value_thb": 25260344252.87,
      "net_value_thb": -192069217.84000015,
      "percent_buy_value": 46.81066949550476,
      "percent_sell_value": 47.16932555237364
    },
    "individual": {
      "buy_value_thb": 13735390796.9,
      "sell_value_thb": 13740230236.94,
      "net_value_thb": -4839440.0400009155,
      "percent_buy_value": 25.64846755857026,
      "percent_sell_value": 25.657504376139048
    }
  },
  "rolling_5d_net_mb": {
    "foreign": 1504.3665942000007,
    "individual": -2900.1422765599996,
    "institution": -3248.19859122,
    "proprietary": 4643.97427358
  },
  "history_size": 30
}
```

## 2. SET Short-Sale Ranking
Top short value: DELTA ฿444M, PTTEP ฿230M, ADVANC ฿194M, PTT ฿189M, AOT ฿172M. Biggest DoD movers: ADVANC +74.4%, TTB -72.4%, MTC -71.8%, PTTEP +66.8%, TOP -51.1%

```json
{
  "date": "2026-12-01T00:00:00+07:00",
  "top20": [
    {
      "symbol": "DELTA",
      "short_value": 444362400.0,
      "short_volume": null
    },
    {
      "symbol": "PTTEP",
      "short_value": 230014900.0,
      "short_volume": null
    },
    {
      "symbol": "ADVANC",
      "short_value": 193622600.0,
      "short_volume": null
    },
    {
      "symbol": "PTT",
      "short_value": 189097260.0,
      "short_volume": null
    },
    {
      "symbol": "AOT",
      "short_value": 172286350.0,
      "short_volume": null
    },
    {
      "symbol": "BBL",
      "short_value": 163679550.0,
      "short_volume": null
    },
    {
      "symbol": "GULF",
      "short_value": 158370800.0,
      "short_volume": null
    },
    {
      "symbol": "BH",
      "short_value": 144088550.0,
      "short_volume": null
    },
    {
      "symbol": "KKP",
      "short_value": 129877400.0,
      "short_volume": null
    },
    {
      "symbol": "CPALL",
      "short_value": 129620225.0,
      "short_volume": null
    },
    {
      "symbol": "SCB",
      "short_value": 120891100.0,
      "short_volume": null
    },
    {
      "symbol": "KBANK",
      "short_value": 91231200.0,
      "short_volume": null
    },
    {
      "symbol": "CPN",
      "short_value": 90225325.0,
      "short_volume": null
    },
    {
      "symbol": "TRUE",
      "short_value": 88515395.0,
      "short_volume": null
    },
    {
      "symbol": "KTB",
      "short_value": 82427600.0,
      "short_volume": null
    },
    {
      "symbol": "SCC",
      "short_value": 79446300.0,
      "short_volume": null
    },
    {
      "symbol": "CPF",
      "short_value": 75132345.0,
      "short_volume": null
    },
    {
      "symbol": "BDMS",
      "short_value": 70175290.0,
      "short_volume": null
    },
    {
      "symbol": "KCE",
      "short_value": 68890725.0,
      "short_volume": null
    },
    {
      "symbol": "TTB",
      "short_value": 66242504.0,
      "short_volume": null
    }
  ],
  "biggest_movers_dod": [
    {
      "symbol": "ADVANC",
      "short_value": 193622600.0,
      "pct_dod": 74.4
    },
    {
      "symbol": "TTB",
      "short_value": 66242504.0,
      "pct_dod": -72.4
    },
    {
      "symbol": "MTC",
      "short_value": 18833860.0,
      "pct_dod": -71.8
    },
    {
      "symbol": "PTTEP",
      "short_value": 230014900.0,
      "pct_dod": 66.8
    },
    {
      "symbol": "TOP",
      "short_value": 52042300.0,
      "pct_dod": -51.1
    }
  ]
}
```

## 3. NVDR Daily Flow
NVDR net BUY top: SCB +฿651M, CPALL +฿274M, KTB +฿179M, KKP +฿178M, BH +฿176M. NVDR net SELL top: DELTA ฿-417M, BBL ฿-339M, PTTEP ฿-304M, KCE ฿-168M, PTTGC ฿-164M

```json
{
  "date": "2026-12-01",
  "top_buy": [
    {
      "symbol": "SCB",
      "buy_value": 1049951225.0,
      "sell_value": 398551881.5,
      "net_value": 651399343.5,
      "total_value": 1448503106.5,
      "percent_of_underlying": 36.77215817254453
    },
    {
      "symbol": "CPALL",
      "buy_value": 1070219482.5,
      "sell_value": 795858018.75,
      "net_value": 274361463.75,
      "total_value": 1866077501.25,
      "percent_of_underlying": 31.74418302179499
    },
    {
      "symbol": "KTB",
      "buy_value": 639161460.0,
      "sell_value": 460307350.0,
      "net_value": 178854110.0,
      "total_value": 1099468810.0,
      "percent_of_underlying": 29.993863000791624
    },
    {
      "symbol": "KKP",
      "buy_value": 431927400.0,
      "sell_value": 254404700.0,
      "net_value": 177522700.0,
      "total_value": 686332100.0,
      "percent_of_underlying": 37.546838865276875
    },
    {
      "symbol": "BH",
      "buy_value": 277170800.0,
      "sell_value": 101345091.5,
      "net_value": 175825708.5,
      "total_value": 378515891.5,
      "percent_of_underlying": 29.56700310727798
    },
    {
      "symbol": "MINT",
      "buy_value": 242738695.0,
      "sell_value": 85298650.0,
      "net_value": 157440045.0,
      "total_value": 328037345.0,
      "percent_of_underlying": 24.726832026274064
    },
    {
      "symbol": "PTT",
      "buy_value": 716191540.0,
      "sell_value": 617801000.3,
      "net_value": 98390539.70000005,
      "total_value": 1333992540.3,
      "percent_of_underlying": 31.796394290834066
    },
    {
      "symbol": "KBANK",
      "buy_value": 799109900.0,
      "sell_value": 709121784.0,
      "net_value": 89988116.0,
      "total_value": 1508231684.0,
      "percent_of_underlying": 39.27863899438409
    },
    {
      "symbol": "BDMS",
      "buy_value": 617026705.0,
      "sell_value": 545095878.2,
      "net_value": 71930826.79999995,
      "total_value": 1162122583.2,
      "percent_of_underlying": 40.766546056810085
    },
    {
      "symbol": "HANA",
      "buy_value": 196965730.0,
      "sell_value": 133878264.0,
      "net_value": 63087466.0,
      "total_value": 330843994.0,
      "percent_of_underlying": 14.168328815390149
    }
  ],
  "top_sell": [
    {
      "symbol": "DELTA",
      "buy_value": 1107945725.0,
      "sell_value": 1524656932.0,
      "net_value": -416711207.0,
      "total_value": 2632602657.0,
      "percent_of_underlying": 30.114930018590503
    },
    {
      "symbol": "B
```
