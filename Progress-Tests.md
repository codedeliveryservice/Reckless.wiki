## Test Setup

- `STC` 8.0+0.08s, 16MB hash  
- `LTC` 40.0+0.4s, 64MB hash  
- `UHO_Lichess_4852_v1.epd` opening book

## Test Results

| Date | STC | LTC | Notes |
| :--: | :-: | :-: | :---: |
| 2025-08-07 | Elo: [143.19 +/- 2.67][005-stc] <br> <sub>nElo: 288.89 +/- 4.80 <br> Ptnml: 11, 284, 2645, 6084, 1038 <br> Pairs Ratio: 24.14 <br> Draw Ratio: 0.26</sub> | Elo: [144.70 +/- 3.10][005-ltc] <br> <sub>nElo: 356.96 +/- 6.80 <br> Ptnml: 1, 67, 1173, 3519, 248 <br> Pairs Ratio: 55.40 <br> Draw Ratio: 0.23</sub> | [main][005-main] vs. [268e9385][005-base] <br> <sub>[\[differences\]][005-diff] `226`</sub> |
| 2025-07-07 | Elo: [126.16 +/- 2.65][004-stc] <br> <sub>nElo: 250.83 +/- 4.81 <br> Ptnml: 14, 390, 3053, 5713, 833 <br> Pairs Ratio: 16.20 <br> Draw Ratio: 0.31</sub> | Elo: [128.50 +/- 3.20][004-ltc] <br> <sub>nElo: 299.66 +/- 6.81 <br> Ptnml: 0, 133, 1389, 3292, 192 <br> Pairs Ratio: 26.20 <br> Draw Ratio: 0.28</sub> | [main][004-main] vs. [268e9385][004-base] <br> <sub>[\[differences\]][004-diff] `171`</sub> |
| 2025-06-03 | Elo: [97.50 +/- 2.71][003-stc] <br> <sub>nElo: 181.80 +/- 4.79 <br> Ptnml: 29, 725, 3748, 4922, 699 <br> Pairs Ratio: 7.45 <br> Draw Ratio: 0.37</sub> | Elo: [96.03 +/- 3.38][003-ltc] <br> <sub>nElo: 203.94 +/- 6.80 <br> Ptnml: 0, 278, 1914, 2670, 157 <br> Pairs Ratio: 10.17 <br> Draw Ratio: 0.38</sub> | [main][003-main] vs. [268e9385][003-base] <br> <sub>[\[differences\]][003-diff] `111`</sub> |
| 2025-05-08 | Elo: [42.92 +/- 2.60][002-stc] <br> <sub>nElo: 79.69 +/- 4.78 <br> Ptnml: 77, 1491, 4685, 3638, 250 <br> Pairs Ratio: 2.48 <br> Draw Ratio: 0.46</sub> | Elo: [44.86 +/- 3.38][002-ltc] <br> <sub>nElo: 91.51 +/- 6.81 <br> Ptnml: 8, 653, 2420, 1885, 34 <br> Pairs Ratio: 2.90 <br> Draw Ratio: 0.48</sub> | [main][002-main] vs. [268e9385][002-base] <br> <sub>[\[differences\]][002-diff] `55`</sub> |
| 2025-04-26 | Elo: [18.59 +/- 2.61][001-stc] <br> <sub>nElo: 34.24 +/- 4.81 <br> Ptnml: 97, 2003, 4813, 2944, 162 <br> Pairs Ratio: 1.48 <br> Draw Ratio: 0.48</sub> | Elo: [18.04 +/ 3.42][001-ltc] <br> <sub>nElo: 36.00 +/- 6.81 <br> Ptnml: 7, 971, 2550, 1446, 29 <br> Pairs Ratio: 1.51 <br> Draw Ratio: 0.51</sub> | [main][001-main] vs. [268e9385][001-base] <br> <sub>[\[differences\]][001-diff] `16`</sub> |

[001-stc]: https://recklesschess.space/test/4278
[001-ltc]: https://recklesschess.space/test/4284
[001-main]: https://github.com/codedeliveryservice/Reckless/commit/bcf860832f1ced21bc3f23c803ff7e83ef1d6d98
[001-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[001-diff]: https://github.com/codedeliveryservice/Reckless/compare/268e9385...bcf86083

[002-stc]: https://recklesschess.space/test/4596
[002-ltc]: https://recklesschess.space/test/4602
[002-main]: https://github.com/codedeliveryservice/Reckless/commit/4e23b85f3c68b4f84a3986ea46fd15e44a67789c  
[002-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82  
[002-diff]: https://github.com/codedeliveryservice/Reckless/compare/268e9385...4e23b85f  

[003-stc]: https://recklesschess.space/test/5324
[003-ltc]: https://recklesschess.space/test/5325
[003-main]: https://github.com/codedeliveryservice/Reckless/commit/377c67d6134182a053563245df7d1060c5a076fd
[003-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[003-diff]: https://github.com/codedeliveryservice/Reckless/compare/268e9385...377c67d6

[004-stc]: https://recklesschess.space/test/6238
[004-ltc]: https://recklesschess.space/test/6239
[004-main]: https://github.com/codedeliveryservice/Reckless/commit/00915e42fdfe21a610d9986cf7e6d0fe20c9648f
[004-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[004-diff]: https://github.com/codedeliveryservice/Reckless/compare/268e9385...00915e42

[005-stc]: https://recklesschess.space/test/6906
[005-ltc]: https://recklesschess.space/test/6907
[005-main]: https://github.com/codedeliveryservice/Reckless/commit/3030835fa478c5da4ddce1ad097feba4db775274
[005-base]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[005-diff]: https://github.com/codedeliveryservice/reckless/compare/268e9385..3030835f