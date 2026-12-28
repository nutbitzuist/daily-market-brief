---
date: 2026-12-28
generated_at_utc: 2026-12-28T22:31:09Z
model_used: deterministic-fallback/openrouter-unavailable
trackers_ok: 3/3
---

# 🇹🇭 Thai Market Pulse — 2026-12-28

Official SET investor-type: Foreign ฿-10M, Individual +฿633M, Institution ฿-53M, Proprietary ฿-569M.

## 1. SET Investor-Type Flow
Official SET investor type: Foreign ฿-10M, Individual +฿633M, Institution ฿-53M, Proprietary ฿-569M

```json
{
  "date": "2026-12-28T00:00:00+07:00",
  "source": "https://www.set.or.th/api/set/market/SET/investor-type",
  "total_value_thb": 32205087673.68,
  "investors": {
    "institution": {
      "buy_value_thb": 3437406168.8,
      "sell_value_thb": 3490756401.92,
      "net_value_thb": -53350233.119999886,
      "percent_buy_value": 10.673488001739743,
      "percent_sell_value": 10.839145781220347
    },
    "proprietary": {
      "buy_value_thb": 7138416475.88,
      "sell_value_thb": 7707495228.08,
      "net_value_thb": -569078752.1999998,
      "percent_buy_value": 22.165493068084263,
      "percent_sell_value": 23.932539188145245
    },
    "foreign": {
      "buy_value_thb": 12608613205.22,
      "sell_value_thb": 12618998372.34,
      "net_value_thb": -10385167.12000084,
      "percent_buy_value": 39.15099791988625,
      "percent_sell_value": 39.18324489659138
    },
    "individual": {
      "buy_value_thb": 9020651823.78,
      "sell_value_thb": 8387837671.34,
      "net_value_thb": 632814152.4400005,
      "percent_buy_value": 28.010021010289744,
      "percent_sell_value": 26.04507013404302
    }
  },
  "rolling_5d_net_mb": {
    "foreign": 1.1320583199996948,
    "individual": -4023.695584299999,
    "institution": 2967.8884912300005,
    "proprietary": 1054.675034750001
  },
  "history_size": 30
}
```

## 2. SET Short-Sale Ranking
Top short value: DELTA ฿551M, AOT ฿68M, TTB ฿60M, KCE ฿56M, GULF ฿53M

```json
{
  "date": "2026-12-28T00:00:00+07:00",
  "top20": [
    {
      "symbol": "DELTA",
      "short_value": 551041100.0,
      "short_volume": null
    },
    {
      "symbol": "AOT",
      "short_value": 68230750.0,
      "short_volume": null
    },
    {
      "symbol": "TTB",
      "short_value": 59608640.0,
      "short_volume": null
    },
    {
      "symbol": "KCE",
      "short_value": 55968725.0,
      "short_volume": null
    },
    {
      "symbol": "GULF",
      "short_value": 52586300.0,
      "short_volume": null
    },
    {
      "symbol": "CPALL",
      "short_value": 51120475.0,
      "short_volume": null
    },
    {
      "symbol": "PTT",
      "short_value": 50757630.0,
      "short_volume": null
    },
    {
      "symbol": "KBANK",
      "short_value": 49605900.0,
      "short_volume": null
    },
    {
      "symbol": "MINT",
      "short_value": 49577825.0,
      "short_volume": null
    },
    {
      "symbol": "TRUE",
      "short_value": 45130135.0,
      "short_volume": null
    },
    {
      "symbol": "BBL",
      "short_value": 42271100.0,
      "short_volume": null
    },
    {
      "symbol": "PTTEP",
      "short_value": 30507500.0,
      "short_volume": null
    },
    {
      "symbol": "TOP",
      "short_value": 29580475.0,
      "short_volume": null
    },
    {
      "symbol": "BH",
      "short_value": 28422750.0,
      "short_volume": null
    },
    {
      "symbol": "IRPC",
      "short_value": 25418602.0,
      "short_volume": null
    },
    {
      "symbol": "CENTEL",
      "short_value": 23693210.0,
      "short_volume": null
    },
    {
      "symbol": "ADVANC",
      "short_value": 23285900.0,
      "short_volume": null
    },
    {
      "symbol": "SCGP",
      "short_value": 22216690.0,
      "short_volume": null
    },
    {
      "symbol": "TLI",
      "short_value": 20226104.0,
      "short_volume": null
    },
    {
      "symbol": "GPSC",
      "short_value": 19923750.0,
      "short_volume": null
    }
  ],
  "biggest_movers_dod": []
}
```

## 3. NVDR Daily Flow
NVDR net BUY top: CPALL +฿227M, DELTA +฿188M, PTT +฿178M, TOP +฿163M, SCB +฿151M. NVDR net SELL top: GULF ฿-159M, KBANK ฿-61M, HANA ฿-59M, AOT ฿-54M, KCE ฿-44M

```json
{
  "date": "2026-12-28",
  "top_buy": [
    {
      "symbol": "CPALL",
      "buy_value": 481866965.0,
      "sell_value": 255024700.0,
      "net_value": 226842265.0,
      "total_value": 736891665.0,
      "percent_of_underlying": 35.26212240010024
    },
    {
      "symbol": "DELTA",
      "buy_value": 781794750.0,
      "sell_value": 594021982.5,
      "net_value": 187772767.5,
      "total_value": 1375816732.5,
      "percent_of_underlying": 23.082906190003545
    },
    {
      "symbol": "PTT",
      "buy_value": 601153790.0,
      "sell_value": 422745010.0,
      "net_value": 178408780.0,
      "total_value": 1023898800.0,
      "percent_of_underlying": 36.41451098398482
    },
    {
      "symbol": "TOP",
      "buy_value": 336442457.75,
      "sell_value": 173206625.0,
      "net_value": 163235832.75,
      "total_value": 509649082.75,
      "percent_of_underlying": 46.87535840508032
    },
    {
      "symbol": "SCB",
      "buy_value": 250717210.5,
      "sell_value": 99426171.5,
      "net_value": 151291039.0,
      "total_value": 350143382.0,
      "percent_of_underlying": 24.526893102364287
    },
    {
      "symbol": "KTB",
      "buy_value": 444703598.0,
      "sell_value": 338452190.0,
      "net_value": 106251408.0,
      "total_value": 783155788.0,
      "percent_of_underlying": 29.480102286654766
    },
    {
      "symbol": "TTB",
      "buy_value": 398119738.0,
      "sell_value": 305167084.0,
      "net_value": 92952654.0,
      "total_value": 703286822.0,
      "percent_of_underlying": 44.64426816317555
    },
    {
      "symbol": "ADVANC",
      "buy_value": 284041666.0,
      "sell_value": 205098720.0,
      "net_value": 78942946.0,
      "total_value": 489140386.0,
      "percent_of_underlying": 35.1157752930835
    },
    {
      "symbol": "PTTEP",
      "buy_value": 276441650.0,
      "sell_value": 202155350.0,
      "net_value": 74286300.0,
      "total_value": 478597000.0,
      "percent_of_underlying": 33.695774969209275
    },
    {
      "symbol": "CENTEL",
      "buy_value": 83122800.0,
      "sell_value": 23615000.0,
      "net_value": 59507800.0,
      "total_value": 106737800.0,
      "percent_of_underlying": 26.032136070525308
    }
  ],
  "top_sell": [
    {
      "symbol": "GULF",
      "buy_value": 314686776.0,
      "sell_value": 474150825.0,
      "net_value": -159464049.0,
      "total_value": 788837601.0,
      "percent_of_underlying": 33.70007205945675
    },
    {
      "symbol": "KBANK",
      "buy_value
```
