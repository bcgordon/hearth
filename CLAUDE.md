# Hearth — project notes

Hearth is a family budget web app, a single file (`index.html`, vanilla JS/HTML/CSS) served by
GitHub Pages at **hearth.stillwater.place** (CNAME → `bcgordon.github.io`). Data lives in
Supabase (project **Home Finance**, table `households`, one JSON `data` record per household).
**Look (v4.4.0): Typewriter**, after myStereo's favourite view: cream paper cards on a pale mint page with Hermes-mint keycaps, band and tab bar (light, mint
sampled from a Hermes typewriter: #a0d8c8 / #b8f0df / #88c0b0), blue ink,
Deep Teal (dark), American Typewriter (on every household device; Courier Prime fallback), a seafoam
band with a chrome strip on each header, cream keycaps for main actions, flat thin-ruled surfaces.
Only Light / Dark / Match phone (`hft_mode`). Icon: teal fireplace with mint flame and piggy bank
(BC's artwork, full-bleed): `apple-touch-icon.png` (180), `hf-icon.png` (512), favicon inline; `hearth-mark.png` = the fireplace cut out (transparent), used
for the Dashboard tab and the sidebar logo. The skin is the `TYPEWRITER SKIN` block at the end of
the `<style>`; colours are the existing tokens (`--coral` = red ink, `--sky` = seafoam ink, etc.).

This repo is **public**. Never commit household data, codes, balances, income figures or keys
beyond the publishable Supabase key already in `index.html`.

## Version
Live: **v4.14.0** (Dec 22, 2026: Change code, and a Not saved message). Bump patch/minor from here unless BC names a version.

## Standing rules
1. **Propose or mock before building.** Build only after BC says **"build it and ship it"**.
   Mock with Hearth's real data where possible (a working prototype on the side branch is fine).
2. **Ship = merge to `main`.** Pages builds from `main`. Work on the session's side branch, then
   fast-forward `main` on "build it and ship it". No PRs needed for Hearth unless BC asks.
3. **Bump the version on every app push, in two places that must match:** `APP_VERSION` in
   `index.html` and `version.txt`. The app compares them to show "Update ready · Reload".
4. **Syntax-check before shipping:** extract the inline `<script>` and run `new Function(code)`.
5. **After pushing, confirm the deploy** (if the Pages *deploy* step fails or sits queued, push a
   small new commit rather than waiting on a re-run; seen on Nov 25, 2026 during a GitHub Actions/Pages incident; a stuck re-run never left the queue): a Pages run for the new commit finished successfully,
   and the live `version.txt` and `APP_VERSION` show the new version. If no build fires,
   a trivial re-commit forces one. If HTTPS breaks (GitHub cert), re-save the custom domain in
   Settings → Pages.
6. **Castle of cards.** Projection, CC-cycle and register code is fragile: change it phase by phase,
   compare the forecast before/after on a copy of the real data, and report what moved.
7. **Supabase:** Claude can read it directly (connector). Reads are fine; **writes to the record
   need BC's OK first**, and should be narrow (one entry/key), guarded, and verified after.
8. Test changes in Playwright against a copy of the record with Supabase writes blocked
   (`page.route` aborting non-GET requests).

## Data model (`record`)
- `entries` keyed by quarter (`2026_Q4`): `{id, ts, amt, cat, type, payMethod, note, pending?,
  fundCoverage?, fundBillId?}`. `payMethod`: `cc`, `checking`, `income`, `credit` (negative amt).
- `bills`: **every** scheduled bill, paycheck and savings transfer (v4.6.3: `DEFAULT_BILLS` in code is empty;
  the old defaults were copied into `record.bills` with their `hc_*` ids, which also sit in `deletedBills`).
  Fields: `freq` (monthly/weekly/biweekly/quarterly/annual/once), `type` (in/out/save),
  `paidBy`, `day`, `startDate` (weekly/biweekly), `startMonth/Year`, `endMonth/Year`,
  `isFundTransfer`, `eom`, `cat` (report category, optional; guessed from the name if absent).
- Per-occurrence stores (easy to confuse): `billOverrides` (`bill_override_{id}_{y}_{m}_{d}` →
  amount or `'skip'`), `ccOverrides` (`cc_override_{y}_{m}`, a complete payment amount),
  `fundCovers` (`fund_cover_{id}_{y}_{m}_{d}`), `dismissedEvents` (`{y}-{m}-{d}-{Name_With_Underscores}`,
  month 0-indexed: the "skip" on upcoming events). `billPending`.
- `config`: `ccCycleStart/End`, `budget`, `names`, `everydayTarget` (code default is a generic 3000),
  `may6Payment` (the one-off May 2026 card payment). `fundTargets[id]` = each sinking fund's target. `budgets`: quarterly category overrides.
- `monthBudgets['YYYY-MM'][category]` = a one-month monthly amount (e.g. December gifts). The
  month's everyday target rises by the difference (`monthTarget`), and so does the CC forecast
  estimate for the cycle that closes in that month. `watchDone[key]` = ts (watch list).

## How the numbers are defined (keep these consistent)
- **Everyday spending** = card entries (cc + credits), not fund-covered, not checking/income.
  Target **$3,500/month** by default (`PACE_TARGET`, editable on the Budget tab, stored in
  `config.everydayTarget`, applied by `applyEverydayTarget()`); the forecast uses the same figure.
- **Weekly** (`renderWeekly`, v4.7.0): Monday–Sunday, three groups (`WEEK_GROUPS`): **Groceries**,
  **Eating out** (Meals + Coffee & treats), **Fun & shopping** (Shopping, Entertainment, Wine & spirits,
  Personal & gifts). Each group's weekly amount = its categories' monthly budgets for the week's month
  × 12 ÷ 52 (or `config.weeklyBudgets[id]` if ever set; BC chose to keep Groceries tied to its $875/month).
  **One-week catch-up**: this week = weekly amount + (last week's amount − last week's spending), floor 0.
  A week belongs to the month its **Sunday** falls in (`_weekMonth`). Medical, Pets, Gas & transit and the
  subscription categories are "watched by the month" (`WEEK_MONTHLY`), shown month-to-date on the card.
  The old catch-up helpers (`_weekTarget`) remain for nothing else; prefer `_weekTotals`.
  **v4.9.0 (BC: "On track" must mean on track):** the headline week, its pill, the day bars, the Today line, the
  Weeks-in-month tiles and the sidebar's This week all use `_weekTotals` = **all everyday spending** (everything
  that isn't a bill, `_everydayBetween`), weekly amount `_weekBase` = the week's month `monthTarget` × 12 ÷ 52,
  same one-week catch-up. The three groups (`_weekGroupTotals`) and "watched by the month" stay underneath as a
  closer look; they sum below the headline on purpose (gas, pets, medical, subscriptions, cushion).
  **v4.10.0: the catch-up compounds through the month** (`_monthWeeksBefore`): a week's carry = Σ(base − spent) over
  every earlier week of the same month (headline and groups); each month starts fresh. `_monthLedger(y,m)` = that
  month's weeks' bases vs spent. When last month finished under, the This week card offers **Move to savings**
  (`openLeftoverMove`: one-time `type:'save'` checking bill `leftover_<YYYY-MM>_<ts>` dated today + raises
  `record.funds[fund].bal`) or **Keep in checking**; `record.monthLeftover['YYYY-MM'] = {moved, fund, billId, ts}` or
  `{kept:true}`; `undoLeftover` reverses a move. BC (Dec 4): no floor on a zeroed-out week for now; soften later if needed.
  **v4.10.2:** `_weekBase` and `_groupBase` are built **day by day** (each day = its month's target or category budget ÷ days
  in that month), so spending exactly the weekly amount = exactly each calendar month's target. Card order: total → left for
  the week + Today (`#wk-sentence`) → day bars → `#wk-action` (only the Move-to-savings prompt) → **What's counted** pill
  (`wkDetailToggle`, `hft_wk_detail`; `#wk-detail`: this week's spend by group and by every other category, how the amount is
  set, last month's result). BC: no standing red "plan short" warnings on the card (tried and dropped).
  **v4.10.3:** in a week that straddles two months, `#wk-sentence` adds "Includes Mon Nov 30 ($29), before December
  started…" (days of the week outside its month, up to today), so the week squares with the calendar-month card.
- **Budget colours** (`_paceStatus`): red only when more than $1 past the budget; met or within $1
  is amber ("At budget"); otherwise green, or amber when ahead of pace.
- **Dashboard pacing** and **Budget tab**: calendar month. Card bills are separate from the $3,500.
  Category budgets sum below $3,500 on purpose; the gap is the **cushion** row.
- **Budget tab**: monthly summary (calendar month), **Your monthly plan** (income − everyday target −
  card bills − checking bills − savings = planned to keep; this month and the next two), and
  **Everyday budgets** (budget, so far, 3-month average, flag when the average is >20% over;
  edit sheet: From now on → `budgets` (quarterly ×3) or This month only → `monthBudgets`).
- **iPad sidebar** (`renderSidebarGlance`): + Add expense keycap, plain nav, and At a glance cards
  (this week, this month, planned to keep, checking now + lowest ahead, card cycle + next payment,
  statements vs Hearth, watch list), all from the same functions as the dashboard; each opens its screen.
  iPad is for detailed review; iPhone for entries and quick checks.
- **Card cycle**: Capital One's cycle is the **25th–24th**, paid on the 19th. `CC_CYCLE_DAY = 25`;
  `refreshCCCycle()` rolls it automatically (no manual dates in Settings any more). The Balance tab
  card check, the History → Card cycle view and the forecast all use it.
- **History**: Register (calendar month, newest first, filters, pending toggles, Mark all posted,
  search across all months), Card cycle (each cycle vs the statement amount in `ccOverrides`),
  Reports (P&L folded in as tap-to-expand Income/Expenses). Quarter/Month/CC Cycle/P&L views retired.
- **Reconciling** (`renderCycles`, `cycleGap`): running total = Σ(statement − Hearth total) over closed
  cycles, minus explained amounts (manual `ccRecon[key].explained`, plus card payments made from
  checking, auto via bill category "Card payment"), minus `ccRecon.baseline.amt` ("Start fresh").
  `ccRecon['{payYear}_{payMonth}'] = {note, explained, ts}`. Reconciling never changes amounts or the forecast.
- **CC payment forecast** (`forecastCCPayment`): override wins → closed cycle uses actual →
  open/future cycle uses max(actual so far + bills still to post, $3,500 + scheduled card bills).
- **Reports** (`reportFigures`): income = paychecks + logged income (not fund draws);
  expenses = card spending incl. fund-covered + card bills + checking bills; **not** expenses:
  sinking-fund transfers, card payments, **allowances** (BC's call: transfers). Taxes stay in.
  v4.8.0 (`renderReportsView`): money out is shown as expenses + **allowances** (personal accounts) +
  **into savings**, stacked; **Change in checking** = income + drawn from funds − all three (the change over
  the period, never a balance); **Saved** = into savings − drawn from funds + change in checking. Display only:
  no records change.
- Bills respect `billOverrides` skips/amounts and `dismissedEvents` everywhere new code sums them
  (see `_paceBillsByDay`). Monthly `eom` bills fall on the last day of the month.

## Known open items
- Next (v4.4.x) to do: Settings day pickers (statement close / autopay) are display-only — wire them
  carefully (cycle code); tidy older screens (Balance, Funds, Bills).
- v4.6.0 (from Monarch / Rocket Money): **merchant memory** on Add (`merchantMemory`, the latest entry
  per note fills category/type/pay); **Subscriptions** screen (`renderSubscriptions`: scheduled bills in
  the two subscription categories + logged merchants charged 2+ times lately; price flags; hides
  merchants marked Done on the watch list); **calendar** on Balance (`renderCalendar`, from
  `buildProjection`); **Goals** on Budget (`record.goals`, `{id,name,kind:save|payoff,target,start,current,monthly}`;
  the Emergency goal always reads the fund balance). Still queued: safe to spend.
- v4.6.1: merchant suggestions are grouped by vendor (`merchantGroups`): case/punctuation/"&" ignored,
  a name that starts another absorbs it, one-letter typos join, and `record.merchantAliases`
  (`{variant: name}`) joins the rest by hand. Entries' notes are never rewritten.
- v4.6.2: **hide the iPad sidebar** (« in the logo row, » tab to reopen; `body.sb-hidden`, `hft_sb_hidden`).
  **Demo mode** (`enterDemo`/`exitDemo`, Settings › Show someone, and "See a demo" on the lock screen):
  `buildDemoRecord()` makes a made-up household from today's date; while `demoMode` is on, `cloudGet`/`cloudSet`
  only touch `demoRecord` in memory and `callSheetsSync` does nothing. Any new code that writes anywhere
  must respect `demoMode` too. Add tiles and the dashboard's budget labels now count `monthBudgets`.
- v4.6.3: no household figures in the code. Bills, paychecks, fund targets, the everyday target and the
  May 2026 payment live in the record; new code must read them from there, never hard-code amounts.
  (Older commits in git history still contain the old figures.)
- v4.6.4: **Version history** (Settings › Account; `VERSION_HISTORY` array, newest first, plain words, no
  figures). **Add a line for every release.** **Text size** (Settings; `hft_text` std/lg/xl → CSS `--tz`
  1/1.1/1.2 applied as `zoom` on `.screen` and the sidebar's children; default Larger). The iPad/desktop
  sidebar is `position: fixed` (sticky never worked: `#app` has `overflow-x:hidden`); `#ipad-content`
  gets `margin-left: 300px` while the sidebar shows. `Runaway Anchor` is a bill category.
- v4.6.5: the Balance calendar shows card bills (💳 next to the date; "On the card" list when a day is
  tapped) for reference only. `buildProjection` still excludes `paidBy: 'cc'` bills on purpose: they're
  inside the card payment on the 19th, so they never change a day's checking total or balance bar.
- v4.6.6: **Calm** (`openCalm`/`closeCalm`, `#calm`): Deep Teal full screen, `calm-hearth.png` (the 640px
  fireplace with the flame dimmed) + `calm-flame.png` (the flame cut out, animated: flicker + sway),
  a glow over the logs, a halo and the words "breathe in / breathe out" on a 10 s cycle (5 in, 5 out),
  "I'm calm now" lower right. Opened from the dashboard (under the quote) and the iPad sidebar.
- v4.6.7 Calm: the **flame** wrapper breathes (smaller on the 5 s breathe in, bigger on the breathe out);
  the **piggy** (`calm-piggy.png`, cut out of `calm-hearth.png`) swells and glows on the breathe in, with
  breath clouds (`.calm-puff`) drawn into its snout on the in and puffed out on the out. **Sound** (Web Audio,
  no files): crackle + brown-noise hum, 🔈 toggle (`hft_calm_sound`); no breath chimes (BC: visual cue only);
  three soft chimes only when a **timer** (∞/1/3/5 min) ends. **Toss a worry**: typed text flies into the fire
  and burns with a flare, whoosh and sparks; nothing saved. Screen **wake lock** while Calm is open. No
  floating embers except the sparks while a worry burns.
- v4.6.8: History → Register amounts: card entries and card bills in `--ccblue` (light #1659c7, dark #9cc4ff),
  checking in `--coral` red, income green, transfers seafoam, upcoming grey.
- v4.6.9: `onActualBalanceInput` saves once (Enter blurs the field; blur saves) and **awaits `cloudSet` before
  `refreshBalance()`** re-reads the record. Before, the re-read beat the save, put the old balance back in the
  box, and blur then saved the old number. Rule for new code: never `cloudGet` right after an un-awaited
  `cloudSet`. `renderDangerAlerts` groups by day (lowest balance that day).
- v4.8.1: **delete a bill** from its Edit sheet (`#bf-delete`) or the ✕, confirmed with `hConfirm()` (an on-screen
  sheet; don't use `confirm()`/`alert()` for anything important, the home-screen app can swallow them). The bill
  editor already has Starting/Ending months (`bf-start-*`, `bf-end-*`): end a bill that stopped, delete one that
  never happened. **Register**: upcoming card bills get a "charged early?" chip → `billPending` (counted as
  pending on the Balance card check); `regUpcomingOpen` keeps "Coming up" open. **Calculator** (`calcPress`/`_calcEval`,
  no eval): × ÷ before + −, adding-machine %, paper tape in `localStorage` (`hft_calc_tape`), Copy, "Add as expense".
- v4.8.2: the calculator is a **floating panel** (`#calc-float`, `calcOpen`/`calcMin`/`calcClose`; no screen of its own),
  opened from Settings › Tools and the iPad sidebar (under Settings). iPad/desktop: lower right, draggable by its
  title bar, stays open across screens. iPhone: docked above the tab bar. **A card bill marked pending counts as
  charged now** (`getCCSpend` cutoff skips the date check for `billPending` occurrences), so App tracked and Confirmed
  pending agree. History's Pending chip/list = `_allPendingRows()` (every pending card entry + pending card bill,
  any date), the same set the Balance card counts; "Mark all posted" clears that whole set.
- v4.8.3: **History rows are all editable**: entries → `openEntryEdit`; bills/paychecks/transfers → `editBillEvent`
  (one-date amount in `billOverrides`; the pending box shows only for card bills); card payment → `editCCPayment`
  (`ccOverrides`). Card totals now honour one-date bill amounts via `_billAmtOn(b, d)` in `getCCSpend` and
  `getScheduledCCInCycle` (they used `b.amt` before). Use `_billAmtOn` in any new code that sums bill occurrences.
- v4.8.4: **Paid on a different day** (bill sheet in History): `moveBillOccurrence` skips the scheduled occurrence
  (`billOverrides` 'skip', drops its pending flag) and adds a one-time copy on the real date named
  "<name> (paid M/D)" with `movedFrom: {id, y, m, d}`; `unmoveBill` reverses it. Workflow for an early card bill:
  "charged early?" while pending → Move once it clears.
- v4.10.1: **Days below $2,000** on Balance's 12-month chart (`_lowDays()`: walks `balProjection` day by day from today,
  a day counts when its lowest point is under `FLOOR`; returns per-month counts, stretches and total). `renderLowDays` shows a
  headline count + each stretch (dates, days, low) in `#bal-lowdays`; each month's bar gets a red "Nd" pin. v4.10.2: the yellow "Upcoming low
  balance dates" box is gone (BC); the red next-30-days warning in `renderDangerAlerts` stays.
- v4.11.0: **BB (bare bones)** (`openBareBones`, `#screen-bb`, `renderBareBones`; pill `.bb-open` next to Calm, sidebar
  "Bare bones"). Spec: claude.ai doc "Hearth BB button spec". What-if only: it READS bills/overrides/fund balances and
  WRITES ONLY `record.config.bb` = `{partnerName, paycheck, freq (biweekly|semimonthly|monthly), payday, health,
  groceriesWeek, gas, taxRate, savings, lines:[{name,amt}], essentialIds, defaults}` (`defaults` = the household's starting
  values, used by Reset; no figures in code: `_bbGeneric()` is zeros + category budgets). Bills counted (`_bbBills`): type out,
  monthly/quarterly/annual/weekly, active this month, not deleted, no "→" or allowance; monthly = this month's occurrences via
  `_billAmtOn` (so one-month overrides count); quarterly ÷3, annual ÷12, weekly ×52÷12. Gap = bare month − pay (×26÷12, or
  2/3 checks via the Average/Two-check/Three-check switch); gross = gap ÷ (1 − tax) × 12 to the $100; runway = savings ÷ gap.
  **v4.11.1: If I'm laid off** (`_bbUI`, `.bb-ui` block in the answer card; inputs card after What-if inputs). `config.bb` adds
  `uiOn, uiWeekly, uiWeeks (26), uiTax (15%), uiSevWeeks, lastDay`. Uses the AVERAGE month's gap whatever the switch shows.
  Net monthly = weekly × 52/12 × (1 − tax); checks start at lastDay (or today) + severance weeks (severance assumed to cover
  those weeks, no waiting week) and run uiWeeks weeks; savings at the end = savings − (gap − net) × months (a surplus is
  assumed saved); then floor(that ÷ gap) more months → "next job should start by".
  **v4.11.2:** BB date inputs use `bbDate` (save without re-render; only 20xx dates) + `onblur="renderBareBones()"`. Re-rendering
  on `change` threw the field away mid-typing (a part-typed year like 0002 is already a valid date). Don't re-render on a
  date input's change anywhere.
  **v4.11.3: Target job** (card after What-if inputs; block in the answer card before If I'm laid off). `config.bb` adds
  `targetLow, targetHigh` (/year, before taxes; one alone = a single figure). Take-home = salary × (1 − taxRate) ÷ 12; room =
  take-home − the AVERAGE month's gap; then whether the Optional bills' monthly total fits in the room.
- v4.12.0: **Planning tab** (`#screen-plan`, `renderPlan`, `planOpenId` = detail view; bottom tab `bn-plan` between Budget and
  History, sidebar `nav-plan` → `openPlanning`). `record.plans = [{id, name, cost, date 'YYYY-MM-DD', useHsa, funds:[fundIds],
  useChecking, added?}]`; `record.config.hsa = {bal, monthly}` (typed by hand; Hearth doesn't track the HSA otherwise).
  `_plAlloc()` takes plans in date order, each using up HSA (bal + monthly × months) → chosen funds (balance + their monthly
  `type:'save'` bill occurrences up to the date, `_plFundGrowth`) → checking room (`_plRoom(D)` = lowest `balProjection` balance
  from D through D+6 months, minus FLOOR) → "still to find". Other fund-covered bills are NOT subtracted from funds (fund covers
  don't say which fund). **Add to forecast** (`planToForecast`): once bills `<planId>_chk` (checking + still to find, paidBy
  checking) and `<planId>_fund` (fund part, with a `fundCovers` flag), `planId` on each; HSA part stays out. `plan.added =
  {cost, date, billIds, split}` locks the sources; changed cost/date offers "Update the forecast"; remove/delete takes the bills
  and flags off. The room chart = `_plRoom` on the 1st of the next 8 months.
- v4.13.0: **Someone else on the card** (`config.cardPerson`, set in Settings › On our card; no name in code). Card/credit
  entries get `user: <name>` from the `#add-person` checkbox (Add, shown for cc/credit only) or `#ee-person` (Edit sheet);
  `_isPersonEntry`, `_personSpend(from, to)`. Shown: Balance card check `#cc-person-row` (this cycle, taps to the Register
  filter), Register chip `person` with a month total, Card cycle view "Of which <name>'s", sidebar card-cycle line. Display only:
  their charges still count everywhere else. (Older entries from April carry an unused `user` field for Brian/Heidi/Charli.)
- v4.13.1: **`/charli/`** (`charli/index.html`): a standalone page for the card person, no household code in it. PIN keypad (the PIN is
  remembered in that phone's `localStorage`, `charli_card_pin`), this cycle's total (25th–24th) and count, recent charges, last cycle,
  "+ Add a charge" (Amount, Where, chips → Groceries / Meals / Coffee & treats / Shopping / Gas & transit / Entertainment / Other, Date).
  It calls only two Supabase RPCs with the anon key: `card_view(p_pin)` → `{person, entries}` (their cc/credit entries, last 100 days) and
  `card_add(p_pin, p_amt, p_note, p_cat, p_date)` (validates amount ≤ 2000, category, date within −45/+1 days; appends a pending `cc`
  entry with `user: person` to `entries[YYYY_Q#]`). The PIN is a bcrypt hash in `card_access` (RLS on, no anon access; never put the
  PIN in the repo); wrong tries go to `card_access_fails`, locked after 20 an hour. Her charges don't reach the Google Sheet, she
  can't edit or delete, and Hearth sees them after a reload (a Hearth save from a stale copy could overwrite one).
- v4.13.2: **Card person's budget** (`config.cardPersonBudget`, per card cycle, set in Settings › On our card `#set-person-budget`,
  `setCardPersonBudget`; row hidden with no person; blank = none). `_cardBudget()`, `_personBudgetText(amt)` → " of $X · $Y over" on the
  Balance `#cc-person-row` and the sidebar card-cycle line. `card_view` also returns `budget` (number or null); `/charli/` shows a bar
  (green, amber at 90%, red over), "$X left / $X over", "of $Y budget", days to go. Display only: changes no budgets or forecast.
- v4.14.0: **Opening and saving** go through three database functions, never the table: `household_open(p_code)` → `{data}`,
  `{moved: true}` or null; `household_save(p_code, p_data)` → true/false, only over a household that exists (so `doSetup`, which no
  screen leads to, can't make one); `household_recode(p_code, p_new)` → ok/short/taken/missing. `cloudGet`/`cloudSet` are the only callers
  besides **Change code** (Settings › Account, `codeOpen`/`codeSave`, 12+ characters, turned off in demo mode). A failed save shows
  `saveBar('failed')` until pressed and holds back the next toast; a code changed elsewhere shows `saveBar('moved')`. The SQL and its tests
  live in the private repo `oym-hq`, `source/hearth/`. Never put a household code in chat, a commit or a log.
- The Camry loan is serviced by Royal Credit Union; due on the 3rd from Dec 2026 (the old bill ends Oct 2026).
- Cycle dates and CC autopay schedule are partly hard-coded in `getScheduledEvents`.
- Some older views (P&L, quarter tracker) count slightly differently from the dashboard
  (e.g. checking entries); align them when touched.
- Data hygiene: occasional hand-logged entries duplicating scheduled card bills.
- Watch list (`getWatchItems`) groups by the first word of the note; `record.watchDone[key]` = ts
  hides a merchant until it charges again.
