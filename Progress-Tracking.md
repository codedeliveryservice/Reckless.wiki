This page tracks measurable progress over time using the distributed testing framework at [recklesschess.space](https://recklesschess.space).

## Metrics Explained

| Metric        | Description                                                                                    |
| :------------ | :--------------------------------------------------------------------------------------------- |
| `Elo ± σ`     | Estimated Elo difference relative to baseline with uncertainty                                 |
| `nElo`        | Normalized Elo to the case where the draw → 0, in the simple case: `Elo / sqrt(1 - draw_rate)` |
| `Ptnml`       | Pentanomial distribution of game pairs: (LL, LD, DD, WD, WW)                                   |
| `Pairs Ratio` | Won/lost ratio of game pairs                                                                   |
| `Draw Ratio`  | Fraction of games that were drawn                                                              |

## Test Configuration

- `STC` 8.0+0.08s, 1 thread, 16MB hash
- `LTC` 40.0+0.4s, 1 thread, 64MB hash
- `UHO_Lichess_4852_v1.epd` opening book

## Current Test Results (v0.10.0-dev)

The base for all tests below is [Reckless v0.9.0][013-base].

| Date | STC | LTC | Notes |
| :--: | :-: | :-: | :---: |
| 2026-05-01 | Elo: [12.11 ± 2.55][014-stc] <br> <sub>nElo: 22.88 ± 4.81 <br> Ptnml: 89, 2108, 4926, 2783, 100 <br> Pairs Ratio: 1.31 <br> Draw Ratio: 0.49</sub> | Elo: [12.13 ± 3.31][014-ltc] <br> <sub>nElo: 24.99 ± 6.81 <br> Ptnml: 7, 984, 2673, 1327, 10 <br> Pairs Ratio: 1.35 <br> Draw Ratio: 0.53</sub>  | [main][014-main] vs. [v0.9.0][014-base] <br> <sub>[\[differences\]][014-diff] `191`</sub> |
| 2026-04-01 | Elo: [6.17 ± 2.49][013-stc] <br> <sub>nElo: 11.87 ± 4.78 <br> Ptnml: 86, 2250, 5073, 2662, 60 <br> Pairs Ratio: 1.17 <br> Draw Ratio: 0.50</sub> | Elo: [8.18 ± 3.31][013-ltc] <br> <sub>nElo: 16.84 ± 6.80 <br> Ptnml: 4, 1051, 2669, 1279, 8 <br> Pairs Ratio: 1.22 <br> Draw Ratio: 0.53</sub>  | [main][013-main] vs. [v0.9.0][013-base] <br> <sub>[\[differences\]][013-diff] `97`</sub> |

[014-stc]: https://recklesschess.space/test/14135
[014-ltc]: https://recklesschess.space/test/14136
[014-main]: https://github.com/codedeliveryservice/Reckless/commit/7300f044812d80397960e3a27a4f085e9487419a
[014-base]: https://github.com/codedeliveryservice/Reckless/commit/0e92358f5acd66e5ac77b1bf558202e47c515435
[014-diff]: https://github.com/codedeliveryservice/Reckless/compare/0e92358f...7300f044

[013-stc]: https://recklesschess.space/test/12897
[013-ltc]: https://recklesschess.space/test/12898
[013-main]: https://github.com/codedeliveryservice/Reckless/commit/8aae7d3c7d40fc760a39276d64cc9956b69d2967
[013-base]: https://github.com/codedeliveryservice/Reckless/commit/0e92358f5acd66e5ac77b1bf558202e47c515435
[013-diff]: https://github.com/codedeliveryservice/Reckless/compare/0e92358f...8aae7d3c

## Test Results (v0.9.0-dev)

The base for all tests below is [Reckless v0.8.0][007-base].

| Date | STC | LTC | Notes |
| :--: | :-: | :-: | :---: |
| 2026-03-01 | | Elo: [62.40 ± 3.31][012-ltc] <br> <sub>nElo: 131.41 ± 6.81 <br> Ptnml: 1, 491, 2275, 2196, 37 <br> Pairs Ratio: 4.54 <br> Draw Ratio: 0.46</sub>  | [main][012-main] vs. [v0.8.0][012-base] <br> <sub>[\[differences\]][012-diff] `293`</sub> |
| 2026-02-05 | Elo: [56.90 ± 2.52][011-stc] <br> <sub>nElo: 110.83 ± 4.81 <br> Ptnml: 28, 1201, 4487, 4088, 210 <br> Pairs Ratio: 3.50 <br> Draw Ratio: 0.45</sub> | Elo: [57.22 ± 3.30][011-ltc] <br> <sub>nElo: 120.08 ± 6.80 <br> Ptnml: 1, 536, 2331, 2119, 28 <br> Pairs Ratio: 4.00 <br> Draw Ratio: 0.46</sub>  | [main-pgo][011-main] vs. [v0.8.0][011-base] <br> <sub>[\[differences\]][011-diff] `260`</sub> |
| 2026-01-07 | Elo: [48.54 ± 2.54][010-stc] <br> <sub>nElo: 93.17 ± 4.80 <br> Ptnml: 59, 1312, 4671, 3827, 199 <br> Pairs Ratio: 2.94 <br> Draw Ratio: 0.46</sub> | Elo: [55.24 ± 3.32][010-ltc] <br> <sub>nElo: 115.24 ± 6.80 <br> Ptnml: 3, 562, 2315, 2107, 20 <br> Pairs Ratio: 3.76 <br> Draw Ratio: 0.46</sub>  | [main-pgo][010-main] vs. [v0.8.0][010-base] <br> <sub>[\[differences\]][010-diff] `218`</sub> |
| 2025-12-06 | Elo: [30.09 ± 2.56][009-stc] <br> <sub>nElo: 56.71 ± 4.80 <br> Ptnml: 59, 1751, 4800, 3267, 169 <br> Pairs Ratio: 1.90 <br> Draw Ratio: 0.48</sub> | Elo: [31.38 ± 3.35][009-ltc] <br> <sub>nElo: 64.29 ± 6.81 <br> Ptnml: 5, 782, 2540, 1655, 19 <br> Pairs Ratio: 2.13 <br> Draw Ratio: 0.51</sub>  | [main][009-main] vs. [v0.8.0][009-base] <br> <sub>[\[differences\]][009-diff] `166`</sub> |
| 2025-11-09 | Elo: [26.52 ± 2.51][008-stc] <br> <sub>nElo: 51.10 ± 4.81 <br> Ptnml: 54, 1776, 4891, 3200, 106 <br> Pairs Ratio: 1.81 <br> Draw Ratio: 0.49</sub> | Elo: [21.18 ± 3.33][008-ltc] <br> <sub>nElo: 43.43 ± 6.81 <br> Ptnml: 4, 896, 2599, 1491, 11 <br> Pairs Ratio: 1.67 <br> Draw Ratio: 0.52</sub>  | [main][008-main] vs. [v0.8.0][008-base] <br> <sub>[\[differences\]][008-diff] `116`</sub> |
| 2025-10-02 | Elo: [16.75 ± 2.52][007-stc] <br> <sub>nElo: 32.04 ± 4.80 <br> Ptnml: 53, 2034, 4976, 2881, 114 <br> Pairs Ratio: 1.44 <br> Draw Ratio: 0.49</sub> | Elo: [17.05 ± 3.34][007-ltc] <br> <sub>nElo: 34.81 ± 6.80 <br> Ptnml: 3, 960, 2606, 1436, 11 <br> Pairs Ratio: 1.50 <br> Draw Ratio: 0.52</sub>  | [main][007-main] vs. [v0.8.0][007-base] <br> <sub>[\[differences\]][007-diff] `62`</sub> |

[012-ltc]: https://recklesschess.space/test/11785
[012-main]: https://github.com/codedeliveryservice/Reckless/commit/e034a3562a8c467a883b7807d41510ed11aa892f
[012-base]: https://github.com/codedeliveryservice/Reckless/commit/697e8a2cf66947c404cbc96438a0ce21966f593b
[012-diff]: https://github.com/codedeliveryservice/Reckless/compare/697e8a2c...e034a356

[011-stc]: https://recklesschess.space/test/11222
[011-ltc]: https://recklesschess.space/test/11223
[011-main]: https://github.com/codedeliveryservice/Reckless/commit/69f935c84b59115fc6bf67787058d2aa5a9b18e2
[011-base]: https://github.com/codedeliveryservice/Reckless/commit/697e8a2cf66947c404cbc96438a0ce21966f593b
[011-diff]: https://github.com/codedeliveryservice/Reckless/compare/697e8a2c...69f935c8

[010-stc]: https://recklesschess.space/test/10484
[010-ltc]: https://recklesschess.space/test/10485
[010-main]: https://github.com/codedeliveryservice/Reckless/commit/43000f32556d33fc1c9fefac41927ea366d552a7
[010-base]: https://github.com/codedeliveryservice/Reckless/commit/697e8a2cf66947c404cbc96438a0ce21966f593b
[010-diff]: https://github.com/codedeliveryservice/Reckless/compare/697e8a2c...43000f32

[009-stc]: https://recklesschess.space/test/9649
[009-ltc]: https://recklesschess.space/test/9650
[009-main]: https://github.com/codedeliveryservice/Reckless/commit/c5af2cea24090452a16206016a473c47bc4aef70
[009-base]: https://github.com/codedeliveryservice/Reckless/commit/697e8a2cf66947c404cbc96438a0ce21966f593b
[009-diff]: https://github.com/codedeliveryservice/reckless/compare/697e8a2c...c5af2cea

[008-stc]: https://recklesschess.space/test/9012
[008-ltc]: https://recklesschess.space/test/9014
[008-main]: https://github.com/codedeliveryservice/Reckless/commit/d8c474883a12272e0db5ac16899333e7c936e624
[008-base]: https://github.com/codedeliveryservice/Reckless/commit/697e8a2cf66947c404cbc96438a0ce21966f593b
[008-diff]: https://github.com/codedeliveryservice/reckless/compare/697e8a2c...d8c47488

[007-stc]: https://recklesschess.space/test/8113
[007-ltc]: https://recklesschess.space/test/8115
[007-main]: https://github.com/codedeliveryservice/Reckless/commit/dff457eec40abb245728edeae260ffe2880fe0a1
[007-base]: https://github.com/codedeliveryservice/Reckless/commit/697e8a2cf66947c404cbc96438a0ce21966f593b
[007-diff]: https://github.com/codedeliveryservice/reckless/compare/697e8a2c...dff457ee

## Test Results (prior to v0.8.0)

The base for all tests below is commit [268e9385de8f3ca5f1834a2e44878493497ede82][001-base].

| Date | STC | LTC | Notes |
| :--: | :-: | :-: | :---: |
| 2025-09-07 | Elo: [153.19 ± 2.76][006-stc] <br> <sub>nElo: 303.48 ± 4.81 <br> Ptnml: 15, 244, 2445, 6079, 1259 <br> Pairs Ratio: 28.33 <br> Draw Ratio: 0.24</sub> | Elo: [149.94 ± 3.19][006-ltc] <br> <sub>nElo: 362.21 ± 6.81 <br> Ptnml: 0, 69, 1108, 3512, 312 <br> Pairs Ratio: 55.42 <br> Draw Ratio: 0.22</sub>  | [main][006-main] vs. [268e9385][006-base] <br> <sub>[\[differences\]][006-diff] `273`</sub> |
| 2025-08-07 | Elo: [143.19 ± 2.67][005-stc] <br> <sub>nElo: 288.89 ± 4.80 <br> Ptnml: 11, 284, 2645, 6084, 1038 <br> Pairs Ratio: 24.14 <br> Draw Ratio: 0.26</sub> | Elo: [144.70 ± 3.10][005-ltc] <br> <sub>nElo: 356.96 ± 6.80 <br> Ptnml: 1, 67, 1173, 3519, 248 <br> Pairs Ratio: 55.40 <br> Draw Ratio: 0.23</sub>  | [main][005-main] vs. [268e9385][005-base] <br> <sub>[\[differences\]][005-diff] `226`</sub> |
| 2025-07-07 | Elo: [126.16 ± 2.65][004-stc] <br> <sub>nElo: 250.83 ± 4.81 <br> Ptnml: 14, 390, 3053, 5713, 833 <br> Pairs Ratio: 16.20 <br> Draw Ratio: 0.31</sub>  | Elo: [128.50 ± 3.20][004-ltc] <br> <sub>nElo: 299.66 ± 6.81 <br> Ptnml: 0, 133, 1389, 3292, 192 <br> Pairs Ratio: 26.20 <br> Draw Ratio: 0.28</sub> | [main][004-main] vs. [268e9385][004-base] <br> <sub>[\[differences\]][004-diff] `171`</sub> |
| 2025-06-03 |  Elo: [97.50 ± 2.71][003-stc] <br> <sub>nElo: 181.80 ± 4.79 <br> Ptnml: 29, 725, 3748, 4922, 699 <br> Pairs Ratio: 7.45 <br> Draw Ratio: 0.37</sub>   | Elo: [96.03 ± 3.38][003-ltc] <br> <sub>nElo: 203.94 ± 6.80 <br> Ptnml: 0, 278, 1914, 2670, 157 <br> Pairs Ratio: 10.17 <br> Draw Ratio: 0.38</sub>  | [main][003-main] vs. [268e9385][003-base] <br> <sub>[\[differences\]][003-diff] `111`</sub> |
| 2025-05-08 |  Elo: [42.92 ± 2.60][002-stc] <br> <sub>nElo: 79.69 ± 4.78 <br> Ptnml: 77, 1491, 4685, 3638, 250 <br> Pairs Ratio: 2.48 <br> Draw Ratio: 0.46</sub>   |   Elo: [44.86 ± 3.38][002-ltc] <br> <sub>nElo: 91.51 ± 6.81 <br> Ptnml: 8, 653, 2420, 1885, 34 <br> Pairs Ratio: 2.90 <br> Draw Ratio: 0.48</sub>   | [main][002-main] vs. [268e9385][002-base] <br> <sub>[\[differences\]][002-diff] `55`</sub>  |
| 2025-04-26 |  Elo: [18.59 ± 2.61][001-stc] <br> <sub>nElo: 34.24 ± 4.81 <br> Ptnml: 97, 2003, 4813, 2944, 162 <br> Pairs Ratio: 1.48 <br> Draw Ratio: 0.48</sub>   |   Elo: [18.04 ± 3.42][001-ltc] <br> <sub>nElo: 36.00 ± 6.81 <br> Ptnml: 7, 971, 2550, 1446, 29 <br> Pairs Ratio: 1.51 <br> Draw Ratio: 0.51</sub>   | [main][001-main] vs. [268e9385][001-base] <br> <sub>[\[differences\]][001-diff] `16`</sub>  |

[006-stc]: https://recklesschess.space/test/7605
[006-ltc]: https://recklesschess.space/test/7606
[006-main]: https://github.com/codedeliveryservice/Reckless/commit/bdd8847177bdcd0ebf7ee34a2c4f5e8a22a15523
[006-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[006-diff]: https://github.com/codedeliveryservice/reckless/compare/268e9385...bdd88471

[005-stc]: https://recklesschess.space/test/6906
[005-ltc]: https://recklesschess.space/test/6907
[005-main]: https://github.com/codedeliveryservice/Reckless/commit/3030835fa478c5da4ddce1ad097feba4db775274
[005-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[005-diff]: https://github.com/codedeliveryservice/reckless/compare/268e9385...3030835f

[004-stc]: https://recklesschess.space/test/6238
[004-ltc]: https://recklesschess.space/test/6239
[004-main]: https://github.com/codedeliveryservice/Reckless/commit/00915e42fdfe21a610d9986cf7e6d0fe20c9648f
[004-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[004-diff]: https://github.com/codedeliveryservice/Reckless/compare/268e9385...00915e42

[003-stc]: https://recklesschess.space/test/5324
[003-ltc]: https://recklesschess.space/test/5325
[003-main]: https://github.com/codedeliveryservice/Reckless/commit/377c67d6134182a053563245df7d1060c5a076fd
[003-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[003-diff]: https://github.com/codedeliveryservice/Reckless/compare/268e9385...377c67d6

[002-stc]: https://recklesschess.space/test/4596
[002-ltc]: https://recklesschess.space/test/4602
[002-main]: https://github.com/codedeliveryservice/Reckless/commit/4e23b85f3c68b4f84a3986ea46fd15e44a67789c
[002-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[002-diff]: https://github.com/codedeliveryservice/Reckless/compare/268e9385...4e23b85f

[001-stc]: https://recklesschess.space/test/4278
[001-ltc]: https://recklesschess.space/test/4284
[001-main]: https://github.com/codedeliveryservice/Reckless/commit/bcf860832f1ced21bc3f23c803ff7e83ef1d6d98
[001-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[001-diff]: https://github.com/codedeliveryservice/Reckless/compare/268e9385...bcf86083
