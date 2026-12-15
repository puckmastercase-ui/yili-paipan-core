# yilibazi-core

Deterministic Chinese Four Pillars (BaZi / 八字) core library (`v0.2.1`, MIT) and zero-dependency Model Context Protocol (MCP) server where every calendar boundary convention is exported, documented, and testable.

Zero network calls. Zero randomness. Zero interpretation or fortune-telling claims.

## Installation

```bash
npm install yilibazi-core
```

```js
import { paipan, ambiguityReport, verify } from 'yilibazi-core'

paipan(2027, 2, 4, 5)
// -> { yearGanZhi: '丙午', monthGanZhi: '辛丑', dayGanZhi: '甲寅', timeGanZhi: '己巳' }

paipan(2027, 2, 4, 6)
// -> { yearGanZhi: '丁未', monthGanZhi: '壬寅', dayGanZhi: '甲寅', timeGanZhi: '庚午' }
```

## Why Calculators Disagree

Most calculators apply silent calendar rules around *Li Chun* (立春), exact *jie* solar terms, and the `23:00–24:00` Zi hour. Read the complete prose analysis and lookup tables:

- [Why Two BaZi Calculators Disagree (Yili Paipan Engineering Note)](https://www.yilibazi.com/en/baike/why-bazi-calculators-disagree.html)
- [Calculation Methodology & Declared Limitations](https://www.yilibazi.com/en/method.html)
- [Open 2026–2027 Solar-Term, Zi-Hour & Dayun Reference Tables (GitHub Pages)](https://puckmastercase-ui.github.io/bazi-reference-tables/)
- [Source Repository (`bazi-reference-tables`)](https://github.com/puckmastercase-ui/bazi-reference-tables)
