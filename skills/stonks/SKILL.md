---
name: stonks
description: Safely locate, launch, query, preview, and update a local Stonks Danish tax-tracker installation via its bundled C# Stonks.Api loopback sidecar. Use when asked to inspect Stonks tax totals, rubriks, voluntary payment estimates, reconcile status, audit history, run What-If previews, import Fidelity/Rewards/Saxo/Nordnet files, refresh Nationalbanken FX rates, create backups, or make validated mutations against a Stonks data directory on Windows, macOS, or Linux.
---

# Stonks Local API

Stonks is a local Danish tax tracker backed by the self-contained C# ASP.NET Core host `Stonks.Api`. This skill works on any machine with the Stonks desktop app installed (or a source checkout) without needing Node or a dev server.

Read [references/api.md](references/api.md) for the full endpoint cheat sheet, environment variables, `POST /api/whatif/mutation` `op` variants, and confirmation phrases.

## 1. Mandatory safety and privacy rules

Follow all of these rules on every session:

1. **Close the Stonks desktop app first** before targeting the live data directory. Electron spawns its own `Stonks.Api` child process; running a second `Stonks.Api` against the same `data/` directory risks concurrent writes.
   - macOS/Linux check: `pgrep -fl "Stonks(\.Api)?($| )"` (confirm no Stonks Electron app or `Stonks.Api` is running against the target data dir).
   - Windows PowerShell check: `Get-Process -Name Stonks, Stonks.Api -ErrorAction SilentlyContinue`.
   - To inspect safely while testing scripts or imports, copy the data dir to a temp folder and pass it via `STONKS_DATA_DIR`.
2. **Never edit `data/*.json` or `audit.json` directly.** Always call `/api/*`. The host performs schema validation, crash-consistent multi-file writes, and append-only `audit.json` entries.
3. **Always dry-run mutations first.** Call `POST /api/whatif/mutation` before any retroactive mutation (transactions, grants, §7P coverage, salary history, settings, taxation, stale-row corrections, withholding pairings), show the user the before/after rubrik deltas (and check `/api/voluntary-payment/{year}` after or explain expected payment impact), and get explicit confirmation before committing. For Fidelity/Rewards/Saxo/Nordnet imports, always run `.../preview` first and confirm the buckets with the user before `.../commit`.
4. **Never auto-fill destructive confirmation phrases.** Operations that wipe or overwrite data (`DELETE /api/data/history`, `POST /api/data/reset`, `POST /api/restore`, `DELETE /api/settings/backup-passphrase`) require explicit user approval for that exact action.
5. **Always pass an audit `reason`.** Describe why the change was made (and who confirmed it). Note whether the endpoint reads `?reason=...` on the query string or `reason` in the JSON body (see [references/api.md](references/api.md)).
6. **Respect money, FX, and date units.**
   - DKK amounts in calc and persistence APIs are **integer øre strings** matching `^-?[0-9]+\z` (`100` øre = `1.00 DKK`, e.g. `"12345"` = `123.45 DKK`). Never pass JSON numbers for DKK or USD calc fields.
   - USD and decimal amounts are decimal strings (e.g. `"412.50"`).
   - Nationalbanken FX rates are quoted as **DKK per 100 USD** (`usdPerHundred`). Divide every FX product by `100` (e.g. `usd * usdPerHundred` yields øre directly because `100 øre/DKK ÷ 100 USD = 1`).
   - §7P vest cost basis is exact `0` øre. Preserve RSU vest dates verbatim; §423 ESPP Q4 purchase dates (Dec 29–31) shift to Jan 1 of year N+1. Use `Europe/Copenhagen` for Danish-law deadlines (Dec 31, July 1).
   - Display-only exception: `GET /api/price/*` returns JSON numbers for display quotes only and never feeds Rubrik 490.
7. **Keep all tax data private and local.** Real exports (PDF, CSV, XLSX), `data/*.json`, `audit.json`, and computed figures must stay on the machine. Never upload them to non-loopback URLs, never commit them to git, and never paste real personal figures or the per-session `STONKS_API_TOKEN` into logs, issues, PRs, or external tools.

## 2. Locate `Stonks.Api` and the data directory

### `Stonks.Api` binary

| Environment | Typical path |
|---|---|
| macOS desktop app | `/Applications/Stonks.app/Contents/Resources/sidecar/Stonks.Api` (or `~/Applications/Stonks.app/Contents/Resources/sidecar/Stonks.Api`) |
| Windows desktop app (NSIS) | `%LOCALAPPDATA%\Programs\Stonks\resources\sidecar\Stonks.Api.exe` (or `C:\Program Files\Stonks\resources\sidecar\Stonks.Api.exe`) |
| Linux desktop app (AppImage) | Extract once with `./Stonks-<v>-linux-x64.AppImage --appimage-extract` → `squashfs-root/resources/sidecar/Stonks.Api`, or read from `/tmp/.mount_Stonks*/resources/sidecar/Stonks.Api` while mounted |
| Source checkout (published) | `<repo>/dotnet/publish/Stonks.Api[.exe]` or `<repo>/desktop/sidecar/<rid>/Stonks.Api[.exe]` (`osx-arm64`, `osx-x64`, `win-x64`, `linux-x64`) |
| Source checkout (run from source) | `dotnet run --project dotnet/src/Stonks.Api/Stonks.Api.csproj --no-launch-profile` |

`STONKS_API_BIN` is an override read by the Electron launcher only — `Stonks.Api` itself does not read it.

### Default data directory

`Stonks.Api` resolves the data directory in this order:

1. `STONKS_DATA_DIR` environment variable, used **verbatim** (the host does not append `data`).
2. OS default (same path Electron writes to):
   - Windows: `%APPDATA%\Stonks\data`
   - macOS: `~/Library/Application Support/Stonks/data`
   - Linux: `$XDG_DATA_HOME/Stonks/data` (or `~/.local/share/Stonks/data` when unset/blank)

`Stonks.Api` binds loopback only (`127.0.0.1`), uses port `0` for an ephemeral free port, and prints `STONKS_API_LISTENING http://127.0.0.1:<port>` on stdout once ready. It enforces `X-Stonks-Token` on every `/api/*` route except `GET /api/health` whenever `STONKS_API_TOKEN` is non-empty. `STONKS_CLIENT_DIR` is optional; omit it for headless API sessions.

## 3. Launch, call, and stop cleanly

Always generate a fresh random token per session, pass it via environment variable (never argv), send it in `X-Stonks-Token`, and stop the process when finished.

### macOS / Linux (bash or zsh)

```bash
BIN="/Applications/Stonks.app/Contents/Resources/sidecar/Stonks.Api"
# Optional: override data dir (e.g. a temp copy for safe testing)
# export STONKS_DATA_DIR="/path/to/data"

TOKEN="$(openssl rand -hex 32)"
LOG="$(mktemp)"
STONKS_API_PORT=0 STONKS_API_TOKEN="$TOKEN" "$BIN" >"$LOG" 2>&1 &
API_PID=$!

cleanup() {
  kill "$API_PID" 2>/dev/null || true
  wait "$API_PID" 2>/dev/null || true
  rm -f "$LOG"
}
trap cleanup EXIT

BASE_URL=""
for _ in $(seq 1 50); do
  LINE="$(grep -m1 '^STONKS_API_LISTENING ' "$LOG" || true)"
  if [ -n "$LINE" ]; then
    BASE_URL="${LINE#STONKS_API_LISTENING }"
    break
  fi
  if ! kill -0 "$API_PID" 2>/dev/null; then
    echo "Stonks.Api exited early; check $LOG" >&2
    exit 1
  fi
  sleep 0.2
done
[ -n "$BASE_URL" ] || { echo "Timed out waiting for STONKS_API_LISTENING" >&2; exit 1; }

curl -fsS "$BASE_URL/api/health"
curl -fsS -H "X-Stonks-Token: $TOKEN" "$BASE_URL/api/years"
```

When using `curl`, pass `-H "X-Stonks-Token: $TOKEN"` (avoid echoing `$TOKEN` into output). To run commands across multiple shell invocations, keep the process PID, `BASE_URL`, and token in an owner-only (`chmod 600`) temp file outside any git repo, and delete it after stopping `API_PID`.

### Windows (PowerShell)

```powershell
$Bin = "$env:LOCALAPPDATA\Programs\Stonks\resources\sidecar\Stonks.Api.exe"
$Bytes = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Fill($Bytes)
$Token = -join ($Bytes | ForEach-Object { $_.ToString("x2") })

$Psi = [System.Diagnostics.ProcessStartInfo]::new($Bin)
$Psi.UseShellExecute = $false
$Psi.RedirectStandardOutput = $true
$Psi.RedirectStandardError = $true
$Psi.Environment["STONKS_API_PORT"] = "0"
$Psi.Environment["STONKS_API_TOKEN"] = $Token
# Optional override:
# $Psi.Environment["STONKS_DATA_DIR"] = "C:\path\to\data"

$Proc = [System.Diagnostics.Process]::Start($Psi)
try {
    $BaseUrl = $null
    $Deadline = (Get-Date).AddSeconds(20)
    while ((Get-Date) -lt $Deadline -and -not $Proc.HasExited) {
        $Line = $Proc.StandardOutput.ReadLine()
        if ($null -ne $Line -and $Line.StartsWith("STONKS_API_LISTENING ")) {
            $BaseUrl = $Line.Substring("STONKS_API_LISTENING ".Length).Trim()
            break
        }
    }
    if (-not $BaseUrl) { throw "Timed out waiting for STONKS_API_LISTENING" }

    $Headers = @{ "X-Stonks-Token" = $Token }
    Invoke-RestMethod "$BaseUrl/api/health"
    Invoke-RestMethod "$BaseUrl/api/years" -Headers $Headers
}
finally {
    if ($Proc -and -not $Proc.HasExited) {
        $Proc.Kill()
        $Proc.WaitForExit()
    }
}
```

## 4. Standard workflow

1. Confirm the Electron Stonks desktop app (and any other `Stonks.Api` instance) is closed.
2. Launch `Stonks.Api` with `STONKS_API_PORT=0` and a random `STONKS_API_TOKEN`; wait for `STONKS_API_LISTENING` and `GET /api/health` → `{"status":"ok"}`.
3. Inspect current state (read-only):
   - `GET /api/years`, `GET /api/data/settings`, `GET /api/data/grants`, `GET /api/data/history`, `GET /api/data/salaryHistory`, `GET /api/data/taxation`.
   - `GET /api/reconcile` (pending imports, unmapped rows, share balance, stale-row findings, tax-entry evidence).
   - `GET /api/totals/{year}`, `GET /api/rubrik-breakdown/{year}`, `GET /api/voluntary-payment/{year}`.
4. For any change, preview first:
   - Data/settings/grant/salary/taxation/stale-row/pairing edit → `POST /api/whatif/mutation`.
   - Broker import → `POST /api/import/fidelity/preview` or `POST /api/import/rewards/preview` (or Saxo/Nordnet preview when portfolio mode is enabled).
   - Data reset → `GET /api/data/reset/preview`.
5. Present the exact before/after deltas (in DKK formatted cleanly from øre strings, plus affected years and any `warnings` or `calculationIssues`) and get user confirmation.
6. Commit via the matching write endpoint with an explicit audit `reason`.
7. Verify post-commit state by re-reading `GET /api/totals/{year}`, `GET /api/reconcile`, and `GET /api/audit` (confirming one new audit entry with the expected action and reason).
8. Stop the `Stonks.Api` process and delete any temp token/log files.

## 5. Common gotchas

- **Backups are anchored.** `POST /api/backup` writes only inside `STONKS_BACKUP_ROOT` (default `~/.stonks-backups`) or a relative/contained `settings.backupTargetPath`; paths outside return `400 BACKUP_TARGET_OUTSIDE_ANCHOR`.
- **Restore header encoding.** `POST /api/restore` requires `X-Restore-Confirm` to be **percent-encoded UTF-8** when overwriting existing data (the phrase contains an em dash `—`; raw non-ASCII bytes fail with `400 MALFORMED_CONFIRM_PHRASE_ENCODING`).
- **Automatic FX refresh after import.** `POST /api/import/fidelity/commit` and `POST /api/import/rewards/commit` automatically refresh Nationalbanken FX rates for post-arrival inserted dates and include an `fxRefresh` field. Check `fxRefresh.ok` — a `>3%` jump triggers the tampering tripwire (`reason: "rejected"`) and leaves rates unchanged.
- **Explicit FX refresh errors.** `POST /api/fetch-fx` returns `422 FX_TRIPWIRE_REJECTED` (nothing written, `data.fx-refresh-rejected` audited) or `502 FX_REFRESH_FAILED` (network/StatBank error, nothing written).
- **Portfolio mode is opt-in.** All `/api/portfolio/*` and `/api/import/{saxo,nordnet}/*` routes return `403 PORTFOLIO_MODE_DISABLED` unless `settings.portfolioMode` is `true`.
- **Cloud sync is disabled.** `/api/cloud/status` returns null providers; other `/api/cloud/*` routes return `501 CLOUD_SYNC_DISABLED`. Use local `POST /api/backup` and `POST /api/restore`.
- **Protected edits return 409 or 422.** Editing or deleting a vest and its withheld-share disposal must stay whole (`422`); duplicate transactions or already-resolved vest schedule rows return `409`; reserved grant name `DividendsReinvestment` returns `422`; `POST /api/data/grants` and `PATCH /api/data/grants/{name}` refuse conflicting `awardId` bindings (`409`).
- **Do not rely on `GET /api/data/exchangeRatesEur` filename assumptions.** The read route serves `exchangeRatesEur.json` on disk. Use the API route rather than reading files directly.
