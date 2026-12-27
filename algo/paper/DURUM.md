# Paper trading durumu

Son guncelleme: 2026-12-27 20:38 UTC. Her sistem 1000 sahte USDT ile basladi. Gercek para yok.

| Sistem | Basladi | Paper | Golge (backtest) | Al-tut 6 coin | Al-tut BTC | Tepeden dusus | Olum siniri | Acik pozisyon |
|---|---|---|---|---|---|---|---|---|
| donchian_4h | 2026-11-17 | 1000 | 999 | 828 | 779 | %-0.0 | %-28 | ETH |
| btc_filter_ema_4h | 2026-11-17 | 1014 | 1013 | 828 | 779 | %-1.6 | %-73 | BTC ETH BNB SOL XRP |
| ema_btcf_1d | 2026-11-17 | 1000 | 1000 | 828 | 779 | %0.0 | %-67 | - |
| cekirdek_v1 | 2026-11-21 | 1012 | 1012 | 897 | 860 | %-1.2 | %-46 | UNI:5% ETH:5% BTC:5% BNB:5% TRX:5% ZEC:5% HYPE:5% LTC:5% LINK:5% SOL:5% XRP:5% BCH:5% |

Sistemler:
- **donchian_4h**: 100 mum zirvesi kirilinca al, 10 mum dibi kirilinca sat
- **btc_filter_ema_4h**: EMA10>EMA100 hem coinde hem BTC'de
- **ema_btcf_1d**: EMA3>EMA17 gunluk, BTC 200 gun ortalamasinin ustundeyken
- **cekirdek_v1**: btc_filter_ema_4h portfoy: coinde ve BTC'de EMA10>EMA100 (4s) ise long, yalniz spot; uygun coin basina 1/N; portfoy oynakligi %50/yil ustundeyse tum defter kucultulur; evren CMC ilk 20 (Binance spot USDT). Kanitsiz aday

Paper ile golge arasindaki fark gercek hayattaki gecikme ve kaymayi gosterir. Islemler: `islemler.csv`, zaman serisi: `ozsermaye.csv`.
