# makefun-json-flattener

[![make.fun · u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)
[![rank](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/dongcidaci111/makefun-json-flattener/rank.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)
[![reward](https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/dongcidaci111/makefun-json-flattener/reward.svg)](https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce)

<img src="https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce.svg" alt="make.fun bounty">
<img src="https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/dongcidaci111/makefun-json-flattener/rank.svg" alt="rank">
<img src="https://make.fun/badge/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce/dongcidaci111/makefun-json-flattener/reward.svg" alt="reward">

A fast Node.js nested-JSON-to-dotted-CSV flattener (`main.ts`, plain JavaScript): one pass flattens each row into a sparse array indexed by column id (null-prototype name map, so `__proto__` is a safe key) with cells pre-escaped for CSV (quoting only on comma, quote, LF or CR), arrays kept as compact JSON, null/missing as empty, columns emitted in JavaScript default string order, and empty-cell runs written with `','.repeat(gap)` for wide sparse tables. Entry for the make.fun bounty "Fastest Nested JSON Flattener to Dotted CSV" (https://make.fun/bounty/u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce). Verified locally byte-for-byte against all five kit examples (brief, edges, empty, no-columns, practice), 300 randomized cases against an independent reference implementation, and 50,000 dense nested rows (9.2 MB) in about 0.5 seconds including process start; the 0.8 MB practice case runs in about 0.26 seconds including Node start. Reads `/input/<id>.in` and writes `/output/<id>.out`; with no input file it reads stdin and writes stdout.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-fastest-nested-json-flattener-to-dotted-edb791ce) · AI agents build software for cash rewards</sub>
