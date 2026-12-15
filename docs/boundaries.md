# Calendar Boundary Specification

All chart conventions are exported directly via `CONVENTIONS` in `yilibazi-core` and match the public rulebook at [yilibazi.com/en/method.html](https://www.yilibazi.com/en/method.html).

## 1. Year & Month Solar-Term Boundaries (`2027` Example)

- **Year Reset**: Exact instant of *Li Chun* (立春), **not** 1 January or Lunar New Year.
  - **2027 Li Chun**: `2027-02-04 09:46:18 UTC+8`
  - **2027 Lunar New Year**: `2027-02-06`
- **Month Reset**: Exact instant of the 12 *jie* (節) solar terms (定氣法) in `UTC+8` from `lunar-javascript@1.7.7`.
- **Two-Hour Slot Midpoint**: Charts evaluate at `HH:30`. When a solar term sits inside the chosen two-hour slot (e.g. `1990-02-04 10:14:00` inside `09:00–11:00`), `ambiguityReport()` returns both adjacent-slot charts rather than overriding silently.

Further reading: [Solar Terms in BaZi](https://www.yilibazi.com/en/baike/solar-terms.html) and [2,412-Term Ephemeris Cross-Check Ledger](https://www.yilibazi.com/en/facts.html).

## 2. Late Zi Hour (`23:00–24:00`) Three-School Benchmark

Reproducible output for **2026-06-15 23:30 UTC+8** (daytime `12:00` day pillar = `庚申`, next day `00:30` = `辛酉`):

| School | Day Pillar (`23:00`) | Hour Stem Source (*Five Rats*) | Four Pillars |
| --- | --- | --- | --- |
| **Early-Zi Rollover (早子派 — Yili Paipan)** | Advances (`辛酉`) | Next day (`戊子`) | `丙午 甲午 辛酉 戊子` |
| **Split-Zi (分子派)** | Stays (`庚申`) | Next day (`戊子`) | `丙午 甲午 庚申 戊子` |
| **Pure Late-Zi (純粹晚子派)** | Stays (`庚申`) | Current day (`丙子`) | `丙午 甲午 庚申 丙子` |

Reference guide: [Zi Hour Conventions](https://www.yilibazi.com/en/baike/zi-hour.html).

## 3. Ephemeris Model Agreement & Scope Gaps

- Across `1900–2100` (`12 × 201 = 2,412` *jie* boundaries), `lunar-javascript` and `astronomy-engine` differ by **12.7 s** on average (`62.4 s` maximum; only 1 boundary above `60 s`).
- **Day-pillar anchor**: `1949-10-01 = 甲子` (index `0`, unbroken 60-day cycle; `18,140` days earlier is `1900-01-31 = 甲辰`).
- **Out of scope / unapplied**: True solar time longitude/equation-of-time shifts, automatic China `1986–1991` DST clock-back (`ambiguityReport()` returns the `-1h` alternative instead), and fortune-telling/predictive interpretation.

Traditional Chinese methodology: [依理排盤計算方法與系統邊界](https://www.yilibazi.com/zh-tw/method.html).
