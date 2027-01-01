# Paper trading durumu

Son guncelleme: 2027-01-01 16:17 UTC. Her sistem 1000 sahte USDT ile basladi. Gercek para yok.

| Sistem | Basladi | Paper | Golge (backtest) | Al-tut 6 coin | Al-tut BTC | Tepeden dusus | Olum siniri | Acik pozisyon |
|---|---|---|---|---|---|---|---|---|
| donchian_4h | 2026-11-17 | 976 | 977 | 819 | 762 | %-2.4 | %-28 | BTC ETH BNB |
| btc_filter_ema_4h | 2026-11-17 | 986 | 982 | 819 | 762 | %-4.4 | %-73 | BTC ETH BNB SOL |
| ema_btcf_1d | 2026-11-17 | 1000 | 1000 | 819 | 762 | %0.0 | %-67 | - |
| cekirdek_v1 | 2026-11-21 | 1012 | 1006 | 887 | 842 | %-1.2 | %-46 | ZEC:7% NEAR:6% HYPE:6% SOL:6% UNI:6% BNB:6% BCH:6% ETH:5% TRX:5% BTC:5% |

Sistemler:
- **donchian_4h**: 100 mum zirvesi kirilinca al, 10 mum dibi kirilinca sat
- **btc_filter_ema_4h**: EMA10>EMA100 hem coinde hem BTC'de
- **ema_btcf_1d**: EMA3>EMA17 gunluk, BTC 200 gun ortalamasinin ustundeyken
- **cekirdek_v1**: btc_filter_ema_4h portfoy: coinde ve BTC'de EMA10>EMA100 (4s) ise long, yalniz spot; uygun coin basina 1/N; portfoy oynakligi %50/yil ustundeyse tum defter kucultulur; evren CMC ilk 20 (Binance spot USDT). Kanitsiz aday

Paper ile golge arasindaki fark gercek hayattaki gecikme ve kaymayi gosterir. Islemler: `islemler.csv`, zaman serisi: `ozsermaye.csv`.
