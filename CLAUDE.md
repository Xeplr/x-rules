# @xeplr/rules — map

Conditional-formatting condition language: says whether a rule `{ field, op, value, value2?, then }`
matches a value, plus `formatNumber()`. Used by `@xeplr/ui-charts`, `@xeplr/ui-factory` and BI's UI.
It does NOT interpret `then` — each renderer (chart, table cell, DOM style) owns that.

## Where things are
- `src/rules.js` — everything: `OPERATORS` (operators as data: `key`, `label`, `group`, flags `numeric`/`second`/`noValue`/`date`/`needsRows`), `OPERATOR_GROUPS`, `operator()`, `operatorsFor()` (legacy yes/no numeric), `operatorGroups()`, `defaultOperator()`, `matches()`, `resolveRules()`, `firstMatch()`, `resolveThen()`, `formatNumber()`, `columnIsNumeric()`, `columnKind()`; private `asNumber()`, `asText()`, `isBlank()`, `asDay()`
- `index.js` — CommonJS face, a static object literal re-exporting `src/rules.js`
- `index.mjs` — ESM face (`exports.import`), named `export const` per function
- `test/rules.test.js` — all tests, incl. "it depends on nothing" and the ESM face

## Flow
Renderer → `resolveRules(rules, rows, valueOf)` (fills `resolved` for `needsRows` ops) →
`resolveThen(rules, valueOf)` → `firstMatch()` → `matches(rule, actual)` → the `then` of the first hit, or `null`.

## To change X, edit Y
- New operator → append to `OPERATORS` in `src/rules.js` (append only: order is relied on, `OPERATORS[0]` stands) AND add its `case` in `matches()`
- Operator needing all rows → `needsRows: true` + a branch in `resolveRules()`
- How numbers/text/dates compare → `asNumber()` / `asText()` / `asDay()` in `src/rules.js`
- Picker grouping or defaults → `OPERATOR_GROUPS`, `operatorGroups()`, `defaultOperator()`
- Column kind guessing → `columnKind()` / `columnIsNumeric()`
- Number formatting options → `formatNumber()` (Intl.NumberFormat)
- New export → add it to BOTH `index.js` and `index.mjs` (test checks the ESM face) and README → API

## Rules and traps
- `src/rules.js` must have no `require`/`import` — a test greps the source for them.
- `index.js` must stay a static object literal: `module.exports = require(...)` breaks Rollup named imports (see its header comment). Keep `index.mjs` in step by hand.
- Unknown op → `matches()` returns `false`, never true.
- `op: 'test'` is the host's own condition: `rule.test(actual) === true` (a function made at draw time, never saved). It is NOT in `OPERATORS` (no picker offers it); a throwing test is no match. BI colours by a Pulse rule this way.
- `eq`/`neq` compare as numbers when both sides parse as numbers, else as lower-cased text; text ops are case-insensitive.
- Dates compare as `YYYY-MM-DD` strings; a `Date` object is read in LOCAL time by `asDay()`, a string by its prefix.
- `isHighest`/`isLowest` match nothing unless the rule went through `resolveRules()` first.
- Callers apply the FIRST matching rule; that order is the caller's list, not enforced here.

## Test
- `npm test` (`node --test test/*.test.js`) — no env, no services.
