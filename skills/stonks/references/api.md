# Stonks.Api Reference

Verified directly against `dotnet/src/Stonks.Api/Program.cs`, `dotnet/src/Stonks.Api/Hosting/*.cs`, `dotnet/src/Stonks.Api/Security/TokenAuthMiddleware.cs`, and `dotnet/src/Stonks.Api/Endpoints/*.cs`.

## Environment variables

Read by `Stonks.Api`:

| Variable | Effect |
|---|---|
| `STONKS_API_PORT` | Loopback TCP port (`0`–`65535`). Default `0` (ephemeral free port on `127.0.0.1`). |
| `STONKS_API_TOKEN` | Per-session bearer token. When non-empty, enforces `X-Stonks-Token` on all `/api/*` routes except `GET /api/health`. Empty disables auth (dev only — always set a random token). |
| `STONKS_DATA_DIR` | Data directory path, used **verbatim**. If unset/blank, falls back to OS default (`%APPDATA%\Stonks\data`, `~/Library/Application Support/Stonks/data`, `$XDG_DATA_HOME/Stonks/data` or `~/.local/share/Stonks/data`). |
| `STONKS_CLIENT_DIR` | Optional path to the built React client bundle (`client/dist`). Omit for headless API sessions. |
| `STONKS_XLSX_TARGET` | Optional override path for the uploaded bootstrap workbook (default `<dataDir>/Stonks-source.xlsx`). |
| `STONKS_BACKUP_ROOT` | Optional override for the backup anchor directory (default `~/.stonks-backups`). |

Read by the Electron launcher only (not `Stonks.Api`): `STONKS_API_BIN` (overrides sidecar binary path).

## Startup, auth, and serialization

- Bind address: `127.0.0.1` only (`LoopbackBinding.Address`).
- Readiness line on stdout: `STONKS_API_LISTENING http://127.0.0.1:<port>`.
- Auth header: `X-Stonks-Token: <token>`. Missing/wrong token returns `401 Missing or invalid API token.`.
- Only token-exempt `/api/*` route: `GET /api/health`.
- JSON serialization: raw UTF-8 (Danish `ø`/`æ`/`å` are not `\uXXXX`-escaped), null optional fields omitted (`WhenWritingNull`) except fields explicitly marked always-present (e.g. `taxEntryEvidence.firstDanishTransactionDateIso`, rubrik breakdown `value`, cloud status providers).
- Money format: DKK = integer øre string matching `^-?[0-9]+\z`; USD / decimals = decimal strings; Nationalbanken FX = DKK per **100 USD** (`usdPerHundred`). Display-only exception: `GET /api/price/*` returns JSON numbers.

## Health and stored reads

| Method | Path | Query / notes | Response |
|---|---|---|---|
| `GET` | `/api/health` | Token-exempt readiness probe | `200 { status: "ok" }` |
| `GET` | `/api/years` | Distinct tax years in `history.json` (excludes pre-arrival-only years), descending | `200 { years: number[] }` |
| `GET` | `/api/data/{key}` | `key` ∈ `history`, `grants`, `exchangeRates`, `exchangeRatesAnnual`, `exchangeRatesEur`, `foreignDepotLog`, `taxation`, `settings`, `salaryHistory` | `200` file envelope (`salaryHistory` v1 migrated to v2 on read; missing `taxation` returns defaults; missing `settings` returns fresh-install defaults; unknown key `404`) |
| `GET` | `/api/audit` | Optional `?year=YYYY`, `?impactYear=YYYY`, `?action=<exact>`, `?q=<substring>` (case-insensitive UTF-8 match) | `200 { items: [...] }` newest-first |

## Derived reads

| Method | Path | Query / notes | Response |
|---|---|---|---|
| `GET` | `/api/reconcile` | Read-only reconciliation view | `200 { unmappedRows, pendingForeignDepot, pendingFidelityItems, ignoredFidelityRows, shareBalance, pendingRewardsCount, staleRows, taxEntryEvidence }` |
| `GET` | `/api/enriched` | Optional `?trace=1` to include per-row rule trace | `200 { items, excluded? }` (`422` validation failure) |
| `GET` | `/api/totals/{year}` | Single-year totals and rubriks | `200 { year, rubrik452Dkk, rubrik454Dkk, rubrik66Dkk, rubrik496Dkk, rubrik490Dkk?, unrecoverableIrsWithholdingDkk, carriedOutLossDkk, taxableShareIncomeDkk, bIncomeDkk, totalShareTaxDkk, voluntaryPaymentDkk }` (`400`/`404`/`422`) |
| `GET` | `/api/rubrik-breakdown/{year}` | Step-by-step formula breakdown per rubrik | `200 { year, rubriks: { rubrik452, rubrik454, rubrik66, rubrik496, rubrik490 } }` (`400`/`404`/`422`) |
| `GET` | `/api/voluntary-payment/{year}` | Optional `?plannedSalesDkk=<non-negative integer øre string, ≤20 digits>` and `?now=YYYY-MM-DD` | `200 { estimatedPaymentDkk, wireAmountDkk, embeddedInterestDkk, deadlineTier, breakdown, coverage? }` (`400`/`404`/`422`) |

## What-If dry-run (always run before mutations)

`POST /api/whatif/mutation` — never writes any data file and never appends to `audit.json`.

Response: `200 { before, after, rubrikImpact, baselineUnavailable?, calculationIssues?, cascade? }`. Note `before[]` / `after[]` omit `voluntaryPaymentDkk`. Errors: `400` validation, `409` stale finding, `422` withheld-pair / pairing / coverage refusal, `500` missing `salaryHistory` year or computation error.

All 14 `op` variants:

| `op` | Required fields |
|---|---|
| `"add"` | `tx` (transaction object; `id` may be `""`) |
| `"bulkAdd"` | `txs` (non-empty array of transaction objects) |
| `"edit"` | `id` (string), `tx` (full transaction object) |
| `"delete"` | `id` (string) |
| `"editGrant"` | `name` (string), `grant` (object without `name`: `coveredBy7P: "Yes" \| "No"`, optional `year`, `coveredDkkByVestDate`, `coverageReviewedVestDates`) |
| `"grant.add"` | `grant` (same as `editGrant` plus `name`) |
| `"grant.delete"` | `name` (string) |
| `"taxation.update"` | `taxation` (`{ schemaVersion: 1, items: [...] }`) |
| `"settings.update"` | `settings` (full settings object, `schemaVersion: 1`) |
| `"salaryHistory.add"` | `entry` (v2 salary entry object without `id`) |
| `"salaryHistory.edit"` | `year` (integer), `patch` (partial salary fields) |
| `"salaryHistory.delete"` | `id` (string) |
| `"staleRow.correct"` | `txId` (string), `signatures` (non-empty string array) |
| `"withholding.pair"` | `pairings` (non-empty array of `{ withholdingId, dividendId \| null }`) |

## Mutations

Pass a clear audit `reason` wherever accepted (`?reason=...` query param or JSON body field as noted).

| Method | Path | Reason | Body / notes | Status |
|---|---|---|---|---|
| `POST` | `/api/data/history` | `?reason=` | Transaction object (`source` forced to `"manual"`, `id` generated if empty). Dedup + Arrival validation inside lock. | `201` (may include `fxRatesMissing: true`), `400`, `409`, `422` |
| `PATCH` | `/api/data/history/{id}` | `?reason=` | Full transaction object. Arrival type cannot flip; withheld-share pairs stay whole. | `200`, `400`, `404`, `422` |
| `DELETE` | `/api/data/history/{id}` | `?reason=` | Deleting a vest deletes its paired withheld-share disposal and updates coverage keys. | `204`, `404`, `422` |
| `POST` | `/api/data/history/withholding-pairings` | `?reason=` | `{ pairings: [{ withholdingId, dividendId \| null }] }` | `200 { updatedCount, items }`, `400`, `422` |
| `DELETE` | `/api/data/history` | `?reason=` | `{ confirm: "DELETE ALL TRANSACTIONS" }` — resets import flags & clears coverage keys. | `200 { cleared, fidelityReset, rewardsReset, scheduleReset }`, `400` |
| `POST` | `/api/data/grants` | `?reason=` | `{ name, coveredBy7P: "Yes" \| "No", year?, awardId?, coveredDkkByVestDate?, coverageReviewedVestDates? }` (`DividendsReinvestment` reserved) | `201`, `400`, `409`, `422` |
| `PATCH` | `/api/data/grants/{name}` | `?reason=` | Same shape (`name` comes from path; omitting `awardId` preserves existing binding; rebinding is `409`). | `200`, `400`, `404`, `409`, `422` |
| `DELETE` | `/api/data/grants/{name}` | `?reason=` | Deletes grant (`DividendsReinvestment` is `422`). | `204`, `404`, `422` |
| `POST` | `/api/data/salaryHistory` | `?reason=` | v2 salary entry (`year`, `baseMonthlyDkk` øre or `null` if `payslipYtd` set, `atpAnnualDkk`, `maBeloebAnnualDkk`, `onTopAnnualDkk`, `promotionDateIso`, `promotionBumpPct`, optional `meritIncreases`, `extraCash`, `statutoryHolidayIncluded`, `taxableBenefitsAnnualDkk`, `employerPensionAnnualDkk`, `atpContributionKind: "employee"`, `payslipYtd`, `notes`). | `201`, `400` |
| `PATCH` | `/api/data/salaryHistory/{id}` | `?reason=` | Full v2 salary entry (server keeps path `id`). | `200`, `400`, `404` |
| `DELETE` | `/api/data/salaryHistory/{id}` | `?reason=` | Removes entry by id. | `204`, `404` |
| `PATCH` | `/api/data/settings` | `?reason=` | Full settings object (`schemaVersion: 1`, `married`, `depotRegistered?`, `eoyPrices`, optional `samlevendeAtYearEnd`, `workplacePension`, `bIncomeSettlement`, `backupTargetPath`, `portfolioMode`, `danishWholeHistoryFromIso`, etc.). Optional header `X-Stonks-Settings-Baseline` (base64 UTF-8 JSON) enables `409` optimistic concurrency check. | `200`, `400`, `409` |
| `PATCH` | `/api/data/taxation` | `?reason=` | `{ schemaVersion: 1, items: [{ year, lowLimitDkk, marginalRate, carriedInLossDkk, marginalRateSource? }] }`. `year` ∈ 2000–2099, `marginalRate` ∈ `(0, 1]`. | `200`, `400` |
| `POST` | `/api/data/foreignDepotLog` | Server-built | `{ txId, reportedAt, ref? }` — append-only; marks `foreignDepotRegistered: true` on the tx (non-retroactive, `rubrikImpact: null`). | `201`, `400` |
| `POST` | `/api/stale-rows/correct` | Body `reason?` | `{ txId, signatures: [...], reason? }` — re-derives corrected values from raw export row and vest schedule. | `200 { transaction, retiredTxIds, appliedSignatures, rubrikImpact }`, `400`, `409`, `422` |
| `POST` | `/api/stale-rows/dismiss` | Body `reason?` | `{ signature, txId, storedValue, reason? }` | `201` (new) / `200` (existing), `400` |
| `POST` | `/api/stale-rows/undismiss` | Body `reason?` | `{ signature, txId, storedValue, reason? }` | `200 { removed }`, `400` |
| `GET` | `/api/vest-schedule` | Optional `?now=YYYY-MM-DD` | Outstanding pending schedule rows with `due` flag. | `200 { todayIso, items }`, `400` |
| `GET` | `/api/vest-schedule/due` | Optional `?now=YYYY-MM-DD` | Due unbooked schedule rows only. | `200 { todayIso, items }`, `400` |
| `POST` | `/api/vest-schedule/{id}/confirm` | Body `reason?` | `{ dateIso, nShares, sharePriceUsd, grantName, reason? }` | `201 { tx, entry, rubrikImpact, fxRatesMissing? }`, `400`, `404`, `409` |
| `POST` | `/api/vest-schedule/{id}/dismiss` | Body `reason?` | `{ reason? }` (empty body allowed) | `200 { entry }`, `400`, `404`, `409` |
| `GET` | `/api/data/reset/preview` | Read-only | Per-scope record counts. | `200 { scopes: [{ id, records }] }` |
| `POST` | `/api/data/reset` | `?reason=` | `{ confirm: "DELETE MY DATA", scopes: [...] }`. Scopes: `transactions`, `vestSchedule`, `grants`, `salaryHistory`, `portfolio`, `importFiles`, `foreignDepot`, `exchangeRates`, `taxSettings`. | `200 { scopes, removed, importFlagsReset }`, `400` |

## Imports and bootstrap

Always preview before committing.

| Method | Path | Body | Response / notes |
|---|---|---|---|
| `POST` | `/api/import/fidelity/preview` | `{ csv: "<string>" }` | `200 { newItems, duplicateItems, unmappedItems, ignoredItems, parseErrors, warnings }` |
| `POST` | `/api/import/fidelity/commit` | `{ newItems, ignoredItems?, reason? }` | `200 { insertedCount, rubrikImpact, fxRefresh?, warnings? }`. Triggers post-arrival FX refresh. Rejects `Arrival` rows (`400`) and validation errors (`422`). |
| `POST` | `/api/import/rewards/preview` | `{ base64: "<base64 xlsx>" }` | `200 { newItems, duplicateItems, evidenceUpdates, unmappedItems, warnings, discoveredGrants, vestSchedule, parseErrors, parseErrorRowCount, suppressedParseErrorCount }` |
| `POST` | `/api/import/rewards/commit` | `{ newItems, vestScheduleRows?, evidenceUpdates?, reason? }` | `200 { insertedCount, evidenceUpdatedCount, vestScheduleRecordedCount, rubrikImpact, fxRefresh? }`. Triggers post-arrival FX refresh. `withheldSale` is validated against the row (`400`). |
| `POST` | `/api/bootstrap/xlsx` | Raw XLSX binary (max 10 MiB; `Content-Type`: `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`, `application/octet-stream`, or `application/zip`). Optional `?force=true\|false`. | `200 { ok: true, summary }`. `409` if `history.json` exists and `force != true`. Reason is server-built. |
| `POST` | `/api/import/saxo/preview` | `{ portfolioId, csv }` or `{ portfolioId, xlsxBase64 }` | Requires `settings.portfolioMode === true` (`403 PORTFOLIO_MODE_DISABLED`). |
| `POST` | `/api/import/saxo/commit` | `{ portfolioId, newItems, reason? }` | `200 { insertedCount, rubrikImpact: {} }`. |
| `POST` | `/api/import/nordnet/preview` | `{ portfolioId, csv }` | Requires `settings.portfolioMode === true`. |
| `POST` | `/api/import/nordnet/commit` | `{ portfolioId, newItems, reason? }` | `200 { insertedCount, rubrikImpact: {} }`. |

## FX, backup, and restore

| Method | Path | Headers / body | Response / notes |
|---|---|---|---|
| `POST` | `/api/fetch-fx` | Empty body or `{ includeDateIso?: "YYYY-MM-DD" }` | `200 { ok, addedDaily, updatedDaily, addedAnnual, updatedAnnual, addedEur, updatedEur, totalDaily, totalAnnual, totalEur, warnings, dailySha256, rejections, candidatesInspected, includeDateCovered? }`; `400 INVALID_FX_DATE`; `422 FX_TRIPWIRE_REJECTED` (nothing written); `502 FX_REFRESH_FAILED`. |
| `POST` | `/api/backup` | `{ includeXlsx?: boolean }` (optional; C# backup bundles JSON data files only); header `X-Backup-Passphrase` required if a passphrase is set (non-ASCII: percent-encode UTF-8 and send `X-Passphrase-Encoding: percent-utf8`) | `200 { ok, filename, bytes, sha256, encrypted, lastBackupAt }`; `400 BACKUP_TARGET_OUTSIDE_ANCHOR` / `MALFORMED_PASSPHRASE_ENCODING` / `PASSPHRASE_REQUIRED` / `PASSPHRASE_MISMATCH`. Writes under `STONKS_BACKUP_ROOT` (default `~/.stonks-backups`). |
| `POST` | `/api/restore` | Raw zip/zip.enc body (`Content-Type: application/octet-stream`); headers `X-Restore-Encrypted: true` (if encrypted), `X-Restore-Passphrase` (same `X-Passphrase-Encoding` rule), `X-Restore-Confirm` (**percent-encoded UTF-8** phrase when overwriting existing `history.json`) | `200 { ok, restoredFiles, restoredYears }`; `400` malformed/encoding/confirm/decrypt error. |
| `POST` | `/api/settings/backup-passphrase` | `{ passphrase }` | `200 { ok: true }` |
| `DELETE` | `/api/settings/backup-passphrase` | `{ confirm: "CLEAR BACKUP PASSPHRASE" }` | `200 { ok: true }`, `400`, `409 NOT_CONFIGURED` |

## Display-only market and price reads

Never used for Rubrik 490 (which reads `settings.eoyPrices` only). Returns JSON numbers.

| Method | Path | Query |
|---|---|---|
| `GET` | `/api/price/msft` | — (`200 { priceUsd, prevCloseUsd, asOf }`, `503` unavailable) |
| `GET` | `/api/price/history` | `ticker=MSFT` (required), optional `days` (`7`–`90`, default `30`) |
| `GET` | `/api/price/msft/historical` | `date=YYYY-MM-DD` (required), optional `selection=on-or-after\|on-or-before` |
| `GET` | `/api/market/msft/insider-transactions` | Optional `refresh=true\|false` |

## Portfolio mode routes

Every route returns `403 PORTFOLIO_MODE_DISABLED` unless `settings.portfolioMode === true`. Mutations append an audit entry with `rubrikImpact: {}`; deletes refuse if referenced (`409`).

- `GET` / `POST` / `PATCH` / `DELETE` `/api/portfolio/portfolios` (`DELETE` body `{ id }`)
- `GET` / `POST` / `PATCH` / `DELETE` `/api/portfolio/instruments` (`DELETE` body `{ isin }`)
- `GET` / `POST` / `PATCH` / `DELETE` `/api/portfolio/transactions` (`DELETE` body `{ id }`)
- `GET` / `POST` / `PATCH` / `DELETE` `/api/portfolio/prices` (`DELETE` body `{ isin, dateIso }`)
- `GET` `/api/portfolio/analytics` (optional `?portfolioId=`, `?now=YYYY-MM-DD`, `?includeFidelity=true\|false`)
- `GET` `/api/portfolio/tax-contribution/{year}`
- `GET` `/api/portfolio/display-history` (optional `?portfolioId=`, `?includeFidelity=true\|false`)
- `POST` `/api/portfolio/display-history` (`{ includeFidelity?: boolean }`; rate-limited to once/minute → `429`)

## Cloud sync stubs

- `GET /api/cloud/status` → `200 { ok: true, providers: { onedrive: null, gdrive: null } }`
- `POST /api/cloud/connect/{provider}`, `POST /api/cloud/disconnect/{provider}`, `POST /api/cloud/backup/{provider}`, `POST /api/cloud/restore/{provider}`, `GET /api/cloud/list/{provider}` → `501 CLOUD_SYNC_DISABLED`

## Exact confirmation phrases (never auto-fill without user approval)

| Endpoint | Where | Exact phrase |
|---|---|---|
| `DELETE /api/data/history` | JSON body `confirm` | `DELETE ALL TRANSACTIONS` |
| `POST /api/data/reset` | JSON body `confirm` | `DELETE MY DATA` |
| `POST /api/restore` (when `history.json` exists) | Header `X-Restore-Confirm` (percent-encoded UTF-8) | `RESTORE FROM BACKUP — OVERWRITE EXISTING DATA` |
| `DELETE /api/settings/backup-passphrase` | JSON body `confirm` | `CLEAR BACKUP PASSPHRASE` |
