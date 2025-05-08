## Test Setup

- `STC` 8.0+0.08s, 16MB hash
- `LTC` 40.0+0.4s, 64MB hash
- `UHO_Lichess_4852_v1.epd` opening book

## Test Results

| Date | STC | LTC | Notes |
| :--: | :-: | :-: | :---: |
| 2025-04-26 | Elo: [18.59 +/- 2.61][001-stc] <br> <sub>nElo: 34.24 +/- 4.81 <br> Ptnml: 97, 2003, 4813, 2944, 162 <br> Pairs Ratio: 1.48 <br> Draw Ratio: 0.48</sub> | Elo: [18.04 +/ 3.42][001-ltc] <br> <sub>nElo: 36.00 +/- 6.81 <br> Ptnml: 7, 971, 2550, 1446, 29 <br> Pairs Ratio: 1.51 <br> Draw Ratio: 0.51</sub> | [main][001-main] vs. [268e9385][001-dev] <br> <sub>[\[differences\]][001-diff] `16`</sub> |

[001-stc]: https://recklesschess.space/test/4278
[001-ltc]: https://recklesschess.space/test/4284
[001-main]: https://github.com/codedeliveryservice/Reckless/commit/bcf860832f1ced21bc3f23c803ff7e83ef1d6d98
[001-dev]: https://github.com/codedeliveryservice/Reckless/commit/268e9385de8f3ca5f1834a2e44878493497ede82
[001-diff]: https://github.com/codedeliveryservice/Reckless/compare/268e9385...bcf86083
